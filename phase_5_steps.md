Это финальный рубеж, который превращает набор скриптов в отказоустойчивую, масштабируемую enterprise-систему. Мы реализуем многоэтапную сборку образов, грамотное управление жизненным циклом в Kubernetes, алертинг на основе бизнес-метрик и нагрузочное тестирование.

---

# ЭТАП 5: Production Hardening и IaC

## Подфаза 5.1: Контейнеризация и оптимизация образов

**Проблема:** ML-зависимости (Faster-Whisper, spaCy, torch) весят гигабайты. Если собирать образ наивно, он будет огромным, медленным и уязвимым.
**Решение:** Multi-stage Docker build с кэшированием моделей и запуском от непривилегированного пользователя.

### Шаг 5.1.1: Production Dockerfile
Создайте файл `Dockerfile` в корне проекта.

```dockerfile
# ==============================================================================
# ЭТАП 1: Сборщик (Builder)
# ==============================================================================
FROM python:3.12-slim as builder

ENV POETRY_VERSION=1.8.2 \
    POETRY_HOME="/opt/poetry" \
    POETRY_VIRTUALENVS_IN_PROJECT=true \
    POETRY_NO_INTERACTION=1 \
    DEBIAN_FRONTEND=noninteractive

# Устанавливаем системные зависимости для ffmpeg, build-essential и spaCy
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    build-essential \
    ffmpeg \
    git \
    && rm -rf /var/lib/apt/lists/*

RUN curl -sSL https://install.python-poetry.org | python3 -
ENV PATH="$POETRY_HOME/bin:$PATH"

WORKDIR /app
COPY pyproject.toml poetry.lock ./

# Устанавливаем зависимости (только main, без dev)
RUN poetry install --no-root --only main

# ПРЕДВАРИТЕЛЬНАЯ ЗАГРУЗКА МОДЕЛЕЙ (Кэширование в образе)
# Это критически важно: иначе каждый под при старте будет качать модели, вызывая задержки и нагрузку на сеть
RUN poetry run python -m spacy download ru_core_news_sm
RUN poetry run python -c "from faster_whisper import WhisperModel; WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')"

COPY . .
# Собираем проект в wheel-пакет для чистой установки на следующем этапе
RUN poetry build

# ==============================================================================
# ЭТАП 2: Рантайм (Runtime)
# ==============================================================================
FROM python:3.12-slim as runtime

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    APP_ENV=production

# Устанавливаем только рантайм-зависимости (ffmpeg для конвертации)
RUN apt-get update && apt-get install -y --no-install-recommends \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*

# Создаем непривилегированного пользователя для безопасности (Security Best Practice)
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

WORKDIR /app

# Копируем виртуальное окружение и собранный wheel из builder-этапа
COPY --from=builder --chown=appuser:appuser /app/.venv /app/.venv
COPY --from=builder --chown=appuser:appuser /app/dist/*.whl /app/

# Устанавливаем наш пакет
RUN .venv/bin/pip install /*.whl

# Точка входа: запускаем основной асинхронный цикл
# В продакшене воркеры часто запускаются через supervisord или отдельные деплойменты K8s
CMD [".venv/bin/python", "-m", "app.main"]
```

---

## Подфаза 5.2: Оркестрация в Kubernetes и Graceful Shutdown

**Проблема:** При обновлении деплоймента (Rolling Update) Kubernetes убивает поды. Если в этот момент воркер обрабатывает аудио или стучится в Битрикс24, задача будет потеряна или оборвана на полуслове.
**Решение:** Настройка `terminationGracePeriodSeconds`, `preStop` хуков и использование **KEDA** (Kubernetes Event-driven Autoscaling) для масштабирования по длине очереди RabbitMQ (стандартный HPA не умеет читать очереди сообщений "из коробки" без сложных кастомных метрик).

### Шаг 5.2.1: Deployment с Graceful Shutdown
Создайте файл `k8s/deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: voice-processor-workers
  labels:
    app: voice-processor
    component: worker
spec:
  replicas: 2 # Базовое количество реплик
  selector:
    matchLabels:
      app: voice-processor
      component: worker
  template:
    metadata:
      labels:
        app: voice-processor
        component: worker
    spec:
      # КРИТИЧЕСКИ ВАЖНО: Даем поду 60 секунд на завершение текущих задач перед SIGKILL
      terminationGracePeriodSeconds: 60
      
      # Запрещаем размещение двух подов на одном узле для отказоустойчивости
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: voice-processor
      
      containers:
      - name: worker
        image: your-registry/voice-processor:latest
        imagePullPolicy: Always
        
        envFrom:
        - secretRef:
            name: voice-processor-secrets # Yandex tokens, Bitrix webhook, RabbitMQ URL
        
        resources:
          requests:
            cpu: "500m"
            memory: "1Gi"
          limits:
            cpu: "2000m" # Лимит для ML-инференса (Whisper)
            memory: "2Gi"
            
        # Проверка живости: если воркер завис, K8s его перезапустит
        livenessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - "pgrep -f 'app.main' || exit 1"
          initialDelaySeconds: 30
          periodSeconds: 15
          failureThreshold: 3
          
        # Хук перед остановкой: даем время RabbitMQ понять, что под уходит, 
        # и перестать отправлять новые сообщения, пока текущие завершаются
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 15"]
```

