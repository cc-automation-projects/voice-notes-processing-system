Это финальный шаг бизнес-пайплайна. Наша задача — не просто "создать тикет", а сделать это **максимально надежно**, красиво оформив данные для оператора и гарантировав, что сбой CRM не положит всю систему (благодаря Circuit Breaker и Dead Letter Queue).

---

## Шаг 4.1: Зависимости и Конфигурация

Нам понадобятся асинхронный HTTP-клиент и библиотека для реализации паттерна Circuit Breaker.

**1. Обновите `pyproject.toml`:**
```toml
[tool.poetry.dependencies]
# ... предыдущие зависимости ...
httpx = "^0.27.0"          # Современный асинхронный HTTP-клиент
pybreaker = "^1.0.2"       # Реализация паттерна Circuit Breaker
```
*Действие:* Выполните `poetry install`.

**2. Обновите `app/core/config.py`:**
```python
    # Bitrix24 Integration
    bitrix24_webhook_url: str = Field(default="https://your-domain.bitrix24.ru/rest/1/your_webhook_token/")
    bitrix24_timeout_sec: float = Field(default=3.0) # Жесткий таймаут для REST API
    bitrix24_cb_fail_max: int = Field(default=3)     # Сколько ошибок подряд, чтобы "разомкнуть" цепь
    bitrix24_cb_reset_timeout: int = Field(default=60) # Секунд до попытки восстановления
```

---

## Шаг 4.2: Асинхронный клиент Битрикс24 с Circuit Breaker

**Критически важный нюанс Битрикс24:** Даже при HTTP-ошибке (например, 500 или 400), Битрикс часто возвращает HTTP-статус `200 OK`, а ошибку кладет в тело ответа: `{"error": "ERROR_CODE", "error_description": "..."}`. Мы должны это обрабатывать.

Также, библиотека `pybreaker` синхронна. Чтобы не блокировать `asyncio` event loop, мы обернем её вызов в `asyncio.to_thread`.

**Файл: `app/integrations/bitrix24.py`**
```python
import asyncio
import json
import pybreaker
import httpx
from typing import Dict, Any, Optional

from app.core.config import settings
from app.core.logger import logger
from app.models.nlu import LLMAnalysisResult, FallbackResponse

# 1. Настраиваем Circuit Breaker
# Если 3 запроса подряд падают, "цепь размыкается" на 60 секунд.
# Все запросы в этот период мгновенно возвращают ошибку, не нагружая Битрикс и не вешая воркер.
bitrixCircuitBreaker = pybreaker.CircuitBreaker(
    fail_max=settings.bitrix24_cb_fail_max,
    reset_timeout=settings.bitrix24_cb_reset_timeout
)

class Bitrix24Client:
    def __init__(self):
        # Создаем один HTTP-клиент на все приложение для переиспользования соединений (connection pooling)
        # Ограничиваем максимальное количество одновременных соединений к одному хосту
        limits = httpx.Limits(max_connections=50, max_keepalive_connections=20)
        self.client = httpx.AsyncClient(
            timeout=settings.bitrix24_timeout_sec,
            limits=limits,
            headers={"Content-Type": "application/json"}
        )
        self.base_url = settings.bitrix24_webhook_url.rstrip('/')
        logger.info("bitrix24_client_initialized_with_circuit_breaker")

    def _check_bitrix_error(self, response: httpx.Response) -> None:
        """Битрикс24 специфичная проверка: ошибка может быть внутри HTTP 200 OK."""
        response.raise_for_status() # Ловим реальные HTTP ошибки (404, 502, 504)
        
        data = response.json()
        if "error" in data:
            raise ValueError(f"Bitrix24 API Error: {data['error']} - {data.get('error_description', '')}")

    async def create_ticket_with_ai_context(
        self,
        chat_id: str,
        original_masked_text: str,
        analysis: LLMAnalysisResult | FallbackResponse,
        audio_presigned_url: str,
        trace_id: str
    ) -> Dict[str, Any]:
        """
        Создает Лид (или Обращение) в Битрикс24 с богатым HTML-комментарием от AI.
        """
        # Формируем красивый HTML для комментария Битрикс24
        sentiment_emoji = {"negative": "😡", "neutral": "😐", "positive": "😊", "unknown": "❓"}
        emoji = sentiment_emoji.get(analysis.sentiment.value, "❓")
        
        is_fallback_tag = "⚠️ <b>(AI недоступен, показан fallback)</b><br><br>" if getattr(analysis, 'is_fallback', False) else ""

        comment_html = f"""
        {is_fallback_tag}
        <b>🤖 AI-Анализ голосового сообщения</b><br><br>
        <b>📝 Суть:</b> {analysis.summary}<br>
        <b>🏷️ Сущности:</b> {json.dumps(analysis.entities, ensure_ascii=False) if analysis.entities else "Не извлечено"}<br>
        <b>⚠️ Настроение:</b> {emoji} {analysis.sentiment.value.upper()}<br><br>
        <hr>
        <b>💬 Черновик ответа для отправки:</b><br>
        <i style="color: #2067b0;">{analysis.draft_reply}</i><br><br>
        <a href="{audio_presigned_url}" target="_blank">🎧 Прослушать исходное аудио</a><br>
        <small style="color: #999;">Trace ID: {trace_id}</small>
        """

        # Данные для создания Лида (можно адаптировать под Сделку/Обращение)
        lead_fields = {
            "TITLE": f"Голосовое сообщение от {chat_id}",
            "SOURCE_ID": "VOICE_BOT",
            "COMMENTS": comment_html,
            # Здесь можно добавить маппинг сущностей в пользовательские поля (UF_CRM_...)
            # "UF_CRM_VOICE_SUMMARY": analysis.summary,
        }

        # 2. Оборачиваем синхронный Circuit Breaker в asyncio.to_thread, чтобы не блокировать event loop
        def _make_request() -> Dict[str, Any]:
            @bitrixCircuitBreaker
            def _protected_request():
                response = self.client.post(
                    f"{self.base_url}/crm.lead.add.json",
                    json={"fields": lead_fields}
                )
                self._check_bitrix_error(response)
                return response.json().get("result", {})
            
            return _protected_request()

        try:
            logger.info("bitrix24_creating_lead", chat_id=chat_id, trace_id=trace_id)
            result = await asyncio.to_thread(_make_request)
            logger.info("bitrix24_lead_created_successfully", lead_id=result.get("id"), trace_id=trace_id)
            return result
            
        except pybreaker.CircuitBreakerError:
            logger.critical(
                "bitrix24_circuit_breaker_open", 
                trace_id=trace_id, 
                msg="Битрикс24 недоступен, запрос отклонен для защиты системы"
            )
            raise # Воркер поймает это и отправит в DLQ
            
        except Exception as e:
            logger.error("bitrix24_api_request_failed", error=str(e), trace_id=trace_id)
            raise

    async def close(self):
        await self.client.aclose()

bitrix_client = Bitrix24Client()
```

