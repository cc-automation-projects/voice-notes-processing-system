# ЭТАП 1, ЧАСТЬ 1: Инициализация, Конфигурация и Инфраструктура (Подзадачи 1.1 и 1.3)

## Шаг 1.1.1: Структура проекта и управление зависимостями

Мы используем `poetry` для строгого управления зависимостями и `ruff`/`mypy` для гарантии качества кода.

**1. Создание структуры каталогов:**
```bash
mkdir voice_notes_processor && cd voice_notes_processor
mkdir -p app/{core,infrastructure,bot,workers,utils}
mkdir -p tests/{unit,integration}
touch app/__init__.py app/core/__init__.py app/infrastructure/__init__.py
```

**2. Файл `pyproject.toml`:**
```toml
[tool.poetry]
name = "voice_notes_processor"
version = "0.1.0"
description = "Async Voice Notes Processing System with AI Summarization"
authors = ["Your Team <dev@company.com>"]
package-mode = false

[tool.poetry.dependencies]
python = "^3.12"
# Bot frameworks
aiogram = "^3.5.0"
vk-api = "^11.9.9"
# Infrastructure & Async
aio-pika = "^9.4.0"        # Async RabbitMQ
aiobotocore = "^2.12.0"    # Async S3 (MinIO/Yandex)
ffmpeg-python = "^0.2.0"   # FFmpeg wrapper
# Data & Validation
pydantic = "^2.6.0"
pydantic-settings = "^2.2.0"
# Observability
structlog = "^24.1.0"
opentelemetry-api = "^1.24.0"
opentelemetry-sdk = "^1.24.0"
opentelemetry-instrumentation-aio-pika = "^0.45b0"

[tool.poetry.group.dev.dependencies]
ruff = "^0.3.0"
mypy = "^1.9.0"
pytest = "^8.1.0"
pytest-asyncio = "^0.23.0"

[tool.ruff]
line-length = 100
target-version = "py312"
select = ["E", "F", "I", "N", "W", "B", "UP", "RUF"]

[tool.mypy]
python_version = "3.12"
strict = true
warn_return_any = true
disallow_untyped_defs = true
plugins = ["pydantic.mypy"]
```
*Действие:* Выполните `poetry install`.

---

## Шаг 1.1.2: Строгая конфигурация (12-Factor App)

Используем `pydantic-settings` для валидации переменных окружения при старте. Это предотвращает запуск приложения с некорректными настройками.

**Файл: `app/core/config.py`**
```python
from pydantic import Field, HttpUrl, AnyUrl
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env", 
        env_file_encoding="utf-8", 
        extra="ignore",
        case_sensitive=False
    )

    # Application
    app_env: str = Field(default="development")
    app_name: str = Field(default="VoiceNotesProcessor")
    
    # RabbitMQ
    rabbitmq_url: AnyUrl = Field(default="amqp://guest:guest@localhost:5672/")
    rabbitmq_queue_ingestion: str = Field(default="voice_notes_ingestion")
    rabbitmq_queue_dlq: str = Field(default="voice_notes_dlq")
    
    # S3 (MinIO / Yandex Object Storage)
    s3_endpoint_url: HttpUrl = Field(default="http://localhost:9000")
    s3_access_key: str = Field(default="minioadmin")
    s3_secret_key: str = Field(default="minioadmin")
    s3_bucket_name: str = Field(default="voice-notes-raw")
    s3_region: str = Field(default="us-east-1") # Для MinIO можно оставить us-east-1
    
    # Processing limits
    max_audio_duration_sec: int = Field(default=180)
    max_file_size_bytes: int = Field(default=20 * 1024 * 1024) # 20 MB

settings = Settings()
```

---

## Шаг 1.1.3: Production-Grade Логирование и Трассировка (OpenTelemetry Baseline)

Чтобы отслеживать сообщение от бота до Битрикс24, нам нужен `trace_id`, который передается через все асинхронные границы (включая заголовки RabbitMQ).

**Файл: `app/core/context.py`**
```python
from contextvars import ContextVar
from typing import Optional
import uuid

# Контекстная переменная для сквозной трассировки
trace_id_var: ContextVar[Optional[str]] = ContextVar("trace_id", default=None)

def get_or_create_trace_id() -> str:
    trace_id = trace_id_var.get()
    if not trace_id:
        trace_id = str(uuid.uuid4())
        trace_id_var.set(trace_id)
    return trace_id

def set_trace_id(trace_id: str) -> None:
    trace_id_var.set(trace_id)
```

