# РОЗДІЛ 2. ОБҐРУНТУВАННЯ АРХІТЕКТУРНИХ РІШЕНЬ ТА ПРОЄКТУВАННЯ СИСТЕМИ

## 2.1. Контекстне та контейнерне моделювання системи (C4 Model)

Моделювання виконано за принципом Diagrams-as-Code засобами декларативної розмітки
Mermaid.js із застосуванням спеціалізованого синтаксису C4, що реалізує нотацію
Саймона Брауна: `C4Context` для рівня 1, `C4Container` для рівня 2 та `C4Component`
для рівня 3. Елементи оголошуються ключовими словами нотації — `Person` для акторів,
`System` для розроблюваної системи, `System_Ext` для зовнішніх систем, `Container`,
`ContainerDb` і `ContainerQueue` для одиниць розгортання, `Component` для внутрішніх
елементів коду. Зв'язки оголошуються конструкцією `Rel`, четвертий аргумент якої
фіксує протокол взаємодії.

### 2.1.1. Діаграма контексту системи (C4 Level 1)

```mermaid
C4Context
    title Рівень 1. Діаграма контексту системи StudyRisk

    System_Ext(smtp, "Поштовий шлюз SMTP", "Доставка сповіщень")
    Person(student, "Студент", "Веде портфель і фіксує прогрес")
    System(studyrisk, "StudyRisk", "Планування навантаження та оцінювання ризику")
    System_Ext(ntp, "Служба часу NTP", "Еталонний час")

    Rel(student, studyrisk, "Керує завданнями", "HTTPS / REST")
    Rel(studyrisk, smtp, "Передає сповіщення", "SMTP / 587")
    Rel(smtp, student, "Доставляє лист", "SMTP")
    Rel(studyrisk, ntp, "Синхронізує час", "NTP / 123")
```

**Опис вузлів діаграми контексту**

