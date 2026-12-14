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

    Person(student, "Студент", "Веде навчальний портфель, фіксує прогрес виконання та споживає результати оцінювання ризику")

    System(studyrisk, "StudyRisk", "Система адаптивного планування навчального навантаження та оцінювання ризику зриву термінів")

    System_Ext(smtp, "Поштовий шлюз SMTP", "Зовнішня служба доставки сповіщень про наближення критичних термінів")
    System_Ext(ntp, "Служба точного часу NTP", "Зовнішнє джерело еталонного часу для обчислення часових інтервалів")

    Rel(student, studyrisk, "Керує дисциплінами та завданнями, переглядає індекс ризику", "HTTPS / REST, JSON")
    Rel(studyrisk, smtp, "Передає повідомлення про критичний термін", "SMTP over TLS, TCP 587")
    Rel(smtp, student, "Доставляє лист", "SMTP")
    Rel(studyrisk, ntp, "Синхронізує системний час", "NTP, UDP 123")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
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

    Person(student, "Студент", "Первинний актор системи")

    System_Boundary(studyrisk, "StudyRisk") {
        Container(spa, "Web SPA", "Vue 3, TypeScript, Pinia, Vue Router, SCSS", "Відображає портфель завдань, індекси ризику та адаптивний план робіт")
        Container(proxy, "Reverse Proxy", "Nginx", "Термінація TLS, роздача статичних ресурсів, обмеження розміру тіла запиту, політики CORS")
        Container(api, "API Application", "Python 3.12, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2.0", "Автентифікація, валідація, авторизація на рівні об'єктів, синхронні операції над портфелем, запис подій до Outbox")
        Container(worker, "Async Workers", "Celery", "Перерахунок індексів ризику, калібрування коефіцієнта темпу, перебудова плану, читання Outbox, надсилання сповіщень")
        Container(beat, "Scheduler", "Celery Beat", "Публікація періодичних задач перерахунку з інтервалом 15 хвилин")
        ContainerDb(db, "PostgreSQL 16", "Реляційна СУБД", "Джерело істини: портфель, профіль часу, історія прогресу, знімки розрахунку, таблиця Outbox")
        ContainerQueue(cache, "Redis 7", "In-memory сховище", "Кеш обчислених індексів, брокер черги Celery, лічильники Token Bucket, розподілені блокування")
        Container(otel, "Observability", "OpenTelemetry Collector, Prometheus, Grafana", "Збір трас HTTP-запитів і задач Celery, метрики продуктивності та влучень у кеш")
    }

    System_Ext(smtp, "Поштовий шлюз SMTP", "Зовнішня служба доставки сповіщень")

    Rel(student, proxy, "Відкриває застосунок", "HTTPS / TLS 1.3")
    Rel(proxy, spa, "Віддає статичні ресурси", "HTTP/1.1")
    Rel(spa, proxy, "Викликає прикладний інтерфейс", "REST / HTTPS, Authorization: Bearer JWT")
    Rel(proxy, api, "Проксіює запити", "HTTP/1.1, REST / JSON")
    Rel(api, db, "Читає та записує стан портфеля", "SQL / TCP 5432")
    Rel(api, cache, "Читає кеш, інкрементує лічильники, публікує задачі", "RESP / TCP 6379")
    Rel(beat, cache, "Ставить періодичну задачу перерахунку", "RESP / TCP 6379")
    Rel(worker, cache, "Споживає задачі з черги", "RESP / TCP 6379")
    Rel(worker, db, "Читає Outbox, записує знімки розрахунку", "SQL / TCP 5432")
    Rel(worker, smtp, "Надсилає сповіщення про критичний термін", "SMTP over TLS / TCP 587")
    Rel(api, otel, "Експортує траси та метрики", "OTLP / gRPC 4317")
    Rel(worker, otel, "Експортує траси та метрики", "OTLP / gRPC 4317")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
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
    title Рівень 3. Діаграма компонентів модуля оцінювання ризику контейнера API Application

    Container(proxy, "Reverse Proxy", "Nginx", "Вхідна точка синхронного контуру")
    ContainerQueue(queue, "Redis 7", "Черга Celery", "Джерело задач асинхронного перерахунку")

    Container_Boundary(api, "API Application: модуль оцінювання ризику") {
        Component(rateGuard, "RateLimitGuard", "Middleware", "Token Bucket, 60 запитів за хвилину на користувача")
        Component(authGuard, "AuthGuard", "Dependency", "Перевірка підпису HS256 та строку дії access-токена")
        Component(ownGuard, "OwnershipGuard", "Dependency", "Перевірка належності ресурсу поточному користувачу")
        Component(ctrl, "RiskController", "FastAPI APIRouter", "Маршрути оцінювання ризику та реєстрації прогресу")
        Component(dto, "RiskSchemas", "Pydantic v2", "Валідація DTO, заборона масового присвоєння")
        Component(errh, "GlobalErrorHandler", "Exception Middleware", "Перетворення доменних винятків у формат RFC 7807")
        Component(appSvc, "RiskApplicationService", "Application Service", "Оркестрація сценарію розрахунку без бізнес-правил")
        Component(riskCalc, "RiskCalculator", "Domain Service", "Обчислення індексу ризику та класифікація за рівнями")
        Component(paceCalc, "PaceCalibrator", "Domain Service", "Медіана відхилень, згладжування, обмеження діапазону")
        Component(budgetCalc, "TimeBudgetCalculator", "Domain Service", "Обчислення фонду доступного часу на інтервалі")
        Component(planner, "SchedulePlanner", "Domain Service", "Розподіл залишкової трудомісткості за днями")
        Component(policy, "RiskThresholdPolicy", "Strategy", "Порогові значення класифікації рівнів ризику")
        Component(taskRepo, "TaskRepository", "SQLAlchemy Repository", "Доступ до завдань і віх")
        Component(budgetRepo, "TimeBudgetRepository", "SQLAlchemy Repository", "Профіль доступного часу та винятки")
        Component(snapRepo, "RiskSnapshotRepository", "SQLAlchemy Repository", "Запис знімків розрахунку")
        Component(outbox, "OutboxWriter", "SQLAlchemy", "Реєстрація подій перерахунку в межах транзакції")
        Component(uow, "UnitOfWork", "Session Scope", "Керування межами транзакції")
        Component(cacheCli, "RiskCacheClient", "redis-py", "Читання та інвалідація кешу індексів")
        Component(telemetry, "TelemetryDecorator", "OpenTelemetry", "Трасування викликів та експорт метрик")
    }

    ContainerDb(db, "PostgreSQL 16", "Реляційна СУБД", "Джерело істини")
    ContainerQueue(cache, "Redis 7", "Кеш", "Обчислені індекси ризику")

    Rel(proxy, rateGuard, "Передає HTTP-запит", "HTTP/1.1, JSON")
    Rel(rateGuard, authGuard, "Передає керування після перевірки ліміту", "Виклик у межах процесу")
    Rel(authGuard, ownGuard, "Передає контекст користувача", "Виклик у межах процесу")
    Rel(ownGuard, ctrl, "Передає валідований запит", "Dependency Injection")
    Rel(ctrl, dto, "Валідує тіло запиту та серіалізує відповідь", "Виклик схеми")
    Rel(ctrl, appSvc, "Викликає сценарій розрахунку", "Інтерфейсний виклик, Dependency Injection")
    Rel(ctrl, errh, "Передає доменний виняток", "Підняття винятку")
    Rel(queue, appSvc, "Ініціює перерахунок за розкладом", "Повідомлення задачі Celery")
    Rel(appSvc, riskCalc, "Передає вхідні величини розрахунку", "Інтерфейсний виклик")
    Rel(appSvc, paceCalc, "Запитує коефіцієнт темпу", "Інтерфейсний виклик")
    Rel(appSvc, budgetCalc, "Запитує фонд доступного часу", "Інтерфейсний виклик")
    Rel(appSvc, planner, "Запитує розподіл годин", "Інтерфейсний виклик")
    Rel(riskCalc, policy, "Отримує порогові значення", "Залежність від абстракції")
    Rel(appSvc, taskRepo, "Читає та оновлює завдання", "Інтерфейс репозиторію, Dependency Inversion")
    Rel(appSvc, budgetRepo, "Читає профіль часу та винятки", "Інтерфейс репозиторію")
    Rel(appSvc, snapRepo, "Зберігає знімок розрахунку", "Інтерфейс репозиторію")
    Rel(appSvc, outbox, "Реєструє подію перерахунку", "Виклик у межах транзакції")
    Rel(appSvc, uow, "Відкриває та фіксує транзакцію", "Контекстний менеджер")
    Rel(appSvc, cacheCli, "Читає та інвалідує кеш", "Інтерфейсний виклик")
    Rel(appSvc, telemetry, "Декорує виклик трасуванням", "Декоратор")
    Rel(taskRepo, db, "Виконує запити", "SQL / TCP 5432")
    Rel(budgetRepo, db, "Виконує запити", "SQL / TCP 5432")
    Rel(snapRepo, db, "Виконує запити", "SQL / TCP 5432")
    Rel(outbox, db, "Записує подію", "SQL / TCP 5432")
    Rel(cacheCli, cache, "Читає та видаляє ключі", "RESP / TCP 6379")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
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

```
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

```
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

```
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