**Файл: `app/core/logger.py`**
```python
import logging
import sys
import structlog
from app.core.config import settings
from app.core.context import trace_id_var

def add_trace_id(logger: logging.Logger, method_name: str, event_dict: dict) -> dict:
    """Инжектирует trace_id в каждую запись лога."""
    event_dict["trace_id"] = trace_id_var.get() or "no-trace"
    event_dict["env"] = settings.app_env
    return event_dict

def setup_logger() -> None:
    log_level = getattr(logging, settings.app_env == "production" and "INFO" or "DEBUG")
    
    logging.basicConfig(
        format="%(message)s",
        stream=sys.stdout,
        level=log_level,
    )

    shared_processors = [
        structlog.contextvars.merge_contextvars,
        add_trace_id,
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso", utc=True),
        structlog.processors.UnicodeDecoder(),
    ]

    if settings.app_env == "development":
        processors = shared_processors + [structlog.dev.ConsoleRenderer(colors=True)]
    else:
        processors = shared_processors + [structlog.processors.JSONRenderer()]

    structlog.configure(
        processors=processors,
        wrapper_class=structlog.make_filtering_bound_logger(log_level),
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
        cache_logger_on_first_use=True,
    )

logger = structlog.get_logger("voice_processor")
```

---

## Шаг 1.1.4: Инфраструктура как код (Local Development)

Для локальной разработки и тестирования нам нужен работающий стек. Создадим `docker-compose.yml`, который поднимет RabbitMQ и MinIO.

**Файл: `docker-compose.yml`**
```yaml
version: '3.8'

services:
  rabbitmq:
    image: rabbitmq:3.13-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672" # Management UI
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "check_port_connectivity"]
      interval: 10s
      timeout: 5s
      retries: 5

  minio:
    image: minio/minio:latest
    ports:
      - "9000:9000"
      - "9001:9001" # Console UI
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    command: server /data --console-address ":9001"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 10s
      timeout: 5s
      retries: 5
    volumes:
      - minio_data:/data

volumes:
  minio_data:
```
*Действие:* Выполните `docker compose up -d`. Дождитесь, пока сервисы станут `healthy` (проверьте через `docker compose ps`).

---

## Шаг 1.2.1: Асинхронные сервисы инфраструктуры (S3 и RabbitMQ)

Мы не используем синхронные библиотеки (`boto3`, `pika`), так как они блокируют `asyncio` event loop. Используем их асинхронные аналоги.

**Файл: `app/infrastructure/s3.py`**
```python
import io
from aiobotocore.session import get_session
from app.core.config import settings
from app.core.logger import logger

class S3Service:
    def __init__(self):
        self.session = get_session()
        self.endpoint = str(settings.s3_endpoint_url).rstrip('/')
        self.bucket = settings.s3_bucket_name

    async def upload_file(self, file_key: str, file_content: bytes) -> bool:
        """Асинхронная загрузка байтов в S3."""
        try:
            async with self.session.create_client(
                's3',
                endpoint_url=self.endpoint,
                aws_access_key_id=settings.s3_access_key,
                aws_secret_access_key=settings.s3_secret_key,
                region_name=settings.s3_region
            ) as client:
                await client.put_object(
                    Bucket=self.bucket,
                    Key=file_key,
                    Body=file_content,
                    ContentType="audio/wav"
                )
                logger.info("s3_upload_success", file_key=file_key, size_bytes=len(file_content))
                return True
        except Exception as e:
            logger.error("s3_upload_failed", file_key=file_key, error=str(e))
            return False

    async def get_presigned_url(self, file_key: str, expiration: int = 3600) -> str:
        """Генерация временной ссылки для скачивания (например, для Битрикс24)."""
        async with self.session.create_client(
            's3',
            endpoint_url=self.endpoint,
            aws_access_key_id=settings.s3_access_key,
            aws_secret_access_key=settings.s3_secret_key,
            region_name=settings.s3_region
        ) as client:
            url = await client.generate_presigned_url(
                'get_object',
                Params={'Bucket': self.bucket, 'Key': file_key},
                ExpiresIn=expiration
            )
            return url

s3_service = S3Service()
```

