# CLAUDE.md

Этот файл содержит инструкции для Claude Code при работе с репозиторием SMK-Monitoring.

## Обзор проекта

SMK-Monitoring - централизованная система мониторинга для всех микросервисов SMK (Smart Mobile Karwash). Система собирает метрики с UserService, SellerService, PriceService и предоставляет визуализацию через Grafana.

**Статус проекта:** ✅ Базовая инфраструктура готова, подключен SellerService

### Tech Stack

- **Prometheus** - сбор и хранение метрик (порт 9090)
- **Grafana** - визуализация метрик (порт 3000)
- **PostgreSQL Exporter** - метрики баз данных (порты 9187, 9188)
- **Docker Compose** - оркестрация контейнеров

## Архитектура мониторинга

```
┌─────────────────────────────────────────────────────────┐
│              SMK-Monitoring (порт 3000)                  │
│                                                           │
│  ┌─────────────┐         ┌──────────────┐               │
│  │ Prometheus  │◄────────┤   Grafana    │               │
│  │  :9090      │         │    :3000     │               │
│  │             │         │              │               │
│  │ - scrapes   │         │ Dashboards:  │               │
│  │   metrics   │         │ - SellerSvc ✅│              │
│  │ - stores    │         │ - UserSvc    │               │
│  │   timeseries│         │ - Overview   │               │
│  │             │         │ - Postgres   │               │
│  └──────▲──────┘         └──────────────┘               │
│         │                                                │
└─────────┼────────────────────────────────────────────────┘
          │
          │ scrape /metrics every 15s
          │
    ┌─────┴─────┬─────────┬──────────┐
    │           │         │          │
┌───▼────┐  ┌──▼────┐ ┌──▼───────┐ ┌▼─────────┐
│  User  │  │Seller │ │ Postgres │ │ Postgres │
│Service │  │Service│ │Exporter  │ │ Exporter │
│ :8080  │  │ :8081 │ │(Seller)  │ │  (User)  │
└────────┘  └───────┘ └──────────┘ └──────────┘
 /metrics    /metrics    :9187        :9188
```

## Структура проекта

```
SMK-Monitoring/
├── CLAUDE.md                       # Инструкции для Claude Code
├── README.md                       # Пользовательская документация
├── docker-compose.yml              # Оркестрация всех сервисов
├── .env                            # Переменные окружения (не в git)
├── .env.example                    # Пример переменных
├── .gitignore                      # Игнорируемые файлы
├── prometheus/
│   ├── prometheus.yml             # Конфигурация Prometheus
│   ├── alerts/                    # Правила алертов (планируется)
│   └── rules/                     # Правила записи (планируется)
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── prometheus.yml    # Автоподключение Prometheus
│   │   └── dashboards/
│   │       └── dashboards.yml    # Автозагрузка дашбордов
│   └── dashboards/
│       └── sellerservice.json    # ✅ Dashboard для SellerService
└── postgres-exporter/             # Конфигурация postgres_exporter (планируется)
```

## Подключённые сервисы

### ✅ SMK-SellerService (порт 8081)
- **Статус**: Подключен
- **Metrics endpoint**: `http://host.docker.internal:8081/metrics`
- **Dashboard**: `grafana/dashboards/sellerservice.json`
- **Database**: PostgreSQL на порту 5436
- **Postgres Exporter**: `postgres-exporter-seller:9187`

**Собираемые метрики:**
- HTTP: `http_requests_total`, `http_request_duration_seconds`, `http_errors_total`
- Database: `db_queries_total`, `db_query_duration_seconds`, `db_errors_total`, `db_connections_*`

### ⏳ SMK-UserService (порт 8080)
- **Статус**: Настроен в prometheus.yml, ожидает подключения
- **Metrics endpoint**: `http://host.docker.internal:8080/metrics`
- **Dashboard**: Требуется создать
- **Database**: PostgreSQL на порту 5435
- **Postgres Exporter**: `postgres-exporter-user:9188`

### 🚧 SMK-PriceService (порт 8082)
- **Статус**: Закомментирован в конфигурации (в разработке)
- **Требуется**: Реализовать Этап 1 (добавить метрики в сервис)

## Метрики которые собираем

### HTTP Metrics (стандарт для всех сервисов)

