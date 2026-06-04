Это критический узел системы. Мы должны принять файл, строго валидировать его, конвертировать в идеальный для ASR формат и сделать это **максимально эффективно**, не блокируя асинхронный цикл событий и по возможности избегая записи на диск (in-memory processing).

---

## Шаг 1.2.2.1: Обновление зависимостей

Нам понадобятся фреймворк для бота и обертка для FFmpeg.

**Обновите `pyproject.toml`:**
```toml
[tool.poetry.dependencies]
# ... предыдущие зависимости ...
aiogram = "^3.5.0"       # Современный асинхронный фреймворк для Telegram
vk-api = "^11.9.9"       # Для VK (используем longpoll или webhook)
ffmpeg-python = "^0.2.0" # Обертка над FFmpeg
```
*Действие:* Выполните `poetry install`. 
*Важно:* На сервере (или локально) должен быть установлен сам бинарный файл `ffmpeg` (например, `apt-get install ffmpeg` или `brew install ffmpeg`).

---

## Шаг 1.2.2.2: Сервис конвертации аудио (In-Memory)

Использование `ffmpeg-python` напрямую блокирует `asyncio` event loop. Чтобы сохранить высокую производительность, мы обернем вызов в `asyncio.to_thread`. Более того, мы настроим FFmpeg так, чтобы он читал из потока байтов и писал в поток байтов, **полностью исключая операции с диском**.

**Файл: `app/utils/audio_converter.py`**
```python
import io
import asyncio
import ffmpeg
from app.core.logger import logger

class AudioConverterService:
    async def convert_to_wav(self, input_bytes: bytes, input_format: str) -> bytes:
        """
        Асинхронно конвертирует аудио в формат WAV 16kHz, 16-bit, mono.
        Вся обработка происходит в оперативной памяти (pipe).
        
        :param input_bytes: Сырые байты аудиофайла (.ogg, .m4a, .opus и т.д.)
        :param input_format: Исходный формат (например, 'ogg')
        :return: Байты сконвертированного WAV файла
        """
        def _run_ffmpeg() -> bytes:
            try:
                # Настраиваем входной поток из памяти
                in_stream = ffmpeg.input('pipe:', format=input_format)
                
                # Настраиваем выходной поток в память со строгими параметрами для ASR
                # ar=16000 (частота дискретизации), ac=1 (моно), sample_fmt=s16 (16-bit)
                out_stream = in_stream.output(
                    'pipe:',
                    format='wav',
                    ar=16000,
                    ac=1,
                    sample_fmt='s16'
                )
                
                # run() блокирует поток, поэтому мы вызываем эту функцию через asyncio.to_thread
                # capture_stdout=True возвращает байты, а не пишет в файл
                out_bytes, stderr = out_stream.run(
                    input=input_bytes, 
                    capture_stdout=True, 
                    capture_stderr=True
                )
                return out_bytes
                
            except ffmpeg.Error as e:
                error_msg = e.stderr.decode('utf-8') if e.stderr else "Unknown FFmpeg error"
                logger.error("ffmpeg_conversion_failed", error=error_msg, format=input_format)
                raise ValueError(f"Audio conversion failed: {error_msg}")

        logger.debug("starting_audio_conversion", format=input_format, size_bytes=len(input_bytes))
        
        # Выполняем синхронную операцию в отдельном потоке, не блокируя main event loop
        result = await asyncio.to_thread(_run_ffmpeg)
        
        logger.info("audio_conversion_success", original_size=len(input_bytes), converted_size=len(result))
        return result

audio_converter = AudioConverterService()
```

---

## Шаг 1.2.2.3: Бот-ингейстер (Telegram)

Мы создадим роутер `aiogram`, который принимает голосовые сообщения и "кружочки" (`VideoNote`), валидирует их по метаданным (размер, длительность), скачивает, конвертирует и отправляет в пайплайн.