### Шаг 5.2.2: Масштабирование на основе очереди (KEDA)
Стандартный HPA масштабирует по CPU/RAM. Для Event-Driven систем нужен KEDA.
Создайте файл `k8s/keda-scaledobject.yaml`.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: voice-worker-scaler
  namespace: default
spec:
  scaleTargetRef:
    name: voice-processor-workers
  minReplicaCount: 2
  maxReplicaCount: 10 # Максимум подов при пиковой нагрузке
  pollingInterval: 15 # Как часто проверять очередь (сек)
  cooldownPeriod: 60  # Сколько ждать перед масштабированием вниз
  triggers:
  - type: rabbitmq
    metadata:
      protocol: amqp
      queueName: voice_notes_ingestion
      queueLength: "10" # Добавлять 1 под на каждые 10 сообщений в очереди
      host: amqp://{{.RABBITMQ_USER}}:{{.RABBITMQ_PASSWORD}}@rabbitmq-service:5672
```
*Примечание: Для работы требуется установленный в кластере KEDA и `rabbitmq-prometheus` exporter.*

---

## Подфаза 5.3: Наблюдаемость, Алертинг и Нагрузочное тестирование

### Шаг 5.3.1: Правила алертинга (Prometheus)
Мы должны знать о проблемах раньше, чем операторы. Создайте файл `k8s/prometheus-rules.yaml`.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: voice-processor-alerts
  namespace: monitoring
spec:
  groups:
  - name: voice-processor.rules
    rules:
    # 1. Алерт на накопление очереди (система не справляется)
    - alert: RabbitMQQueueBuildup
      expr: rabbitmq_queue_messages_ready{queue="voice_notes_ingestion"} > 50
      for: 2m
      labels:
        severity: warning
      annotations:
        summary: "Накопление очереди голосовых сообщений"
        description: "В очереди voice_notes_ingestion более 50 сообщений в течение 2 минут. Проверьте логи воркеров или масштабируйте поды."

    # 2. Алерт на деградацию LLM (срабатывание Fallback)
    - alert: HighLLMFallbackRate
      expr: rate(voice_processor_llm_fallback_total[5m]) / rate(voice_processor_nlu_processed_total[5m]) > 0.1
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Высокий процент fallback-ответов от LLM"
        description: "Более 10% запросов к LLM завершаются таймаутом или ошибкой. Проверьте доступность YandexGPT или сетевые задержки."

    # 3. Алерт на срабатывание Circuit Breaker Битрикс24
    - alert: BitrixCircuitBreakerOpen
      expr: pybreaker_circuit_state{name="bitrixCircuitBreaker", state="open"} == 1
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "Circuit Breaker для Битрикс24 разомкнут"
        description: "Интеграция с Битрикс24 временно отключена из-за множественных ошибок. Задачи накапливаются или уходят в DLQ."
```

### Шаг 5.3.2: Нагрузочное тестирование (Locust)
Тестировать Telegram-бота через Locust сложно (нужно эмулировать протокол MTProto). Гораздо эффективнее нагрузить **самое узкое место** – пайплайн обработки, напрямую отправляя сообщения в RabbitMQ.

Создайте файл `load_tests/locustfile.py`:

