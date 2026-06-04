# 🎙️ Voice Notes Processing System (AI Copilot)

[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![FastAPI & aiogram](https://img.shields.io/badge/FastAPI%20%26%20aiogram-Async-green.svg)](https://fastapi.tiangolo.com/)
[![License](https://img.shields.io/badge/License-Internal%20Enterprise-gray.svg)]()
[![Compliance](https://img.shields.io/badge/Compliance-152--FZ%20Ready-brightgreen.svg)]()

**Enterprise-система интеллектуальной обработки асинхронных голосовых сообщений.** 
Мгновенно превращает длинные голосовые сообщения (до 3 минут) из мессенджеров в структурированные тикеты в Битрикс24 с кратким AI-саммари, извлеченными сущностями и готовым черновиком ответа для оператора.

---

## 📖 О проекте

### 🎯 Проблема и Решение
**Проблема:** Операторы контакт-центров тратят слишком много времени на прослушивание длинных голосовых сообщений (1–3 минуты) и ручной ввод данных, что увеличивает время обработки (AHT) и нагрузку на персонал.

**Решение:** Асинхронный микросервисный пайплайн, который автоматически обрабатывает входящие голосовые сообщения (войсы, «кружочки») из мессенджеров (Telegram, VK, Yandex MAX), избавляя оператора от рутины.

### ⚙️ Как работает система (Пайплайн)
Вместо ручного прослушивания и набора текста, система автоматически:
1. 📥 **Принимает** аудиофайл от бота и валидирует его.
2. 🎙️ **Транскрибирует** речь в текст с таймкодами *локально* (на GPU-серверах компании).
3. 🧠 **Анализирует** текст через LLM: определяет намерение, извлекает ключевые сущности (номер заказа, сумма, дата) и оценивает сентимент клиента.
4. 📝 **Формирует** обращение (Лид/Сделку) в Битрикс24, где вместо «сырой» расшифровки оператор видит **краткое AI-саммари** и **готовый черновик ответа**.
5. 👨‍💻 **Передает управление** оператору (принцип Human-in-the-Loop): он читает саммари, при необходимости правит черновик и нажимает «Отправить».

### 🚀 Ключевые особенности архитектуры
Наше решение работает полностью асинхронно и локально (On-Premise), обеспечивая:
* **Мгновенный прием:** Нативная интеграция с Telegram, VK, Yandex MAX.
* **Приватная транскрибация:** Использование Faster-Whisper без отправки аудио в публичные облака.
* **Безопасность данных (152-ФЗ):** Автоматическое маскирование PII (Presidio) *строго перед* анализом LLM.
* **Умная генерация:** Структурирование данных и создание черновиков через YandexGPT Pro / Llama 3.
* **Бесшовная интеграция:** Rich-форматирование тикетов в Битрикс24 с гарантией доставки (Circuit Breaker + DLQ).

### 💼 Бизнес-задачи и ожидаемый эффект
1. **Кардинальное сокращение AHT (Average Handling Time):** Полное исключение этапа прослушивания аудио и ручного набора текста оператором.
2. **Рост пропускной способности КЦ:** Увеличение количества обработанных обращений в 2–3 раза за смену благодаря готовым черновикам ответов.
3. **Стандартизация качества коммуникации:** AI генерирует ответы, строго соответствующие Tone-of-Voice бренда и скриптам, нивелируя «человеческий фактор».
4. **100% Compliance (152-ФЗ):** Полный отказ от отправки голосовых данных клиентов во внешние облачные сервисы распознавания речи.

---

## 🏗️ Архитектура системы

### 1. Высокоуровневая архитектура компонентов
Система построена на принципах Event-Driven Architecture (EDA) с четким разделением ответственности между микросервисами-воркерами.

```mermaid
graph TD
    subgraph ClientLayer [Клиентский уровень]
        User[👤 Клиент]
        Messenger[💬 Telegram / VK / MAX]
    end

    subgraph Ingestion [Прием и Валидация]
        Bot[🤖 Async Bot Ingestor]
        FFmpeg[⚙️ In-Memory Audio Converter]
    end

    subgraph EventBus [Event-Driven Core]
        MQ[(📨 RabbitMQ)]
        DLQ[(🚨 Dead Letter Queue)]
    end

    subgraph AIWorkers [AI Processing Workers]
        ASR[🎙️ Faster-Whisper Worker]
        PII[🔒 Presidio Masking]
        NLU[🧠 LLM NLU & Draft Generator]
    end

    subgraph Integrations [Интеграции и Хранилища]
        S3[(🗄️ S3 / MinIO)]
        Bitrix[🏢 Битрикс24 REST API]
        Redis[(⚡ Redis: Idempotency)]
    end

    User -->|Voice Note| Messenger
    Messenger -->|Webhook| Bot
    Bot -->|Download & Validate| FFmpeg
    FFmpeg -->|Upload WAV| S3
    FFmpeg -->|Publish Task| MQ
    
    MQ -->|Consume| ASR
    ASR -->|Transcribe| PII
    PII -->|Publish Masked Text| MQ
    
    MQ -->|Consume| NLU
    NLU -->|Generate Draft| MQ
    
    MQ -->|Consume| BitrixWorker[📝 Bitrix24 Worker]
    BitrixWorker -->|Create Lead + Rich Comment| Bitrix
    
    Redis -.->|Check Dupes| ASR
    ASR -.->|On Error| DLQ
    NLU -.->|On Error| DLQ
    BitrixWorker -.->|On Error| DLQ
```

### 2. Поток данных в реальном времени (Real-time Data Flow)
Детализация пайплайна обработки одного голосового сообщения. Все этапы оптимизированы для достижения P95 latency < 3 секунд.

```mermaid
graph LR
    A[🎤 Голосовое сообщение] --> B{Валидация: < 20MB, < 3 мин}
    B -->|Fail| C[Отклонить с ошибкой]
    B -->|Pass| D[Конвертация in-memory: WAV 16kHz mono]
    D --> E[Загрузка в S3 + Публикация в RabbitMQ]
    E --> F[ASR Worker: Faster-Whisper int8]
    F --> G[PII Masking: Presidio]
    G --> H{Semantic Cache / LLM NLU}
    H -->|Timeout > 2s| I[Graceful Degradation: Fallback Response]
    H -->|Success| J[Structured JSON: Summary, Entities, Draft]
    I --> K[Bitrix24 Worker]
    J --> K
    K --> L[✅ Тикет создан с AI-контекстом]
    
    style I fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style L fill:#d4edda,stroke:#28a745,stroke-width:2px
```

### 3. Sequence Diagram: Жизненный цикл обработки
Как система реагирует на сообщение от момента получения до появления тикета у оператора.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Клиент
    participant Bot as Bot Ingestor
    participant MQ as RabbitMQ
    participant ASR as ASR Worker
    participant NLU as NLU Worker
    participant BX as Bitrix24 Worker
    participant CRM as Битрикс24 API

    Client->>Bot: 🎙️ Отправляет голосовое (3 мин)
    Bot->>Bot: Валидация размера/длительности
    Bot->>Bot: Конвертация in-memory (FFmpeg)
    Bot->>MQ: Publish: {s3_key, chat_id, trace_id}
    
    ASR->>MQ: Consume task
    ASR->>ASR: Faster-Whisper transcribe
    ASR->>ASR: Presidio PII Masking
    ASR->>MQ: Publish: {masked_text, trace_id}
    
    NLU->>MQ: Consume task
    NLU->>NLU: LLM Analysis (Timeout: 2.0s)
    alt LLM Success
        NLU->>NLU: Pydantic V2 Validation
    else LLM Timeout/Error
        NLU->>NLU: Generate FallbackResponse
    end
    NLU->>MQ: Publish: {analysis_json, trace_id}
    
    BX->>MQ: Consume task
    BX->>CRM: crm.lead.add (Rich HTML Comment + Audio Link)
    CRM-->>BX: Lead ID Created
    BX->>MQ: Ack message
```

---

## 📚 Карта документации

Проект обладает исчерпывающей, поэтапной документацией. Используйте ссылки ниже для перехода к нужному уровню детализации.

### 📋 Общее описание и стратегия
| Документ | Описание |
| :--- | :--- |
| 📄 **[specification.md](specification.md)** | Полное Техническое Задание: бизнес-цели, KPI, функциональные/нефункциональные требования, стек. |
| 🗺️ **[phases.md](phases.md)** | Высокоуровневая дорожная карта (Roadmap) реализации проекта. |
| 🔍 **[review.md](review.md)** | **Architecture Review:** Аудит кода, список улучшений для Enterprise-уровня (DI, Идемпотентность, ONNX, K8s Hardening). |

### 🏗️ Этап 1: Инфраструктура и Event-Driven ядро
| Документ | Описание |
| :--- | :--- |
| 📦 **[phase_1_steps_1_3.md](phase_1_steps_1_3.md)** | Инициализация, строгая конфигурация (Pydantic), контекстное логирование, OpenTelemetry baseline, S3 и RabbitMQ сервисы. |
| ⚙️ **[phase_1_step_2.md](phase_1_step_2.md)** | Bot Ingestor и **In-Memory Audio Conversion** (FFmpeg через `asyncio.to_thread`), исключающая запись на диск. |

### 🎙️ Этап 2: Локальный пайплайн ASR
| Документ | Описание |
| :--- | :--- |
| 🗣️ **[phase_2_steps.md](phase_2_steps.md)** | Развертывание Faster-Whisper (int8 квантование), асинхронный RabbitMQ Consumer, интеграция Presidio для маскирования PII (152-ФЗ). |

### 🧠 Этап 3: NLU и Генерация черновика
| Документ | Описание |
| :--- | :--- |
| 🤖 **[phase_3_steps.md](phase_3_steps.md)** | Интеграция LLM, строгий Structured Output (Pydantic V2), и критически важный паттерн **Graceful Degradation** (Fallback при таймаутах). |

### 🏢 Этап 4: Интеграция с Битрикс24 и HITL
| Документ | Описание |
| :--- | :--- |
| 💼 **[phase_4_steps.md](phase_4_steps.md)** | Асинхронный клиент Битрикс24 с **Circuit Breaker** (`pybreaker`), форматирование Rich HTML комментариев, принцип Human-in-the-Loop. |

### 🚀 Этап 5: Production Hardening и IaC
| Документ | Описание |
| :--- | :--- |
| 🛡️ **[phase_5_steps.md](phase_5_steps.md)** | Multi-stage Docker build, K8s Deployment с Graceful Shutdown, KEDA Autoscaling, Prometheus Alerting и Locust Load Testing. |

---

## 🛠️ Технологический стек

*   **Backend & Async:** Python 3.12, `aiogram 3.x`, `aio-pika`, `httpx`, `pydantic-settings`.
*   **AI & ML:** `faster-whisper` (CTranslate2, int8), `presidio-analyzer/anonymizer`, `spacy` (ru_core_news_sm), YandexGPT Pro / Llama 3 (vLLM).
*   **Event-Driven & Storage:** RabbitMQ (с DLQ), MinIO / Yandex Object Storage (S3), Redis (Idempotency).
*   **Integrations:** Bitrix24 REST API (с Circuit Breaker паттерном).
*   **DevOps & Observability:** Docker (Multi-stage), Kubernetes (KEDA, Graceful Shutdown), Prometheus, Grafana, OpenTelemetry, Locust.

---

## ⚡ Быстрый старт (Local Development)

1. **Клонирование и установка зависимостей:**
   ```bash
   git clone <repository-url>
   cd voice_notes_processor
   poetry install
   # Загрузка языковой модели для Presidio
   poetry run python -m spacy download ru_core_news_sm
   ```

2. **Настройка окружения:**
   ```bash
   cp .env.example .env
   # Заполните YANDEX_CLOUD_IAM_TOKEN, YANDEX_CLOUD_FOLDER_ID, BITRIX24_WEBHOOK_URL
   ```

3. **Запуск инфраструктуры (Docker Compose):**
   ```bash
   docker compose up -d
   # Дождитесь статуса 'healthy' для RabbitMQ и MinIO
   ```

4. **Запуск приложения:**
   ```bash
   poetry run python -m app.main
   ```
   *Отправьте тестовое голосовое сообщение вашему Telegram-боту и наблюдайте за структурированными логами в консоли.*

---

## 🔒 Безопасность и Комплаенс (152-ФЗ)

Проект спроектирован с учетом строгих требований к обработке персональных данных в РФ:
1. **In-Memory Processing:** Аудиопоток конвертируется через FFmpeg `pipe:` и никогда не сохраняется на диск в сыром виде.
2. **Локальный ASR:** Использование `faster-whisper` внутри контура компании гарантирует, что голосовые данные клиентов не покидают периметр.
3. **PII Masking:** Перед отправкой любого текста в LLM, он проходит через `presidio` для замены телефонов, паспортов и карт на токены.
4. **Идемпотентность:** Защита от дублирования тикетов при сетевых сбоях (реализована через Redis).

---

## 🚦 Статус проекта

✅ **Архитектура и дизайн:** Завершены.  
✅ **Детальная спецификация (Этапы 1-5):** Завершены.  
✅ **Кодовая база (Core Pipeline):** Реализована и готова к интеграционному тестированию.  
