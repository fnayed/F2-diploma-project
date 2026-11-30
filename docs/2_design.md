# РОЗДІЛ 2. ОБҐРУНТУВАННЯ АРХІТЕКТУРНИХ РІШЕНЬ ТА ПРОЄКТУВАННЯ СИСТЕМИ

## 2.1. Контекстне та контейнерне моделювання системи (C4 Model)

### 2.1.1. Діаграма контексту системи (C4 Level 1)

```mermaid
graph TB
    student["Студент<br/>(Person)<br/>Веде навчальний портфель,<br/>фіксує прогрес виконання"]
    system["StudyRisk<br/>(Software System)<br/>Планування навантаження<br/>та оцінювання ризику зриву термінів"]
    smtp["Поштовий шлюз SMTP<br/>(External System)<br/>Доставка сповіщень"]
    ntp["Служба точного часу<br/>(External System)<br/>Синхронізація системного часу"]

    student -->|"Керує завданнями, переглядає індекси ризику<br/>HTTPS / REST, JSON"| system
    system -->|"Надсилає сповіщення про критичні терміни<br/>SMTP over TLS, порт 587"| smtp
    smtp -->|"Доставляє лист<br/>SMTP"| student
    system -->|"Запитує еталонний час<br/>NTP / UDP 123"| ntp
```

**Опис вузлів діаграми контексту**