**Файл: `app/bot/telegram_ingestor.py`**
```python
import uuid
from aiogram import Router, F, Bot
from aiogram.types import Message, Voice, VideoNote
from aiogram.exceptions import TelegramAPIError

from app.core.config import settings
from app.core.logger import logger
from app.core.context import set_trace_id
from app.infrastructure.s3 import s3_service
from app.infrastructure.rabbitmq import rabbitmq_service
from app.utils.audio_converter import audio_converter

router = Router()

@router.message(F.voice | F.video_note)
async def handle_voice_message(message: Message, bot: Bot):
    # 1. Унификация данных для голосового и кружочка
    media: Voice | VideoNote = message.voice or message.video_note
    media_type = "voice" if message.voice else "video_note"
    
    # Генерируем trace_id для этого конкретного сообщения
    trace_id = str(uuid.uuid4())
    set_trace_id(trace_id)
    
    logger.info(
        "voice_message_received",
        chat_id=message.chat.id,
        message_id=message.message_id,
        media_type=media_type,
        file_size=media.file_size,
        duration=media.duration
    )

    # 2. Строгая валидация на стороне бота (экономим ресурсы на скачивание мусора)
    if media.file_size and media.file_size > settings.max_file_size_bytes:
        await message.answer("⚠️ Файл слишком большой. Максимальный размер: 20 МБ.")
        logger.warning("validation_failed_file_size", chat_id=message.chat.id, size=media.file_size)
        return

    if media.duration and media.duration > settings.max_audio_duration_sec:
        await message.answer("⚠️ Сообщение слишком длинное. Максимальная длительность: 3 минуты.")
        logger.warning("validation_failed_duration", chat_id=message.chat.id, duration=media.duration)
        return

    try:
        # 3. Скачивание файла в память (BytesIO)
        file = await bot.get_file(media.file_id)
        file_bytes = await bot.download_file(file.file_path)
        
        # 4. Конвертация в целевой формат
        # Telegram voice обычно приходит в .ogg (opus), video_note в .mp4
        input_format = "ogg" if media_type == "voice" else "mp4"
        wav_bytes = await audio_converter.convert_to_wav(
            input_bytes=file_bytes, 
            input_format=input_format
        )
        
        # 5. Загрузка в S3
        file_key = f"raw/{trace_id}.wav"
        upload_success = await s3_service.upload_file(file_key, wav_bytes)
        
        if not upload_success:
            raise RuntimeError("Failed to upload to S3")
            
        # 6. Публикация задачи в RabbitMQ
        await rabbitmq_service.publish_ingestion_task(
            s3_key=file_key,
            chat_id=str(message.chat.id),
            file_size=len(wav_bytes)
        )
        
        # 7. Подтверждение пользователю (неблокирующее)
        await message.answer("✅ Сообщение получено. Анализируем...")
        logger.info("ingestion_pipeline_completed", trace_id=trace_id)

    except TelegramAPIError as e:
        logger.error("telegram_api_error", error=str(e), trace_id=trace_id)
        await message.answer("❌ Произошла ошибка при получении файла. Попробуйте еще раз.")
    except Exception as e:
        logger.error("ingestion_pipeline_failed", error=str(e), trace_id=trace_id, exc_info=True)
        await message.answer("❌ Внутренняя ошибка системы. Мы уже работаем над этим.")
```

*(Примечание: Для VK логика будет аналогичной, но с использованием `vk_api` и обработки событий `message_new` с типом `audio_message`. Структура валидации и конвертации останется идентичной).*

---

## Шаг 1.2.2.4: Точка входа и интеграционное тестирование

Соберем всё вместе и проверим работу пайплайна.

**Файл: `app/main.py`** (Обновленный)
```python
import asyncio
from aiogram import Bot, Dispatcher
from app.core.config import settings
from app.core.logger import setup_logger, logger
from app.infrastructure.rabbitmq import rabbitmq_service
from app.bot.telegram_ingestor import router as telegram_router

async def main():
    setup_logger()
    logger.info("starting_voice_notes_processor")
    
    # Инициализация инфраструктуры
    await rabbitmq_service.connect()
    
    # Инициализация бота
    bot = Bot(token="YOUR_TELEGRAM_BOT_TOKEN_HERE") # Замените на реальный токен для теста
    dp = Dispatcher()
    dp.include_router(telegram_router)
    
    logger.info("bot_and_infrastructure_ready")
    
    # Запуск поллинга (для production лучше использовать webhook через aiogram.webhook)
    try:
        await dp.start_polling(bot)
    finally:
        await bot.session.close()
        await rabbitmq_service.connection.close()

if __name__ == "__main__":
    asyncio.run(main())
```

**Инструкция по тестированию:**
1. Убедитесь, что `ffmpeg` установлен в системе (`ffmpeg -version`).
2. Запустите инфраструктуру: `docker compose up -d`.
3. Вставьте реальный токен Telegram-бота в `app/main.py` (или передайте через `.env`).
4. Запустите приложение: `poetry run python -m app.main`.
5. Откройте Telegram, найдите своего бота и отправьте ему голосовое сообщение или "кружочек".
6. Наблюдайте за логами в консоли. Вы должны увидеть последовательность:
   - `voice_message_received`
   - `starting_audio_conversion`
   - `audio_conversion_success`
   - `s3_upload_success`
   - `task_published_to_rabbitmq`
   - `ingestion_pipeline_completed`
7. Зайдите в MinIO Console (`http://localhost:9001`), найдите бакет `voice-notes-raw` и убедитесь, что там появился файл `.wav`.
8. Зайдите в RabbitMQ Management (`http://localhost:15672`), откройте очередь `voice_notes_ingestion` и убедитесь, что там лежит сообщение с `trace_id` и `s3_key`.

---

### Что мы достигли на этом этапе:  
✅ **Строгая валидация на входе:** Отсечение некорректных файлов до начала дорогостоящих операций.  
✅ **Истинная асинхронность:** Использование `asyncio.to_thread` для FFmpeg гарантирует, что конвертация одного файла не заблокирует прием сообщений от других пользователей.  
✅ **In-Memory Processing:** Аудио конвертируется и передается через потоки (`pipe:`), ни разу не коснувшись диска, что критично для безопасности (152-ФЗ) и скорости.  
✅ **Сквозная трассировка:** `trace_id` сгенерирован при получении сообщения и будет сопровождать его до самого конца.  