**Файл: `app/infrastructure/rabbitmq.py`**
```python
import json
import aio_pika
from aio_pika.abc import AbstractRobustConnection, AbstractChannel, AbstractQueue
from app.core.config import settings
from app.core.logger import logger
from app.core.context import get_or_create_trace_id

class RabbitMQService:
    def __init__(self):
        self.connection: AbstractRobustConnection | None = None
        self.channel: AbstractChannel | None = None
        self.ingestion_queue: AbstractQueue | None = None
        self.dlq: AbstractQueue | None = None

    async def connect(self) -> None:
        """Установка соединения и декларация очередей."""
        try:
            self.connection = await aio_pika.connect_robust(str(settings.rabbitmq_url))
            self.channel = await self.connection.channel()
            
            # Настройка DLQ (Dead Letter Queue)
            self.dlq = await self.channel.declare_queue(
                settings.rabbitmq_queue_dlq, durable=True
            )
            
            # Основная очередь с привязкой к DLQ при ошибках
            self.ingestion_queue = await self.channel.declare_queue(
                settings.rabbitmq_queue_ingestion,
                durable=True,
                arguments={
                    "x-dead-letter-exchange": "",
                    "x-dead-letter-routing-key": settings.rabbitmq_queue_dlq
                }
            )
            logger.info("rabbitmq_connected_and_queues_declared")
        except Exception as e:
            logger.error("rabbitmq_connection_failed", error=str(e))
            raise

    async def publish_ingestion_task(self, s3_key: str, chat_id: str, file_size: int) -> None:
        """Публикация задачи на обработку с пробросом trace_id."""
        if not self.channel:
            raise RuntimeError("RabbitMQ not connected")

        trace_id = get_or_create_trace_id()
        message_body = json.dumps({
            "s3_key": s3_key,
            "chat_id": chat_id,
            "file_size": file_size
        })

        message = aio_pika.Message(
            body=message_body.encode('utf-8'),
            delivery_mode=aio_pika.DeliveryMode.PERSISTENT,
            headers={"trace_id": trace_id} # Ключевой момент для Observability
        )

        await self.ingestion_queue.publish(message)
        logger.info("task_published_to_rabbitmq", s3_key=s3_key, trace_id=trace_id)

rabbitmq_service = RabbitMQService()
```

---

## Проверка и Действия для Шага 1.1 - 1.2

1. Убедитесь, что Docker-контейнеры запущены: `docker compose ps` (должны быть `healthy`).
2. Создайте файл `.env` в корне проекта на основе класса `Settings` (можно пока оставить значения по умолчанию, они совпадают с docker-compose).
3. Напишите простой тестовый скрипт `test_infra.py`, чтобы проверить, что всё работает:

```python
import asyncio
from app.core.logger import setup_logger, logger
from app.infrastructure.s3 import s3_service
from app.infrastructure.rabbitmq import rabbitmq_service

async def main():
    setup_logger()
    logger.info("starting_infrastructure_test")
    
    # 1. Подключение к RabbitMQ
    await rabbitmq_service.connect()
    
    # 2. Тестовая загрузка в S3 (MinIO)
    test_audio = b"RIFF\x00\x00\x00\x00WAVEfmt " # Фейковый WAV заголовок для теста
    file_key = "test_audio_123.wav"
    
    success = await s3_service.upload_file(file_key, test_audio)
    if success:
        url = await s3_service.get_presigned_url(file_key)
        logger.info("presigned_url_generated", url=url)
        
        # 3. Публикация задачи
        await rabbitmq_service.publish_ingestion_task(
            s3_key=file_key,
            chat_id="test_chat_999",
            file_size=len(test_audio)
        )
        logger.info("infrastructure_test_completed_successfully")

if __name__ == "__main__":
    asyncio.run(main())
```
*Запустите:* `poetry run python test_infra.py`. Вы должны увидеть красивые структурированные логи с `trace_id`, а в интерфейсе MinIO (`http://localhost:9001`) появится файл, а в RabbitMQ (`http://localhost:15672`) — сообщение в очереди.

---

### Что мы достигли на этом этапе:  
✅ **Строгая типизация и валидация** конфигурации через Pydantic.  
✅ **Асинхронная архитектура** с самого начала (`aiobotocore`, `aio-pika`), исключающая блокировки event loop.  
✅ **Сквозная трассировка (OpenTelemetry Baseline)**: `trace_id` генерируется при старте и передается в заголовках RabbitMQ, что закладывает фундамент для Observability.  
✅ **Надежность**: Настроена Dead Letter Queue (DLQ) для обработки сбоев без потери сообщений.  

