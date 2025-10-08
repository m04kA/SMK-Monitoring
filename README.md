# SMK-Monitoring

Централизованная система мониторинга для всех микросервисов SMK (Smart Mobile Karwash).

## 📊 Что внутри

- **Prometheus** - сбор и хранение метрик
- **Grafana** - визуализация метрик через дашборды
- **PostgreSQL Exporter** - метрики баз данных

## 🏗 Архитектура

```
┌──────────────────────────────────────────┐
│         SMK-Monitoring                    │
│                                           │
│  ┌─────────────┐    ┌──────────────┐    │
│  │ Prometheus  │◄───┤   Grafana    │    │
│  │   :9090     │    │    :3000     │    │
│  └──────▲──────┘    └──────────────┘    │
│         │                                 │
└─────────┼─────────────────────────────────┘
          │
          │ scrape /metrics every 15s
          │
    ┌─────┴─────┬─────────┬──────────┐
    │           │         │          │
┌───▼────┐  ┌──▼────┐ ┌──▼───────┐ ┌▼─────┐
│  User  │  │Seller │ │ Postgres │ │Postgres│
│Service │  │Service│ │Exporter  │ │Exporter│
│ :8080  │  │ :8081 │ │(Seller)  │ │(User)  │
└────────┘  └───────┘ └──────────┘ └────────┘
 /metrics    /metrics    :9187        :9188
```

## 🚀 Быстрый старт

### 1. Клонирование и настройка

```bash
cd /Users/yapanarin/GolandProjects/SMK-Monitoring

# Создать .env из примера
cp .env.example .env

# Отредактировать .env при необходимости
# Для macOS/Windows дефолтные значения подходят
```

### 2. Запуск сервисов

**Убедитесь что запущены микросервисы:**
```bash
# SMK-SellerService должен работать на :8081
# SMK-UserService должен работать на :8080
```

**Запуск мониторинга:**
```bash
docker-compose up -d
```

**Проверка статуса:**
```bash
docker-compose ps
```

### 3. Доступ к интерфейсам

- **Grafana**: http://localhost:3000
  - Логин: `admin` (настраивается в `.env`)
  - Пароль: `admin` (настраивается в `.env`)

- **Prometheus**: http://localhost:9090
  - Targets: http://localhost:9090/targets
  - Queries: http://localhost:9090/graph

- **PostgreSQL Exporter (Seller)**: http://localhost:9187/metrics
- **PostgreSQL Exporter (User)**: http://localhost:9188/metrics

## 📈 Дашборды

### SMK-SellerService Metrics ✅

**Панели 2XX Responses:**
- **RPM (Requests Per Minute)** - Линейный график с разделением по endpoints
  - Каждый endpoint отдельной линией
  - Плавные линии с градиентной заливкой (20% прозрачность)
- **Response Time** - Timeseries график с ступенчатыми линиями
  - Среднее время ответа по каждому endpoint
  - Ступенчатая интерполация (stepBefore)
  - Очень прозрачная заливка (10%)

**Панели 4XX Responses:**
- **RPM** - Линейный график (оранжевый цвет)
- **Response Time** - Ступенчатые линии по endpoints

**Панели 5XX Responses:**
- **RPM** - Линейный график (красный цвет)
- **Response Time** - Ступенчатые линии по endpoints

**Database Metrics:**
- **Queries Per Second (QPS)** - с разделением по операциям (SELECT, INSERT, UPDATE, DELETE)
- **Query Duration** - Ступенчатые линии по типам операций
- **Errors Per Minute** - с разделением по типам ошибок
- **Connection Pool** - Active/Idle/Max connections

**Визуализация:**
- RPM графики: плавные линии с заливкой 20%
- RT графики: ступенчатые линии с заливкой 10%
- Временная ось по горизонтали, метрики по вертикали
- Автообновление каждые 10 секунд

## 🔧 Конфигурация

### Переменные окружения (.env)

| Переменная | Описание | Значение по умолчанию |
|------------|----------|----------------------|
| `GRAFANA_ADMIN_USER` | Логин администратора Grafana | `admin` |
| `GRAFANA_ADMIN_PASSWORD` | Пароль администратора | `admin` |
| `DOCKER_HOST_INTERNAL` | Хост для подключения к сервисам | `host.docker.internal` |
| `SELLER_DB_PORT` | Порт БД SellerService | `5436` |
| `USER_DB_PORT` | Порт БД UserService | `5435` |
| `PROMETHEUS_SCRAPE_INTERVAL` | Интервал сбора метрик | `15s` |
| `PROMETHEUS_RETENTION_TIME` | Время хранения метрик | `15d` |

### Prometheus Targets

Prometheus собирает метрики со следующих endpoints:

- `http://host.docker.internal:8081/metrics` - SMK-SellerService
- `http://host.docker.internal:8080/metrics` - SMK-UserService
- `http://postgres-exporter-seller:9187/metrics` - SellerService DB
- `http://postgres-exporter-user:9187/metrics` - UserService DB

## 🐧 Настройка для Linux

Для Linux необходимо изменить `DOCKER_HOST_INTERNAL`:

```bash
# В .env
DOCKER_HOST_INTERNAL=host-gateway
```