| Вузол | Тип | Призначення |
| --- | --- | --- |
| Студент | Person | Первинний актор. Веде перелік дисциплін і завдань, задає профіль доступного часу, фіксує прогрес, споживає результати розрахунку ризику. |
| StudyRisk | Software System | Розроблювана система. Реалізує вимоги [SRS-FUN-01](./srs.md#2-functional-requirements) — SRS-FUN-24. |
| Поштовий шлюз SMTP | External System | Зовнішня інфраструктурна послуга доставки сповіщень, реалізує канал для [SRS-FUN-21](./srs.md#2-functional-requirements). |
| Служба точного часу | External System | Забезпечує коректність обчислення часових інтервалів, від якої залежить достовірність індексу ризику. |

### 2.1.2. Діаграма контейнерів (C4 Level 2)

```mermaid
graph TB
    student["Студент<br/>(Person)"]

    subgraph boundary["StudyRisk — межі системи"]
        spa["Web SPA<br/>(Container: Vue 3, TypeScript, Pinia)<br/>Клієнтський інтерфейс"]
        proxy["Reverse Proxy<br/>(Container: Nginx)<br/>Термінація TLS, статика,<br/>обмеження розміру тіла запиту"]
        api["API Application<br/>(Container: Python 3.12, FastAPI, Uvicorn)<br/>Обслуговування HTTP-запитів,<br/>автентифікація, валідація"]
        worker["Async Workers<br/>(Container: Celery)<br/>Перерахунок індексів ризику,<br/>публікація подій, сповіщення"]
        beat["Scheduler<br/>(Container: Celery Beat)<br/>Періодичний запуск задач"]
        db[("PostgreSQL 16<br/>(Container: Database)<br/>Джерело істини, Outbox")]
        cache[("Redis 7<br/>(Container: Cache / Broker)<br/>Кеш індексів, черга задач,<br/>розподілені блокування")]
        otel["Observability<br/>(Container: OpenTelemetry Collector,<br/>Prometheus, Grafana)"]
    end

    smtp["Поштовий шлюз SMTP<br/>(External System)"]

    student -->|"HTTPS / TLS 1.3"| proxy
    proxy -->|"HTTP/1.1, proxy_pass"| spa
    proxy -->|"HTTP/1.1, REST + JSON,<br/>Bearer JWT"| api
    spa -->|"REST / HTTPS, JSON,<br/>Authorization: Bearer"| proxy
    api -->|"SQL / TCP 5432,<br/>пул з'єднань SQLAlchemy"| db
    api -->|"RESP / TCP 6379,<br/>читання кешу, Token Bucket"| cache
    api -->|"Публікація задачі<br/>RESP / TCP 6379"| cache
    beat -->|"Постановка періодичної задачі<br/>RESP / TCP 6379"| cache
    worker -->|"Споживання задачі<br/>RESP / TCP 6379"| cache
    worker -->|"SQL / TCP 5432,<br/>читання Outbox, запис знімків"| db
    worker -->|"SMTP over TLS / TCP 587"| smtp
    api -->|"OTLP / gRPC 4317"| otel
    worker -->|"OTLP / gRPC 4317"| otel
```

**Опис контейнерів**

| Контейнер | Технологія | Призначення | Трасування на вимоги |
| --- | --- | --- | --- |
| Web SPA | Vue 3, TypeScript, Pinia, Vue Router, SCSS | Відображення портфеля завдань, індексів ризику та плану робіт; надсилання команд через REST. | SRS-FUN-03 – SRS-FUN-06 |
| Reverse Proxy | Nginx | Термінація TLS, роздача статичних ресурсів, обмеження розміру тіла запиту, політики CORS. | SRS-NFR-SEC-03 |
| API Application | Python 3.12, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2.0 | Автентифікація, валідація вхідних даних, авторизація на рівні об'єктів, синхронні операції над портфелем, публікація подій до Outbox. | SRS-FUN-01 – SRS-FUN-10, SRS-FUN-19, SRS-NFR-SEC-01 – SRS-NFR-SEC-05 |
| Async Workers | Celery | Перерахунок індексів ризику, калібрування коефіцієнта темпу, перебудова плану, читання Outbox та надсилання сповіщень. | SRS-FUN-11 – SRS-FUN-18, SRS-FUN-20 – SRS-FUN-22 |
| Scheduler | Celery Beat | Постановка періодичних задач перерахунку з інтервалом 15 хвилин. | SRS-FUN-20 |
| PostgreSQL 16 | СУБД | Джерело істини: портфель, профіль часу, історія прогресу, знімки розрахунку, таблиця Outbox. | SRS-FUN-22, SRS-NFR-REL-01, SRS-NFR-REL-04 |
| Redis 7 | In-memory сховище | Кеш обчислених індексів ризику, брокер черги Celery, лічильники Token Bucket, розподілені блокування перерахунку. | SRS-NFR-PERF-04, SRS-NFR-SEC-03 |
| Observability | OpenTelemetry Collector, Prometheus, Grafana | Збір трас HTTP-запитів і задач Celery, метрик продуктивності та влучень у кеш. | SRS-NFR-OBS-01 |

Вибір модульно-монолітної структури з винесеним у окремий процес розгортання асинхронним
контуром обґрунтовано в документі [ADR-001](./adr/0001-choice-of-technology.md).

## 2.2. Компонентне моделювання критичного сервісу системи (C4 Level 3)

Для декомпозиції обрано контейнер **API Application** у частині модуля оцінювання ризику,
оскільки саме він містить основне обчислювальне навантаження системи та реалізує вимоги
SRS-FUN-11 – SRS-FUN-18.

```mermaid
graph TB
    proxyIn["Reverse Proxy<br/>(Container)"]
    queueIn["Redis Queue<br/>(Container)"]

    subgraph app["API Application — компоненти модуля оцінювання ризику"]
        subgraph inbound["Inbound Layer"]
            ctrl["RiskController<br/>(FastAPI APIRouter)<br/>Маршрути /api/v1/tasks/{id}/risk"]
            authGuard["AuthGuard<br/>(Dependency)<br/>Перевірка підпису та строку дії JWT"]
            ownGuard["OwnershipGuard<br/>(Dependency)<br/>Перевірка належності ресурсу користувачу"]
            rateGuard["RateLimitGuard<br/>(Middleware)<br/>Token Bucket, 60 запитів/хв"]
            dto["RiskRequestSchema / RiskResponseSchema<br/>(Pydantic v2)<br/>Валідація та серіалізація"]
            errHandler["GlobalErrorHandler<br/>(Exception Middleware)<br/>Перетворення винятків у RFC 7807"]
        end

        subgraph core["Core Layer — доменне ядро (без залежностей від фреймворку)"]
            riskCalc["RiskCalculator<br/>(Domain Service)<br/>Обчислення індексу та рівня ризику"]
            paceCalc["PaceCalibrator<br/>(Domain Service)<br/>Медіана відхилень, згладжування"]
            budgetCalc["TimeBudgetCalculator<br/>(Domain Service)<br/>Фонд часу на інтервалі"]
            planner["SchedulePlanner<br/>(Domain Service)<br/>Розподіл годин за днями"]
            policy["RiskThresholdPolicy<br/>(Strategy)<br/>Порогові значення класифікації"]
        end

        subgraph outbound["Outbound Layer"]
            taskRepo["TaskRepository<br/>(SQLAlchemy)<br/>Доступ до завдань і віх"]
            budgetRepo["TimeBudgetRepository<br/>(SQLAlchemy)<br/>Профіль часу та винятки"]
            snapRepo["RiskSnapshotRepository<br/>(SQLAlchemy)<br/>Запис знімків розрахунку"]
            outbox["OutboxWriter<br/>(SQLAlchemy)<br/>Реєстрація подій перерахунку"]
            uow["UnitOfWork<br/>(Session Scope)<br/>Межі транзакції"]
            cacheClient["RiskCacheClient<br/>(redis-py)<br/>Читання та інвалідація кешу"]
        end

        appSvc["RiskApplicationService<br/>(Use Case / Orchestrator)<br/>Координація сценарію розрахунку"]
        telemetry["TelemetryDecorator<br/>(OpenTelemetry)<br/>Трасування та метрики"]
    end

    dbOut[("PostgreSQL")]
    cacheOut[("Redis")]

    proxyIn -->|"HTTP / JSON"| rateGuard
    rateGuard -->|"виклик наступного middleware"| authGuard
    authGuard -->|"контекст користувача"| ownGuard
    ownGuard -->|"валідований запит"| ctrl
    ctrl -->|"валідація схемою"| dto
    ctrl -->|"виклик через інтерфейс, DI"| appSvc
    ctrl -.->|"виняток домену"| errHandler

    appSvc -->|"інтерфейсний виклик"| riskCalc
    appSvc -->|"інтерфейсний виклик"| paceCalc
    appSvc -->|"інтерфейсний виклик"| budgetCalc
    appSvc -->|"інтерфейсний виклик"| planner
    riskCalc -->|"залежність від абстракції"| policy

    appSvc -->|"інтерфейс репозиторію, DI"| taskRepo
    appSvc -->|"інтерфейс репозиторію, DI"| budgetRepo
    appSvc -->|"інтерфейс репозиторію, DI"| snapRepo
    appSvc -->|"реєстрація події в межах транзакції"| outbox
    appSvc -->|"межі транзакції"| uow
    appSvc -->|"читання та інвалідація"| cacheClient
    appSvc -.->|"декорування виклику"| telemetry

    taskRepo -->|"SQL / TCP 5432"| dbOut
    budgetRepo -->|"SQL / TCP 5432"| dbOut
    snapRepo -->|"SQL / TCP 5432"| dbOut
    outbox -->|"SQL / TCP 5432"| dbOut
    cacheClient -->|"RESP / TCP 6379"| cacheOut
    queueIn -->|"повідомлення задачі"| appSvc
```

**Опис компонентів**

| Компонент | Шар | Призначення |
| --- | --- | --- |
| RateLimitGuard | Inbound | Обмеження частоти запитів за алгоритмом Token Bucket із лічильниками в Redis. Реалізує SRS-NFR-SEC-03. |
| AuthGuard | Inbound | Перевірка підпису HS256 та строку дії access-токена, формування контексту користувача. Реалізує SRS-NFR-SEC-01. |
| OwnershipGuard | Inbound | Перевірка належності запитуваного ресурсу поточному користувачу до виконання бізнес-логіки. Реалізує SRS-NFR-SEC-04, закриває клас вразливостей BOLA/IDOR. |
| RiskRequestSchema / RiskResponseSchema | Inbound | Валідація вхідних даних за явним переліком полів, що блокує масове присвоєння. Реалізує SRS-NFR-SEC-05. |
| GlobalErrorHandler | Inbound | Єдина точка перетворення доменних винятків у відповіді формату RFC 7807 без розкриття внутрішніх деталей. |
| RiskApplicationService | Application | Оркестратор сценарію: отримує дані через інтерфейси репозиторіїв, викликає доменні служби, записує знімок і подію, інвалідує кеш. Не містить правил розрахунку. |
| RiskCalculator | Core | Обчислення індексу ризику та класифікація за рівнями. Реалізує SRS-FUN-11 – SRS-FUN-14. Не має залежностей від ORM та фреймворку. |
| PaceCalibrator | Core | Обчислення коефіцієнта темпу з медіаною, згладжуванням і обмеженням діапазону. Реалізує SRS-FUN-15 – SRS-FUN-17. |
| TimeBudgetCalculator | Core | Обчислення фонду доступного часу на інтервалі з урахуванням винятків. Реалізує SRS-FUN-10. |
| SchedulePlanner | Core | Розподіл залишкової трудомісткості за днями горизонту планування. Реалізує SRS-FUN-18. |
| RiskThresholdPolicy | Core | Винесена стратегія порогових значень класифікації, що дозволяє змінювати політику без модифікації калькулятора (Open/Closed Principle). |
| TaskRepository, TimeBudgetRepository, RiskSnapshotRepository | Outbound | Реалізації інтерфейсів доступу до даних, оголошених у доменному шарі; напрямок залежності інвертовано згідно з Dependency Inversion Principle. |
| OutboxWriter | Outbound | Запис події перерахунку в таблицю Outbox у межах транзакції зміни стану. Реалізує SRS-FUN-19. |
| UnitOfWork | Outbound | Керування межами транзакції та атомарністю операцій запису. |
| RiskCacheClient | Outbound | Читання обчислених індексів із кешу та його інвалідація при зміні стану. Реалізує SRS-NFR-PERF-04. |
| TelemetryDecorator | Наскрізний | Трасування викликів та експорт метрик без змішування з бізнес-логікою. Реалізує SRS-NFR-OBS-01. |

Контролери не мають прямих залежностей від репозиторіїв: доступ до даних виконується
виключно через `RiskApplicationService`. Доменні служби залежать від абстракцій
репозиторіїв, оголошених у шарі ядра, а конкретні реалізації впроваджуються через
механізм Dependency Injection, що забезпечує тестованість ядра без розгорнутої бази даних.

## 2.3. Документування архітектурних рішень (ADR)

| Документ | Рішення | Статус |
| --- | --- | --- |
| [ADR-001](./adr/0001-choice-of-technology.md) | Модульний моноліт із винесеним асинхронним контуром замість мікросервісної декомпозиції | Approved |