```prometheus
# Счётчик запросов
http_requests_total{service="sellerservice", method="GET", endpoint="/api/v1/companies", status_code="200"}

# Гистограмма времени ответа
http_request_duration_seconds{service="sellerservice", method="GET", endpoint="/api/v1/companies", status_code="200"}

# Счётчик ошибок
http_errors_total{service="sellerservice", method="POST", status_code="500", error_type="internal_error"}
```

### Database Metrics (стандарт для всех сервисов)

```prometheus
# Счётчик запросов
db_queries_total{service="sellerservice", operation="select", table="companies", status="success"}

# Гистограмма времени запросов
db_query_duration_seconds{service="sellerservice", operation="select", table="companies"}

# Счётчик ошибок
db_errors_total{service="sellerservice", operation="insert", table="companies", error_type="duplicate_key"}

# Gauge для connection pool
db_connections_active{service="sellerservice"}
db_connections_idle{service="sellerservice"}
db_connections_max{service="sellerservice"}
```

### PostgreSQL Metrics (от postgres_exporter)

```prometheus
pg_up
pg_stat_activity_count
pg_stat_database_tup_fetched
pg_stat_database_tup_inserted
pg_stat_database_tup_updated
pg_stat_database_tup_deleted
...и многие другие
```

## Grafana Dashboards

### SellerService Dashboard (sellerservice.json) ✅

**Структура:**

**Row 1: 2XX Responses**
- Panel 1 (Left): **2XX RPM** - Timeseries line chart с градиентной заливкой
  - Показывает количество успешных запросов в минуту
  - Разделение по endpoints (каждый endpoint отдельной линией)
- Panel 2 (Right): **2XX Response Time** - Timeseries bar chart
  - Показывает среднее время ответа для 2XX по каждому endpoint
  - Вертикальные столбцы с прозрачной заливкой (fillOpacity: 10)
  - Миллисекунды по вертикали, время по горизонтали

**Row 2: 4XX Responses**
- Panel 3 (Left): **4XX RPM** - Timeseries line chart (оранжевый цвет)
  - Количество клиентских ошибок в минуту
  - Разделение по endpoints
- Panel 4 (Right): **4XX Response Time** - Timeseries bar chart
  - Среднее время ответа для 4XX по endpoint
  - Прозрачные столбцы

**Row 3: 5XX Responses**
- Panel 5 (Left): **5XX RPM** - Timeseries line chart (красный цвет)
  - Количество серверных ошибок в минуту
  - Разделение по endpoints
- Panel 6 (Right): **5XX Response Time** - Timeseries bar chart
  - Среднее время ответа для 5XX по endpoint
  - Прозрачные столбцы

**Row 4: Database Metrics**
- Panel 7 (Left): **Database QPS** - Timeseries line chart
  - Queries Per Second с разделением по операциям (SELECT, INSERT, UPDATE, DELETE)
- Panel 8 (Right): **Database Query Duration** - Timeseries bar chart
  - Среднее время выполнения запросов по типам операций
  - Прозрачные столбцы (fillOpacity: 10)
- Panel 9 (Left): **Database Errors** - Timeseries line chart (красный)
  - Ошибки БД в минуту с разделением по типам
- Panel 10 (Right): **Connection Pool** - Timeseries line chart
  - Active/Idle/Max connections

**PromQL запросы:**
```promql
# 2XX RPM (с разделением по endpoints)
sum(rate(http_requests_total{service="sellerservice",status_code=~"2.."}[1m])) by (endpoint) * 60

# 2XX Response Time (средний по endpoint)
avg(rate(http_request_duration_seconds_sum{service="sellerservice",status_code=~"2.."}[5m])) by (endpoint)
  / avg(rate(http_request_duration_seconds_count{service="sellerservice",status_code=~"2.."}[5m])) by (endpoint)
  * 1000

# Database QPS (с разделением по операциям)
sum(rate(db_queries_total{service="sellerservice"}[1m])) by (operation)

# Database Query Duration (средний по операциям)
avg(rate(db_query_duration_seconds_sum{service="sellerservice"}[5m])) by (operation)
  / avg(rate(db_query_duration_seconds_count{service="sellerservice"}[5m])) by (operation)
  * 1000

# Database Connection Pool
db_connections_active{service="sellerservice"}
db_connections_idle{service="sellerservice"}
db_connections_max{service="sellerservice"}
```

