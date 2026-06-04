Это интеллектуальный центр системы. Здесь мы должны превратить сырой (но уже замаскированный) текст в структурированные данные и готовый ответ, при этом гарантируя, что система **никогда не зависнет** и не сломается из-за капризов LLM. Мы реализуем это через строгую валидацию схем (Pydantic V2) и паттерн Graceful Degradation.

Для соблюдения принципов Event-Driven Architecture (EDA), мы разделим пайплайн: ASR-воркер после маскирования будет публиковать событие в новую очередь `nlu_processing`, а новый NLU-воркер будет его обрабатывать.

---

## Шаг 3.1: Модели данных и строгий вывод (Structured Output)

Мы используем Pydantic V2, чтобы заставить LLM возвращать строго типизированный JSON. Это исключает необходимость писать хрупкие регулярные выражения для парсинга ответа.

**Файл: `app/models/nlu.py`**
```python
from enum import Enum
from typing import Dict, Any, Optional
from pydantic import BaseModel, Field, field_validator

class Sentiment(str, Enum):
    NEGATIVE = "negative"
    NEUTRAL = "neutral"
    POSITIVE = "positive"
    UNKNOWN = "unknown"

class LLMAnalysisResult(BaseModel):
    """Строгая схема ответа от LLM."""
    summary: str = Field(
        description="Краткая суть обращения клиента в 1-2 предложениях. Без воды."
    )
    entities: Dict[str, Any] = Field(
        default_factory=dict,
        description="Извлеченные сущности: номер заказа, сумма, дата, имя и т.д."
    )
    sentiment: Sentiment = Field(
        description="Эмоциональная окраска сообщения клиента."
    )
    draft_reply: str = Field(
        description="Вежливый, готовый к отправке черновик ответа оператором. Должен решать проблему, описанную в summary."
    )

    @field_validator('draft_reply')
    @classmethod
    def draft_must_not_be_empty(cls, v: str) -> str:
        if not v or len(v.strip()) < 10:
            raise ValueError("Черновик ответа слишком короткий или пустой")
        return v.strip()

class FallbackResponse(BaseModel):
    """Схема ответа при сбое или таймауте LLM (Graceful Degradation)."""
    summary: str
    entities: Dict[str, Any] = {}
    sentiment: Sentiment = Sentiment.UNKNOWN
    draft_reply: str = "Здравствуйте! Мы получили ваше голосовое сообщение. Оператор уже изучает его и ответит вам в ближайшее время. Спасибо за ожидание!"
    is_fallback: bool = True
```

---

## Шаг 3.2: Сервис LLM с поддержкой Graceful Degradation

Мы реализуем клиент для YandexGPT Pro (как наиболее доступный для тестирования вариант с гарантией 152-ФЗ). Архитектура позволяет легко заменить его на локальный `vLLM` (Llama 3), просто изменив URL и заголовки.