---

## Шаг 4.3: Bitrix24 Worker (Завершение EDA-цепочки)

Теперь создаем финального потребителя, который забирает результат от NLU-воркера и стучится в CRM.

**Файл: `app/workers/bitrix_worker.py`**
```python
import json
import aio_pika
from app.core.logger import logger
from app.core.context import set_trace_id
from app.core.config import settings
from app.infrastructure.rabbitmq import rabbitmq_service
from app.infrastructure.s3 import s3_service
from app.integrations.bitrix24 import bitrix_client
from app.models.nlu import LLMAnalysisResult, FallbackResponse

class BitrixWorker:
    def __init__(self):
        self.is_running = False
        self.queue_name = "bitrix_integration"

    async def start(self):
        if not rabbitmq_service.connection:
            await rabbitmq_service.connect()
            
        self.is_running = True
        
        # Декларируем очередь с привязкой к DLQ
        bitrix_queue = await rabbitmq_service.channel.declare_queue(
            self.queue_name,
            durable=True,
            arguments={
                "x-dead-letter-exchange": "",
                "x-dead-letter-routing-key": settings.rabbitmq_queue_dlq
            }
        )
        
        await bitrix_queue.set_qos(prefetch_count=1) # CRM операции тяжелые, берем по одной
        await bitrix_queue.consume(self._process_message)
        logger.info("bitrix_worker_started_listening", queue=self.queue_name)

    async def _process_message(self, message: aio_pika.IncomingMessage):
        async with message.process(requeue=False):
            trace_id = message.headers.get("trace_id", "no-trace")
            set_trace_id(trace_id)
            
            try:
                body = json.loads(message.body.decode('utf-8'))
                s3_key = body["s3_key"]
                chat_id = body["chat_id"]
                original_masked_text = body["original_masked_text"]
                analysis_data = body["analysis"]
                
                logger.info("bitrix_integration_started", s3_key=s3_key, trace_id=trace_id)
                
                # 1. Восстанавливаем объект анализа из словаря
                if analysis_data.get("is_fallback"):
                    analysis = FallbackResponse(**analysis_data)
                else:
                    analysis = LLMAnalysisResult(**analysis_data)
                
                # 2. Получаем временную ссылку на аудио (HITL: оператор должен иметь возможность послушать оригинал)
                audio_url = await s3_service.get_presigned_url(s3_key, expiration=86400) # 24 часа
                
                # 3. Создаем тикет в Битрикс24
                await bitrix_client.create_ticket_with_ai_context(
                    chat_id=chat_id,
                    original_masked_text=original_masked_text,
                    analysis=analysis,
                    audio_presigned_url=audio_url,
                    trace_id=trace_id
                )
                
                logger.info("bitrix_pipeline_completed_successfully", trace_id=trace_id)
                
            except Exception as e:
                logger.error(
                    "bitrix_worker_processing_failed", 
                    error=str(e), 
                    trace_id=trace_id, 
                    exc_info=True
                )
                # Исключение здесь автоматически отправит сообщение в Dead Letter Queue (DLQ)
                raise

bitrix_worker = BitrixWorker()
```

---

## Шаг 4.4: Модификация NLU Воркера для замыкания цепи