**Визуализация:**
- **RPM графики**: Timeseries с `drawStyle: "line"`, `lineInterpolation: "smooth"`, `fillOpacity: 20`, `gradientMode: "opacity"`
- **RT графики**: Timeseries с `drawStyle: "line"`, `lineInterpolation: "stepBefore"`, `fillOpacity: 10`, `gradientMode: "opacity"`, `spanNulls: false`
- **Цвета**: 2XX (синий/зелёный), 4XX (оранжевый), 5XX (красный)
- **Трансформации RT графиков**: `convertFieldType` для корректной обработки null значений
- **Line width**: RPM = default, RT = 1 (тонкие линии)

## Добавление нового сервиса в мониторинг

### Этап 1: Подготовка микросервиса

**В репозитории микросервиса выполнить:**

1. **Добавить зависимости:**
```bash
go get github.com/prometheus/client_golang/prometheus
go get github.com/prometheus/client_golang/prometheus/promauto
go get github.com/prometheus/client_golang/prometheus/promhttp
```

2. **Создать pkg/metrics/metrics.go:**
```go
package metrics

import (
	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

type Metrics struct {
	HTTPRequestsTotal   *prometheus.CounterVec
	HTTPRequestDuration *prometheus.HistogramVec
	HTTPErrorsTotal     *prometheus.CounterVec
	DBQueriesTotal      *prometheus.CounterVec
	DBQueryDuration     *prometheus.HistogramVec
	DBErrorsTotal       *prometheus.CounterVec
	DBConnectionsActive prometheus.Gauge
	DBConnectionsIdle   prometheus.Gauge
	DBConnectionsMax    prometheus.Gauge
}

func New(serviceName string) *Metrics {
	// См. реализацию в SMK-SellerService/pkg/metrics/metrics.go
}
```

3. **Создать pkg/dbmetrics/dbmetrics.go:**
```go
package dbmetrics

import "database/sql"

type DB struct {
	*sql.DB
	metrics     *metrics.Metrics
	serviceName string
}

func Wrap(db *sql.DB, metrics *metrics.Metrics, serviceName string) *DB {
	// См. реализацию в SMK-SellerService/pkg/dbmetrics/dbmetrics.go
}
```

4. **Создать internal/api/middleware/metrics.go:**
```go
package middleware

func MetricsMiddleware(metrics *metrics.Metrics, serviceName string) func(http.Handler) http.Handler {
	// См. реализацию в SMK-SellerService/internal/api/middleware/metrics.go
}
```

5. **Обновить config.toml:**
```toml
[metrics]
enabled = true
path = "/metrics"
service_name = "yourservice"
```

6. **Интегрировать в main.go:**
```go
// Инициализация метрик
metricsCollector := metrics.New(cfg.Metrics.ServiceName)

// Обернуть DB
wrappedDB := dbmetrics.WrapWithDefault(db, metricsCollector, cfg.Metrics.ServiceName, stopMetricsCh)

// Добавить middleware
router.Use(middleware.MetricsMiddleware(metricsCollector, cfg.Metrics.ServiceName))

// Expose /metrics endpoint
router.Handle(cfg.Metrics.Path, promhttp.Handler())
```

### Этап 2: Добавление в SMK-Monitoring

**В репозитории SMK-Monitoring выполнить:**

1. **Обновить .env и .env.example:**
```bash
# Добавить переменные для нового сервиса
YOURSERVICE_DB_PORT=5437
YOURSERVICE_DB_USER=postgres
YOURSERVICE_DB_PASSWORD=postgres
YOURSERVICE_DB_NAME=smk_yourservice
YOURSERVICE_DB_SSLMODE=disable
YOURSERVICE_SERVICE_PORT=8082
```

2. **Обновить docker-compose.yml:**
```yaml
# Добавить postgres-exporter для нового сервиса
postgres-exporter-yourservice:
  image: prometheuscommunity/postgres-exporter:latest
  container_name: smk-postgres-exporter-yourservice
  restart: unless-stopped
  ports:
    - "9189:9187"
  environment:
    DATA_SOURCE_NAME: "postgresql://${YOURSERVICE_DB_USER}:${YOURSERVICE_DB_PASSWORD}@${DOCKER_HOST_INTERNAL}:${YOURSERVICE_DB_PORT}/${YOURSERVICE_DB_NAME}?sslmode=${YOURSERVICE_DB_SSLMODE}"
  networks:
    - smk-monitoring-network
  extra_hosts:
    - "host.docker.internal:host-gateway"
```