**Файл: `app/services/llm_nlu.py`**
```python
import json
import asyncio
import httpx
from tenacity import retry, stop_after_attempt, wait_fixed, retry_if_exception_type

from app.core.config import settings
from app.core.logger import logger
from app.models.nlu import LLMAnalysisResult, FallbackResponse, Sentiment

# Системный промпт, заточенный на строгий JSON и Tone-of-Voice
SYSTEM_PROMPT = """Ты — интеллектуальный помощник оператора контакт-центра.
Твоя задача: проанализировать транскрипцию голосового сообщения клиента и вернуть СТРОГО валидный JSON.

ПРАВИЛА:
1. Возвращай ТОЛЬКО JSON, без markdown-оберток (без ```json).
2. summary: 1-2 предложения, только факты.
3. entities: извлеки номера заказов, суммы, даты. Если нет, оставь пустым объектом {}.
4. sentiment: оцени настроение (negative, neutral, positive).
5. draft_reply: напиши вежливый, эмпатичный ответ от имени компании, который решает проблему клиента. Используй официальный, но дружелюбный тон.
"""

class LLMService:
    def __init__(self):
        # Используем один HTTP-клиент на приложение для connection pooling
        self.client = httpx.AsyncClient(timeout=5.0) # Базовый таймаут HTTP
        self.endpoint = "https://llm.api.cloud.yandex.net/foundationModels/v1/completion"
        logger.info("llm_service_initialized")

    def _build_payload(self, masked_text: str) -> dict:
        return {
            "modelUri": f"gpt://{settings.yandex_cloud_folder_id}/yandexgpt/latest",
            "completionOptions": {
                "stream": False,
                "temperature": 0.1, # Критически важно: низкая температура для детерминированного JSON
                "maxTokens": "500"
            },
            "messages": [
                {"role": "system", "text": SYSTEM_PROMPT},
                {"role": "user", "text": f"Транскрипция сообщения клиента:\n\n{masked_text}"}
            ]
        }

    @retry(
        stop=stop_after_attempt(2), # Максимум 2 попытки (оригинал + 1 retry при ошибке парсинга)
        wait=wait_fixed(0.5),
        retry=retry_if_exception_type(ValueError), # Ретраим только ошибки валидации Pydantic
        reraise=True
    )
    async def _generate_and_parse(self, masked_text: str, previous_error: str = "") -> LLMAnalysisResult:
        headers = {
            "Authorization": f"Bearer {settings.yandex_cloud_iam_token}",
            "x-folder-id": settings.yandex_cloud_folder_id,
            "Content-Type": "application/json"
        }
        
        prompt = SYSTEM_PROMPT
        if previous_error:
            prompt += f"\n\nВ предыдущей попытке ты допустил ошибку: {previous_error}. Исправь JSON и верни только его."

        payload = self._build_payload(masked_text)
        # Переопределяем системный промпт в payload, если был предыдущий error
        if previous_error:
            payload["messages"][0]["text"] = prompt

        response = await self.client.post(self.endpoint, json=payload, headers=headers)
        response.raise_for_status()
        data = response.json()
        
        raw_text = data["result"]["alternatives"][0]["message"]["text"].strip()
        
        # Очистка от возможных markdown-оберток, которые LLM иногда добавляет вопреки инструкциям
        if raw_text.startswith("```json"):
            raw_text = raw_text[7:]
        if raw_text.endswith("```"):
            raw_text = raw_text[:-3]
            
        raw_text = raw_text.strip()

        # Строгая валидация через Pydantic V2
        try:
            return LLMAnalysisResult.model_validate_json(raw_text)
        except Exception as e:
            logger.warning("llm_json_validation_failed", raw_text_preview=raw_text[:100], error=str(e))
            raise ValueError(f"Invalid JSON from LLM: {str(e)}")

    async def analyze_with_fallback(self, masked_text: str) -> LLMAnalysisResult | FallbackResponse:
        """
        Обертка с жестким таймаутом для реализации Graceful Degradation.
        """
        try:
            # Жесткий таймаут 2.0 секунды на весь процесс генерации и парсинга
            result = await asyncio.wait_for(
                self._generate_and_parse(masked_text),
                timeout=2.0
            )
            result.is_fallback = False # type: ignore
            return result
            
        except asyncio.TimeoutError:
            logger.warning("llm_analysis_timeout_fallback_triggered", text_preview=masked_text[:50])
            return FallbackResponse(summary=f"Транскрипция: {masked_text[:100]}...")
            
        except Exception as e:
            logger.error("llm_analysis_critical_error_fallback_triggered", error=str(e))
            return FallbackResponse(summary=f"Ошибка AI: {masked_text[:100]}...")

llm_service = LLMService()
```

---

## Шаг 3.3: NLU Воркер (Event-Driven Processing)

Теперь мы создаем отдельный воркер, который слушает очередь `nlu_processing`. ASR-воркер (из Этапа 2) должен быть слегка модифицирован, чтобы публиковать сюда, а не просто логировать.

**Файл: `app/workers/nlu_worker.py`**
```python
import json
import aio_pika
from app.core.logger import logger
from app.core.context import set_trace_id
from app.core.config import settings
from app.infrastructure.rabbitmq import rabbitmq_service
from app.services.llm_nlu import llm_service
from app.models.nlu import LLMAnalysisResult, FallbackResponse

class NLUWorker:
    def __init__(self):
        self.is_running = False
        self.queue_name = "nlu_processing"

    async def start(self):
        if not rabbitmq_service.connection:
            await rabbitmq_service.connect()
            
        self.is_running = True
        
        # Декларируем очередь для NLU (с привязкой к DLQ)
        nlu_queue = await rabbitmq_service.channel.declare_queue(
            self.queue_name,
            durable=True,
            arguments={
                "x-dead-letter-exchange": "",
                "x-dead-letter-routing-key": settings.rabbitmq_queue_dlq
            }
        )
        
        await nlu_queue.set_qos(prefetch_count=2) # NLU может быть тяжелее, берем по 2 задачи
        await nlu_queue.consume(self._process_message)
        logger.info("nlu_worker_started_listening", queue=self.queue_name)

    async def _process_message(self, message: aio_pika.IncomingMessage):
        async with message.process(requeue=False):
            trace_id = message.headers.get("trace_id", "no-trace")
            set_trace_id(trace_id)
            
            try:
                body = json.loads(message.body.decode('utf-8'))
                s3_key = body["s3_key"]
                chat_id = body["chat_id"]
                masked_text = body["masked_text"]
                
                logger.info("nlu_processing_started", s3_key=s3_key, trace_id=trace_id)
                
                # 1. Вызов LLM с гарантированным таймаутом (Graceful Degradation)
                analysis = await llm_service.analyze_with_fallback(masked_text)
                
                # 2. Логирование результата
                if isinstance(analysis, FallbackResponse):
                    logger.warning("nlu_completed_with_fallback", trace_id=trace_id)
                else:
                    logger.info(
                        "nlu_completed_successfully", 
                        trace_id=trace_id,
                        sentiment=analysis.sentiment.value,
                        entities_count=len(analysis.entities)
                    )
                
                # 3. Подготовка данных для Этапа 4 (Битрикс24)
                # В реальной системе мы бы опубликовали это в очередь `bitrix_integration`
                # Для демонстрации мы просто логируем финальный результат пайплайна
                final_payload = {
                    "s3_key": s3_key,
                    "chat_id": chat_id,
                    "original_masked_text": masked_text,
                    "analysis": analysis.model_dump()
                }
                
                logger.info(
                    "pipeline_ready_for_bitrix", 
                    trace_id=trace_id,
                    draft_preview=analysis.draft_reply[:50]
                )
                
                # TODO Этап 4: await bitrix_service.create_ticket(final_payload)
                
            except Exception as e:
                logger.error(
                    "nlu_worker_processing_failed", 
                    error=str(e), 
                    trace_id=trace_id, 
                    exc_info=True
                )
                raise # Отправит в DLQ

nlu_worker = NLUWorker()
```

---

## Шаг 3.4: Модификация ASR Воркера для EDA

Чтобы цепочка замкнулась, обновим ASR-воркер, чтобы он публиковал результат в очередь `nlu_processing`.

**Обновите `app/workers/asr_worker.py` (фрагмент метода `_process_message`):**
```python
                # ... (предыдущий код: скачивание, ASR, PII Masking) ...
                
                masked_text = pii_masking_service.mask_text(full_text)
                
                # НОВОЕ: Публикация в очередь NLU вместо простого логирования
                nlu_task_body = json.dumps({
                    "s3_key": s3_key,
                    "chat_id": chat_id,
                    "masked_text": masked_text
                })
                
                nlu_message = aio_pika.Message(
                    body=nlu_task_body.encode('utf-8'),
                    delivery_mode=aio_pika.DeliveryMode.PERSISTENT,
                    headers={"trace_id": trace_id}
                )
                
                # Публикуем в очередь nlu_processing
                await rabbitmq_service.channel.default_exchange.publish(
                    nlu_message,
                    routing_key="nlu_processing"
                )
                
                logger.info("asr_published_to_nlu_queue", trace_id=trace_id)
```

---

## Шаг 3.5: Интеграция и Тестирование

Обновим `app/main.py`, чтобы запустить оба воркера.

**Обновите `app/main.py`:**
```python
import asyncio
from aiogram import Bot, Dispatcher
from app.core.config import settings
from app.core.logger import setup_logger, logger
from app.infrastructure.rabbitmq import rabbitmq_service
from app.bot.telegram_ingestor import router as telegram_router
from app.workers.asr_worker import asr_worker
from app.workers.nlu_worker import nlu_worker # <-- НОВЫЙ ИМПОРТ

async def main():
    setup_logger()
    logger.info("starting_voice_notes_processor_system")
    
    await rabbitmq_service.connect()
    
    # Запуск обоих воркеров в фоне
    asr_task = asyncio.create_task(asr_worker.start())
    nlu_task = asyncio.create_task(nlu_worker.start())
    
    bot = Bot(token="YOUR_TELEGRAM_BOT_TOKEN_HERE")
    dp = Dispatcher()
    dp.include_router(telegram_router)
    
    logger.info("system_ready: bot, asr_worker, and nlu_worker are running")
    
    try:
        await dp.start_polling(bot)
    finally:
        logger.info("shutting_down_system")
        asr_task.cancel()
        nlu_task.cancel()
        await bot.session.close()
        await rabbitmq_service.connection.close()

if __name__ == "__main__":
    asyncio.run(main())
```

**Инструкция по тестированию Этапа 3:**
1. Убедитесь, что в `.env` прописаны `YANDEX_CLOUD_FOLDER_ID` и `YANDEX_CLOUD_IAM_TOKEN`.
2. Запустите систему: `poetry run python -m app.main`.
3. Отправьте боту голосовое сообщение с конкретными данными, например: *"Здравствуйте, мой номер 89001112233, я не могу оплатить заказ номер 554433, у меня ошибка, я очень расстроен"*.
4. Наблюдайте за логами. Вы должны увидеть:
   - `asr_published_to_nlu_queue`
   - `nlu_processing_started`
   - `nlu_completed_successfully` (или `nlu_completed_with_fallback`, если вы искусственно занизите таймаут в коде до 0.1 сек для проверки).
5. В логе `nlu_completed_successfully` вы увидите, что сентимент определен как `negative`, а в `draft_reply` сгенерирован вежливый текст, предлагающий помощь с заказом 554433, при этом номер телефона в исходных данных был заменен на `[ТЕЛЕФОН_СКРЫТ]`.

---

### Что мы достигли на ЭТАПЕ 3:  
✅ **Строгий Structured Output:** Использование Pydantic V2 гарантирует, что мы получаем предсказуемую структуру данных, а не "поток сознания" от LLM.  
✅ **Настоящий Graceful Degradation:** `asyncio.wait_for` с таймаутом 2.0 секунды гарантирует, что если YandexGPT "задумается", система мгновенно вернет безопасный `FallbackResponse`, не блокируя очередь и не заставляя клиента ждать.  
✅ **Чистая Event-Driven Архитектура:** Разделение на `asr_worker` и `nlu_worker` позволяет масштабировать их независимо. Если NLU требует больше ресурсов (GPU), мы можем запустить 10 копий `nlu_worker`, не трогая `asr_worker`.  
✅ **Ретраи при ошибках парсинга:** Механизм `tenacity` автоматически дает LLM второй шанс исправить JSON, если он случайно добавил лишние символы, повышая общую надежность пайплайна.  