```python
import time
import json
import uuid
import asyncio
from locust import User, task, events
import aio_pika

class RabbitMQPublisherUser(User):
    """Эмулирует отправку задач на обработку, минуя бота, для стресс-теста воркеров."""
    
    def on_start(self):
        self.queue_name = "voice_notes_ingestion"
        self.rabbitmq_url = self.host or "amqp://guest:guest@localhost:5672/"
        self.connection = None
        self.channel = None
        
        # Запускаем асинхронный цикл для работы с aio_pika внутри Locust
        self.loop = asyncio.new_event_loop()
        asyncio.set_event_loop(self.loop)
        self.loop.run_until_complete(self._connect())

    async def _connect(self):
        self.connection = await aio_pika.connect_robust(self.rabbitmq_url)
        self.channel = await self.connection.channel()
        self.queue = await self.channel.declare_queue(self.queue_name, durable=True)

    @task
    def publish_mock_task(self):
        """Публикует фейковую задачу на обработку."""
        start_time = time.time()
        
        trace_id = str(uuid.uuid4())
        payload = {
            "s3_key": f"mock_audio/{trace_id}.wav",
            "chat_id": f"load_test_{uuid.uuid4().hex[:8]}",
            "masked_text": "Здравствуйте, мой номер [ТЕЛЕФОН_СКРЫТ], я не могу оплатить заказ номер 12345, у меня ошибка, очень срочно!"
        }
        
        message = aio_pika.Message(
            body=json.dumps(payload).encode('utf-8'),
            delivery_mode=aio_pika.DeliveryMode.PERSISTENT,
            headers={"trace_id": trace_id}
        )
        
        try:
            # Асинхронная публикация в цикле событий Locust
            future = asyncio.run_coroutine_threadsafe(
                self.queue.publish(message),
                self.loop
            )
            future.result(timeout=5.0) # Ждем подтверждения от RabbitMQ
            
            # Фиксируем успешную метрику в Locust
            events.request.fire(
                request_type="RabbitMQ",
                name="publish_ingestion_task",
                response_time=(time.time() - start_time) * 1000,
                response_length=len(payload),
                exception=None,
            )
        except Exception as e:
            events.request.fire(
                request_type="RabbitMQ",
                name="publish_ingestion_task",
                response_time=(time.time() - start_time) * 1000,
                response_length=0,
                exception=e,
            )

    def on_stop(self):
        if self.connection:
            self.loop.run_until_complete(self.connection.close())
        self.loop.close()
```

**Запуск нагрузочного теста:**
```bash
# Установка locust
poetry add --group dev locust

# Запуск веб-интерфейса Locust (укажите URL вашего RabbitMQ)
poetry run locust -f load_tests/locustfile.py --host amqp://guest:guest@localhost:5672/
```
Откройте `http://localhost:8089`, установите Users: 50, Spawn rate: 5 и наблюдайте, как KEDA (или вручную) масштабирует поды, а воркеры обрабатывают поток без потери сообщений (благодаря `prefetch_count` и DLQ).

---

## Шаг 5.4: Чек-лист готовности к Production (Go-Live)

Перед развертыванием в реальном кластере убедитесь, что выполнены следующие пункты:

- [ ] **Безопасность:** Docker-образ запускается от пользователя `appuser` (не root), чувствительные данные вынесены в K8s Secrets.
- [ ] **Отказоустойчивость:** Настроены `preStop` хуки и `terminationGracePeriodSeconds: 60` для корректного завершения воркеров.
- [ ] **Масштабируемость:** Установлен KEDA, настроен `ScaledObject` на очередь `voice_notes_ingestion`.
- [ ] **Наблюдаемость:** В Grafana импортированы дашборды RabbitMQ, а в Prometheus загружены `prometheus-rules.yaml`. Проверена отправка тестовых алертов в Slack/Telegram.
- [ ] **Тестирование:** Проведен нагрузочный тест через Locust, подтверждено, что при 100+ сообщениях в минуту задержка обработки (P95) не превышает 3 секунд, а ошибки уходят в DLQ, а не теряются.
- [ ] **Fallback:** Искусственно "положен" YandexGPT (например, через неправильный токен), проверено, что система корректно генерирует `FallbackResponse` и создает тикет в Битрикс24 с пометкой об ошибке AI.

---

### 🏆 ФИНАЛЬНЫЙ ИТОГ ПРОЕКТА

Что мы построили:
1. **Этап 1:** Event-Driven фундамент с асинхронным ботом, in-memory конвертацией аудио и базовой трассировкой.
2. **Этап 2:** Локальный, приватный и сверхбыстрый пайплайн ASR (Faster-Whisper int8) с гарантированным маскированием PII (Presidio).
3. **Этап 3:** Интеллектуальный NLU-слой со строгим JSON-выводом (Pydantic V2) и железобетонным Graceful Degradation.
4. **Этап 4:** Бесшовная интеграция с Битрикс24 через Circuit Breaker, предоставляющая оператору богатый контекст и принцип Human-in-the-Loop.
5. **Этап 5:** Enterprise-инфраструктура: Multi-stage Docker, K8s с KEDA-масштабированием, Prometheus-алертинг и Locust-тестирование.