3. **Обновить prometheus/prometheus.yml:**
```yaml
# Добавить scrape config для нового сервиса
- job_name: 'yourservice'
  metrics_path: '/metrics'
  scrape_interval: 15s
  static_configs:
    - targets: ['host.docker.internal:8082']
      labels:
        service: 'yourservice'
        team: 'backend'
        instance: 'yourservice-1'

# Добавить scrape config для postgres-exporter
- job_name: 'postgres-yourservice'
  static_configs:
    - targets: ['postgres-exporter-yourservice:9187']
      labels:
        service: 'postgres'
        database: 'smk_yourservice'
        instance: 'yourservice-db'
```

4. **Создать dashboard grafana/dashboards/yourservice.json:**
```bash
# Скопировать шаблон
cp grafana/dashboards/sellerservice.json grafana/dashboards/yourservice.json

# Заменить "sellerservice" на "yourservice" во всех PromQL запросах
# Обновить title: "SMK-YourService Metrics"
```

5. **Перезапустить мониторинг:**
```bash
docker-compose down
docker-compose up -d
```

6. **Проверить подключение:**
```bash
# Проверить что target активен
open http://localhost:9090/targets

# Проверить метрики
curl http://localhost:8082/metrics

# Открыть dashboard в Grafana
open http://localhost:3000
```

## Конфигурация

### Переменные окружения (.env)

```bash
# Grafana
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=admin

# Docker Host (для macOS/Windows)
DOCKER_HOST_INTERNAL=host.docker.internal

# Для Linux измените на:
# DOCKER_HOST_INTERNAL=host-gateway

# SellerService DB
SELLER_DB_PORT=5436
SELLER_DB_USER=postgres
SELLER_DB_PASSWORD=postgres
SELLER_DB_NAME=smk_sellerservice
SELLER_DB_SSLMODE=disable

# UserService DB
USER_DB_PORT=5435
USER_DB_USER=postgres
USER_DB_PASSWORD=postgres
USER_DB_NAME=smk_userservice
USER_DB_SSLMODE=disable

# Services
SELLER_SERVICE_PORT=8081
USER_SERVICE_PORT=8080

# Prometheus
PROMETHEUS_SCRAPE_INTERVAL=15s
PROMETHEUS_EVALUATION_INTERVAL=15s
PROMETHEUS_RETENTION_TIME=15d
```

### Docker Compose автоматически читает .env

Docker Compose ищет файл `.env` в той же директории и автоматически загружает переменные.

**Подстановка переменных:**
```yaml
environment:
  - GRAFANA_ADMIN_USER=${GRAFANA_ADMIN_USER}  # Подставляется из .env
```

**Проверка подстановки:**
```bash
docker-compose config  # Показывает итоговый конфиг
```

## Development Commands

### Запуск

```bash
# Запуск всех сервисов
docker-compose up -d

# Просмотр логов
docker-compose logs -f

# Просмотр логов конкретного сервиса
docker-compose logs -f prometheus
docker-compose logs -f grafana
```

### Остановка

```bash
# Остановка всех сервисов
docker-compose down

# Остановка + удаление volumes (ВНИМАНИЕ: удалятся метрики!)
docker-compose down -v
```

### Перезагрузка конфигурации

**Prometheus (без рестарта):**
```bash
curl -X POST http://localhost:9090/-/reload
```

**Grafana (с рестартом):**
```bash
docker-compose restart grafana
```

## Troubleshooting

### Prometheus не видит targets

**Симптом:** Targets в состоянии "DOWN" на http://localhost:9090/targets

**Решение:**
1. Проверьте что микросервис запущен:
   ```bash
   curl http://localhost:8081/metrics
   ```

2. Для Linux убедитесь что `DOCKER_HOST_INTERNAL=host-gateway` в `.env`

3. Проверьте логи Prometheus:
   ```bash
   docker-compose logs prometheus | grep error
   ```

### Grafana не показывает данные

**Симптом:** Панели пустые или "No Data"

**Решение:**
1. Проверьте что Prometheus собирает метрики:
   - http://localhost:9090/targets - все targets "UP"

2. Сделайте запросы к API для генерации метрик:
   ```bash
   curl http://localhost:8081/api/v1/companies
   ```

3. Проверьте datasource в Grafana:
   - Settings → Data Sources → Prometheus → Test

### PostgreSQL Exporter не работает

**Симптом:** Exporter не может подключиться к БД

**Решение:**
1. Проверьте что PostgreSQL запущен:
   ```bash
   psql -h localhost -p 5436 -U postgres -d smk_sellerservice
   ```