`extra_hosts` уже настроен в `docker-compose.yml`:
```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

## 📂 Структура проекта

```
SMK-Monitoring/
├── docker-compose.yml              # Основной файл для запуска всех сервисов
├── .env                            # Переменные окружения (не в git)
├── .env.example                    # Пример переменных окружения
├── .gitignore                      # Игнорируемые файлы
├── README.md                       # Документация
├── prometheus/
│   ├── prometheus.yml             # Конфигурация Prometheus
│   ├── alerts/                    # Правила алертов (опционально)
│   └── rules/                     # Правила записи (опционально)
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── prometheus.yml    # Автоматическое подключение Prometheus
│   │   └── dashboards/
│   │       └── dashboards.yml    # Автоматическая загрузка дашбордов
│   └── dashboards/
│       └── sellerservice.json    # Дашборд SellerService
└── postgres-exporter/             # Конфигурация postgres_exporter
```

## 🛠 Команды управления

### Запуск

```bash
# Запуск всех сервисов
docker-compose up -d

# Запуск с пересборкой
docker-compose up -d --build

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

# Остановка + удаление volumes (ВНИМАНИЕ: удалятся все метрики!)
docker-compose down -v
```

### Перезагрузка конфигурации

**Prometheus (без рестарта):**
```bash
curl -X POST http://localhost:9090/-/reload
```

**Grafana:**
```bash
docker-compose restart grafana
```

## 📊 Метрики

### HTTP Metrics (приложения)

```
http_requests_total{service, method, endpoint, status_code}
http_request_duration_seconds{service, method, endpoint, status_code}
http_errors_total{service, method, endpoint, status_code, error_type}
```

### Database Metrics (приложения)

```
db_queries_total{service, operation, table, status}
db_query_duration_seconds{service, operation, table}
db_errors_total{service, operation, table, error_type}
db_connections_active{service}
db_connections_idle{service}
db_connections_max{service}
```

### PostgreSQL Metrics (postgres_exporter)

```
pg_up
pg_stat_activity_count
pg_stat_database_tup_fetched
pg_stat_database_tup_inserted
pg_stat_database_tup_updated
pg_stat_database_tup_deleted
...и многие другие
```

## 🔍 Troubleshooting

### Prometheus не видит targets

**Проблема:** Targets в состоянии "DOWN"

**Решение:**
1. Проверьте что микросервисы запущены:
   ```bash
   curl http://localhost:8081/metrics  # SellerService
   curl http://localhost:8080/metrics  # UserService
   ```

2. Для Linux убедитесь что `DOCKER_HOST_INTERNAL=host-gateway` в `.env`

3. Проверьте логи Prometheus:
   ```bash
   docker-compose logs prometheus | grep error
   ```

### Grafana не показывает данные

**Проблема:** Панели пустые или "No Data"

**Решение:**
1. Убедитесь что Prometheus собирает метрики:
   - Откройте http://localhost:9090/targets
   - Все targets должны быть "UP"

2. Проверьте что приложения генерируют метрики:
   ```bash
   # Сделайте несколько запросов к API
   curl http://localhost:8081/api/v1/companies

   # Проверьте что метрики появились
   curl http://localhost:8081/metrics | grep http_requests_total
   ```

3. В Grafana проверьте datasource:
   - Settings → Data Sources → Prometheus
   - Нажмите "Test" - должно быть "Data source is working"

### PostgreSQL Exporter не работает

**Проблема:** Exporter не может подключиться к БД

**Решение:**
1. Проверьте что PostgreSQL запущен:
   ```bash
   # SellerService DB
   psql -h localhost -p 5436 -U postgres -d smk_sellerservice

   # UserService DB
   psql -h localhost -p 5435 -U postgres -d smk_userservice
   ```

2. Проверьте переменные окружения в `.env`:
   - `SELLER_DB_PORT`, `SELLER_DB_USER`, `SELLER_DB_PASSWORD`
   - `USER_DB_PORT`, `USER_DB_USER`, `USER_DB_PASSWORD`

3. Проверьте логи exporter:
   ```bash
   docker-compose logs postgres-exporter-seller
   docker-compose logs postgres-exporter-user
   ```

## 🔐 Security

**⚠️ ВАЖНО для Production:**

1. Смените пароль администратора Grafana:
   ```bash
   # В .env
   GRAFANA_ADMIN_PASSWORD=your-strong-password
   ```

2. Настройте HTTPS для Grafana

3. Ограничьте доступ к портам через firewall

4. Используйте Vault или другой secret manager для паролей БД

5. Включите аутентификацию в Prometheus (если нужен внешний доступ)

## 📚 Полезные ссылки

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [PromQL Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [PostgreSQL Exporter](https://github.com/prometheus-community/postgres_exporter)

## 🤝 Добавление нового сервиса

### 1. Добавьте метрики в сервис

Следуйте примеру SMK-SellerService (см. `claudeMetricHelp.md`)

### 2. Обновите Prometheus config

Добавьте в `prometheus/prometheus.yml`:
```yaml
- job_name: 'yourservice'
  metrics_path: '/metrics'
  static_configs:
    - targets: ['host.docker.internal:YOUR_PORT']
      labels:
        service: 'yourservice'
```

### 3. Перезагрузите Prometheus

```bash
curl -X POST http://localhost:9090/-/reload
```

### 4. Создайте dashboard в Grafana

Используйте `grafana/dashboards/sellerservice.json` как шаблон

---

**Версия:** 1.0.0
**Дата создания:** 2025-10-07
**Последнее обновление:** 2025-10-08
**Статус:** ✅ Production Ready (SellerService подключён и работает)