NLU-воркер больше не должен просто логировать результат. Он должен передать эстафету Bitrix-воркеру.

**Обновите `app/workers/nlu_worker.py` (фрагмент метода `_process_message`):**
```python
                # ... (предыдущий код: вызов LLM, логирование) ...
                
                # НОВОЕ: Публикация в очередь bitrix_integration
                bitrix_task_body = json.dumps({
                    "s3_key": s3_key,
                    "chat_id": chat_id,
                    "original_masked_text": masked_text,
                    "analysis": analysis.model_dump()
                })
                
                bitrix_message = aio_pika.Message(
                    body=bitrix_task_body.encode('utf-8'),
                    delivery_mode=aio_pika.DeliveryMode.PERSISTENT,
                    headers={"trace_id": trace_id}
                )
                
                await rabbitmq_service.channel.default_exchange.publish(
                    bitrix_message,
                    routing_key="bitrix_integration"
                )
                
                logger.info("nlu_published_to_bitrix_queue", trace_id=trace_id)
```

---

## Шаг 4.5: Интеграция и Финальное Тестирование Пайплайна

Собираем все компоненты в точке входа.

**Обновите `app/main.py`:**
```python
import asyncio
from aiogram import Bot, Dispatcher
from app.core.config import settings
from app.core.logger import setup_logger, logger
from app.infrastructure.rabbitmq import rabbitmq_service
from app.bot.telegram_ingestor import router as telegram_router
from app.workers.asr_worker import asr_worker
from app.workers.nlu_worker import nlu_worker
from app.workers.bitrix_worker import bitrix_worker # <-- НОВЫЙ ИМПОРТ

async def main():
    setup_logger()
    logger.info("starting_full_voice_notes_processor_system")
    
    await rabbitmq_service.connect()
    
    # Запуск всех трех воркеров в фоне
    asr_task = asyncio.create_task(asr_worker.start())
    nlu_task = asyncio.create_task(nlu_worker.start())
    bitrix_task = asyncio.create_task(bitrix_worker.start())
    
    bot = Bot(token="YOUR_TELEGRAM_BOT_TOKEN_HERE")
    dp = Dispatcher()
    dp.include_router(telegram_router)
    
    logger.info("system_ready: bot, asr, nlu, and bitrix workers are running")
    
    try:
        await dp.start_polling(bot)
    finally:
        logger.info("shutting_down_system")
        for task in (asr_task, nlu_task, bitrix_task):
            task.cancel()
        await bot.session.close()
        await rabbitmq_service.connection.close()
        await bitrix_client.close() # Закрываем HTTP сессии

if __name__ == "__main__":
    asyncio.run(main())
```

**Инструкция по комплексному тестированию (End-to-End):**
1. Убедитесь, что в `.env` прописаны корректные `YANDEX_CLOUD_FOLDER_ID`, `YANDEX_CLOUD_IAM_TOKEN` и `BITRIX24_WEBHOOK_URL`.
2. Запустите систему: `poetry run python -m app.main`.
3. Отправьте боту в Telegram голосовое сообщение, например: *"Добрый день, я не могу войти в личный кабинет, мой номер 89991234567, очень срочно!"*.
4. Наблюдайте за логами. Вы должны увидеть идеальную цепочку событий с **одним и тем же `trace_id`**:
   - `[bot] voice_message_received`
   - `[bot] task_published_to_rabbitmq`
   - `[asr] processing_ingestion_task`
   - `[asr] asr_published_to_nlu_queue`
   - `[nlu] nlu_processing_started`
   - `[nlu] nlu_published_to_bitrix_queue`
   - `[bitrix] bitrix_integration_started`
   - `[bitrix] bitrix24_lead_created_successfully`
5. Зайдите в свой Битрикс24. Вы должны увидеть новый Лид, в комментарии к которому будет красиво отформатированный HTML-текст с саммари, извлеченным (и замаскированным!) номером телефона, оценкой сентимента ("negative" или "neutral"), готовым черновиком ответа и **рабочей ссылкой** на прослушивание исходного аудио.

---

### Что мы достигли на ЭТАПЕ 4:  
✅ **Human-in-the-Loop (HITL) в действии:** Оператор получает не "черный ящик", а структурированную сводку с возможностью в один клик прослушать оригинал и проверить корректность черновика перед отправкой.  
✅ **Железобетонная отказоустойчивость (Circuit Breaker):** Если Битрикс24 начнет "тормозить" или вернет 500 ошибку, `pybreaker` разомкнет цепь. Воркер не зависнет, а сообщение уйдет в DLQ для последующего ручного или автоматического ретрая, защищая всю систему от каскадного отказа.  
✅ **Специфичная обработка ошибок Битрикс24:** Реализована проверка `{"error": ...}` внутри HTTP 200 OK, что является частой причиной скрытых багов в интеграциях с этой CRM.  
✅ **Завершенная Event-Driven Архитектура:** Пайплайн `Bot -> ASR -> NLU -> Bitrix` полностью асинхронен, масштабируем и наблюдаем через единый `trace_id`.  