2. Проверьте переменные в `.env`

3. Проверьте логи:
   ```bash
   docker-compose logs postgres-exporter-seller
   ```

## Полезные PromQL запросы

### HTTP метрики

```promql
# Total requests per minute
sum(rate(http_requests_total[1m])) * 60

# Requests by status code
sum(rate(http_requests_total[1m])) by (status_code) * 60

# P95 latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# Error rate (5xx)
sum(rate(http_requests_total{status_code=~"5.."}[1m])) / sum(rate(http_requests_total[1m]))
```

### Database метрики

```promql
# Queries per second
sum(rate(db_queries_total[1m]))

# Queries by operation
sum(rate(db_queries_total[1m])) by (operation)

# P99 query duration
histogram_quantile(0.99, sum(rate(db_query_duration_seconds_bucket[5m])) by (le))

# Error rate
sum(rate(db_errors_total[1m])) / sum(rate(db_queries_total[1m]))
```

## Текущий статус проекта

### ✅ Завершено:
- [x] Создание базовой инфраструктуры (Prometheus + Grafana + postgres-exporter)
- [x] Конфигурация Prometheus для всех сервисов
- [x] Grafana provisioning (datasources + dashboards)
- [x] Dashboard для SellerService (2XX/4XX/5XX + DB метрики)
- [x] Подключение SMK-SellerService с полной системой метрик
- [x] PostgreSQL Exporter для SellerService и UserService
- [x] Документация (README.md + CLAUDE.md)
- [x] Интеграция метрик в SMK-SellerService:
  - [x] pkg/metrics - HTTP и DB метрики
  - [x] pkg/dbmetrics - обёртка над sql.DB с метриками
  - [x] pkg/dbmetrics/interfaces.go - общие интерфейсы DBExecutor и TxExecutor
  - [x] internal/api/middleware/metrics.go - HTTP middleware для метрик
  - [x] Интеграция в cmd/main.go с условной инициализацией
  - [x] Поддержка транзакций через интерфейсы (совместимость sql.DB и dbmetrics.DB)

### ⏳ В планах:
- [ ] Подключение SMK-UserService (добавить метрики в сервис)
- [ ] Dashboard для UserService
- [ ] Dashboard: Overview (все сервисы)
- [ ] Dashboard: PostgreSQL (общий для всех БД)
- [ ] Алерты в Prometheus (error rate, latency, service down)
- [ ] Подключение SMK-PriceService (когда будет готов)

## Важные ссылки

- **Grafana**: http://localhost:3000 (admin/admin)
- **Prometheus**: http://localhost:9090
- **Prometheus Targets**: http://localhost:9090/targets
- **SMK-SellerService**: http://localhost:8081/metrics
- **SMK-UserService**: http://localhost:8080/metrics
- **Postgres Exporter (Seller)**: http://localhost:9187/metrics
- **Postgres Exporter (User)**: http://localhost:9188/metrics

## Референсные репозитории

- **SMK-SellerService**: `/Users/yapanarin/GolandProjects/SMK-SellerService`
  - Эталонная реализация метрик
  - См. `pkg/metrics`, `pkg/dbmetrics`, `internal/api/middleware/metrics.go`
  - См. `claudeMetricHelp.md` для подробного плана

- **SMK-UserService**: `/Users/yapanarin/GolandProjects/SMK-UserService`
  - Требует добавления метрик по аналогии с SellerService

---

**Версия:** 1.0.0
**Дата создания:** 2025-10-08
**Последнее обновление:** 2025-10-08

## История изменений

### 2025-10-08 - v1.0.0
- ✅ Создана базовая инфраструктура (Prometheus + Grafana + PostgreSQL Exporter)
- ✅ Реализована интеграция метрик в SMK-SellerService
- ✅ Создан dashboard для SellerService с 10 панелями
- ✅ Настроена визуализация:
  - RPM графики: плавные линии (smooth) с заливкой 20%
  - RT графики: ступенчатые линии (stepBefore) с заливкой 10%
  - Разделение по статус-кодам: 2XX / 4XX / 5XX
  - Database метрики: QPS, Duration, Errors, Connection Pool
- ✅ Решена проблема совместимости транзакций (sql.DB и dbmetrics.DB)
- ✅ Создана архитектура с общими интерфейсами (DBExecutor, TxExecutor)
- ✅ Написана полная документация (README.md, CLAUDE.md)