| Вузол | Елемент нотації | Призначення |
| --- | --- | --- |
| Студент | `Person` | Первинний актор. Веде перелік дисциплін і завдань, задає профіль доступного часу, фіксує прогрес, споживає результати розрахунку ризику. Реалізує сценарії [SRS-FUN-03](./srs.md#2-functional-requirements) — SRS-FUN-06. |
| StudyRisk | `System` | Розроблювана система. Межі визначено в блоці System Context файлу [srs.md](./srs.md#1-system-context). |
| Поштовий шлюз SMTP | `System_Ext` | Зовнішня інфраструктурна послуга. Реалізує канал доставки для [SRS-FUN-21](./srs.md#2-functional-requirements). |
| Служба точного часу NTP | `System_Ext` | Зовнішнє джерело часу. Достовірність індексу ризику залежить від коректності системного часу, оскільки алгоритм підрозділу 2.6.1 обчислює інтервал до терміну. |

**Опис зв'язків**

| Напрям | Протокол | Призначення |
| --- | --- | --- |
| Студент → StudyRisk | HTTPS / REST, JSON | Синхронні операції над портфелем та читання індексів ризику |
| StudyRisk → SMTP | SMTP over TLS, TCP 587 | Асинхронне надсилання сповіщень воркером Celery |
| SMTP → Студент | SMTP | Доставка листа кінцевому отримувачу |
| StudyRisk → NTP | NTP, UDP 123 | Синхронізація системного часу хоста |

### 2.1.2. Діаграма контейнерів (C4 Level 2)

```mermaid
C4Container
    title Рівень 2. Діаграма контейнерів системи StudyRisk

    Person(student, "Студент", "Первинний актор")

    System_Boundary(studyrisk, "StudyRisk") {
        Container(spa, "Web SPA", "Vue 3, TypeScript, Pinia", "Інтерфейс портфеля і ризику")
        Container(proxy, "Reverse Proxy", "Nginx", "TLS, статика, CORS")
        Container(api, "API Application", "Python 3.12, FastAPI", "Синхронні операції над портфелем")
        Container(otel, "Observability", "OpenTelemetry, Prometheus", "Траси і метрики")
        Container(worker, "Async Workers", "Celery", "Перерахунок ризику і сповіщення")
        ContainerQueue(cache, "Redis 7", "In-memory сховище", "Кеш, брокер черги, лічильники")
        Container(beat, "Scheduler", "Celery Beat", "Періодичні задачі")
        ContainerDb(db, "PostgreSQL 16", "Реляційна СУБД", "Джерело істини і Outbox")
    }

    System_Ext(smtp, "Поштовий шлюз SMTP", "Доставка сповіщень")

    Rel(student, proxy, "Відкриває застосунок", "HTTPS / TLS 1.3")
    Rel(proxy, spa, "Віддає статику", "HTTP/1.1")
    Rel(spa, proxy, "Викликає API", "REST / Bearer JWT")
    Rel(proxy, api, "Проксіює запити", "REST / JSON")
    Rel(api, cache, "Кеш і черга", "RESP / 6379")
    Rel(beat, cache, "Ставить задачу", "RESP / 6379")
    Rel(api, db, "Читає і пише", "SQL / 5432")
    Rel(api, otel, "Телеметрія", "OTLP / 4317")
    Rel(worker, otel, "Телеметрія", "OTLP / 4317")
    Rel(worker, db, "Outbox і знімки", "SQL / 5432")
    Rel(worker, cache, "Споживає задачі", "RESP / 6379")
    Rel(worker, smtp, "Надсилає сповіщення", "SMTP / 587")
```

**Опис контейнерів та трасування на вимоги**

| Контейнер | Елемент нотації | Технологія | Трасування на вимоги |
| --- | --- | --- | --- |
| Web SPA | `Container` | Vue 3, TypeScript, Pinia, Vue Router, SCSS | [SRS-FUN-03](./srs.md#2-functional-requirements) — SRS-FUN-06 |
| Reverse Proxy | `Container` | Nginx | [SRS-NFR-SEC-03](./srs.md#3-non-functional-requirements) |
| API Application | `Container` | Python 3.12, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2.0 | SRS-FUN-01 — SRS-FUN-10, SRS-FUN-19, SRS-NFR-SEC-01 — SRS-NFR-SEC-05 |
| Async Workers | `Container` | Celery | SRS-FUN-11 — SRS-FUN-18, SRS-FUN-20 — SRS-FUN-22 |
| Scheduler | `Container` | Celery Beat | SRS-FUN-20 |
| PostgreSQL 16 | `ContainerDb` | Реляційна СУБД | SRS-FUN-22, SRS-NFR-REL-01, SRS-NFR-REL-04 |
| Redis 7 | `ContainerQueue` | In-memory сховище | SRS-NFR-PERF-04, SRS-NFR-SEC-03 |
| Observability | `Container` | OpenTelemetry Collector, Prometheus, Grafana | SRS-NFR-OBS-01 |

**Опис зв'язків із протоколами**

| Напрям | Протокол і порт | Призначення |
| --- | --- | --- |
| Студент → Reverse Proxy | HTTPS / TLS 1.3 | Вхідна точка системи |
| Reverse Proxy → Web SPA | HTTP/1.1 | Роздача зібраного клієнтського застосунку |
| Web SPA → Reverse Proxy | REST / HTTPS, Bearer JWT | Виклики прикладного інтерфейсу |
| Reverse Proxy → API Application | HTTP/1.1, REST / JSON | Проксіювання у внутрішню мережу Docker |
| API Application → PostgreSQL | SQL / TCP 5432 | Пул з'єднань SQLAlchemy розміром 20 |
| API Application → Redis | RESP / TCP 6379 | Кеш, Token Bucket, публікація задач |
| Scheduler → Redis | RESP / TCP 6379 | Постановка періодичної задачі |
| Async Workers → Redis | RESP / TCP 6379 | Споживання задач |
| Async Workers → PostgreSQL | SQL / TCP 5432 | Читання Outbox, запис знімків |
| Async Workers → SMTP | SMTP over TLS / TCP 587 | Доставка сповіщень |
| API Application → Observability | OTLP / gRPC 4317 | Експорт трас і метрик |
| Async Workers → Observability | OTLP / gRPC 4317 | Експорт трас і метрик |

Вибір модульно-монолітної структури з винесеним у окремий процес розгортання
асинхронним контуром обґрунтовано в документі
[ADR-001](./adr/0001-choice-of-technology.md).

## 2.2. Компонентне моделювання критичного сервісу системи (C4 Level 3)

Для декомпозиції обрано контейнер **API Application** у частині модуля оцінювання
ризику, оскільки саме він містить основне обчислювальне навантаження системи
та реалізує вимоги SRS-FUN-11 — SRS-FUN-18. Внутрішні елементи оголошено ключовим
словом `Component` у межах `Container_Boundary`.

```mermaid
C4Component
    title Рівень 3. Діаграма компонентів модуля оцінювання ризику

    Container(proxy, "Reverse Proxy", "Nginx", "Вхідна точка")
    ContainerQueue(queue, "Redis 7", "Черга Celery", "Джерело задач")

    Container_Boundary(api, "API Application: модуль оцінювання ризику") {
        Component(rateGuard, "RateLimitGuard", "Middleware", "Token Bucket")
        Component(authGuard, "AuthGuard", "Dependency", "Перевірка JWT")
        Component(ownGuard, "OwnershipGuard", "Dependency", "Власність ресурсу")
        Component(ctrl, "RiskController", "FastAPI APIRouter", "Маршрути модуля")
        Component(dto, "RiskSchemas", "Pydantic v2", "Валідація DTO")
        Component(errh, "GlobalErrorHandler", "Exception Middleware", "Формат RFC 7807")
        Component(appSvc, "RiskApplicationService", "Application Service", "Оркестрація сценарію")
        Component(telemetry, "TelemetryDecorator", "OpenTelemetry", "Трасування викликів")
        Component(riskCalc, "RiskCalculator", "Domain Service", "Індекс ризику")
        Component(policy, "RiskThresholdPolicy", "Strategy", "Пороги рівнів")
        Component(paceCalc, "PaceCalibrator", "Domain Service", "Коефіцієнт темпу")
        Component(budgetCalc, "TimeBudgetCalculator", "Domain Service", "Фонд часу")
        Component(planner, "SchedulePlanner", "Domain Service", "Розподіл годин")
        Component(uow, "UnitOfWork", "Session Scope", "Межі транзакції")
        Component(taskRepo, "TaskRepository", "SQLAlchemy Repository", "Завдання і віхи")
        Component(budgetRepo, "TimeBudgetRepository", "SQLAlchemy Repository", "Профіль часу")
        Component(snapRepo, "RiskSnapshotRepository", "SQLAlchemy Repository", "Знімки розрахунку")
        Component(outbox, "OutboxWriter", "SQLAlchemy", "Події перерахунку")
        Component(cacheCli, "RiskCacheClient", "redis-py", "Кеш індексів")
    }

    ContainerDb(db, "PostgreSQL 16", "Реляційна СУБД", "Джерело істини")
    ContainerQueue(cache, "Redis 7", "Кеш", "Обчислені індекси")

    Rel(proxy, rateGuard, "Передає запит", "HTTP/1.1")
    Rel(rateGuard, authGuard, "Передає керування", "Виклик")
    Rel(authGuard, ownGuard, "Передає контекст", "Виклик")
    Rel(ownGuard, ctrl, "Передає запит", "DI")
    Rel(ctrl, dto, "Валідує тіло", "Схема")
    Rel(ctrl, errh, "Передає виняток", "Raise")
    Rel(ctrl, appSvc, "Викликає сценарій", "DI")
    Rel(appSvc, telemetry, "Декорує виклик", "Декоратор")
    Rel(appSvc, riskCalc, "Передає величини", "Інтерфейс")
    Rel(riskCalc, policy, "Отримує пороги", "Абстракція")
    Rel(appSvc, paceCalc, "Запитує темп", "Інтерфейс")
    Rel(appSvc, budgetCalc, "Запитує фонд", "Інтерфейс")
    Rel(appSvc, planner, "Запитує розподіл", "Інтерфейс")
    Rel(appSvc, uow, "Фіксує транзакцію", "Контекст")
    Rel(appSvc, taskRepo, "Читає завдання", "Репозиторій")
    Rel(appSvc, budgetRepo, "Читає профіль", "Репозиторій")
    Rel(appSvc, snapRepo, "Зберігає знімок", "Репозиторій")
    Rel(appSvc, outbox, "Реєструє подію", "Транзакція")
    Rel(appSvc, cacheCli, "Інвалідує кеш", "Інтерфейс")
    Rel(taskRepo, db, "Виконує запити", "SQL / TCP 5432")
    Rel(budgetRepo, db, "Виконує запити", "SQL / TCP 5432")
    Rel(snapRepo, db, "Виконує запити", "SQL / TCP 5432")
    Rel(outbox, db, "Записує подію", "SQL / TCP 5432")
    Rel(cacheCli, cache, "Читає і видаляє", "RESP / TCP 6379")
    Rel(queue, appSvc, "Задача", "Celery")
```

**Опис компонентів**

| Компонент | Шар | Призначення |
| --- | --- | --- |
| RateLimitGuard | Inbound | Обмеження частоти запитів за алгоритмом Token Bucket із лічильниками в Redis. Реалізує SRS-NFR-SEC-03. |
| AuthGuard | Inbound | Перевірка підпису HS256 та строку дії access-токена, формування контексту користувача. Реалізує SRS-NFR-SEC-01. |
| OwnershipGuard | Inbound | Перевірка належності запитуваного ресурсу поточному користувачу до виконання бізнес-логіки. Реалізує SRS-NFR-SEC-04, закриває клас вразливостей BOLA/IDOR. |
| RiskSchemas | Inbound | Валідація вхідних даних за явним переліком полів, що блокує масове присвоєння. Реалізує SRS-NFR-SEC-05. |
| GlobalErrorHandler | Inbound | Єдина точка перетворення доменних винятків у відповіді формату RFC 7807 без розкриття внутрішніх деталей. |
| RiskApplicationService | Application | Оркестратор сценарію: отримує дані через інтерфейси репозиторіїв, викликає доменні служби, записує знімок і подію, інвалідує кеш. Не містить правил розрахунку. |
| RiskCalculator | Core | Обчислення індексу ризику та класифікація за рівнями. Реалізує SRS-FUN-11 — SRS-FUN-14. Не має залежностей від ORM та фреймворку. |
| PaceCalibrator | Core | Обчислення коефіцієнта темпу з медіаною, згладжуванням і обмеженням діапазону. Реалізує SRS-FUN-15 — SRS-FUN-17. |
| TimeBudgetCalculator | Core | Обчислення фонду доступного часу на інтервалі з урахуванням винятків. Реалізує SRS-FUN-10. |
| SchedulePlanner | Core | Розподіл залишкової трудомісткості за днями горизонту планування. Реалізує SRS-FUN-18. |
| RiskThresholdPolicy | Core | Винесена стратегія порогових значень класифікації, що дозволяє змінювати політику без модифікації калькулятора. |
| TaskRepository, TimeBudgetRepository, RiskSnapshotRepository | Outbound | Реалізації інтерфейсів доступу до даних, оголошених у доменному шарі; напрямок залежності інвертовано згідно з принципом Dependency Inversion. |
| OutboxWriter | Outbound | Запис події перерахунку в таблицю Outbox у межах транзакції зміни стану. Реалізує SRS-FUN-19. |
| UnitOfWork | Outbound | Керування межами транзакції та атомарністю операцій запису. |
| RiskCacheClient | Outbound | Читання обчислених індексів із кешу та його інвалідація при зміні стану. Реалізує SRS-NFR-PERF-04. |
| TelemetryDecorator | Наскрізний | Трасування викликів та експорт метрик без змішування з бізнес-логікою. Реалізує SRS-NFR-OBS-01. |

**Контроль дотримання шарів.** Контролери не мають прямих зв'язків із репозиторіями:
на діаграмі відсутнє ребро `RiskController → TaskRepository`, доступ до даних
виконується виключно через `RiskApplicationService`. Доменні служби залежать
від абстракцій репозиторіїв, оголошених у шарі ядра, а конкретні реалізації
впроваджуються механізмом Dependency Injection, що забезпечує тестованість ядра
без розгорнутої бази даних і є передумовою досягнення покриття 85 % за SRS-NFR-MNT-01.

## 2.3. Документування архітектурних рішень (ADR)

| Документ | Рішення | Статус |
| --- | --- | --- |
| [ADR-001](./adr/0001-choice-of-technology.md) | Модульний моноліт із винесеним асинхронним контуром замість мікросервісної декомпозиції | Approved |

## 2.4. Проєктування та моделювання баз даних

Шар збереження даних деталізує два контейнери сховища, оголошені на рівні 2
діаграми C4: **PostgreSQL 16** (`ContainerDb`) та **Redis 7** (`ContainerQueue`).
Моделі подано двома різними нотаціями відповідно до типу сховища: реляційна схема
PostgreSQL — синтаксисом `erDiagram` (підрозділ 2.4.1), структура ключів Redis —
синтаксисом `classDiagram` (підрозділ 2.4.4).

| Сховище | Тип | Роль | Що зберігає |
| --- | --- | --- | --- |
| PostgreSQL 16 | Реляційна СУБД | Джерело істини | Портфель завдань, профіль часу, історія прогресу, знімки розрахунку, таблиця Outbox, сповіщення |
| Redis 7 | In-memory Key-Value | Похідні та службові дані | Кеш індексів ризику та планів, лічильники обмеження частоти, розподілені блокування, черга задач Celery |

Критерій розподілу: у PostgreSQL потрапляє все, втрата чого є втратою даних
користувача; у Redis — лише те, що відновлюється перерахунком.

### 2.4.1. Логіко-фізична модель даних (ERD)

```mermaid
erDiagram
    USERS ||--o{ COURSES : "володіє"
    USERS ||--o{ TASKS : "володіє"
    USERS ||--o{ TIME_BUDGET_PROFILES : "задає"
    USERS ||--o{ AVAILABILITY_EXCEPTIONS : "реєструє"
    USERS ||--o{ NOTIFICATIONS : "отримує"
    COURSES ||--o{ TASKS : "містить"
    TASKS ||--o{ MILESTONES : "декомпозується на"
    TASKS ||--o{ PROGRESS_ENTRIES : "має історію"
    TASKS ||--o{ RISK_SNAPSHOTS : "має знімки"
    TASKS ||--o{ NOTIFICATIONS : "ініціює"

    USERS {
        uuid id PK
        citext email UK "UNIQUE, NOT NULL"
        varchar password_hash "NOT NULL, Argon2id"
        varchar timezone "NOT NULL, DEFAULT 'Europe/Kyiv'"
        numeric pace_factor "NOT NULL, DEFAULT 1.0, CHECK 0.5..3.0"
        timestamptz pace_calculated_at "NULL"
        timestamptz created_at "NOT NULL, DEFAULT now()"
        timestamptz updated_at "NOT NULL"
        timestamptz deleted_at "NULL, Soft Delete"
    }

    COURSES {
        uuid id PK
        uuid user_id FK "NOT NULL, ON DELETE CASCADE"
        varchar title "NOT NULL"
        smallint semester "NOT NULL, CHECK 1..12"
        numeric weight "NOT NULL, DEFAULT 1.0, CHECK 0.1..5.0"
        timestamptz created_at "NOT NULL"
        timestamptz updated_at "NOT NULL"
    }

    TASKS {
        uuid id PK
        uuid user_id FK "NOT NULL, ON DELETE CASCADE"
        uuid course_id FK "NOT NULL, ON DELETE RESTRICT"
        varchar title "NOT NULL"
        task_type_enum task_type "NOT NULL"
        task_status_enum status "NOT NULL, DEFAULT 'planned'"
        numeric estimate_hours "NOT NULL, CHECK 0.25..500"
        numeric spent_hours "NOT NULL, DEFAULT 0, CHECK >= 0"
        smallint progress_percent "NOT NULL, DEFAULT 0, CHECK 0..100"
        timestamptz deadline_at "NOT NULL"
        risk_level_enum risk_level "NULL"
        numeric risk_index "NULL"
        timestamptz risk_computed_at "NULL"
        integer version "NOT NULL, DEFAULT 0, Optimistic Locking"
        timestamptz completed_at "NULL"
        timestamptz created_at "NOT NULL"
        timestamptz updated_at "NOT NULL"
    }

    MILESTONES {
        uuid id PK
        uuid task_id FK "NOT NULL, ON DELETE CASCADE"
        varchar title "NOT NULL"
        numeric estimate_hours "NOT NULL, CHECK > 0"
        smallint order_index "NOT NULL"
        boolean is_done "NOT NULL, DEFAULT false"
        timestamptz due_at "NULL"
    }

    PROGRESS_ENTRIES {
        uuid id PK
        uuid task_id FK "NOT NULL, ON DELETE CASCADE"
        numeric spent_hours_delta "NOT NULL, CHECK >= 0"
        smallint progress_after "NOT NULL, CHECK 0..100"
        varchar note "NULL"
        timestamptz created_at "NOT NULL, DEFAULT now()"
    }

    TIME_BUDGET_PROFILES {
        uuid id PK
        uuid user_id FK "NOT NULL, ON DELETE CASCADE"
        smallint weekday "NOT NULL, CHECK 0..6"
        numeric available_hours "NOT NULL, CHECK 0..24"
    }

    AVAILABILITY_EXCEPTIONS {
        uuid id PK
        uuid user_id FK "NOT NULL, ON DELETE CASCADE"
        date date_from "NOT NULL"
        date date_to "NOT NULL, CHECK date_to >= date_from"
        numeric available_hours "NOT NULL, CHECK 0..24"
        varchar reason "NULL"
    }

    RISK_SNAPSHOTS {
        uuid id PK
        uuid task_id FK "NOT NULL, ON DELETE CASCADE"
        timestamptz computed_at "NOT NULL, DEFAULT now()"
        numeric risk_index "NULL"
        risk_level_enum risk_level "NOT NULL"
        numeric remaining_hours "NOT NULL"
        numeric available_hours "NOT NULL"
        numeric pace_factor "NOT NULL"
        boolean is_overdue "NOT NULL, DEFAULT false"
        numeric debt_hours "NOT NULL, DEFAULT 0"
    }

    OUTBOX_EVENTS {
        uuid id PK
        varchar aggregate_type "NOT NULL"
        uuid aggregate_id "NOT NULL"
        varchar event_type "NOT NULL"
        jsonb payload "NOT NULL"
        varchar idempotency_key UK "UNIQUE, NOT NULL"
        timestamptz created_at "NOT NULL, DEFAULT now()"
        timestamptz published_at "NULL"
        smallint attempts "NOT NULL, DEFAULT 0"
    }

    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK "NOT NULL, ON DELETE CASCADE"
        uuid task_id FK "NOT NULL, ON DELETE CASCADE"
        risk_level_enum triggered_level "NOT NULL"
        notification_status_enum status "NOT NULL, DEFAULT 'pending'"
        varchar idempotency_key UK "UNIQUE, NOT NULL"
        timestamptz created_at "NOT NULL"
        timestamptz sent_at "NULL"
    }
```

### 2.4.2. Специфікація сутностей

**Таблиця `users`.** Зберігає облікові записи. Поле `email` має тип `citext`
для реєстронезалежної унікальності без функціонального індексу. Поле `pace_factor`
кешує обчислений коефіцієнт темпу з обмеженням `CHECK` на діапазон згідно
з [SRS-FUN-17](./srs.md#2-functional-requirements); `pace_calculated_at` фіксує момент
останнього калібрування і дозволяє уникнути перерахунку на незмінній вибірці.
Поле `deleted_at` реалізує Soft Delete для виконання вимоги SRS-NFR-CMP-01:
запис позначається видаленим негайно, фізичне каскадне видалення виконується
фоновою задачею протягом 30 діб.

**Таблиця `tasks`.** Центральна сутність портфеля. Поле `version` типу `integer`
забезпечує оптимістичне блокування: операція оновлення містить умову
`WHERE id = :id AND version = :version`, і нульова кількість змінених рядків
інтерпретується як конфлікт із поверненням `409 Conflict` (SRS-FUN-07,
SRS-NFR-REL-01). Денормалізовані поля `risk_level`, `risk_index` та `risk_computed_at`
зберігають результат останнього розрахунку безпосередньо в рядку завдання, що усуває
з'єднання з таблицею знімків при відображенні переліку. Таке контрольоване дублювання
є відступом від третьої нормальної форми, прийнятим свідомо: поля є похідними від
`risk_snapshots` і оновлюються виключно асинхронним контуром в одній транзакції
із записом знімка.

**Таблиця `progress_entries`.** Журнал змін прогресу у вигляді append-only структури.
Зберігає приріст витраченого часу, а не підсумкове значення, що дозволяє відновити
історію витрат і є джерелом вибірки для калібрування коефіцієнта темпу.

**Таблиці `time_budget_profiles` та `availability_exceptions`.** Тижневий профіль
зберігається сімома рядками на користувача з унікальним обмеженням
`UNIQUE (user_id, weekday)`. Винятки перевизначають значення профілю на інтервалі дат;
обмеження `EXCLUDE USING gist` за діапазоном дат запобігає перекриттю інтервалів
для одного користувача.

**Таблиця `outbox_events`.** Реалізує патерн Transactional Outbox. Запис події
виконується в тій самій транзакції, що й зміна стану завдання, чим досягається
атомарність без розподіленої транзакції. Поле `idempotency_key` має унікальне
обмеження, що робить повторну публікацію події неможливою на рівні схеми даних
(SRS-NFR-REL-02). Поле `attempts` обмежує кількість повторних спроб згідно
з SRS-NFR-REL-03.

**Таблиця `risk_snapshots`.** Зберігає не лише результат, а й усі вхідні величини
розрахунку (`remaining_hours`, `available_hours`, `pace_factor`), що робить кожен
розрахунок відтворюваним та придатним до аудиту розбіжностей «план — факт»
(SRS-FUN-22).

### 2.4.3. План індексування

| Індекс | Таблиця та поля | Тип | Обґрунтування |
| --- | --- | --- | --- |
| `ix_tasks_user_deadline` | `tasks (user_id, deadline_at)` | B-Tree | Основний шаблон запиту: портфель користувача, впорядкований за терміном |
| `ix_tasks_user_risk` | `tasks (user_id, risk_level)` | B-Tree | Фільтрація переліку за рівнем ризику (параметр `risk_level` контракту API) |
| `ix_tasks_active_recalc` | `tasks (deadline_at) WHERE status IN ('planned','in_progress')` | Частковий B-Tree | Вибірка активних завдань для періодичного перерахунку; виключає завершені записи з індексу |
| `ix_progress_task_created` | `progress_entries (task_id, created_at DESC)` | B-Tree | Отримання останніх записів прогресу та формування вибірки калібрування |
| `ix_snapshots_task_computed` | `risk_snapshots (task_id, computed_at DESC)` | B-Tree | Запит історії знімків за період (SRS-FUN-23) |
| `ix_outbox_unpublished` | `outbox_events (created_at) WHERE published_at IS NULL` | Частковий B-Tree | Опитування неопублікованих подій; розмір індексу не зростає з накопиченням оброблених подій |
| `ux_outbox_idempotency` | `outbox_events (idempotency_key)` | Унікальний B-Tree | Захист від дублювання подій на рівні схеми |
| `ux_notifications_idempotency` | `notifications (idempotency_key)` | Унікальний B-Tree | Захист від повторного надсилання сповіщення |
| `ix_exceptions_user_range` | `availability_exceptions (user_id, date_from, date_to)` | GiST | Пошук перекриття інтервалів винятків при обчисленні фонду часу |
| `ux_budget_user_weekday` | `time_budget_profiles (user_id, weekday)` | Унікальний B-Tree | Гарантія одного запису профілю на день тижня |

Поля ідентифікаторів мають тип `uuid` замість `bigserial`, оскільки ідентифікатор
генерується на стороні застосунку до початку транзакції, що потрібно для формування
ключа ідемпотентності події Outbox. Грошові та часові величини трудомісткості
зберігаються типом `numeric(6,2)` замість `double precision` для уникнення похибки
двійкового представлення при накопиченні витрат часу. Часові позначки зберігаються
типом `timestamptz` у UTC.

### 2.4.4. Схема ключів Redis 7 (Key-Value)

Другий контейнер сховища, оголошений на рівні 2 діаграми C4 елементом
`ContainerQueue`. Синтаксис `erDiagram` для нього не застосовується, оскільки
орієнтований на реляційні моделі; структуру ключів подано синтаксисом
`classDiagram` розмітки Mermaid.js із зазначенням типу структури даних, шаблону
ключа, значення, строку життя та команди запису.

Redis не є джерелом істини. Усі ключі мають обмежений строк життя, а їх втрата
не призводить до втрати даних предметної області: кеш перераховується з
PostgreSQL, лічильники відновлюються з наступного вікна, черга відтворюється
з таблиці `outbox_events`.

```mermaid
classDiagram
    direction LR

    class RiskCache {
        <<String>>
        key risk:task_id
        value RiskSnapshot JSON
        TTL 300 s
        SET EX
    }
    class PlanCache {
        <<String>>
        key plan:user_id:horizon
        value SchedulePlan JSON
        TTL 300 s
        SET EX
    }
    class RateLimitUser {
        <<String>>
        key rate:user_id:window
        value INCR counter
        TTL 60 s
        INCR + EXPIRE
    }
    class RateLimitIp {
        <<String>>
        key rate:ip:address:window
        value INCR counter
        TTL 60 s
        INCR + EXPIRE
    }
    class RecalcLock {
        <<String>>
        key lock:task:task_id
        value owner token uuid
        TTL 5000 ms
        SET NX PX
    }
    class CeleryQueue {
        <<List>>
        key celery
        value task message JSON
        TTL none, AOF
        LPUSH / BRPOP
    }

    RiskCache ..> risk_snapshots : projection
    PlanCache ..> tasks : aggregate
    RecalcLock ..> tasks : guards
    CeleryQueue ..> outbox_events : events
```

**Специфікація структур**

| Ключ | Тип | TTL | Призначення | Механізм | Наслідок втрати |
| --- | --- | --- | --- | --- | --- |
| `risk:{task_id}` | String | 300 с | Обчислений знімок ризику для читання переліку завдань без повторного розрахунку | Cache-aside: промах читає `risk_snapshots` і записує ключ; зміна прогресу інвалідує ключ у межах транзакції | Індекс перераховується з PostgreSQL, зростає затримка одного запиту |
| `plan:{user_id}:{horizon}` | String | 300 с | Адаптивний план робіт на горизонт планування | Cache-aside на основі `tasks` і `time_budget_profiles` | План перераховується алгоритмом 2.6.3 |
| `rate:{user_id}:{window}` | String | 60 с | Лічильник Token Bucket, 60 запитів за хвилину на користувача | `INCR` із встановленням `EXPIRE` на першому інкременті; перевищення повертає `429` із заголовком `Retry-After` | Обмеження частоти не діє до кінця поточного вікна |
| `rate:ip:{address}:{window}` | String | 60 с | Лічильник для маршрутів автентифікації, 5 запитів за хвилину на адресу | `INCR` із `EXPIRE`; реалізує SRS-NFR-SEC-03 | Те саме, дані не втрачаються |
| `lock:task:{task_id}` | String | 5000 мс | Розподілене блокування завдання на час перерахунку, щоб синхронний запит і періодична задача не записали два знімки | `SET NX PX` із токеном власника; знімається після фіксації транзакції або за строком життя | Захист дублюється оптимістичним блокуванням за полем `version` таблиці `tasks` |
| `celery` | List | — (AOF) | Черга фонових задач: перерахунок ризику, калібрування темпу, читання Outbox, надсилання сповіщень | Планувальник і застосунок додають задачу (`LPUSH`), воркер забирає (`BRPOP`) | AOF відновлює чергу; невиконані події повторно вибираються з `outbox_events` |

Розподіл відповідальності між сховищами зафіксовано явно: будь-який запис, втрата
якого є втратою даних користувача, виконується в PostgreSQL; Redis обслуговує
лише похідні та службові величини.

## 2.5. Специфікація міжсервісних контрактів (API)

Взаємодія між контейнерами **Web SPA** та **API Application** реалізована за стилем
REST поверх HTTPS із форматом обміну JSON. Деталізовану специфікацію ендпоінтів
у форматі OpenAPI 3.0 зафіксовано у файлі [openapi.yaml](./api/openapi.yaml).

Контракт охоплює чотири маршрути, що покривають критичний бізнес-сценарій системи:
отримання переліку завдань із пагінацією та фільтрацією, створення завдання,
реєстрацію прогресу з оптимістичним блокуванням та отримання результату оцінювання
ризику. Авторизація описана схемою `bearerAuth` типу `http`/`bearer` з форматом `JWT`
і застосована до всіх маршрутів, що відповідає вимозі SRS-NFR-SEC-01.

Негативні сценарії задокументовано явно: `400` для некоректного запиту, `401` для
відсутнього або простроченого токена, `403` для спроби доступу до чужого ресурсу,
`404` для неіснуючого ресурсу, `409` для конфлікту версій при конкурентному оновленні,
`422` для помилок валідації полів та `429` при перевищенні ліміту частоти запитів
із заголовком `Retry-After`. Тіло помилки описане схемою `Problem` згідно з RFC 7807.
Схеми запитів містять `additionalProperties: false`, що блокує передавання полів поза
переліком і закриває клас вразливостей масового присвоєння (SRS-NFR-SEC-05).

## 2.6. Моделювання логіки критичних вузлів

### 2.6.1. Алгоритм обчислення індексу ризику зриву терміну

Реалізує вимоги SRS-FUN-11 — SRS-FUN-14.

**Вхідні дані:** `Task` — завдання; `Now` — поточний момент часу; `Profile` —
тижневий профіль доступного часу; `Exceptions[]` — масив винятків доступності;
`PaceFactor` — коефіцієнт темпу користувача.

**Вихідні дані:** `RiskIndex` — індекс ризику; `RiskLevel` — рівень класифікації.

```text
Крок 1.  [Термінатор/Початок]
Крок 2.  [Процес] RemainingHours := MAX(0, Task.estimate_hours - Task.spent_hours)
Крок 3.  [Рішення] RemainingHours = 0 ?
         ТАК  -> Крок 4
         НІ   -> Крок 6
Крок 4.  [Процес] RiskIndex := 0 ; RiskLevel := "low"
Крок 5.  [Перехід] -> Крок 20
Крок 6.  [Рішення] Task.deadline_at <= Now ?
         ТАК  -> Крок 7
         НІ   -> Крок 9
Крок 7.  [Процес] DebtHours := RemainingHours ; IsOverdue := TRUE
Крок 8.  [Процес] RiskIndex := NULL ; RiskLevel := "critical" ; -> Крок 20
Крок 9.  [Процес] AdjustedHours := RemainingHours * PaceFactor
Крок 10. [Процес] AvailableHours := 0 ; D := Date(Now)
Крок 11. [Рішення] D < Date(Task.deadline_at) ?
         ТАК  -> Крок 12
         НІ   -> Крок 16
Крок 12. [Процес] DayHours := Profile[Weekday(D)].available_hours
Крок 13. [Рішення] (EXISTS i: Exceptions[i].date_from <= D) AND (Exceptions[i].date_to >= D) ?
         ТАК  -> DayHours := Exceptions[i].available_hours
         НІ   -> DayHours залишається без змін
Крок 14. [Процес] AvailableHours := AvailableHours + DayHours
Крок 15. [Процес] D := D + 1 ; -> Крок 11
Крок 16. [Рішення] AvailableHours <= 0.5 ?
         ТАК  -> RiskIndex := NULL ; RiskLevel := "critical" ; -> Крок 20
         НІ   -> Крок 17
Крок 17. [Процес] RiskIndex := AdjustedHours / AvailableHours
Крок 18. [Рішення] RiskIndex < 0.5 ?
         ТАК  -> RiskLevel := "low"
         НІ   -> Крок 19
Крок 19. [Рішення] (RiskIndex >= 0.5) AND (RiskIndex < 0.8) ?
         ТАК  -> RiskLevel := "medium"
         НІ   -> ЯКЩО (RiskIndex >= 0.8) AND (RiskIndex < 1.0)
                 ТО RiskLevel := "high" ІНАКШЕ RiskLevel := "critical"
Крок 20. [Дані/Вивід] Запис RiskSnapshot(RiskIndex, RiskLevel, RemainingHours,
         AvailableHours, PaceFactor, IsOverdue, DebtHours)
Крок 21. [Термінатор/Кінець]
```

```mermaid
graph TD
    A([Початок]) --> B["RemainingHours := MAX 0, estimate - spent"]
    B --> C{"RemainingHours = 0 ?"}
    C -->|ТАК| D["RiskIndex := 0<br/>RiskLevel := low"]
    D --> S[/"Запис RiskSnapshot"/]
    C -->|НІ| E{"deadline_at <= Now ?"}
    E -->|ТАК| F["DebtHours := RemainingHours<br/>IsOverdue := TRUE<br/>RiskLevel := critical"]
    F --> S
    E -->|НІ| G["AdjustedHours := RemainingHours * PaceFactor<br/>AvailableHours := 0; D := Date Now"]
    G --> H{"D < Date deadline_at ?"}
    H -->|ТАК| I["DayHours := Profile Weekday D"]
    I --> J{"Exceptions i.date_from <= D<br/>AND Exceptions i.date_to >= D ?"}
    J -->|ТАК| K["DayHours := Exceptions i.available_hours"]
    J -->|НІ| L["DayHours без змін"]
    K --> M["AvailableHours := AvailableHours + DayHours<br/>D := D + 1"]
    L --> M
    M --> H
    H -->|НІ| N{"AvailableHours <= 0.5 ?"}
    N -->|ТАК| O["RiskLevel := critical"]
    O --> S
    N -->|НІ| P["RiskIndex := AdjustedHours / AvailableHours"]
    P --> Q{"Класифікація за порогами<br/>0.5 / 0.8 / 1.0"}
    Q --> R["RiskLevel := low | medium | high | critical"]
    R --> S
    S --> T([Кінець])
```

**Граничні стани.** Операція ділення виконується виключно на кроці 17, після перевірок
на кроках 6 та 16, що виключає ділення на нуль та на від'ємну величину. Прострочений
термін обробляється окремою гілкою без обчислення відношення, оскільки за від'ємного
інтервалу фонд часу не визначений. Завдання з нульовою залишковою трудомісткістю
отримує рівень `low` незалежно від терміну. Цикл на кроках 11—15 обмежений
кількістю діб до терміну і є скінченним, оскільки `D` монотонно зростає.

### 2.6.2. Алгоритм калібрування коефіцієнта темпу

Реалізує вимоги SRS-FUN-15 — SRS-FUN-17.

**Вхідні дані:** `Completed[]` — масив завершених завдань користувача;
`MIN_SAMPLE := 5`; `SMOOTH_WEIGHT := 3`; `NEUTRAL := 1.0`; `MIN_PACE := 0.5`;
`MAX_PACE := 3.0`.

**Вихідні дані:** `PaceFactor` — коефіцієнт темпу.

```text
Крок 1.  [Термінатор/Початок]
Крок 2.  [Процес] Ratios := [] ; i := 0
Крок 3.  [Рішення] i < LENGTH(Completed) ?
         ТАК  -> Крок 4
         НІ   -> Крок 8
Крок 4.  [Рішення] (Completed[i].estimate_hours > 0) AND (Completed[i].spent_hours > 0) ?
         ТАК  -> Крок 5
         НІ   -> Крок 7
Крок 5.  [Процес] R := Completed[i].spent_hours / Completed[i].estimate_hours
Крок 6.  [Процес] Ratios := Ratios + [MIN(MAX(R, MIN_PACE), MAX_PACE)]
Крок 7.  [Процес] i := i + 1 ; -> Крок 3
Крок 8.  [Процес] N := LENGTH(Ratios)
Крок 9.  [Рішення] N = 0 ?
         ТАК  -> PaceFactor := NEUTRAL ; -> Крок 14
         НІ   -> Крок 10
Крок 10. [Процес] Sorted := SORT_ASC(Ratios)
Крок 11. [Рішення] (N MOD 2) = 1 ?
         ТАК  -> Median := Sorted[(N - 1) / 2]
         НІ   -> Median := (Sorted[N / 2 - 1] + Sorted[N / 2]) / 2
Крок 12. [Рішення] N < MIN_SAMPLE ?
         ТАК  -> PaceFactor := (N * Median + SMOOTH_WEIGHT * NEUTRAL) / (N + SMOOTH_WEIGHT)
         НІ   -> PaceFactor := Median
Крок 13. [Процес] PaceFactor := MIN(MAX(PaceFactor, MIN_PACE), MAX_PACE)
Крок 14. [Дані/Вивід] users.pace_factor := PaceFactor ;
         users.pace_calculated_at := Now
Крок 15. [Термінатор/Кінець]
```

**Граничні стани.** За відсутності завершених завдань (`N = 0`) повертається нейтральне
значення 1.0, що унеможливлює ділення на нуль на кроці 11. Завдання з нульовою оцінкою
або нульовими витратами виключаються з вибірки на кроці 4, оскільки відношення для них
не визначене. Медіана застосована замість середнього арифметичного як стійка до
викидів характеристика: одне аномально тривале завдання не зміщує оцінку. Згладжування
на кроці 12 забезпечує плавний перехід від нейтрального значення до емпіричного
в міру накопичення вибірки.

### 2.6.3. Алгоритм адаптивного перерозподілу фонду часу

Реалізує вимогу SRS-FUN-18.

**Вхідні дані:** `Tasks[]` — масив активних завдань; `HorizonDays` — горизонт
планування; `Profile`, `Exceptions[]`; `PaceFactor`.

**Вихідні дані:** `Plan[]` — масив днів із розподілом годин; `Unallocated` — обсяг
нерозміщених годин.

```text
Крок 1.  [Термінатор/Початок]
Крок 2.  [Процес] Queue := SORT_BY(Tasks, deadline_at ASC, risk_index DESC)
Крок 3.  [Процес] Unallocated := 0 ; d := 0
Крок 4.  [Рішення] d < HorizonDays ?
         ТАК  -> Крок 5
         НІ   -> Крок 16
Крок 5.  [Процес] CurrentDate := Date(Now) + d
Крок 6.  [Процес] Capacity := AvailableHoursOf(CurrentDate, Profile, Exceptions)
Крок 7.  [Процес] Plan[d].date := CurrentDate ; Plan[d].allocations := [] ; j := 0
Крок 8.  [Рішення] (j < LENGTH(Queue)) AND (Capacity > 0) ?
         ТАК  -> Крок 9
         НІ   -> Крок 15
Крок 9.  [Процес] Need := Queue[j].remaining_hours * PaceFactor
Крок 10. [Рішення] (Need > 0) AND (Queue[j].deadline_at > CurrentDate) ?
         ТАК  -> Крок 11
         НІ   -> Крок 14
Крок 11. [Процес] Give := MIN(Need, Capacity)
Крок 12. [Процес] Plan[d].allocations := Plan[d].allocations + [(Queue[j].id, Give)]
Крок 13. [Процес] Capacity := Capacity - Give ;
         Queue[j].remaining_hours := Queue[j].remaining_hours - Give / PaceFactor
Крок 14. [Процес] j := j + 1 ; -> Крок 8
Крок 15. [Процес] d := d + 1 ; -> Крок 4
Крок 16. [Процес] k := 0
Крок 17. [Рішення] k < LENGTH(Queue) ?
         ТАК  -> Unallocated := Unallocated + Queue[k].remaining_hours ;
                 k := k + 1 ; -> Крок 17
         НІ   -> Крок 18
Крок 18. [Дані/Вивід] Повернення (Plan, Unallocated)
Крок 19. [Термінатор/Кінець]
```

**Граничні стани.** Зовнішній цикл обмежений величиною `HorizonDays`, внутрішній —
довжиною черги, тому алгоритм є скінченним і не містить ризику зациклення. Умова
на кроці 10 виключає розміщення годин після настання терміну завдання. Нерозміщений
залишок не відкидається, а повертається у полі `Unallocated`, що є сигналом
перевантаження горизонту: ненульове значення означає фізичну недосяжність усіх
термінів за наявного фонду часу. Дні з нульовим фондом (`Capacity = 0`) не спричиняють
помилки, оскільки умова на кроці 8 завершує внутрішній цикл одразу.

## 2.7. Інтеграційний аудит та верифікація цілісності доменів

Проведено перехресну перевірку узгодженості трьох артефактів: схеми даних (підрозділ 2.4),
контракту OpenAPI (підрозділ 2.5) та алгоритмів критичних вузлів (підрозділ 2.6).

### 2.7.1. Виявлені розбіжності та їх усунення

| Артефакт | Виявлена розбіжність | Внесене виправлення |
| --- | --- | --- |
| API ↔ БД | Поле `risk_index` у схемі `RiskSnapshot` оголошено обов'язковим, тоді як алгоритм 2.6.1 повертає `NULL` для прострочених завдань та за нульового фонду часу | Поле позначено `nullable: true` у контракті; колонка `risk_index` у таблицях `tasks` і `risk_snapshots` оголошена як `NULL` |
| API ↔ Логіка | Схема `RiskSnapshot` не містила ознаки прострочення, через що клієнт не міг відрізнити стан «критичний через перевантаження» від стану «термін минув» | Додано поля `is_overdue` та `debt_hours`, що відповідають вихідним величинам кроків 7—8 алгоритму 2.6.1 |
| API ↔ БД | Тип `estimate_hours` у контракті оголошено як `number/double`, тоді як у схемі даних застосовано `numeric(6,2)` | Обмеження узгоджено: `minimum: 0.25`, `maximum: 500` у контракті відповідають обмеженню `CHECK` таблиці; серіалізація виконується з двома знаками після коми |
| Логіка ↔ БД | Алгоритм 2.6.2 оперує вибіркою завершених завдань, проте ознака завершення не мала індексу, що призводило б до повного сканування таблиці | Додано часткові індекси `ix_tasks_active_recalc` та поле `completed_at` як критерій формування вибірки |
| API ↔ Логіка | Операція реєстрації прогресу не передавала версію запису, що унеможливлювало оптимістичне блокування на рівні контракту | До схеми `ProgressRequest` додано обов'язкове поле `version`; визначено відповідь `409 Conflict` |
| Логіка ↔ БД | Рівень класифікації в алгоритмі 2.6.1 на кроці 19 використовував проміжне позначення, відсутнє у переліку рівнів | Перелік `risk_level_enum` зафіксовано чотирма значеннями `low`, `medium`, `high`, `critical`; відповідність порогів наведено в таблиці нижче |

### 2.7.2. Узгоджена таблиця класифікації рівнів ризику

| Умова | Рівень | Значення `risk_level_enum` |
| --- | --- | --- |
| `RemainingHours = 0` | Ризик відсутній | `low` |
| `RiskIndex < 0.5` | Фонд часу використано менш ніж наполовину | `low` |
| `0.5 <= RiskIndex < 0.8` | Помірне завантаження інтервалу | `medium` |
| `0.8 <= RiskIndex < 1.0` | Фонд часу близький до вичерпання | `high` |
| `RiskIndex >= 1.0` | Фонду часу недостатньо | `critical` |
| `deadline_at <= Now` AND `RemainingHours > 0` | Термін минув, борг зафіксовано | `critical` |
| `AvailableHours <= 0.5` AND `RemainingHours > 0` | Фонд часу відсутній | `critical` |

### 2.7.3. Висновок про готовність до реалізації

Перехресна перевірка встановила відповідність типів полів між схемою бази даних
та схемами запитів і відповідей контракту API. Усі сутності та атрибути, якими оперують
алгоритми підрозділу 2.6, присутні у схемі даних та доступні через описані маршрути.
Виявлені на етапі аудиту шість розбіжностей усунуто внесенням змін до відповідних
артефактів. Блокувальних невідповідностей, здатних призвести до помилок інтеграції
на етапі реалізації, не виявлено. Специфікації визнано придатними до передавання
на етап програмної реалізації, що є предметом Розділу 3.

## 2.8. Обґрунтування архітектурного стилю та патернів проєктування

### 2.8.1. Макро-архітектурний стиль

Для системи обрано стиль **модульного моноліту з винесеним асинхронним контуром
обчислень**. Серверна частина складається з двох процесів розгортання, що розділяють
спільну кодову базу та схему даних: застосунок FastAPI обслуговує синхронні
HTTP-запити, пул воркерів Celery виконує обчислювальні операції. Обґрунтування вибору
та розглянуті альтернативи зафіксовано в [ADR-001](./adr/0001-choice-of-technology.md).

Вибір технічно забезпечує виконання нефункціональних вимог у такий спосіб.
Вимога [SRS-NFR-PERF-01](./srs.md#3-non-functional-requirements) обмежує час відгуку
операцій читання величиною 200 мс на 95-му перцентилі при навантаженні 150 RPS.
Відсутність мережевих меж між модулями виключає накладні витрати на серіалізацію
та міжпроцесну передачу даних, які за синхронної мікросервісної взаємодії додали б
до бюджету затримки від 5 до 20 мс на кожен виклик. Оскільки сценарій відображення
портфеля звертається до трьох логічних областей (завдання, профіль часу, знімки
ризику), мікросервісна декомпозиція додала б щонайменше два мережевих переходи,
що становить до 20 % бюджету затримки.

Вимога SRS-NFR-PERF-03 обмежує тривалість повного перерахунку портфеля обсягом
1000 завдань величиною 5 с. Ця операція на порядок перевищує бюджет синхронного
запиту за SRS-NFR-PERF-02, тому виконується виключно в асинхронному контурі.
Розділення процесів розгортання усуває конкуренцію за робочі процеси: тривале
обчислення не утримує воркер Uvicorn і не впливає на час відгуку решти запитів.
Вимога SRS-NFR-SCAL-01 задовольняється зміною кількості екземплярів воркера Celery
незалежно від кількості екземплярів HTTP-застосунку, оскільки воркери не зберігають
стану між задачами.

Транзакційна узгодженість розрахунку забезпечується спільною схемою даних: читання
завдання, профілю часу та історії прогресу виконується в межах однієї транзакції
з рівнем ізоляції `READ COMMITTED`, що усуває потребу в патерні Saga та компенсуючих
діях. Модель узгодженості залишається строгою в межах синхронного контуру; режим
Eventual Consistency застосовується виключно до похідних полів `risk_level`
та `risk_index` таблиці `tasks`, затримка оновлення яких обмежена інтервалом
періодичного перерахунку в 15 хвилин (SRS-FUN-20).

### 2.8.2. Патерни мікрорівня

**Clean Architecture (ізоляція доменного ядра).** Компоненти `RiskCalculator`,
`PaceCalibrator`, `TimeBudgetCalculator` та `SchedulePlanner` не містять імпортів
FastAPI, SQLAlchemy чи Celery і оперують простими структурами даних. Патерн вирішує
проблему зв'язності бізнес-логіки з інфраструктурою: правила розрахунку ризику
залишаються незмінними при заміні вебфреймворку або ORM, а модульне тестування ядра
виконується без розгорнутої бази даних, що є передумовою досягнення покриття 85 %
за SRS-NFR-MNT-01.

**Repository та Unit of Work.** Інтерфейси репозиторіїв оголошені в шарі ядра,
а реалізації на базі SQLAlchemy розташовані в зовнішньому шарі, чим інвертовано
напрямок залежності. `UnitOfWork` керує межами транзакції, забезпечуючи атомарність
запису знімка розрахунку та події Outbox. Патерн вирішує проблему просочування
деталей ORM у доменну логіку та виключає ситуацію, за якої частина операції
зафіксована, а частина — ні.

**Strategy (`RiskThresholdPolicy`).** Порогові значення класифікації винесено
в окрему абстракцію. Зміна політики класифікації не потребує модифікації
`RiskCalculator`, що відповідає принципу відкритості/закритості. Патерн застосовано
точково: альтернативою було б розміщення порогів константами в тілі калькулятора,
що унеможливило б тестування різних політик та їх подальшу персоналізацію.

**Transactional Outbox.** Подія перерахунку записується в таблицю `outbox_events`
у тій самій транзакції, що й зміна стану завдання. Патерн вирішує проблему подвійного
запису: за безпосередньої публікації в чергу відмова брокера після фіксації транзакції
призвела б до втрати події, а публікація до фіксації — до події про зміну, якої
не відбулося. Унікальне обмеження на полі `idempotency_key` робить повторну публікацію
неможливою на рівні схеми даних (SRS-NFR-REL-02).

**Optimistic Locking.** Поле `version` таблиці `tasks` інкрементується при кожному
оновленні; умова `WHERE version = :expected` виявляє конкурентну зміну. Патерн
обрано замість песимістичного блокування, оскільки ймовірність конфлікту в межах
портфеля одного користувача є низькою, а утримання блокування на час читання
збільшувало б час відгуку. Виявлений конфлікт повертається клієнту як `409 Conflict`
(SRS-FUN-07).

**Dependency Injection.** Механізм `Depends` FastAPI застосовано для впровадження
реалізацій репозиторіїв, сесії бази даних та контексту користувача. Патерн забезпечує
заміну реалізацій тестовими двійниками та виключає створення залежностей усередині
доменних служб.

### 2.8.3. Архітектурні ризики та засоби протидії

| Ризик | Прояв | Засіб протидії |
| --- | --- | --- |
| Спільна відмова процесів | Критична помилка в спільній кодовій базі зупиняє обидва процеси розгортання | Розділення процесів за профілем навантаження; відмова воркерів не впливає на доступність синхронного контуру для операцій читання |
| Єдина точка відмови сховища | Недоступність PostgreSQL зупиняє систему повністю | Прийнятий ризик, зафіксований в ADR-001; пом'якшення — щодобове резервне копіювання за SRS-NFR-REL-04 |
| Концентрація функцій у Redis | Відмова Redis одночасно виводить з ладу чергу, кеш та лічильники обмеження частоти | Деградація з обходом кешу: за недоступності Redis операції читання виконуються безпосередньо до бази даних зі збільшенням часу відгуку; обмеження частоти переходить у режим відмови з `503` |
| Накопичення необроблених подій | Зупинка воркерів призводить до зростання таблиці Outbox | Обмеження кількості спроб полем `attempts` за SRS-NFR-REL-03; метрика віку найстарішої неопублікованої події в Prometheus |
| Ерозія меж модулів | Прямі імпорти між модулями в обхід оголошених інтерфейсів | Перевірка напрямку імпортів у конвеєрі CI; заборона імпорту інфраструктурних пакетів у модулі доменного ядра |
| Каскадна відмова при зовнішньому виклику | Недоступність поштового шлюзу блокує воркер | Обмеження часу очікування 10 с, не більше 3 спроб з експоненційною затримкою; відмова фіксується в статусі запису `notifications` і не впливає на основний контур |

## 2.9. Моделювання користувацького досвіду та транзакційних сценаріїв (Use Cases)

### 2.9.1. Актори та прецеденти

| Актор | Тип | Прецеденти |
| --- | --- | --- |
| Студент | Первинний | UC-01 Зареєструвати прогрес виконання завдання; UC-02 Отримати адаптивний план робіт; UC-03 Керувати портфелем завдань; UC-04 Налаштувати профіль доступного часу |
| Планувальник Celery Beat | Первинний (системний) | UC-05 Ініціювати періодичний перерахунок індексів ризику |
| Поштовий шлюз SMTP | Вторинний | Бере участь у UC-01 та UC-05 через `<<extend>>` сценарію надсилання сповіщення |
| Служба точного часу | Вторинний | Бере участь у всіх прецедентах, що оперують часовими інтервалами |

Зв'язки діаграми прецедентів:

- UC-01 `<<include>>` UC-06 «Обчислити індекс ризику» — обчислення виконується
  обов'язково при кожній реєстрації прогресу;
- UC-02 `<<include>>` UC-06 — план формується на основі актуальних індексів;
- UC-05 `<<include>>` UC-06;
- UC-01 `<<extend>>` UC-07 «Надіслати сповіщення про критичний термін» — виконується
  лише за умови переходу завдання до рівня `high` або `critical`;
- UC-03 узагальнює прецеденти створення, редагування та видалення завдання.

Вихідний файл моделі для CASE-інструменту наведено в каталозі
[docs/uml](./uml/use-case-diagram.puml).

### 2.9.2. UC-01: Зареєструвати прогрес виконання завдання

**Первинний актор:** Студент.

**Вторинні актори:** Поштовий шлюз SMTP (через `<<extend>>`).

**Короткий опис:** Користувач фіксує обсяг витраченого на завдання часу; система
перераховує індекс ризику, зберігає знімок розрахунку та за потреби ініціює сповіщення.

**Preconditions**

*Продуктові та користувацькі:*

- Користувач автентифікований, дійсний access-токен не прострочений.
- Завдання існує, належить поточному користувачу та перебуває у статусі
  `planned` або `in_progress`.
- Профіль доступного часу користувача заповнений щонайменше одним днем
  з ненульовим значенням.

*Інфраструктурні:*

- З'єднання з PostgreSQL активне, пул з'єднань має щонайменше одне вільне з'єднання.
- Redis доступний для читання лічильника обмеження частоти запитів; за недоступності
  система переходить у режим відмови обслуговування з кодом `503`.
- Клієнт володіє актуальним значенням поля `version` запису завдання.

**Main Success Scenario (Happy Path)**

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Користувач відкриває картку завдання та вводить обсяг витраченого часу | Клієнт формує запит `POST /api/v1/tasks/{task_id}/progress` з тілом `{spent_hours, progress_percent, version}` та заголовком `Authorization: Bearer <access_token>` |
| 2 | — | `RateLimitGuard` інкрементує лічильник Token Bucket у Redis командою `INCR` з `EXPIRE 60`; за значення понад 60 повертає `429` із заголовком `Retry-After` |
| 3 | — | `AuthGuard` перевіряє підпис HS256 та строк дії токена, витягує `user_id` з твердження `sub` |
| 4 | — | `RiskRequestSchema` валідує тіло запиту: `spent_hours` у діапазоні 0–24, `version` невід'ємне ціле; поля поза переліком відхиляються (`additionalProperties: false`) |
| 5 | — | `OwnershipGuard` виконує `SELECT id FROM tasks WHERE id = :task_id AND user_id = :user_id`; за порожнього результату повертає `404` без розкриття факту існування запису |
| 6 | — | `UnitOfWork` відкриває транзакцію з рівнем ізоляції `READ COMMITTED` |
| 7 | — | Виконується `UPDATE tasks SET spent_hours = spent_hours + :delta, progress_percent = :pp, version = version + 1, updated_at = now() WHERE id = :id AND version = :version`; кількість змінених рядків перевіряється |
| 8 | — | Виконується `INSERT INTO progress_entries (task_id, spent_hours_delta, progress_after)` |
| 9 | — | `TimeBudgetCalculator` обчислює фонд доступного часу до терміну за профілем та винятками; `RiskCalculator` обчислює індекс ризику та рівень класифікації за алгоритмом підрозділу 2.6.1 |
| 10 | — | Виконується `INSERT INTO risk_snapshots` із фіксацією вхідних величин та `UPDATE tasks SET risk_level, risk_index, risk_computed_at` |
| 11 | — | Виконується `INSERT INTO outbox_events` з `event_type = 'task.risk_recalculated'` та ключем ідемпотентності `{task_id}:{version}` у межах тієї самої транзакції |
| 12 | — | `UnitOfWork` фіксує транзакцію; `RiskCacheClient` видаляє ключ кешу `risk:{task_id}` командою `DEL` |
| 13 | — | Система повертає `200 OK` з тілом `TaskResponse`, що містить оновлені `version`, `risk_level` та `risk_index` |
| 14 | Користувач бачить оновлений рівень ризику в картці завдання | Клієнт оновлює стан сховища Pinia без повторного запиту переліку |

**Postconditions**

- Значення `spent_hours` та `progress_percent` завдання збільшено, поле `version`
  інкрементовано на одиницю.
- Створено незмінний запис у `progress_entries`.
- Створено запис у `risk_snapshots` із повним набором вхідних величин розрахунку.
- Створено запис у `outbox_events` зі станом `published_at IS NULL`.
- Ключ кешу `risk:{task_id}` інвалідовано.

**Alternative Flows**

| Параметр | Значення |
| --- | --- |
| ID потоку | AF-01A |
| Старт із кроку Happy Path | Крок 7 |
| Умова-тригер | `UPDATE` змінив 0 рядків: версія запису, передана клієнтом, не збігається з поточною (завдання оновлено з іншої сесії) |
| Повернення на крок Happy Path | Крок 1 після повторного отримання актуального стану |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | `UnitOfWork` виконує відкат транзакції; жодних змін до бази даних не зафіксовано |
| 2 | — | Система повертає `409 Conflict` з тілом `Problem`, що містить поточне значення `version` |
| 3 | Користувач бачить повідомлення про зміну завдання з іншого пристрою | Клієнт виконує `GET /api/v1/tasks/{task_id}`, оновлює локальний стан і пропонує повторити введення |

| Параметр | Значення |
| --- | --- |
| ID потоку | AF-01B |
| Старт із кроку Happy Path | Крок 9 |
| Умова-тригер | (`deadline_at` <= `Now`) AND (`RemainingHours` > 0): термін завдання вже минув |
| Повернення на крок Happy Path | Крок 10 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | `RiskCalculator` обходить операцію ділення, встановлює `is_overdue := TRUE`, `debt_hours := RemainingHours`, `risk_index := NULL`, `risk_level := 'critical'` |
| 2 | — | Знімок зберігається з ознакою прострочення; процес продовжується з кроку 10 основного сценарію |
| 3 | Користувач бачить позначку «термін минув» і обсяг боргу в годинах | Клієнт відображає `debt_hours` замість числового індексу |

| Параметр | Значення |
| --- | --- |
| ID потоку | AF-01C |
| Старт із кроку Happy Path | Крок 9 |
| Умова-тригер | (`AvailableHours` <= 0.5) AND (`RemainingHours` > 0): профіль часу порожній або повністю перекритий винятками доступності |
| Повернення на крок Happy Path | Крок 10 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | Система встановлює `risk_index := NULL`, `risk_level := 'critical'` без виконання ділення |
| 2 | — | До тіла відповіді додається ознака `budget_unavailable`, що відрізняє цей стан від перевантаження |
| 3 | Користувач отримує підказку про необхідність заповнити профіль доступного часу | Клієнт відображає посилання на налаштування профілю |

**Exception Flows**

| Параметр | Значення |
| --- | --- |
| Exception Flow ID | EF-01A |
| Назва збою | Відмова бази даних після перевірки версії до фіксації транзакції |
| Умова тригеру | Розрив з'єднання з PostgreSQL або вичерпання часу очікування на кроці 10 чи 11 |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Користувач бачить повідомлення: «Не вдалося зберегти прогрес. Дані не змінено, спробуйте ще раз» | Драйвер фіксує розрив з'єднання; транзакція відкочується повністю засобами СУБД, часткові зміни не зберігаються; `GlobalErrorHandler` формує відповідь `503` з тілом `Problem` |
| 2 | Кнопка повторного надсилання залишається активною, введені значення зберігаються у формі | Подія записується в журнал із рівнем `ERROR` та ідентифікатором траси OpenTelemetry; з'єднання повертається до пулу як недійсне та перестворюється |
| 3 | — | Оскільки запис до `outbox_events` виконувався в тій самій транзакції, подія перерахунку також відсутня; розбіжність між станом завдання та чергою подій не виникає |

| Параметр | Значення |
| --- | --- |
| Exception Flow ID | EF-01B |
| Назва збою | Відмова Redis після успішної фіксації транзакції |
| Умова тригеру | Транзакція зафіксована на кроці 12, проте команда `DEL` інвалідації кешу завершилася помилкою |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Користувач отримує `200 OK` та бачить оновлені дані завдання | Стан у базі даних коректний; помилка інвалідації кешу перехоплюється та не поширюється на відповідь, оскільки джерелом істини є PostgreSQL |
| 2 | Інші представлення можуть протягом обмеженого часу показувати застарілий індекс ризику | Подія записується в журнал із рівнем `WARNING`; ключі кешу мають час життя 300 с, після спливання якого значення перечитується з бази даних |
| 3 | — | Метрика `cache_invalidation_failures_total` інкрементується; перевищення порогу формує попередження в Grafana |

| Параметр | Значення |
| --- | --- |
| Exception Flow ID | EF-01C |
| Назва збою | Недоступність поштового шлюзу при надсиланні сповіщення |
| Умова тригеру | Воркер обробив подію `task.risk_recalculated`, рівень ризику досяг `critical`, проте SMTP-сервер не відповідає |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Користувач не бачить змін в інтерфейсі; індекс ризику відображається коректно | Запис `notifications` створюється зі статусом `pending`; спроба надсилання обмежена часом очікування 10 с |
| 2 | — | Виконується до 3 повторних спроб із затримками 10, 30 та 90 с згідно з SRS-NFR-REL-03; лічильник `attempts` інкрементується в межах окремої транзакції |
| 3 | Після вичерпання спроб сповіщення відображається у стрічці подій усередині застосунку | Статус запису змінюється на `failed`; подія Outbox позначається обробленою, щоб не блокувати чергу; метрика `notification_failures_total` інкрементується |
| 4 | — | Цілісність даних збережено: відмова каналу доставки не впливає на стан завдання та знімки розрахунку, оскільки надсилання виконується поза транзакцією зміни стану |

### 2.9.3. UC-02: Отримати адаптивний план робіт

**Первинний актор:** Студент.

**Вторинні актори:** Служба точного часу (визначає межі горизонту планування).

**Короткий опис:** Користувач запитує розподіл годин за днями на горизонт планування;
система впорядковує активні завдання за терміном і рівнем ризику та розміщує залишкову
трудомісткість у межах фонду доступного часу.

**Preconditions**

*Продуктові та користувацькі:*

- Користувач автентифікований, access-токен не прострочений.
- У портфелі існує щонайменше одне завдання у статусі `planned` або `in_progress`.
- Тижневий профіль доступного часу заповнений щонайменше одним днем із ненульовим
  значенням годин.

*Інфраструктурні:*

- З'єднання з PostgreSQL активне, пул з'єднань має вільне з'єднання.
- Системний час хоста синхронізований; горизонт планування обчислюється від поточної дати.
- Значення параметра `horizon_days` перебуває в діапазоні 1–60; за відсутності
  параметра застосовується значення за замовчуванням 14.

**Main Success Scenario (Happy Path)**

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Користувач відкриває розділ плану робіт | Клієнт формує запит `GET /api/v1/plan?horizon_days=14` із заголовком `Authorization: Bearer <access_token>` |
| 2 | — | `RateLimitGuard` інкрементує лічильник Token Bucket у Redis; за перевищення 60 запитів за хвилину повертає `429` із заголовком `Retry-After` |
| 3 | — | `AuthGuard` перевіряє підпис HS256 та строк дії токена, витягує `user_id` з твердження `sub` |
| 4 | — | Схема Pydantic валідує параметр `horizon_days`: ціле число в діапазоні 1–60; порушення повертає `422` |
| 5 | — | `TaskRepository` виконує `SELECT ... FROM tasks WHERE user_id = :user_id AND status IN ('planned','in_progress')` за частковим індексом `ix_tasks_active_recalc` |
| 6 | — | `TimeBudgetRepository` зчитує сім рядків тижневого профілю та перелік винятків доступності, що перетинаються з горизонтом планування |
| 7 | — | `PaceCalibrator` повертає кешоване значення `users.pace_factor`; за відсутності значення обчислює його за алгоритмом підрозділу 2.6.2 |
| 8 | — | `SchedulePlanner` упорядковує чергу за `deadline_at ASC, risk_index DESC` та виконує жадібний розподіл годин за алгоритмом підрозділу 2.6.3 |
| 9 | — | Для кожного дня обчислюється `Capacity` з урахуванням винятків; години розподіляються лише завданням, термін яких настає пізніше за поточний день горизонту |
| 10 | — | Нерозміщений залишок акумулюється у величині `Unallocated` |
| 11 | — | `RiskCacheClient` записує обчислений план до Redis за ключем `plan:{user_id}:{horizon_days}` із часом життя 300 с |
| 12 | — | Система повертає `200 OK` з тілом `PlanResponse`: масив днів із розподілом годин та поле `unallocated_hours` |
| 13 | Користувач бачить розподіл годин за днями та попередження про недостачу часу, якщо воно є | Клієнт відображає стовпчикову діаграму завантаження днів горизонту |

**Postconditions**

- Стан портфеля **не змінюється**: прецедент є операцією читання.
- У Redis створено запис кешу плану з обмеженим часом життя.
- Зафіксовано трасу виконання в OpenTelemetry з міткою тривалості побудови плану.

**Alternative Flows**

| Параметр | Значення |
| --- | --- |
| ID потоку | AF-02A |
| Старт із кроку Happy Path | Крок 10 |
| Умова-тригер | `Unallocated` > 0: сумарна скоригована трудомісткість перевищує фонд доступного часу на горизонті |
| Повернення на крок Happy Path | Крок 12 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | Система завершує розподіл і повертає план разом із ненульовим `unallocated_hours` |
| 2 | Користувач бачить попередження про фізичну недосяжність усіх термінів із зазначенням обсягу недостачі в годинах | Клієнт виділяє завдання з рівнем `critical` та пропонує перенести термін або скоригувати оцінку трудомісткості |

| Параметр | Значення |
| --- | --- |
| ID потоку | AF-02B |
| Старт із кроку Happy Path | Крок 5 |
| Умова-тригер | (LENGTH(Tasks) = 0) OR (усі завдання у статусі `done`): активних завдань немає |
| Повернення на крок Happy Path | Крок 12 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | `SchedulePlanner` формує масив днів із порожніми переліками розподілу та `unallocated_hours := 0` |
| 2 | Користувач бачить порожній план із підказкою створити завдання | Відповідь `200 OK` з валідною структурою; код `404` не використовується, оскільки ресурс плану існує |

| Параметр | Значення |
| --- | --- |
| ID потоку | AF-02C |
| Старт із кроку Happy Path | Крок 6 |
| Умова-тригер | (SUM(Profile.available_hours) = 0) OR (усі дні горизонту перекрито винятками з нульовим фондом) |
| Повернення на крок Happy Path | Крок 12 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | Усі значення `Capacity` дорівнюють нулю; внутрішній цикл розподілу завершується одразу |
| 2 | — | Уся трудомісткість потрапляє до `Unallocated`; до тіла відповіді додається ознака `budget_unavailable` |
| 3 | Користувач отримує підказку заповнити профіль доступного часу | Клієнт відображає посилання на налаштування профілю |

**Exception Flows**

| Параметр | Значення |
| --- | --- |
| Exception Flow ID | EF-02A |
| Назва збою | Недоступність бази даних під час читання портфеля |
| Умова тригеру | Вичерпання часу очікування з'єднання з пулу (5 с) або розрив з'єднання на кроці 5 чи 6 |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Користувач бачить повідомлення: «Не вдалося побудувати план. Спробуйте за хвилину» | Драйвер фіксує відмову; операція читання не має побічних ефектів, тому відкочувати нічого; `GlobalErrorHandler` формує відповідь `503` у форматі RFC 7807 |
| 2 | Якщо в кеші є план, збудований раніше, клієнт відображає його з позначкою часу побудови | `RiskCacheClient` намагається віддати останній збережений план за ключем `plan:{user_id}:{horizon_days}`; за його відсутності повертається помилка |
| 3 | — | Подія записується в журнал із рівнем `ERROR` та ідентифікатором траси; недійсне з'єднання повертається до пулу та перестворюється |

| Параметр | Значення |
| --- | --- |
| Exception Flow ID | EF-02B |
| Назва збою | Недоступність Redis під час читання та запису кешу плану |
| Умова тригеру | Відмова з'єднання з Redis на кроці 11 |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Користувач отримує коректний план без помітних відмінностей | План обчислено з даних PostgreSQL; помилка запису кешу перехоплюється і не поширюється на відповідь |
| 2 | Наступні запити виконуються повільніше, оскільки кеш не використовується | Система працює в режимі деградації: кожен запит перебудовує план наново; метрика `cache_write_failures_total` інкрементується |
| 3 | — | За недоступності Redis `RateLimitGuard` переходить у режим відмови обслуговування з кодом `503`, щоб не втратити контроль над частотою запитів |

| Параметр | Значення |
| --- | --- |
| Exception Flow ID | EF-02C |
| Назва збою | Розсинхронізація системного часу хоста |
| Умова тригеру | Системний час відхилився від еталонного більш ніж на одну добу |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Користувач бачить план, побудований від некоректної дати початку | Горизонт планування обчислюється від `Date(Now)`; зсув часу зміщує весь план |
| 2 | — | Планова задача контролю часу порівнює системний час із відповіддю служби NTP; відхилення понад 24 години формує попередження в Grafana |
| 3 | Після відновлення синхронізації користувач отримує коректний план | Кеш планів інвалідується повністю; знімки ризику перераховуються найближчим періодичним запуском |

### 2.9.4. UC-05: Ініціювати періодичний перерахунок індексів ризику

**Первинний актор:** Планувальник Celery Beat.

**Preconditions:** воркери Celery запущені та підключені до черги; у базі даних
наявні завдання зі статусом `planned` або `in_progress`.

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Планувальник за розкладом з інтервалом 15 хвилин публікує задачу `recalculate_portfolio` | Повідомлення потрапляє до черги Redis |
| 2 | — | Воркер отримує задачу та намагається встановити розподілене блокування `SET lock:recalc NX EX 900`; за наявності блокування задача завершується без обробки, що виключає паралельний перерахунок |
| 3 | — | Виконується вибірка активних завдань за частковим індексом `ix_tasks_active_recalc` блоками по 200 записів |
| 4 | — | Для кожного блоку обчислюються індекси ризику, записуються знімки та оновлюються похідні поля `tasks` у межах транзакції на блок |
| 5 | — | Завдання, що змінили рівень на `high` або `critical`, формують події в `outbox_events` з ключем ідемпотентності `{task_id}:{new_level}:{date}`, що обмежує надсилання одним сповіщенням на добу згідно з SRS-FUN-21 |
| 6 | — | Блокування знімається; метрики тривалості та кількості оброблених записів експортуються до Prometheus |

## 2.10. Топологія API-маршрутів та наскрізні потоки даних

### 2.10.1. Карта інтерфейсних маршрутів системи

| ID | Метод | Топологічний шлях (URI) | Вхідні параметри / Payload | Призначення та контейнер-обробник |
| --- | --- | --- | --- | --- |
| API-REQ-01 | POST | `/api/v1/auth/register` | body: `{email: string, password: string}` | Реєстрація облікового запису. API Application, модуль `identity` |
| API-REQ-02 | POST | `/api/v1/auth/token` | body: `{username: string, password: string}` (form-urlencoded) | Видача пари токенів. API Application, модуль `identity` |
| API-REQ-03 | POST | `/api/v1/auth/refresh` | body: `{refresh_token: string}` | Оновлення access-токена. API Application, модуль `identity` |
| API-REQ-04 | GET | `/api/v1/courses` | query: `page: int`, `limit: int` | Перелік дисциплін. API Application, модуль `portfolio` |
| API-REQ-05 | POST | `/api/v1/courses` | body: `{title: string, semester: int, weight: number}` | Створення дисципліни. API Application, модуль `portfolio` |
| API-REQ-06 | GET | `/api/v1/tasks` | query: `course_id: uuid`, `risk_level: enum`, `page: int`, `limit: int` | Перелік завдань із пагінацією. API Application, модуль `portfolio` |
| API-REQ-07 | POST | `/api/v1/tasks` | body: `TaskCreateRequest` | Створення завдання. API Application, модуль `portfolio` |
| API-REQ-08 | PATCH | `/api/v1/tasks/{task_id}` | path: `task_id: uuid`; body: `TaskUpdateRequest` з полем `version` | Редагування завдання з оптимістичним блокуванням. API Application, модуль `portfolio` |
| API-REQ-09 | DELETE | `/api/v1/tasks/{task_id}` | path: `task_id: uuid` | Видалення завдання. API Application, модуль `portfolio` |
| API-REQ-10 | POST | `/api/v1/tasks/{task_id}/progress` | path: `task_id: uuid`; body: `ProgressRequest` | Реєстрація прогресу та перерахунок. API Application, модуль `risk` |
| API-REQ-11 | GET | `/api/v1/tasks/{task_id}/risk` | path: `task_id: uuid` | Поточний знімок розрахунку. API Application, модуль `risk`, кеш Redis |
| API-REQ-12 | GET | `/api/v1/tasks/{task_id}/risk/history` | path: `task_id: uuid`; query: `date_from: date`, `date_to: date`, `page: int`, `limit: int` | Історія знімків. API Application, модуль `risk` |
| API-REQ-13 | GET | `/api/v1/plan` | query: `horizon_days: int` (1–60) | Адаптивний план робіт. API Application, модуль `planning` |
| API-REQ-14 | GET | `/api/v1/time-budget` | — | Поточний профіль доступного часу. API Application, модуль `planning` |
| API-REQ-15 | PUT | `/api/v1/time-budget` | body: `{days: [{weekday: int, available_hours: number}]}` | Оновлення профілю. API Application, модуль `planning` |
| API-REQ-16 | POST | `/api/v1/time-budget/exceptions` | body: `{date_from: date, date_to: date, available_hours: number, reason: string}` | Реєстрація винятку доступності. API Application, модуль `planning` |
| API-REQ-17 | DELETE | `/api/v1/users/me` | — | Видалення облікового запису з каскадним видаленням похідних записів. API Application, модуль `identity` |
| API-REQ-18 | GET | `/metrics` | — | Експорт метрик у форматі Prometheus. API Application, доступ обмежено внутрішньою мережею |

Ідентифікатори ресурсів передаються виключно в шляху або тілі запиту; конфіденційні
дані в параметрах рядка запиту не передаються, оскільки рядок запиту потрапляє
до журналів зворотного проксі. Автентифікаційні дані передаються в заголовку
`Authorization`; маршрут API-REQ-02 приймає облікові дані в тілі запиту
методом `POST`. Усі мутуючі маршрути (`POST`, `PUT`, `PATCH`, `DELETE`) вимагають
дійсного Bearer-токена; виняток становлять маршрути API-REQ-01 — API-REQ-03,
для яких застосовано окреме обмеження частоти — 5 запитів за хвилину на IP-адресу
для протидії підбору облікових даних.

### 2.10.2. Наскрізний потік даних: реєстрація прогресу

**Крок 1.** Клієнтський застосунок формує запит `POST /api/v1/tasks/{task_id}/progress`
з тілом JSON обсягом до 2 КіБ та заголовками `Content-Type: application/json`
і `Authorization: Bearer <access_token>`. З'єднання встановлюється за протоколом
TLS 1.3.

**Крок 2.** Nginx приймає з'єднання, виконує термінацію TLS та перевіряє політику
CORS: заголовок `Origin` зіставляється з переліком дозволених джерел, для
несупадіння запит відхиляється з кодом `403`. Директива `client_max_body_size 1m`
обмежує розмір тіла запиту; перевищення повертає `413 Payload Too Large`
до передавання запиту застосунку.

**Крок 3.** Запит передається застосунку FastAPI за протоколом HTTP/1.1 через
внутрішню мережу Docker. `RateLimitGuard` виконує команду `INCR` у Redis за ключем
`rl:{user_id}:{minute}` з подальшим `EXPIRE 60`; за перевищення порогу 60 запитів
повертається `429` із заголовком `Retry-After: 60`.

**Крок 4.** `AuthGuard` перевіряє підпис токена алгоритмом HS256 та строк дії;
`OwnershipGuard` виконує перевірку належності ресурсу поточному користувачу,
чим закривається клас вразливостей BOLA.

**Крок 5.** `RiskRequestSchema` валідує тіло запиту за схемою Pydantic v2; невідомі
поля відхиляються з кодом `422` та переліком помилок у форматі RFC 7807.

**Крок 6.** `RiskApplicationService` відкриває транзакцію, виконує умовне оновлення
завдання, записує прогрес, обчислює індекс ризику та створює записи
в `risk_snapshots` і `outbox_events`. Обмін із PostgreSQL виконується за протоколом
frontend/backend поверх TCP, порт 5432, через пул з'єднань розміром 20 з часом
очікування отримання з'єднання 5 с.

**Крок 7.** Після фіксації транзакції ключ `risk:{task_id}` видаляється з Redis
за протоколом RESP, порт 6379.

**Крок 8.** Відповідь `200 OK` з тілом `TaskResponse` повертається клієнту; трасу
запиту експортовано до OpenTelemetry Collector за протоколом OTLP поверх gRPC,
порт 4317.

**Крок 9.** Асинхронно воркер Celery зчитує неопубліковані записи `outbox_events`
за частковим індексом, публікує задачу надсилання сповіщення та позначає подію
обробленою, встановлюючи `published_at`.

### 2.10.3. Інфраструктурні обмеження потоків даних

| Обмеження | Значення | Обґрунтування |
| --- | --- | --- |
| Максимальний розмір тіла запиту | 1 МіБ (`client_max_body_size`) | Захист від вичерпання пам'яті; операції завантаження файлів у системі відсутні |
| Пагінація переліків | `limit` за замовчуванням 20, максимум 100 | Обмеження обсягу відповіді та часу виконання запиту до бази даних |
| Політика CORS | Явний перелік джерел, `credentials: true`, дозволені методи `GET, POST, PUT, PATCH, DELETE` | Заборона запитів із довільних джерел |
| Час очікування зовнішнього виклику | 10 с для SMTP | Запобігання блокуванню воркера |
| Час життя запису кешу | 300 с | Обмеження вікна неузгодженості при відмові інвалідації |
| Обмеження частоти | 60 запитів/хв на користувача; 5 запитів/хв на IP для маршрутів автентифікації | Протидія підбору облікових даних та вичерпанню ресурсів |
| Розмір пулу з'єднань до БД | 20 з'єднань, час очікування 5 с | Обмеження конкуренції за з'єднання між контурами |

## 2.11. Контур безпеки програмного рішення (Application Security)

### 2.11.1. Автентифікація та керування сесіями

Автентифікація реалізована за схемою OAuth 2.0 Password Flow. Паролі зберігаються
у вигляді хешів Argon2id з параметрами `memory_cost` 64 МіБ, `time_cost` 3,
`parallelism` 4 та випадковою сіллю довжиною 16 байтів, що відповідає
SRS-NFR-SEC-02. Вибір Argon2id замість bcrypt обґрунтований стійкістю до атак
із застосуванням спеціалізованих обчислювачів за рахунок вимоги до обсягу пам'яті.

Access-токен формату JWT підписується алгоритмом HS256 і має строк дії 15 хвилин;
refresh-токен зі строком дії 30 діб зберігається у вигляді хешу SHA-256 у таблиці
сесій, що дозволяє його відкликання. Токени передаються клієнту та зберігаються
в пам'яті застосунку, а refresh-токен — у файлі cookie з атрибутами `HttpOnly`,
`Secure` та `SameSite=Strict`, що виключає доступ до нього засобами сценаріїв
сторінки та знижує ризик міжсайтової підробки запиту.

### 2.11.2. Контроль доступу

Перевірка належності ресурсу виконується компонентом `OwnershipGuard` до виклику
бізнес-логіки: кожен запит до ресурсу з ідентифікатором супроводжується умовою
`user_id = :current_user` у запиті до бази даних. За відсутності збігу повертається
`404` замість `403`, що не розкриває факту існування чужого запису. Такий підхід
закриває клас вразливостей Broken Object Level Authorization: підміна ідентифікатора
в шляху маршруту не надає доступу до чужого завдання.

### 2.11.3. Валідація вхідних даних та захист від ін'єкцій

Усі вхідні дані валідуються схемами Pydantic v2 з явним переліком полів
та параметром `additionalProperties: false`. Поля, відсутні у схемі, відхиляються,
що блокує масове присвоєння: передавання полів `user_id`, `version` або `risk_level`
у тілі запиту не призводить до їх запису. Доступ до бази даних виконується
виключно через параметризовані запити SQLAlchemy; конкатенація рядків SQL
у коді відсутня, що усуває вектор ін'єкції SQL. Поля текстового типу обмежені
максимальною довжиною на рівні схеми та обмеженням `CHECK` на рівні бази даних.

### 2.11.4. Протидія автоматизованим атакам

Обмеження частоти запитів реалізоване за алгоритмом Token Bucket із лічильниками
в Redis: 60 запитів за хвилину на автентифікованого користувача та 5 запитів
за хвилину на IP-адресу для маршрутів автентифікації. Після п'яти послідовних
невдалих спроб входу обліковий запис переходить у стан тимчасового блокування
на 15 хвилин із фіксацією події в журналі безпеки.

### 2.11.5. Журналювання подій безпеки

Фіксуються: невдалі спроби автентифікації із зазначенням IP-адреси та часової
позначки; відмови авторизації при зверненні до чужого ресурсу; перевищення ліміту
частоти запитів; зміна пароля та видалення облікового запису. Записи журналу
не містять паролів, токенів та їх фрагментів. Журнали структуровані у форматі JSON
та доповнені ідентифікатором траси OpenTelemetry, що дозволяє зіставити подію
безпеки з конкретним запитом.

### 2.11.6. Захист конфігурації та ланцюга постачання

Секрети (ключ підпису токенів, облікові дані бази даних, параметри SMTP) передаються
через змінні середовища та не потрапляють до репозиторію; файл `.env` внесено
до `.gitignore`, а репозиторій містить лише шаблон `.env.example` без значень.
Образи контейнерів та файл залежностей скануються Trivy на етапі збирання;
виявлення вразливості рівня `HIGH` або `CRITICAL` зупиняє конвеєр згідно
з SRS-NFR-SUP-01. Статичний аналіз коду виконується Ruff і mypy, контроль
технічного боргу — SonarQube з обов'язковим проходженням Quality Gate.

### 2.11.7. Відповідність OWASP Top 10

| Категорія OWASP | Засіб протидії в системі |
| --- | --- |
| A01 Broken Access Control | `OwnershipGuard` з перевіркою `user_id` на кожному маршруті; відповідь `404` замість `403` |
| A02 Cryptographic Failures | Argon2id для паролів; TLS 1.3 для транспорту; зберігання refresh-токена у вигляді хешу |
| A03 Injection | Параметризовані запити SQLAlchemy; валідація схемами Pydantic; відсутність конкатенації SQL |
| A04 Insecure Design | Фіксація архітектурних рішень в ADR; моделювання сценаріїв відмов у Exception Flows |
| A05 Security Misconfiguration | Секрети у змінних середовища; вимкнений режим налагодження у середовищі розгортання; заголовки безпеки на рівні Nginx |
| A06 Vulnerable Components | Сканування Trivy в конвеєрі CI; фіксація версій залежностей |
| A07 Identification and Authentication Failures | Обмеження частоти спроб входу; тимчасове блокування облікового запису; короткий строк дії access-токена |
| A08 Software and Data Integrity Failures | Фіксація версій базових образів за дайджестом; перевірка цілісності залежностей |
| A09 Security Logging and Monitoring Failures | Структуроване журналювання подій безпеки; метрики та попередження в Grafana |
| A10 Server-Side Request Forgery | Зовнішні виклики обмежені переліком дозволених хостів; користувацькі URL-адреси системою не обробляються |

## Висновки до розділу 2

У розділі спроєктовано архітектуру системи адаптивного планування навчального
навантаження. Обрано стиль модульного моноліту з винесеним асинхронним контуром
обчислень; вибір обґрунтовано зіставленням двох профілів навантаження з вимогами
SRS-NFR-PERF-01 — SRS-NFR-PERF-03 та зафіксовано в документі ADR-001 із явним
переліком негативних наслідків, серед яких спільна відмова процесів розгортання
та концентрація функцій у Redis. Архітектуру описано трьома рівнями моделі C4;
кожен зв'язок специфіковано протоколом взаємодії, а кожен контейнер і компонент
трасовано на пункти специфікації вимог.

Спроєктовано логіко-фізичну модель даних із десяти сутностей із визначенням ключів,
обмежень цілісності та плану індексування, що включає часткові індекси для вибірки
активних завдань і неопублікованих подій. Контрольоване дублювання полів результату
розрахунку в таблиці завдань обґрунтовано як відступ від третьої нормальної форми
заради усунення з'єднання при відображенні переліку. Специфіковано контракт REST API
у форматі OpenAPI 3.0 з описом схем авторизації, пагінації та повного набору
негативних сценаріїв у форматі RFC 7807. Алгоритмізовано три критичні вузли системи
з визначенням поведінки в граничних станах: прострочений термін, нульовий фонд часу,
порожня вибірка калібрування та перевантаження горизонту планування.

Проведено перехресний інтеграційний аудит схеми даних, контракту API та алгоритмів,
за результатами якого виявлено та усунуто шість розбіжностей у типах полів
і переліках значень. Поведінковий контур системи формалізовано діаграмою прецедентів
та табличними специфікаціями, що описують еталонний сценарій, три альтернативні
потоки та три сценарії технічних збоїв із зазначенням механізмів відкату транзакцій
і повернення системи в узгоджений стан. Спроєктовано контур безпеки застосунку
з відображенням засобів протидії на категорії OWASP Top 10. Сформовані специфікації
є достатніми для переходу до програмної реалізації, що становить предмет Розділу 3.
