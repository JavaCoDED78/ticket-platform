# Детальный план разработки — Highload Ticket & Event Platform + AI Operations

Основан на **ТЗ v2.14** (`v2_14.md`) и плане по спринтам `sprints_v2_14.md`.

**Всего: 810 атомарных задач, из них 390 с обязательным построчным review (🔍).**

## Как работать с планом

* **Задача** — одно проверяемое изменение и один коммит. Если агент не может закончить её за одну сессию или diff тяжело прочитать целиком, разделите задачу.
* **Блок** (например, 3.5) — один PR или несколько маленьких. Задачи внутри блока выполняются сверху вниз. «Зависит от» указывает блоки, которые нужно закрыть раньше.
* **Готово** — наблюдаемый результат: тест, файл или поведение. Без него задача не закрыта.
* **🔍** — разработчик читает diff построчно (Inventory, Payment/Ledger, authorization, migrations, idempotency, Workflow, CI, решения ADR).
* **сц. N** — обязательный конкурентный сценарий из раздела 11.2 ТЗ.

## Definition of Done для каждого PR

* Код, миграции (`expand/contract`), тесты инвариантов и документация/ADR/runbook лежат в одном PR.
* CI зелёный: сборка, unit, ArchUnit, Testcontainers, миграции, secret/dependency scan.
* Агент не меняет acceptance tests, ArchUnit-правила, ADR и CI без явного разрешения разработчика.
* ADR принят до реализации зависящего от него поведения.

## Шаблон постановки задачи агенту

```text
Задача: <ID и название>
Контекст: <ADR, раздел ТЗ, файлы>
Границы: <что можно менять; что нельзя>
Готово когда: <строка «Готово» из плана>
Порядок: план → тест → реализация → локальный прогон → diff на review
```

## Карта спринтов

| Спринт | Блоки | Задач | 🔍 |
|---|---|---:|---:|
| MVP: Спринт 1 — Этап 0. Domain & Architecture Design | 1.1–1.7 | 62 | 6 |
| MVP: Спринт 2 — Этап 1. Project Foundation / Modular Monolith | 2.1–2.8 | 66 | 20 |
| MVP: Спринт 3 — Этап 2. Inventory Engine (запас 1.5×) | 3.1–3.9 | 81 | 45 |
| MVP: Спринт 4a — Этап 3 (часть 1a). Catalog, Auth и Observability | 4.1–4.7 | 57 | 9 |
| MVP: Спринт 4b — Этап 3 (часть 1b). Booking Foundation и Command Dispatcher | 4.8–4.10 | 38 | 26 |
| MVP: Спринт 5a — Этап 3 (часть 2a). Payment, PSP emulator и Ledger (запас 1.5×) | 5.1–5.8 | 72 | 44 |
| MVP: Спринт 5b — Этап 3 (часть 2b). Relay, Fraud и Workflow (запас 1.5×) | 5.9–5.13 | 48 | 36 |
| MVP: Спринт 6 — Этап 3 (часть 3). Ticketing, Reconciliation, сквозные тесты | 6.1–6.7 | 67 | 46 |
| MVP: Спринт 7 — Этап 4a–4b. Отмены, возвраты, 3-D Secure | 7.1–7.6 | 48 | 39 |
| MVP: Спринт 8 — Этап 4c. Отмена мероприятия, Operations, приёмка MVP | 8.1–8.7 | 70 | 44 |
| MVP: Спринт 8.5 — Буфер стабилизации (опционально) | 8.5.1–8.5.1 | 8 | 0 |
| Release 1: Спринт 9 — Этап 5. Event-Driven Architecture | 9.1–9.7 | 70 | 27 |
| Release 1: Спринт 10 — Этап 6. Performance Protection | 10.1–10.6 | 40 | 12 |
| Advanced: Спринт 11 — Этап 7. Analytics & AI | 11.1–11.6 | 43 | 14 |
| Advanced: Спринт 12 — Этап 8. Production HA & Extraction | 12.1–12.5 | 42 | 23 |

---

## MVP: Спринт 1 — Этап 0. Domain & Architecture Design

**Цель:** Закрыть архитектурные решения и контракты до боевого кода.

### 1.1. Каркас документации

*Зависит от: — · задач: 5*

- [x] **1.1-01** Создать репозиторий и каталоги `docs/{spec,architecture,adr,diagrams,events,runbooks,templates}`. *Готово:* каталоги в Git.
- [x] **1.1-02** Положить ТЗ v2.14 в `docs/spec/` и завести `CHANGELOG.md`. *Готово:* ссылка на ТЗ из README.
- [x] **1.1-03** Создать шаблон ADR: context, options, decision, consequences, constraints, migration/rollback, verification tests, owner. *Готово:* `docs/templates/adr.md`.
- [x] **1.1-04** Создать шаблон runbook: симптом, алерт, бизнес-риск, диагностика, действия, эскалация. *Готово:* `docs/templates/runbook.md`.
- [x] **1.1-05** Завести реестр открытых вопросов и рисков. *Готово:* `docs/architecture/risks.md`, у каждой записи есть владелец.

### 1.2. Глоссарий

*Зависит от: 1.1 · задач: 5*

- [x] **1.2-01** Описать Module, Service, Bounded Context, API role, Worker role. *Готово:* термины в `glossary.md`.
- [x] **1.2-02** Описать Hold, Allocation, Sale, Block, Release, Return to sale. *Готово:* для каждого указан статус инвентаря.
- [x] **1.2-03** Описать Booking, booking item, `booking_item_unit`, ticket. *Готово:* показана связь 1→N.
- [x] **1.2-04** Описать payment attempt, payment operation, `operation_id`, idempotency key, request hash. *Готово:* различия не пересекаются.
- [x] **1.2-05** Описать Reconciliation case, unknown outcome, compensation unit. *Готово:* термины в глоссарии.

### 1.3. C4 и границы модулей

*Зависит от: 1.2 · задач: 7*

- [x] **1.3-01** Нарисовать C4 Context: покупатель, организатор, админ, сканер, PSP, Keycloak. *Готово:* Mermaid рендерится.
- [x] **1.3-02** Нарисовать C4 Container: API, Worker, PostgreSQL, Temporal, Keycloak. *Готово:* у каждой связи подписан протокол.
- [x] **1.3-03** Нарисовать диаграмму зависимостей шести модулей. *Готово:* в графе нет циклов, нет `payment → booking`.
- [x] **1.3-04** Составить таблицу «вызывающий → владелец → операции» по разделу 7.1. *Готово:* все строки ТЗ перенесены.
- [x] **1.3-05** Составить таблицу владения данными по разделу 2.2. *Готово:* у каждой таблицы один владелец.
- [x] **1.3-06** Зафиксировать `fraud`: внутри `booking`, своя схема, отдельный интерфейс. *Готово:* раздел в `modules.md`.
- [x] **1.3-07** Зафиксировать `operations`: read/admin-оркестратор без доступа к чужим таблицам. *Готово:* раздел в `modules.md`. (хвост: modules OQ1) (хвост: ownership OQ3)

### 1.4. State machines

*Зависит от: 1.2 · задач: 10*

- [x] **1.4-01** Нарисовать state diagram Booking со всеми 11 статусами. *Готово:* все статусы раздела 5.1 достижимы.
- [x] **1.4-02** Таблица переходов Booking: из, команда/событие, guard, в, побочные эффекты. *Готово:* терминальные статусы без исходящих регрессий. (хвост: state-booking OQ1, OQ2, OQ4; R-17, R-18, R-19)
- [x] **1.4-03** Таблица конкурентных переходов Booking (pay, cancel, expiry, confirm). *Готово:* для каждой пары указан победитель. (хвост: R-22 — порядок cancel/expiry, R-23 — HTTP-статус pay при cancel)
- [x] **1.4-04** State diagram инвентаря Reserved Seating. *Готово:* все переходы раздела 3.4.3.
- [x] **1.4-05** State diagram инвентаря GA в терминах счётчиков. *Готово:* для каждого перехода указано, какие счётчики меняются. (хвост: state-inventory-ga OQ1–OQ7; R-27, R-28)
- [x] **1.4-06** State diagram reservation, включая `CANCELLED` от раннего release. *Готово:* повторный hold из `CANCELLED` запрещён. (хвост: state-reservation OQ1–OQ7; R-29)
- [x] **1.4-07** State diagram Payment flow (`AUTHORIZATION_PENDING`, `AUTHORIZED`, `CAPTURE_PENDING` и др. по разделу 5.2). *Готово:* `UNKNOWN` не терминален. (хвост: state-payment OQ1–OQ6; R-30, R-31, R-32, R-33, R-34)
- [x] **1.4-08** State diagram PaymentOperation: `CREATED/SENT/SUCCEEDED/FAILED/UNKNOWN/RECONCILIATION_REQUIRED`. *Готово:* `REQUIRES_ACTION` отнесён только к authorize flow. (хвост: state-payment-operation OQ1–OQ5; R-30, R-33, R-35, R-36, R-37)
- [x] **1.4-09** State diagram Ticket: `ISSUED/USED/CANCELLED/REFUNDED`. *Готово:* `USED` не переходит в `CANCELLED` автоматически.
- [x] **1.4-10** State diagram Event: `DRAFT→PUBLISHING→ON_SALE→SALES_CLOSED/CANCELLED`. *Готово:* переходы и инициаторы указаны. (хвост: state-event OQ1–OQ4; R-41, R-42, R-43, R-44)

### 1.5. Sequence diagrams

*Зависит от: 1.3, 1.4 · задач: 16*

- [x] **1.5-01** Диаграмма: покупка Reserved Seating, happy path. *Готово:* все operation ID подписаны.
- [x] **1.5-02** Диаграмма: покупка GA с созданием `booking_item_units`. *Готово:* показана транзакция создания N units. (хвост: seq-purchase-ga OQ1–OQ5; R-15, R-16, R-31, R-34, R-39, R-45, R-46)
- [x] **1.5-03** Диаграмма: создание Booking + `workflow_command_outbox` + старт Workflow. *Готово:* отмечены commit boundaries. (хвост: seq-booking-create OQ1–OQ3; R-18, R-47, R-48)
- [x] **1.5-04** Диаграмма: результат Payment через relay → booking inbox → command outbox → Signal. *Готово:* совпадает с разделом 2.5. (хвост: seq-payment-result OQ1, OQ3; R-49, R-50)
- [x] **1.5-05** Диаграмма: release раньше hold. *Готово:* результат `RESERVATION_CANCELLED` без retry. (хвост: seq-release-before-hold OQ1, OQ2, OQ3; R-51)
- [x] **1.5-06** Диаграмма: гонка expiry vs allocate. *Готово:* ровно один победитель. (хвост: seq-expiry-vs-allocate OQ1–OQ6; R-52, R-53, R-54)
- [x] **1.5-07** Диаграмма: unknown authorize и поздний `VOID`. *Готово:* ресурс освобождается только по TTL. (хвост: seq-unknown-authorize OQ1, OQ2, OQ3, OQ4, OQ5; R-55)
- [x] **1.5-08** Диаграмма: unknown capture. *Готово:* ресурс остаётся `ALLOCATED`. (хвост: seq-unknown-capture OQ1–OQ4; R-20, R-30, R-56)
- [x] **1.5-09** Диаграмма: 3-D Secure, возврат из браузера без подтверждения. *Готово:* Booking не `CONFIRMED`. (хвост: seq-3ds-return OQ1–OQ4; R-33, R-57)
- [x] **1.5-10** Диаграмма: challenge после expiry → `VOID`. *Готово:* чужой резерв не затронут. (хвост: seq-3ds-return OQ4; R-57) (хвост: seq-3ds-after-expiry OQ1–OQ5; R-20, R-30, R-55, R-57)
- [x] **1.5-11** Диаграмма: гонка cancel / pay / capture / `CONFIRMED`. *Готово:* показан арбитраж. (хвост: seq-unknown-capture OQ4) (хвост: seq-cancel-race OQ1–OQ3; R-58, R-59, R-60)
- [x] **1.5-12** Диаграмма: refund vs validation. *Готово:* один переход из `ISSUED`. (хвост: seq-cancel-race OQ2; R-59) (хвост: seq-refund-vs-validation OQ1, OQ2; R-61, R-62)
- [x] **1.5-13** Диаграмма: публикация мероприятия с повтором команды. *Готово:* инвентарь не дублируется. (хвост: state-event OQ2, OQ4; R-42, R-44) (хвост: seq-publish OQ2; R-63)
- [x] **1.5-14** Диаграмма: отмена мероприятия с возобновлением. *Готово:* отмечены checkpoints. (хвост: state-event OQ1; R-41) (хвост: seq-event-cancel OQ2, OQ3, OQ4, OQ6, OQ8, OQ10; R-64, R-65)
- [x] **1.5-15** Диаграмма: валидация билета двумя сканерами. *Готово:* один `ACCEPTED`.
- [x] **1.5-16** Для каждой диаграммы приписать recovery path после падения на каждом commit. *Готово:* у всех процессов есть восстановление. (хвост: seq-*.md recovery; R-66, R-67, R-68, R-69, R-70, R-71, R-72)

### 1.6. ADR-001–005

*Зависит от: 1.3, 1.4, 1.5 · задач: 6*

- [ ] **1.6-01** 🔍 ADR-001: source of truth, module ownership, схемы PostgreSQL включая `fraud` и `operations`. *Готово:* статус Accepted. (хвост: ownership OQ2, OQ3) (хвост: modules.md OQ 7–8, OQ 10)
- [x] **1.6-02** 🔍 ADR-002: Reserved Seating и GA, quantity/unit model. *Готово:* Accepted. (хвост R-13: где Catalog определяет тип билета) (хвост: state-inventory-rs OQ3, OQ4; R-25, R-26) (хвост: state-inventory-ga OQ1, OQ2, OQ5; R-27, R-28) (хвост: state-reservation OQ1, OQ2, OQ5, OQ6; R-29) (хвост: seq-purchase-ga OQ2, OQ4; R-45, R-46) (хвост: seq-release-before-hold OQ2, OQ3) (хвост: seq-publish OQ2; R-63) (хвост: seq-publish OQ3) (хвост: seq-publish OQ5; R-44) (хвост: seq-publish OQ6; R-28) (хвост: seq-purchase-rs/seq-purchase-ga recovery; R-66, R-67) (хвост: seq-publish recovery; R-68) (хвост: seq-expiry-vs-allocate CB; R-73) (хвост: seq-purchase-ga/seq-unknown-authorize CB; R-74)
- [ ] **1.6-03** 🔍 ADR-003: Modular Monolith, роли API/Worker, критерии extraction. *Готово:* критерии измеримы. (подготовка R-10: критерии) (хвост: c4-container OQ1, OQ2, OQ4) (хвост: module-dependencies OQ3) (хвост: modules.md OQ 7–8)
- [ ] **1.6-04** 🔍 ADR-004: authorize/capture, 3-D Secure, неизвестный результат. *Готово:* таблица «исход → действие». (хвост: c4-container OQ5) (хвост: state-payment OQ1, OQ3, OQ4, OQ5, OQ6; R-30, R-32, R-33, R-34) (хвост: state-payment-operation OQ1, OQ5; R-30, R-33) (хвост: state-ticket OQ4; R-40) (хвост: seq-purchase-ga OQ1; R-31, R-34) (хвост: seq-unknown-authorize OQ1, OQ2, OQ3; R-55) (хвост: seq-unknown-capture OQ1, OQ3; R-56) (хвост: seq-3ds-return OQ1, OQ2, OQ3, OQ4; R-57) (хвост: seq-cancel-race OQ4; R-56) (хвост: seq-event-cancel OQ4, OQ9; R-40) (хвост: seq-unknown-capture recovery; R-67) (хвост: seq-expiry-vs-allocate recovery; R-69) (хвост: seq-unknown-authorize recovery; R-72) (хвост: seq-3ds-after-expiry OQ1, OQ2, OQ3, OQ4; R-20, R-30, R-55, R-57) (хвост: seq-refund-vs-validation OQ3; R-40, R-60) (хвост: seq-purchase-ga/seq-unknown-authorize CB; R-74)
- [ ] **1.6-05** 🔍 ADR-005: три уровня идемпотентности (HTTP, Workflow commands, внешние эффекты). *Готово:* Accepted.
- [ ] **1.6-06** 🔍 ADR-005: поля записи idempotency, уникальность `(scope, idempotency_key)`, сроки хранения. *Готово:* таблица retention по типам операций.

### 1.7. Контракты и NFR

*Зависит от: 1.6 · задач: 13*

- [ ] **1.7-01** Черновик OpenAPI `catalog`. *Готово:* проходит OpenAPI-линтер. (хвост: state-event OQ1, OQ2, OQ3; R-41, R-42, R-43) (хвост: seq-publish OQ1) (хвост: seq-publish OQ2; R-63) (хвост: seq-publish OQ4; R-42) (хвост: seq-publish OQ5; R-44) (хвост: seq-event-cancel OQ1, OQ5; R-43, R-41) (хвост: seq-publish recovery; R-68)
- [ ] **1.7-02** Черновик OpenAPI `inventory` (операции организатора и read). *Готово:* проходит линтер, reserve наружу не выставлен.
- [ ] **1.7-03** Черновик OpenAPI `booking` (create, get, pay, cancel). *Готово:* `202`, `statusUrl`, `Idempotency-Key`. (хвост R-23: HTTP-статус `pay` при записанном cancel) (хвост: seq-cancel-race OQ6; R-23)
- [ ] **1.7-04** Черновик OpenAPI `payment` (get, webhook). *Готово:* webhook принимает сырое тело. (хвост: seq-3ds-return OQ3)
- [ ] **1.7-05** Черновик OpenAPI `ticketing` (validate). *Готово:* коды `ACCEPTED/ALREADY_USED`. (хвост: seq-refund-vs-validation OQ1; R-61) (хвост: seq-validation OQ1, OQ3, OQ4)
- [ ] **1.7-06** Единый формат ошибок и список доменных кодов. *Готово:* транспортные и доменные исходы разделены.
- [ ] **1.7-07** Черновик event envelope (9 полей раздела 7.3). *Готово:* `docs/events/envelope.md`.
- [ ] **1.7-08** Каталог будущих event types по модулям. *Готово:* у каждого указан producer, aggregate и ключ.
- [ ] **1.7-09** Черновая финансовая модель: счета и пример capture/refund. *Готово:* помечено «финально в ADR-012».
- [ ] **1.7-10** Перенести целевые NFR раздела 9.1 в `nfr.md` с пометкой provisional. *Готово:* все 7 сценариев.
- [ ] **1.7-11** Пронумеровать инварианты 5.5 и дать тестируемую формулировку каждому. *Готово:* у каждого есть способ проверки.
- [ ] **1.7-12** Матрица «сценарии 1–34 → спринт → тестовый класс». *Готово:* 34 строки, 10/12/18 помечены Release 1.
- [ ] **1.7-13** Требования к privacy/retention matrix: категории, purpose, owner, legal basis, срок. *Готово:* шаблон матрицы. (подготовка R-03)

### Приёмка спринта

- [ ] Все state и sequence diagrams и ADR-001–005 согласованы.
- [ ] Границы `fraud` и `operations` однозначны.
- [ ] Нет конфликтов между контрактами Booking, Payment и Inventory.
- [ ] У каждого инварианта есть тестируемая формулировка.

---

## MVP: Спринт 2 — Этап 1. Project Foundation / Modular Monolith

**Цель:** Собираемый monorepo, жёсткие границы модулей, проверенная связка Spring Boot + PostgreSQL + Temporal.

### 2.1. Gradle

*Зависит от: 1.7 · задач: 7*

- [ ] **2.1-01** Добавить Gradle wrapper и `settings.gradle.kts`. *Готово:* `./gradlew help` проходит.
- [ ] **2.1-02** Зафиксировать Java LTS через toolchain. *Готово:* сборка не зависит от системного JDK.
- [ ] **2.1-03** Создать `gradle/libs.versions.toml` с Spring Boot BOM. *Готово:* версии только в catalog.
- [ ] **2.1-04** Добавить в catalog Temporal SDK, Testcontainers, ArchUnit, Flyway/Liquibase, Protobuf. *Готово:* версии закреплены.
- [ ] **2.1-05** Convention plugin `java-library` в `build-logic/`. *Готово:* применяется одной строкой.
- [ ] **2.1-06** Convention plugin для Spring Boot application. *Готово:* применяется одной строкой.
- [ ] **2.1-07** Convention plugin для тестов: JUnit 5, отдельная задача `integrationTest`. *Готово:* unit запускаются без Docker.

### 2.2. Приложения и модули

*Зависит от: 2.1 · задач: 10*

- [ ] **2.2-01** Создать `applications/ticket-platform-api` с пустым Spring Boot приложением. *Готово:* стартует, health = UP.
- [ ] **2.2-02** Создать `applications/ticket-platform-worker`. *Готово:* стартует отдельным процессом.
- [ ] **2.2-03** Создать модуль `catalog` (`api`, `application`, `domain`). *Готово:* компилируется.
- [ ] **2.2-04** Создать модуль `inventory`. *Готово:* компилируется.
- [ ] **2.2-05** Создать модуль `booking`. *Готово:* компилируется.
- [ ] **2.2-06** Создать модуль `payment`. *Готово:* компилируется.
- [ ] **2.2-07** Создать модуль `ticketing`. *Готово:* компилируется.
- [ ] **2.2-08** Создать модуль `operations`. *Готово:* компилируется.
- [ ] **2.2-09** Подключить модули к API и Worker только через нужные зависимости. *Готово:* граф Gradle без циклов.
- [ ] **2.2-10** Создавать `libs/observability`, `security-support`, `event-envelope`, `test-support` по мере появления кода. *Готово:* пустых модулей нет.

### 2.3. ArchUnit

*Зависит от: 2.2 · задач: 6*

- [ ] **2.3-01** 🔍 Тест: нет циклов между модулями. *Готово:* намеренный цикл роняет тест.
- [ ] **2.3-02** 🔍 Тест: `domain` не зависит от Spring, JPA, REST, Temporal, messaging. *Готово:* нарушение ловится.
- [ ] **2.3-03** 🔍 Тест: модуль импортирует из чужого модуля только `api`. *Готово:* нарушение ловится.
- [ ] **2.3-04** 🔍 Тест: JPA Entity не выходят за пределы модуля. *Готово:* нарушение ловится.
- [ ] **2.3-05** 🔍 Тест: applications не зависят от `persistence` модулей. *Готово:* нарушение ловится.
- [ ] **2.3-06** Тест: Workflow-классы не обращаются к JPA/repository. *Готово:* нарушение ловится.

### 2.4. База и миграции

*Зависит от: 2.2 · задач: 11*

- [ ] **2.4-01** Выбрать Flyway или Liquibase и записать в ADR-007. *Готово:* один инструмент.
- [ ] **2.4-02** `compose.yaml`: сервис PostgreSQL с профилем и volume. *Готово:* `docker compose up` даёт здоровую БД.
- [ ] **2.4-03** 🔍 Роли БД: migrator и application с минимальными правами. *Готово:* приложение не может делать DDL.
- [ ] **2.4-04** 🔍 Миграции создания схем `catalog`, `inventory`, `booking`, `fraud`, `payment`, `ticketing`, `operations`. *Готово:* 7 схем на чистой БД.
- [ ] **2.4-05** Отдельное расположение и history миграций на модуль. *Готово:* модуль мигрирует только свою схему.
- [ ] **2.4-06** Настроить `spring.jpa.open-in-view=false`. *Готово:* проверено тестом конфигурации.
- [ ] **2.4-07** Настроить `ddl-auto=validate`. *Готово:* расхождение entity/схемы роняет старт.
- [ ] **2.4-08** Базовый Testcontainers-класс с PostgreSQL в `libs/test-support`. *Готово:* переиспользуется двумя модулями.
- [ ] **2.4-09** Тест миграций на чистой БД. *Готово:* зелёный.
- [ ] **2.4-10** Тест миграций поверх предыдущей версии схемы. *Готово:* зелёный.
- [ ] **2.4-11** Проверка «нет FK между схемами модулей» SQL-запросом к каталогу. *Готово:* тест падает при cross-schema FK.

### 2.5. Temporal spike

*Зависит от: 2.4 · задач: 8*

- [ ] **2.5-01** Добавить Temporal в `compose.yaml`. *Готово:* UI открывается локально.
- [ ] **2.5-02** Подключить Temporal client и worker factory в Worker. *Готово:* worker виден на task queue.
- [ ] **2.5-03** Spike: Workflow с `WorkflowId = bookingId`. *Готово:* повторный старт отклоняется при `REJECT_DUPLICATE`.
- [ ] **2.5-04** Spike: Activity с retry policy. *Готово:* повтор виден в history.
- [ ] **2.5-05** Spike: Signal в работающий Workflow. *Готово:* состояние меняется.
- [ ] **2.5-06** Spike: durable timer с рестартом Worker. *Готово:* таймер срабатывает после рестарта.
- [ ] **2.5-07** Spike: сохранить history и написать replay test. *Готово:* несовместимое изменение роняет тест.
- [ ] **2.5-08** Записать выводы spike и удалить временный код. *Готово:* `docs/architecture/temporal-spike.md`.

### 2.6. Protobuf для Outbox

*Зависит от: 2.1 · задач: 3*

- [ ] **2.6-01** Подключить генерацию Java-классов из `contracts/events/<context>/v1/*.proto`. *Готово:* код генерируется при сборке.
- [ ] **2.6-02** Описать `.proto` envelope. *Готово:* все поля раздела 7.3.
- [ ] **2.6-03** Тест serialize/deserialize envelope в `bytea`. *Готово:* round-trip без потерь.

### 2.7. ADR-006–007 и логирование

*Зависит от: 2.2, 2.4 · задач: 4*

- [ ] **2.7-01** 🔍 ADR-006: observability, trace propagation, PII policy. *Готово:* список запрещённых в логах полей. (закрывает R-03)
- [ ] **2.7-02** 🔍 ADR-007: JPA boundaries, conditional updates, locking, transaction rules, expand/contract. *Готово:* Accepted. (хвост: c4-container OQ2)
- [ ] **2.7-03** Настроить структурированные JSON-логи в API и Worker. *Готово:* есть `traceId`, `correlationId`.
- [ ] **2.7-04** Маскирование authorization header, токенов, email, телефона, платёжных данных. *Готово:* unit-тест на каждое поле.

### 2.8. CI/CD и правила агента

*Зависит от: 2.3, 2.4, 2.5 · задач: 17*

- [ ] **2.8-01** 🔍 GitHub Actions на PR: сборка и unit tests. *Готово:* PR получает статус.
- [ ] **2.8-02** 🔍 Job: ArchUnit. *Готово:* обязательная проверка.
- [ ] **2.8-03** 🔍 Job: Testcontainers integration и миграции. *Готово:* обязательная проверка.
- [ ] **2.8-04** 🔍 Job: secret scan. *Готово:* тестовый фиктивный секрет ловится.
- [ ] **2.8-05** 🔍 Job: dependency scan. *Готово:* отчёт в PR.
- [ ] **2.8-06** Job: OpenAPI lint и генерация агрегированной спецификации. *Готово:* артефакт CI.
- [ ] **2.8-07** Job: проверка Markdown. *Готово:* битая ссылка роняет job.
- [ ] **2.8-08** 🔍 Закрепить сторонние Actions по commit SHA. *Готово:* нет ссылок по тегам.
- [ ] **2.8-09** 🔍 Не выдавать секреты PR из fork. *Готово:* проверены permissions.
- [ ] **2.8-10** 🔍 Branch protection: обязательные проверки и review, запрет прямого push. *Готово:* прямой push отклонён.
- [ ] **2.8-11** 🔍 Job на merge в `main`: immutable images API и Worker в registry. *Готово:* есть digest.
- [ ] **2.8-12** 🔍 Job на merge: SBOM и vulnerability scan образов. *Готово:* артефакты сохранены.
- [ ] **2.8-13** `README.md`: prerequisites и запуск за несколько команд. *Готово:* проверено на clean clone.
- [ ] **2.8-14** `CONTRIBUTING.md`: ветки, коммиты, PR, DoD. *Готово:* файл в корне.
- [ ] **2.8-15** `AGENTS.md`: команды сборки и тестов. *Готово:* команды копируются и работают.
- [ ] **2.8-16** `AGENTS.md`: правила модулей и бизнес-инварианты. *Готово:* ссылки на ADR.
- [ ] **2.8-17** 🔍 `AGENTS.md`: запрещённые изменения (acceptance tests, ArchUnit, ADR, CI), нет prod credentials. *Готово:* чек-лист review приложен.

### Приёмка спринта

- [ ] Clean clone build проходит.
- [ ] API и Worker запускаются отдельно.
- [ ] ArchUnit, migration smoke test и Temporal spike зелёные.

---

## MVP: Спринт 3 — Этап 2. Inventory Engine (запас 1.5×)

**Цель:** Доказать отсутствие overselling для Reserved Seating и GA.

### 3.1. ADR-008–009

*Зависит от: 2.8 · задач: 2*

- [ ] **3.1-01** 🔍 ADR-008: владелец expiry, sweeper, release раньше hold, защита от гонок. *Готово:* Accepted. (хвост: state-reservation OQ5; R-29) (хвост: seq-release-before-hold OQ1; R-51) (хвост: seq-expiry-vs-allocate OQ1; R-52) (хвост: seq-expiry-vs-allocate OQ3; R-53) (хвост: seq-expiry-vs-allocate OQ4; R-54) (хвост: seq-expiry-vs-allocate CB; R-73)
- [ ] **3.1-02** 🔍 ADR-009: offer versions, publication, инициализация, изменение квоты, `fillfactor`. *Готово:* Accepted.

### 3.2. Схема inventory

*Зависит от: 3.1 · задач: 11*

- [ ] **3.2-01** 🔍 Миграция `event_sales_state` (статус продаж, версия публикации). *Готово:* constraints проверены тестом.
- [ ] **3.2-02** 🔍 Миграция `event_offers` с версиями, amount в minor units, currency, exponent. *Готово:* уникальность версии.
- [ ] **3.2-03** 🔍 Миграция `event_seats`: PK `(event_id, seat_id)`, status CHECK, `reservation_id`, `hold_expires_at`, `version`. *Готово:* недопустимый статус отклоняется.
- [ ] **3.2-04** 🔍 Миграция `event_inventory`: счётчики и CHECK неотрицательности и суммы = capacity. *Готово:* нарушение отклоняется БД.
- [ ] **3.2-05** 🔍 Задать `fillfactor` и не создавать вторичных индексов на `event_inventory`. *Готово:* проверено запросом к каталогу.
- [ ] **3.2-06** 🔍 Миграция `inventory_reservations`: unique `reservation_id`, `booking_id`, status, TTL, offer version. *Готово:* дубль отклоняется.
- [ ] **3.2-07** 🔍 Миграция `inventory_reservation_items` (seat ID или quantity). *Готово:* CHECK на ровно один вариант.
- [ ] **3.2-08** 🔍 Миграция `inventory_commands`: ключ операции, request hash, result. *Готово:* unique constraint.
- [ ] **3.2-09** Миграция `inventory.outbox_events` со всеми полями раздела 7.2. *Готово:* payload `bytea`.
- [ ] **3.2-10** Индексы по `status`, `hold_expires_at`, `event_id` там, где нужны. *Готово:* `EXPLAIN` sweeper использует индекс.
- [ ] **3.2-11** Миграция аудита освобождений, компенсаций и изменений квот/цен. *Готово:* append-only.

### 3.3. Домен и контракты

*Зависит от: 3.2 · задач: 10*

- [ ] **3.3-01** 🔍 Domain enum статусов и функция допустимых переходов. *Готово:* unit-тест всей матрицы переходов.
- [ ] **3.3-02** Command/result DTO: initialize, hold, allocate, confirmSold, release, returnToSale, availability. *Готово:* не содержат JPA-типов. (хвост: state-inventory-rs OQ4; command names [PROPOSED]; R-26) (хвост: state-reservation OQ3, OQ4, OQ7; command names [PROPOSED]; R-29)
- [ ] **3.3-03** Доменные результаты: `SOLD_OUT`, `SEAT_UNAVAILABLE`, `RESERVATION_CANCELLED`, `SALES_CLOSED`, `HOLD_EXPIRED`, `CONFLICT`. *Готово:* отделены от исключений транспорта.
- [ ] **3.3-04** Entities и repositories inventory. *Готово:* `validate` проходит.
- [ ] **3.3-05** Для заранее назначенных UUID реализовать `Persistable`. *Готово:* тест: `save` без лишнего `SELECT`.
- [ ] **3.3-06** 🔍 Канонический request hash команды. *Готово:* одинаковый payload в другом порядке даёт тот же hash.
- [ ] **3.3-07** 🔍 Сервис идемпотентности `inventory_commands` через `ON CONFLICT DO NOTHING`. *Готово:* повтор возвращает сохранённый результат.
- [ ] **3.3-08** 🔍 Повтор с другим hash возвращает конфликт без эффекта. *Готово:* тест.
- [ ] **3.3-09** Запись outbox event в той же транзакции. *Готово:* rollback удаляет и бизнес-изменение, и событие.
- [ ] **3.3-10** `.proto` событий reservation: held, released, allocated, sold, returned. *Готово:* round-trip тест.

### 3.4. Инициализация и управление

*Зависит от: 3.3 · задач: 12*

- [ ] **3.4-01** 🔍 Инициализация RS-мест с JDBC batching, без `IDENTITY`. *Готово:* тест на большом зале, batch виден в статистике.
- [ ] **3.4-02** 🔍 Инициализация GA-счётчика. *Готово:* `available = total`. (хвост: state-inventory-ga OQ2; R-28)
- [ ] **3.4-03** 🔍 Идемпотентность по `(eventId, version)`. *Готово:* повторная публикация не меняет строки (сц. 16).
- [ ] **3.4-04** Создание offer и новой версии при смене цены. *Готово:* старая версия не изменяется.
- [ ] **3.4-05** Snapshot версии, валюты и суммы в reservation. *Готово:* смена цены не меняет существующий hold.
- [ ] **3.4-06** 🔍 Увеличение GA-квоты. *Готово:* растёт только `available`. (хвост: state-inventory-ga OQ2; R-28)
- [ ] **3.4-07** 🔍 Уменьшение GA-квоты только за счёт `available`. *Готово:* ниже занятой суммы отклоняется. (хвост: state-inventory-ga OQ2; R-28)
- [ ] **3.4-08** 🔍 Атомарное закрытие продаж. *Готово:* после commit hold и allocate отклоняются.
- [ ] **3.4-09** Освобождение активных `HELD` при закрытии отдельными идемпотентными командами. *Готово:* `ALLOCATED` не тронут.
- [ ] **3.4-10** 🔍 `AVAILABLE → BLOCKED` и обратно для мест. *Готово:* из `HELD/SOLD` отклоняется. (хвост: state-inventory-rs OQ1, OQ5; R-24) (хвост: state-inventory-ga OQ4, OQ7)
- [ ] **3.4-11** 🔍 Block/unblock части GA-квоты. *Готово:* инвариант суммы сохраняется. (хвост: state-inventory-ga OQ3)
- [ ] **3.4-12** Аудит квот, цен и блокировок с actor и reason. *Готово:* запись на каждую операцию.

### 3.5. Reserved Seating

*Зависит от: 3.4 · задач: 11*

- [ ] **3.5-01** 🔍 `hold` одного места условным `@Modifying` update. *Готово:* проверяется число изменённых строк.
- [ ] **3.5-02** 🔍 `hold` нескольких мест: `ORDER BY seat_id FOR UPDATE NOWAIT`. *Готово:* нет deadlock при обратном порядке запросов.
- [ ] **3.5-03** 🔍 All-or-nothing для нескольких мест. *Готово:* одно занятое место откатывает всё.
- [ ] **3.5-04** Маппинг ошибки `NOWAIT` в доменный конфликт. *Готово:* не 500.
- [ ] **3.5-05** Увеличение `version`, `flushAutomatically`, `clearAutomatically`. *Готово:* тест на stale persistence context.
- [ ] **3.5-06** 🔍 `allocate` HELD→ALLOCATED с проверкой `reservationId`, TTL по времени БД и sales state. *Готово:* каждая проверка покрыта тестом. (хвост: seq-expiry-vs-allocate OQ1; R-52) (хвост: seq-expiry-vs-allocate OQ3; R-53) (хвост: seq-expiry-vs-allocate OQ5) (хвост: seq-expiry-vs-allocate OQ6) (хвост: seq-unknown-authorize OQ5)
- [ ] **3.5-07** 🔍 `confirmSold` ALLOCATED→SOLD. *Готово:* повтор идемпотентен.
- [ ] **3.5-08** 🔍 `release` HELD→AVAILABLE. *Готово:* чужой `reservationId` не освобождает.
- [ ] **3.5-09** 🔍 `release` ALLOCATED→AVAILABLE только отдельной компенсационной командой с основанием (void / failed capture). *Готово:* обычный release отклоняется.
- [ ] **3.5-10** 🔍 `returnToSale` SOLD→AVAILABLE или BLOCKED по sales state. *Готово:* оба случая в тестах.
- [ ] **3.5-11** `availability` как read-запрос. *Готово:* не меняет состояние.

### 3.6. General Admission и release раньше hold

*Зависит от: 3.4 · задач: 9*

- [ ] **3.6-01** 🔍 Вставка reservation, command, outbox и `flush` до update счётчика. *Готово:* порядок SQL проверен тестом.
- [ ] **3.6-02** 🔍 `hold`: условный update `available_quantity >= requested` последним действием. *Готово:* 0 строк → `SOLD_OUT` и rollback. (хвост: seq-purchase-ga OQ2; R-45)
- [ ] **3.6-03** 🔍 `allocate` HELD→ALLOCATED по счётчикам и reservation. *Готово:* повтор не двигает счётчик дважды. (хвост: state-inventory-ga OQ1; R-27) (хвост: seq-purchase-ga OQ2; R-45)
- [ ] **3.6-04** 🔍 `confirmSold` ALLOCATED→SOLD. *Готово:* идемпотентно. (хвост: state-inventory-ga OQ1; R-27) (хвост: seq-purchase-ga OQ2; R-45)
- [ ] **3.6-05** 🔍 `release` HELD→AVAILABLE. *Готово:* идемпотентно. (хвост: state-inventory-ga OQ1; R-27) (хвост: seq-purchase-ga OQ2; R-45)
- [ ] **3.6-06** 🔍 Компенсационный release ALLOCATED и `returnToSale`. *Готово:* инвариант суммы сохраняется. (хвост: state-inventory-ga OQ1; R-27) (хвост: seq-purchase-ga OQ2; R-45)
- [ ] **3.6-07** 🔍 `release` неизвестного `reservationId` создаёт `CANCELLED` без изменения остатков (RS и GA). *Готово:* тест. (хвост: seq-release-before-hold OQ1; R-51)
- [ ] **3.6-08** 🔍 `hold` после этого возвращает `RESERVATION_CANCELLED`. *Готово:* резерв не создан (сц. 31). (хвост: seq-release-before-hold OQ3)
- [ ] **3.6-09** 🔍 Параллельные hold и release сериализуются unique `reservation_id`. *Готово:* повторяемый конкурентный тест. (хвост: seq-release-before-hold concurrent variant)

### 3.7. Sweeper

*Зависит от: 3.5, 3.6 · задач: 6*

- [ ] **3.7-01** 🔍 Запрос просроченных: `hold_expires_at <= database_now()` c `FOR UPDATE SKIP LOCKED` и лимитом batch. *Готово:* два экземпляра не берут одну строку. (хвост: seq-expiry-vs-allocate OQ2) (хвост: seq-expiry-vs-allocate OQ3; R-53)
- [ ] **3.7-02** 🔍 Release пачки через тот же доменный метод. *Готово:* нет дублирующей логики. (хвост: seq-expiry-vs-allocate OQ2)
- [ ] **3.7-03** Расписание в Worker с периодом 5 с из конфигурации. *Готово:* в тестах период сокращается.
- [ ] **3.7-04** Просроченный GA остаётся в `HELD` до commit release. *Готово:* тест.
- [ ] **3.7-05** Изоляция ошибки одного reservation. *Готово:* остальные освобождаются.
- [ ] **3.7-06** Метрика `reservation_expired_total` и возраст самого старого просроченного hold. *Готово:* видны в тесте.

### 3.8. Конкурентные тесты

*Зависит от: 3.7 · задач: 9*

- [ ] **3.8-01** Harness параллельного запуска с барьером. *Готово:* переиспользуется всеми тестами.
- [ ] **3.8-02** 🔍 Два пользователя на одно место → один успех (сц. 1). *Готово:* 100 повторов без сбоев.
- [ ] **3.8-03** 🔍 N покупателей на M билетов GA → продано ≤ M (сц. 2). *Готово:* счётчики сходятся.
- [ ] **3.8-04** 🔍 Повтор reserve не создаёт второй резерв (сц. 3). *Готово:* одна строка reservation.
- [ ] **3.8-05** 🔍 Expiry vs allocate → один исход (сц. 4). *Готово:* 100 повторов без сбоев. (хвост: seq-expiry-vs-allocate OQ1; R-52) (хвост: seq-expiry-vs-allocate OQ3; R-53)
- [ ] **3.8-06** Тест повторной публикации (сц. 16). *Готово:* число мест не меняется.
- [ ] **3.8-07** Тест release раньше hold, включая повторный hold (сц. 31). *Готово:* аудит записан. (хвост: seq-release-before-hold OQ1; R-51)
- [ ] **3.8-08** SQL-assert `AVAILABLE+HELD+ALLOCATED+SOLD+BLOCKED = TOTAL_CAPACITY`. *Готово:* вызывается после каждого GA-теста.
- [ ] **3.8-09** Тест числа SQL-запросов на hold 1 и 10 мест. *Готово:* нет N+1.

### 3.9. k6 benchmark

*Зависит от: 3.8 · задач: 11*

- [ ] **3.9-01** Тестовый adapter над application API, вне production-сборки. *Готово:* отсутствует в production image.
- [ ] **3.9-02** Скрипт подготовки данных: event, seats, GA quota. *Готово:* воспроизводим одной командой.
- [ ] **3.9-03** k6: hot event, распределённые места RS. *Готово:* результаты сохранены.
- [ ] **3.9-04** k6: hot event GA. *Готово:* результаты сохранены.
- [ ] **3.9-05** k6: один hot seat. *Готово:* доля конфликтов отдельно.
- [ ] **3.9-06** k6: экстремальный GA contention. *Готово:* время update→commit измерено.
- [ ] **3.9-07** Снять `fillfactor`, bloat, autovacuum для `event_inventory` до и после. *Готово:* baseline в отчёте.
- [ ] **3.9-08** Проверить инварианты после каждого прогона. *Готово:* overselling = 0.
- [ ] **3.9-09** Отчёт: стенд, версии, pool, p50/p95/p99, RPS, errors, conflicts. *Готово:* `tests/performance/inventory/`.
- [ ] **3.9-10** Разобрать отклонения от 1 000 RPS / p99 ≤ 150 ms. *Готово:* достигнуто или объяснено.
- [ ] **3.9-11** Добавить scheduled job CI для k6 smoke. *Готово:* запускается по расписанию.

### Приёмка спринта

- [ ] Overselling = 0; expiry/allocate и release/hold имеют ровно один исход.
- [ ] Профиль 1 000 Reserve RPS (p99 ≤ 150 ms) измерен и задокументирован.
- [ ] Baseline `fillfactor`/bloat/autovacuum зафиксирован.

---

## MVP: Спринт 4a — Этап 3 (часть 1a). Catalog, Auth и Observability

**Цель:** Каталог с публикацией в Inventory, аутентификация, edge-защита и наблюдаемость.

### 4.1. Схема Catalog

*Зависит от: 2.8 · задач: 7*

- [ ] **4.1-01** Миграция `venues`. *Готово:* CHECK и PK.
- [ ] **4.1-02** Миграция `seating_sections`, `seating_rows`, `seats_catalog`. *Готово:* уникальность места внутри площадки.
- [ ] **4.1-03** Миграция `events` со статусом и `version`. *Готово:* недопустимый статус отклоняется.
- [ ] **4.1-04** Миграция `event_venue_config` и `event_prices`. *Готово:* деньги в minor units + currency/exponent.
- [ ] **4.1-05** 🔍 Миграция `organizer_event_permissions`. *Готово:* уникальность пары organizer–event.
- [ ] **4.1-06** Миграция `catalog.outbox_events`. *Готово:* поля раздела 7.2.
- [ ] **4.1-07** Entities и repositories. *Готово:* `validate` проходит, связи `LAZY`.

### 4.2. Catalog API

*Зависит от: 4.1 · задач: 8*

- [ ] **4.2-01** CRUD площадки и схемы зала. *Готово:* contract tests.
- [ ] **4.2-02** Создание и редактирование события в `DRAFT`. *Готово:* тонкий controller, DTO ≠ Entity.
- [ ] **4.2-03** Управление ценами и квотами события. *Готово:* валидация currency и сумм.
- [ ] **4.2-04** 🔍 Проверка владельца на каждой изменяющей операции. *Готово:* `ROLE_ORGANIZER` без права получает отказ.
- [ ] **4.2-05** Чтение, список и поиск опубликованных событий с пагинацией. *Готово:* `EXPLAIN` без seq scan на ключевом запросе.
- [ ] **4.2-06** Тест на N+1 для карточки события. *Готово:* фиксированное число запросов.
- [ ] **4.2-07** `.proto` событий каталога и запись в outbox. *Готово:* в одной транзакции с изменением.
- [ ] **4.2-08** Аудит изменения цен и квот. *Готово:* actor, old, new.

### 4.3. Публикация

*Зависит от: 4.2, 3.4 · задач: 9*

- [ ] **4.3-01** 🔍 Переход `DRAFT→PUBLISHING` с optimistic lock. *Готово:* параллельная публикация одна.
- [ ] **4.3-02** 🔍 Вызов Inventory initialize с `(eventId, version)` вне транзакции Catalog. *Готово:* повтор безопасен.
- [ ] **4.3-03** 🔍 `ON_SALE` только после подтверждения Inventory. *Готово:* при сбое остаётся `PUBLISHING`.
- [ ] **4.3-04** Повторный запуск застрявшей публикации. *Готово:* доводит до `ON_SALE` без дублей.
- [ ] **4.3-05** Изменение цены после публикации → новая offer version в Inventory. *Готово:* старые holds не меняются.
- [ ] **4.3-06** Изменение квоты через Catalog → Inventory. *Готово:* отказ Inventory виден клиенту.
- [ ] **4.3-07** Закрытие продаж и снятие с публикации → `SALES_CLOSED`. *Готово:* новые hold отклоняются.
- [ ] **4.3-08** REST-операции организатора block/unblock мест. *Готово:* проверка владельца.
- [ ] **4.3-09** Аудит публикации и снятия. *Готово:* запись с actor.

### 4.4. Кэш

*Зависит от: 4.2 · задач: 6*

- [ ] **4.4-01** Caffeine L1 для карточки события с TTL + jitter. *Готово:* конфигурируется.
- [ ] **4.4-02** Single-flight загрузка ключа. *Готово:* 100 параллельных промахов = 1 запрос в БД.
- [ ] **4.4-03** Локальная инвалидация после commit. *Готово:* тест чтения после изменения.
- [ ] **4.4-04** Availability отдельным вызовом Inventory, не из кэша. *Готово:* тест.
- [ ] **4.4-05** Описать допустимую устарелость каталога. *Готово:* раздел в документации.
- [ ] **4.4-06** Метрики cache hit/miss. *Готово:* видны в Prometheus.

### 4.5. Keycloak и JWT

*Зависит от: 2.8 · задач: 10*

- [ ] **4.5-01** Keycloak в `compose.yaml` с импортом realm. *Готово:* поднимается без ручных действий.
- [ ] **4.5-02** Роли `ROLE_USER/ORGANIZER/ADMIN`. *Готово:* в export realm.
- [ ] **4.5-03** Scopes `booking:write`, `catalog:write`, `ticket:validate`, `admin:operations`, `dlq:replay`. *Готово:* в export realm.
- [ ] **4.5-04** Public client с Authorization Code + PKCE и service client с Client Credentials. *Готово:* токены получаются.
- [ ] **4.5-05** Короткий access token и ротация refresh token. *Готово:* настройки в realm.
- [ ] **4.5-06** Тестовые пользователи без секретов в Git. *Готово:* скрипт выдачи токена.
- [ ] **4.5-07** 🔍 Resource Server: проверка `iss`, `aud`, `exp`, `nbf`, алгоритмов. *Готово:* негативный тест на каждое.
- [ ] **4.5-08** 🔍 JWKS cache и ротация `kid`. *Готово:* тест со сменой ключа.
- [ ] **4.5-09** 🔍 Mapping scopes/roles в authorities. *Готово:* тест запрета по каждому scope.
- [ ] **4.5-10** 🔍 Security context в application layer: identity из токена, не из тела запроса. *Готово:* тест подмены `userId`.

### 4.6. Edge-защита

*Зависит от: 4.5 · задач: 5*

- [ ] **4.6-01** Лимит размера payload. *Готово:* 413 в тесте.
- [ ] **4.6-02** Timeouts и ограничение параллелизма запросов. *Готово:* перегрузка даёт контролируемый отказ.
- [ ] **4.6-03** Простые endpoint-specific rate limits (Ingress/bulkhead). *Готово:* 429 в тесте.
- [ ] **4.6-04** Correlation ID и request ID: принять или создать, вернуть в ответе. *Готово:* есть в логах.
- [ ] **4.6-05** Единый exception handler с доменными кодами. *Готово:* нет stack trace в ответе.

### 4.7. Observability

*Зависит от: 2.7 · задач: 12*

- [ ] **4.7-01** OTEL SDK в API и Worker. *Готово:* spans экспортируются.
- [ ] **4.7-02** OTEL Collector, Prometheus, Grafana в `compose.yaml` profile. *Готово:* поднимаются одной командой.
- [ ] **4.7-03** Propagation `traceparent` через HTTP. *Готово:* один trace на запрос.
- [ ] **4.7-04** Propagation через Temporal Workflow/Activity context. *Готово:* trace не рвётся в Worker.
- [ ] **4.7-05** Сохранение `traceparent` в outbox. *Готово:* поле заполнено.
- [ ] **4.7-06** Метрики HTTP: RPS, errors, p50/p95/p99. *Готово:* панель.
- [ ] **4.7-07** Метрики JVM, GC, threads, virtual threads. *Готово:* панель.
- [ ] **4.7-08** Метрики HikariCP и PostgreSQL locks/slow queries. *Готово:* панель.
- [ ] **4.7-09** `reservation_attempts_total`, `reservation_conflicts_total`. *Готово:* растут в тесте.
- [ ] **4.7-10** `inventory_allocated_age`. *Готово:* gauge.
- [ ] **4.7-11** Lint: нет labels `bookingId/userId/ticketId`. *Готово:* тест реестра метрик.
- [ ] **4.7-12** Дашборды как код в `infrastructure/observability`. *Готово:* появляются после `up`.

### Приёмка спринта

- [ ] Публикация из Catalog создаёт инвентарь в Inventory.
- [ ] Негативные тесты JWT, scopes и проверки владельца зелёные.
- [ ] REST-запросы видны в traces/metrics.

---

## MVP: Спринт 4b — Этап 3 (часть 1b). Booking Foundation и Command Dispatcher

**Цель:** Durable-создание заказа и доставка команд в Temporal через `workflow_command_outbox`.

### 4.8. ADR-010–011 и схема Booking

*Зависит от: 2.8 · задач: 13*

- [ ] **4.8-01** 🔍 ADR-010: Workflow, command outbox, relay, signals, арбитраж отмены, versioning. *Готово:* Accepted. (хвост: module-dependencies OQ4) (хвост: ownership OQ1, R-14) (хвост: seq-booking-create OQ2; R-47) (хвост: seq-payment-result OQ1, OQ5; R-49) (хвост: seq-event-cancel OQ2, OQ3, OQ10; R-64, R-65)
- [ ] **4.8-02** 🔍 ADR-010: каноническая таблица переходов Booking. *Готово:* совпадает со state diagram. (хвост R-12: COMPENSATION_PENDING) (хвост: state-booking OQ1, OQ2; R-17, R-18, R-20, R-21, R-22) (хвост: state-ticket OQ2; R-39) (хвост: seq-purchase-ga OQ5; R-39) (хвост: seq-booking-create OQ1; R-48) (хвост: seq-payment-result OQ3; R-50) (хвост: seq-unknown-authorize OQ2, OQ4) (хвост: seq-unknown-capture OQ2, OQ4) (хвост: seq-cancel-race OQ1, OQ2, OQ3, OQ5; R-58, R-59, R-60) (хвост: seq-refund-vs-validation OQ2; R-62) (хвост: seq-event-cancel OQ7, OQ9; R-62, R-60, R-40) (хвост: seq-purchase-rs/seq-purchase-ga recovery; R-66) (хвост: seq-refund-vs-validation recovery; R-70) (хвост: seq-3ds-after-expiry OQ4, OQ5; R-20, R-30) (хвост: seq-refund-vs-validation OQ3, OQ5; R-40, R-59, R-60)
- [ ] **4.8-03** 🔍 ADR-011: Checkout API, `202`, polling, клиентский flow. *Готово:* Accepted.
- [ ] **4.8-04** 🔍 Миграция `bookings` с `reservation_id`, статусом, `version`, `user_id`. *Готово:* unique `reservation_id`.
- [ ] **4.8-05** 🔍 Миграция `booking_items` с immutable snapshot (тип, quantity, unit price, currency, fees, offer version, total). *Готово:* обновление запрещено кодом.
- [ ] **4.8-06** 🔍 Миграция `booking_item_units`: unique `(booking_item_id, unit_number)` и `unit_id`. *Готово:* дубль отклоняется.
- [ ] **4.8-07** Миграция `booking_status_history`. *Готово:* append-only.
- [ ] **4.8-08** 🔍 Миграция `booking_idempotency`: unique `(scope, key)`, hash, status, response, `expires_at`. *Готово:* поля ADR-005.
- [ ] **4.8-09** 🔍 Миграция `workflow_command_outbox`: все поля раздела 3.5.1. *Готово:* unique `command_id` и `(booking_id, seq)`.
- [ ] **4.8-10** Миграция `booking.outbox_events`. *Готово:* поля раздела 7.2.
- [ ] **4.8-11** 🔍 Миграция booking inbox (unique `eventId`) — в списке 6.3 ТЗ таблицы нет. *Готово:* дубль события отклоняется.
- [ ] **4.8-12** 🔍 Domain: переходы Booking. *Готово:* unit-тест всей матрицы.
- [ ] **4.8-13** Запись status history при каждом переходе. *Готово:* тест.

### 4.9. POST и GET /bookings

*Зависит от: 4.8, 4.5, 3.3 · задач: 10*

- [ ] **4.9-01** OpenAPI и DTO create/get. *Готово:* contract test.
- [ ] **4.9-02** 🔍 Канонический `request_hash` запроса. *Готово:* стабилен к порядку полей.
- [ ] **4.9-03** 🔍 Идемпотентность `POST /bookings` через `ON CONFLICT`. *Готово:* тот же ответ на повтор.
- [ ] **4.9-04** 🔍 Параллельные одинаковые ключи → одна операция (сц. 21). *Готово:* конкурентный тест.
- [ ] **4.9-05** 🔍 Тот же ключ с другим hash → conflict (сц. 22). *Готово:* нет нового эффекта.
- [ ] **4.9-06** 🔍 Одна транзакция: `HOLD_PENDING`, `reservationId`, items, idempotency, команда `START`. *Готово:* сбой откатывает всё.
- [ ] **4.9-07** 🔍 Для GA quantity N создать N units `PENDING`. *Готово:* тест.
- [ ] **4.9-08** Ответ `202` + `bookingId`, `statusUrl`, статус. *Готово:* contract test.
- [ ] **4.9-09** Запрет `POST /bookings` для события не `ON_SALE`. *Готово:* доменная ошибка.
- [ ] **4.9-10** 🔍 `GET /bookings/{id}`: проверка владельца, статус, TTL, требуемое действие. *Готово:* чужой получает отказ.

### 4.10. Command Dispatcher

*Зависит от: 4.9, 2.5 · задач: 15*

- [ ] **4.10-01** 🔍 Выборка команд с lease и conditional update. *Готово:* два экземпляра не берут одну команду.
- [ ] **4.10-02** 🔍 Строгий порядок по `booking_id`. *Готово:* следующая не уходит раньше предыдущей.
- [ ] **4.10-03** 🔍 `START`: `WorkflowId = bookingId`, `REJECT_DUPLICATE`. *Готово:* второго процесса нет. (хвост: seq-booking-create OQ2; R-47)
- [ ] **4.10-04** 🔍 Проверка терминального статуса Booking перед `START`. *Готово:* терминальный не запускается. (хвост: seq-booking-create OQ1; R-48)
- [ ] **4.10-05** 🔍 Обработка `AlreadyStarted` после проверки Workflow. *Готово:* команда закрывается. (хвост: seq-booking-create OQ2; R-47)
- [ ] **4.10-06** Отправка Signal с `command_id`. *Готово:* payload без PII.
- [ ] **4.10-07** 🔍 `dispatched_at` только после подтверждения Temporal. *Готово:* при ошибке команда остаётся.
- [ ] **4.10-08** Retry с backoff, `attempt_count`, `next_attempt_at`, `last_error`. *Готово:* тест. (хвост: seq-booking-create OQ3)
- [ ] **4.10-09** 🔍 Перехват команд с истёкшим `lease_until`. *Готово:* тест с убитым dispatcher. (хвост: seq-booking-create OQ3)
- [ ] **4.10-10** Поведение при недоступном Temporal. *Готово:* команды копятся и доставляются после восстановления.
- [ ] **4.10-11** 🔍 Падение после commit Booking до старта Workflow (сц. 19). *Готово:* запуск восстановлен.
- [ ] **4.10-12** Метрика `workflow_command_outbox_lag`. *Готово:* растёт при остановленном dispatcher.
- [ ] **4.10-13** 🔍 Отдельный service execution context для Activities и jobs. *Готово:* `userId` берётся из сохранённого Booking.
- [ ] **4.10-14** Сохранение `traceparent` в command outbox. *Готово:* поле заполнено.
- [ ] **4.10-15** Gauge `booking_hold_pending_age`. *Готово:* растёт у заказа, застрявшего в `HOLD_PENDING`.

### Приёмка спринта

- [ ] `POST /bookings` создаёт заказ и восстанавливается через `workflow_command_outbox`.
- [ ] Идемпотентность создания и проверка владельца подтверждены тестами.
- [ ] Остановка Command Dispatcher не теряет команды и видна по метрике.

---

## MVP: Спринт 5a — Этап 3 (часть 2a). Payment, PSP emulator и Ledger (запас 1.5×)

**Цель:** Платёжные операции с защитой от «шторма», webhook inbox, void intents и double-entry Ledger.

### 5.1. ADR-012, ADR-014

*Зависит от: 4.10 · задач: 3*

- [ ] **5.1-01** 🔍 ADR-012: ledger accounts, minor units, exponent. *Готово:* Accepted. (закрывает R-04)
- [ ] **5.1-02** 🔍 ADR-012: комиссия, округление, примеры проводок capture и refund. *Готово:* числовые примеры сходятся. (закрывает R-04)
- [ ] **5.1-03** 🔍 ADR-014: webhook inbox, operation state, reconciliation, таблица регресса статусов. *Готово:* Accepted. (хвост: module-dependencies OQ2) (хвост: state-payment OQ2; R-31) (хвост: state-payment-operation OQ1–OQ4; R-30, R-35, R-36, R-37) (хвост: seq-purchase-ga OQ1; R-31, R-34)

### 5.2. Схема Payment

*Зависит от: 5.1 · задач: 10*

- [ ] **5.2-01** 🔍 Миграция `payment_attempts`. *Готово:* связь с `booking_id` только по ID. (хвост: state-payment OQ2; R-31) (хвост: seq-purchase-ga OQ1; R-31, R-34)
- [ ] **5.2-02** 🔍 Миграция `payment_operations`: `operation_id`, type, key, hash, provider ref, amount, status, timestamps. *Готово:* unique исключает повторный capture/refund. (хвост: state-payment OQ2; R-31) (хвост: seq-purchase-ga OQ1; R-31, R-34)
- [ ] **5.2-03** 🔍 Миграция `payment_idempotency`. *Готово:* unique `(scope, key)`.
- [ ] **5.2-04** 🔍 Миграция `provider_webhook_inbox`: raw bytes, unique `provider_event_id`. *Готово:* дубль отклоняется.
- [ ] **5.2-05** 🔍 Миграция `payment_cancel_intents`. *Готово:* один активный intent на authorize.
- [ ] **5.2-06** Миграция `payment.outbox_events`. *Готово:* поля раздела 7.2.
- [ ] **5.2-07** 🔍 Миграция `ledger_accounts` и seed `PSP_CLEARING`, `ORGANIZER_PAYABLE`, `PLATFORM_REVENUE`, `REFUND_PAYABLE`. *Готово:* seed идемпотентен.
- [ ] **5.2-08** 🔍 Миграция `ledger_transactions` с unique operation reference. *Готово:* дубль отклоняется.
- [ ] **5.2-09** 🔍 Миграция `ledger_entries` с unique reference/entry type. *Готово:* amount > 0, debit/credit.
- [ ] **5.2-10** 🔍 REVOKE `UPDATE/DELETE` на ledger у роли приложения. *Готово:* тест получает ошибку БД.

### 5.3. PSP Emulator

*Зависит от: 5.1 · задач: 16*

- [ ] **5.3-01** Приложение `tools/psp-emulator` и его сервис в compose. *Готово:* health = UP.
- [ ] **5.3-02** Описать API эмулятора. *Готово:* OpenAPI.
- [ ] **5.3-03** `authorize` с идемпотентностью. *Готово:* повтор даёт тот же результат.
- [ ] **5.3-04** `capture`. *Готово:* нельзя без authorize.
- [ ] **5.3-05** `void`. *Готово:* нельзя после capture.
- [ ] **5.3-06** `refund`. *Готово:* не больше captured.
- [ ] **5.3-07** `getOperationStatus`. *Готово:* отражает фактический исход.
- [ ] **5.3-08** Подпись webhook с timestamp. *Готово:* проверяется клиентом.
- [ ] **5.3-09** Отправка webhook с retry. *Готово:* повторы настраиваются.
- [ ] **5.3-10** Режим задержки ответа. *Готово:* управляется тестом.
- [ ] **5.3-11** Режим timeout с фактическим успехом. *Готово:* status = succeeded.
- [ ] **5.3-12** Режим timeout с фактическим отказом. *Готово:* status = failed.
- [ ] **5.3-13** Режим дублей webhook. *Готово:* N копий.
- [ ] **5.3-14** Режим out-of-order webhook. *Готово:* порядок задаётся.
- [ ] **5.3-15** Режим `REQUIRES_ACTION` с challenge и deadline. *Готово:* challenge завершается тестовым вызовом.
- [ ] **5.3-16** Режим decline и недоступности. *Готово:* управляется тестом.

### 5.4. Payment domain и операции

*Зависит от: 5.2, 5.3 · задач: 15*

- [ ] **5.4-01** Application contract и DTO: authorize, capture, void, refund, getPaymentStatus, getOperationStatus, handleProviderWebhook. *Готово:* без JPA-типов.
- [ ] **5.4-02** 🔍 Матрица переходов Payment. *Готово:* unit-тест.
- [ ] **5.4-03** 🔍 Матрица переходов PaymentOperation без регресса. *Готово:* unit-тест. (хвост: state-payment-operation OQ2, OQ4; R-35, R-37)
- [ ] **5.4-04** 🔍 Идемпотентное создание операции: тот же ключ+hash → прежний результат. *Готово:* другой hash = conflict.
- [ ] **5.4-05** 🔍 Транзакция 1: `CREATED/SENT` до сетевого вызова. *Готово:* запись переживает падение.
- [ ] **5.4-06** 🔍 Вызов PSP вне транзакции БД. *Готово:* тест: нет открытого соединения во время вызова.
- [ ] **5.4-07** 🔍 Транзакция 2: результат, Payment, outbox. *Готово:* атомарно.
- [ ] **5.4-08** 🔍 `authorize`: success, decline, requires action, unknown. *Готово:* тест на каждый исход.
- [ ] **5.4-09** 🔍 `capture`: только из `AUTHORIZED`. *Готово:* success, fail, unknown.
- [ ] **5.4-10** 🔍 `void` известного authorize. *Готово:* идемпотентен.
- [ ] **5.4-11** 🔍 `refund` не больше captured минус возвращённое. *Готово:* свой idempotency key и связь с capture.
- [ ] **5.4-12** 🔍 Timeout/reset после отправки → `UNKNOWN`, не `FAILED`. *Готово:* новый operation ID не создаётся.
- [ ] **5.4-13** Connect/read timeout 30 с и deadline операции 35 с из конфигурации. *Готово:* в тестах сокращаются.
- [ ] **5.4-14** `.proto` payment-событий. *Готово:* round-trip тест.
- [ ] **5.4-15** Метрики `payment_authorize_total`, `capture_total`, `duplicate_requests_total`, `unknown_status_total`, `operation_unknown_age`. *Готово:* растут в тестах.

### 5.5. Защита PSP

*Зависит от: 5.4 · задач: 5*

- [ ] **5.5-01** 🔍 Выбрать bulkhead/rate limit (Resilience4j или отдельная Task Queue). *Готово:* зафиксировано в ADR-014.
- [ ] **5.5-02** 🔍 Ограничение параллелизма исходящих вызовов. *Готово:* тест не превышает лимит.
- [ ] **5.5-03** 🔍 Rate limit исходящих вызовов. *Готово:* тест всплеска.
- [ ] **5.5-04** Отказ по лимиту классифицируется как «не отправлено», а не `UNKNOWN`. *Готово:* тест.
- [ ] **5.5-05** Status inquiry проходит через те же лимиты. *Готово:* тест «шторма» не исчерпывает HikariCP.

### 5.6. Webhook

*Зависит от: 5.4 · задач: 10*

- [ ] **5.6-01** 🔍 Endpoint принимает raw bytes, без JWT, с лимитом размера. *Готово:* тело не пересериализуется.
- [ ] **5.6-02** 🔍 Проверка подписи. *Готово:* неверная отклоняется.
- [ ] **5.6-03** 🔍 Проверка timestamp/replay window и merchant account. *Готово:* старое событие отклоняется.
- [ ] **5.6-04** 🔍 Durable insert в inbox до `2xx`. *Готово:* ошибка БД даёт не-2xx.
- [ ] **5.6-05** 🔍 Асинхронный обработчик с `SKIP LOCKED` в Worker. *Готово:* два экземпляра без дублей.
- [ ] **5.6-06** 🔍 Сопоставление с operation и допустимый переход. *Готово:* неизвестная операция остаётся для разбора.
- [ ] **5.6-07** 🔍 Изменение Payment и outbox в одной транзакции. *Готово:* тест rollback.
- [ ] **5.6-08** 🔍 Многократный webhook → одна операция (сц. 5). *Готово:* `payment_webhook_duplicates_total` растёт.
- [ ] **5.6-09** 🔍 Out-of-order webhook не регрессирует статус (сц. 6). *Готово:* тест.
- [ ] **5.6-10** Retry и error-статус необработанного события. *Готово:* виден возраст.

### 5.7. Ledger

*Зависит от: 5.4 · задач: 7*

- [ ] **5.7-01** 🔍 Расчёт комиссии и округления по ADR-012 в integer. *Готово:* property-тест: net + fee = gross.
- [ ] **5.7-02** 🔍 Проводка capture. *Готово:* `SUM(debit) = SUM(credit)` по валюте.
- [ ] **5.7-03** 🔍 Проверка баланса перед записью. *Готово:* несбалансированная отклоняется.
- [ ] **5.7-04** 🔍 Уникальный operation reference. *Готово:* повторный capture не даёт второй проводки.
- [ ] **5.7-05** 🔍 Проводки refund как компенсирующие. *Готово:* исходные не меняются.
- [ ] **5.7-06** `@Immutable` на ledger entities. *Готово:* тест.
- [ ] **5.7-07** Метрика `ledger_balance_mismatch_total` и проверочный запрос. *Готово:* 0 после всех тестов.

### 5.8. Void intents и unknown

*Зависит от: 5.6 · задач: 6*

- [ ] **5.8-01** 🔍 Сохранение intent `VOID` для unknown authorize. *Готово:* идемпотентно. (хвост: seq-unknown-authorize OQ1; R-55) (хвост: seq-unknown-authorize recovery; R-69, R-72) (хвост: seq-3ds-after-expiry OQ2; R-55)
- [ ] **5.8-02** 🔍 Поздний успешный authorize при активном intent → `VOID`. *Готово:* тест. (хвост: seq-unknown-authorize OQ1; R-55) (хвост: seq-unknown-authorize recovery; R-69) (хвост: seq-3ds-after-expiry OQ2; R-55)
- [ ] **5.8-03** 🔍 Неуспешный authorize закрывает intent. *Готово:* `FAILED`.
- [ ] **5.8-04** 🔍 Расписание inquiry 10 с, 30 с, 1, 2, 5 мин, далее 15 мин. *Готово:* сроки из конфигурации.
- [ ] **5.8-05** Webhook в любой момент завершает ожидание. *Готово:* тест. (хвост: seq-3ds-return OQ2) (хвост: seq-3ds-after-expiry OQ3)
- [ ] **5.8-06** `GET /payments/{id}` с проверкой владельца. *Готово:* чужой получает отказ. (хвост: seq-3ds-return OQ3)

### Приёмка спринта

- [ ] Операции authorize, capture, void и refund проходят через эмулятор; Ledger сбалансирован.
- [ ] Дубли и out-of-order webhook не регрессируют статус и не создают вторую проводку.
- [ ] Поздний успешный authorize при активном intent получает `VOID`.
- [ ] Bulkhead/rate limit PSP проверены тестами.

---

## MVP: Спринт 5b — Этап 3 (часть 2b). Relay, Fraud и Workflow (запас 1.5×)

**Цель:** Оркестрация покупки: relay результатов Payment, Fraud Rule Engine, оплата и Booking Workflow.

### 5.9. Relay Payment → Booking

*Зависит от: 5.4, 4.10 · задач: 11*

- [ ] **5.9-01** 🔍 Хранение прогресса relay отдельно от будущей позиции CDC. *Готово:* миграция.
- [ ] **5.9-02** 🔍 Polling `payment.outbox_events` с `FOR UPDATE SKIP LOCKED`. *Готово:* порядок по aggregate version.
- [ ] **5.9-03** 🔍 Wiring relay в Worker без зависимости `payment → booking`. *Готово:* ArchUnit зелёный.
- [ ] **5.9-04** 🔍 Booking inbox по `eventId` + команда `PAYMENT_RESULT` в одной транзакции. *Готово:* дубль без эффекта.
- [ ] **5.9-05** 🔍 Отметка прогресса только после commit Booking. *Готово:* падение даёт повторную доставку.
- [ ] **5.9-06** 🔍 Падение relay после передачи (сц. 32). *Готово:* один эффект.
- [ ] **5.9-07** Метрика `outbox_oldest_event_age`. *Готово:* растёт при остановке relay.
- [ ] **5.9-08** Алерт на `workflow_command_outbox_lag`. *Готово:* срабатывает в тесте.
- [ ] **5.9-09** Алерт на `outbox_oldest_event_age` (1 мин). *Готово:* срабатывает в тесте.
- [ ] **5.9-10** Runbook отставания relay и dispatcher. *Готово:* ссылка в алерте.
- [ ] **5.9-11** 🔍 Тест «тихого зависания»: процесс жив, но не продвигается. *Готово:* алерт срабатывает.

### 5.10. Fraud Rule Engine

*Зависит от: 4.8 · задач: 10*

- [ ] **5.10-01** Миграции `fraud_decisions`, `fraud_rules`, `user_restrictions`, `audit_events` (раздел 6.6). *Готово:* схема `fraud`.
- [ ] **5.10-02** Интерфейс `FraudCheck` с `ALLOW/REVIEW/DENY`. *Готово:* отдельный пакет в booking.
- [ ] **5.10-03** Правило частоты попыток резервирования. *Готово:* unit-тест.
- [ ] **5.10-04** Правило доли неуспешных резервов. *Готово:* unit-тест.
- [ ] **5.10-05** Правило множества мест/событий за короткое окно. *Готово:* unit-тест.
- [ ] **5.10-06** Проверка `user_restrictions`. *Готово:* заблокированный получает `DENY`.
- [ ] **5.10-07** 🔍 Жёсткий timeout проверки. *Готово:* тест. (закрывает R-16) (хвост: seq-purchase-ga OQ3; R-16)
- [ ] **5.10-08** 🔍 Явная policy при недоступности по типу операции и риску. *Готово:* зафиксирована и протестирована. (закрывает R-16) (хвост: seq-purchase-ga OQ3; R-16)
- [ ] **5.10-09** 🔍 Определить поведение Booking при `REVIEW` и `DENY`. *Готово:* таблица переходов обновлена. (закрывает R-15) (хвост: state-booking OQ3) (хвост: seq-purchase-ga OQ3; R-15, R-16)
- [ ] **5.10-10** Запись решения и аудит. *Готово:* одна запись на `bookingId`.

### 5.11. Booking Workflow: hold

*Зависит от: 5.10, 4.10, 3.6 · задач: 11*

- [ ] **5.11-01** 🔍 Интерфейс Workflow, signals с дедупликацией по `command_id`. *Готово:* повторный signal отброшен.
- [ ] **5.11-02** 🔍 Activity options: timeouts, retry по классам ошибок. *Готово:* доменные отказы non-retryable.
- [ ] **5.11-03** 🔍 Activity Fraud Check. *Готово:* идемпотентна.
- [ ] **5.11-04** 🔍 Activity `Inventory.hold` с сохранённым `reservationId`, deadline 2 с. *Готово:* retry с тем же ID.
- [ ] **5.11-05** 🔍 `HELD` и snapshot цены в Booking. *Готово:* атомарно.
- [ ] **5.11-06** 🔍 `RESERVATION_CANCELLED` → `CANCELLED` без retry, units отменены. *Готово:* тест.
- [ ] **5.11-07** 🔍 Прочий доменный отказ → `FAILED`, units отменены. *Готово:* тест. (хвост R-21)
- [ ] **5.11-08** 🔍 Неизвестный результат hold → уточнение по `reservationId`. *Готово:* второй hold не создаётся.
- [ ] **5.11-09** 🔍 Падение после hold до фиксации Booking (сц. 20). *Готово:* результат восстановлен.
- [ ] **5.11-10** 🔍 Таймер на `hold_expires_at`, затем опрос Inventory каждые 5 с. *Готово:* без прямого release.
- [ ] **5.11-11** 🔍 `EXPIRED` только после подтверждённого release, units отменены (сц. 34). *Готово:* тест с задержанным sweeper.

### 5.12. POST /bookings/{id}/pay

*Зависит от: 5.11 · задач: 4*

- [ ] **5.12-01** 🔍 Проверка владельца и статуса `HELD`. *Готово:* иначе доменная ошибка.
- [ ] **5.12-02** 🔍 Остаток TTL ≥ 5 минут по времени БД. *Готово:* граничный тест.
- [ ] **5.12-03** 🔍 Одна транзакция: intent, `PAYMENT_PENDING`, idempotency, `PAY_REQUESTED`. *Готово:* прямого Signal из REST нет.
- [ ] **5.12-04** 🔍 Повторный запрос не создаёт вторую оплату. *Готово:* тест.

### 5.13. Booking Workflow: оплата

*Зависит от: 5.12, 5.8, 5.9 · задач: 12*

- [ ] **5.13-01** 🔍 Activity `authorize` со стабильным `paymentOperationId`. *Готово:* retry не создаёт новую операцию.
- [ ] **5.13-02** 🔍 Ожидание signal `PAYMENT_RESULT` плюс inquiry. *Готово:* работает без webhook. (хвост: seq-3ds-return OQ2) (хвост: seq-3ds-after-expiry OQ3)
- [ ] **5.13-03** 🔍 Decline → release hold и `FAILED`. *Готово:* тест.
- [ ] **5.13-04** 🔍 Успешный authorize → `allocate`. *Готово:* гонка с expiry имеет один исход.
- [ ] **5.13-05** 🔍 Allocate отклонён (expiry или закрытие продаж) → `VOID`. *Готово:* тест. (хвост: seq-expiry-vs-allocate OQ4; R-54) (хвост: seq-expiry-vs-allocate OQ5)
- [ ] **5.13-06** 🔍 Поздний authorize после expiry → `VOID`, чужой резерв не тронут (сц. 13). *Готово:* тест. (хвост: seq-unknown-authorize OQ1, OQ4; R-55) (хвост: seq-expiry-vs-allocate recovery; R-69) (хвост: seq-unknown-capture recovery; R-72) (хвост: seq-3ds-after-expiry OQ2, OQ5; R-55)
- [ ] **5.13-07** 🔍 `capture` только после подтверждённого `ALLOCATED`. *Готово:* тест.
- [ ] **5.13-08** 🔍 `UNKNOWN` capture держит `ALLOCATED` (сц. 7). *Готово:* release не вызывается.
- [ ] **5.13-09** 🔍 Успешный capture → `confirmSold`. *Готово:* повтор идемпотентен.
- [ ] **5.13-10** 🔍 Достоверный отказ capture → void/release, `COMPENSATION_PENDING`. *Готово:* тест. (хвост: seq-unknown-capture OQ1; R-56) (хвост: seq-cancel-race OQ4)
- [ ] **5.13-11** 🔍 Переход в `RECONCILIATION_REQUIRED` по порогам раздела 3.13. *Готово:* тест. (хвост: seq-unknown-capture OQ2)
- [ ] **5.13-12** Workflow versioning: правило использования и пример. *Готово:* описано в ADR-010.

### Приёмка спринта

- [ ] Платёжный цикл проходит через эмулятор, relay и Workflow; Ledger сбалансирован.
- [ ] `UNKNOWN` capture держит `ALLOCATED`; поздний authorize получает `VOID`.
- [ ] Fraud-решения `ALLOW/REVIEW/DENY` и policy при недоступности проверены тестами.
- [ ] Алерты «тихой» деградации relay и dispatcher проверены тестами.

---

## MVP: Спринт 6 — Этап 3 (часть 3). Ticketing, Reconciliation, сквозные тесты

**Цель:** Замкнуть покупку, выпуск и проверку билетов, ключи, базовую reconciliation и безопасность.

### 6.1. ADR-013 и схема

*Зависит от: 5.13 · задач: 10*

- [ ] **6.1-01** 🔍 ADR-013: формат токена, энтропия, версия, hash или `jti`. *Готово:* Accepted. (закрывает R-09) (хвост: seq-validation OQ2) (хвост: seq-validation recovery; R-71)
- [ ] **6.1-02** 🔍 ADR-013: `key_id`, ротация, отзыв, хранение секрета. *Готово:* Accepted. (закрывает R-09) (хвост: seq-validation OQ2)
- [ ] **6.1-03** 🔍 Миграция `ticket_issuance_requests`. *Готово:* unique `ticketIssuanceId + booking_item_unit_id`.
- [ ] **6.1-04** 🔍 Миграция `tickets` со статусом и token hash. *Готово:* unique `ticket_id`, индекс по hash. (хвост: state-ticket OQ1; R-38)
- [ ] **6.1-05** 🔍 Partial unique index: действующий билет на `(event_id, seat_id)`. *Готово:* дубль отклоняется.
- [ ] **6.1-06** 🔍 Partial unique index: действующий билет на `booking_item_unit_id`. *Готово:* дубль отклоняется.
- [ ] **6.1-07** Миграция `ticket_validation_log` (время, gate/device, результат). *Готово:* append-only.
- [ ] **6.1-08** Миграция `ticket_status_history`. *Готово:* append-only.
- [ ] **6.1-09** Миграция `ticketing.outbox_events`. *Готово:* поля раздела 7.2.
- [ ] **6.1-10** `.proto` ticket-событий. *Готово:* round-trip тест.

### 6.2. Выпуск

*Зависит от: 6.1 · задач: 10*

- [ ] **6.2-01** 🔍 Domain: переходы Ticket. *Готово:* unit-тест матрицы. (хвост: state-ticket OQ1; R-38) (хвост: seq-refund-vs-validation OQ1, OQ6; R-61) (хвост: seq-validation OQ1, OQ3, OQ4, OQ6) (хвост: seq-validation recovery; R-71)
- [ ] **6.2-02** 🔍 Генерация случайного токена и хранение только hash. *Готово:* в БД нет открытого токена.
- [ ] **6.2-03** 🔍 Подпись с `key_id` (если выбрана в ADR-013), секрет из secret store. *Готово:* секрета нет в Git и БД.
- [ ] **6.2-04** Проверить по ADR-013, как владелец получает QR повторно, не храня токен открыто. *Готово:* способ описан и протестирован.
- [ ] **6.2-05** 🔍 Идемпотентный `issueTickets` для RS. *Готово:* повтор без дубля. (хвост: state-ticket OQ2; R-39) (хвост: seq-purchase-ga OQ5; R-39)
- [ ] **6.2-06** 🔍 Идемпотентный `issueTickets` для GA по каждой unit. *Готово:* N units → N билетов (сц. 27). (хвост: state-ticket OQ2; R-39) (хвост: seq-purchase-ga OQ5; R-39)
- [ ] **6.2-07** 🔍 Частичный сбой выпуска продолжается с невыпущенных units. *Готово:* тест.
- [ ] **6.2-08** Чтение своих билетов с проверкой владельца. *Готово:* чужой получает отказ.
- [ ] **6.2-09** Outbox и status history в транзакции выпуска. *Готово:* тест.
- [ ] **6.2-10** Аудит выпуска. *Готово:* запись.

### 6.3. Выпуск в Workflow

*Зависит от: 6.2 · задач: 5*

- [ ] **6.3-01** 🔍 Activity `issueTickets` со стабильным `ticketIssuanceId`, deadline 2 с. *Готово:* retry безопасен.
- [ ] **6.3-02** 🔍 Retry при недоступном Ticketing без отмены capture. *Готово:* тест (сц. 8).
- [ ] **6.3-03** 🔍 `CONFIRMED` только после `SOLD` и выпуска всех units. *Готово:* тест каждого неполного состояния.
- [ ] **6.3-04** 🔍 Условный переход в `CONFIRMED`. *Готово:* терминальный статус не регрессирует.
- [ ] **6.3-05** Метрика `ticket_issuance_delay` и алерт 5 мин / ручная очередь 30 мин. *Готово:* тест алерта.

### 6.4. Валидация

*Зависит от: 6.2 · задач: 9*

- [ ] **6.4-01** OpenAPI `POST /tickets/validate` c token и `gateId/deviceId`. *Готово:* contract test.
- [ ] **6.4-02** 🔍 Scope `ticket:validate`. *Готово:* без него отказ.
- [ ] **6.4-03** 🔍 Поиск по hash и проверка подлинности. *Готово:* подделка отклоняется.
- [ ] **6.4-04** 🔍 Атомарный `ISSUED → USED`. *Готово:* `ACCEPTED` только победителю.
- [ ] **6.4-05** 🔍 `ALREADY_USED`, `CANCELLED`, `REFUNDED`, unknown token. *Готово:* отдельные коды.
- [ ] **6.4-06** Запись в `ticket_validation_log` для каждой попытки. *Готово:* включая отказы.
- [ ] **6.4-07** 🔍 Параллельное сканирование → один `ACCEPTED` (сц. 11). *Готово:* 100 повторов.
- [ ] **6.4-08** Метрики success, rejected, latency. *Готово:* видны.
- [ ] **6.4-09** Аудит использования. *Готово:* запись.

### 6.5. Ключи и утечки

*Зависит от: 6.4 · задач: 4*

- [ ] **6.5-01** 🔍 Ротация `key_id`: новые билеты новым ключом, старые валидны. *Готово:* тест.
- [ ] **6.5-02** 🔍 Отзыв ключа. *Готово:* билеты отозванного ключа отклоняются.
- [ ] **6.5-03** 🔍 Тест логов и traces на QR token, PII, authorization, секреты PSP. *Готово:* 0 совпадений.
- [ ] **6.5-04** Runbook ротации и восстановления ключей. *Готово:* `docs/runbooks/`.

### 6.6. Базовая Reconciliation

*Зависит от: 6.3 · задач: 11*

- [ ] **6.6-01** Общий интерфейс detector: владелец, max age, alert, авто-действие, критерий ручной очереди. *Готово:* один контракт.
- [ ] **6.6-02** Приёмник кейсов (до таблицы из 8.3: лог и метрика). *Готово:* заменяем без изменения detectors.
- [ ] **6.6-03** 🔍 `HOLD_PENDING` без hold. *Готово:* безопасное уточнение или перезапуск.
- [ ] **6.6-04** 🔍 `authorize` `UNKNOWN`: алерт 15 мин, ручная очередь 1 ч. *Готово:* inquiry с тем же ID.
- [ ] **6.6-05** 🔍 `capture` `UNKNOWN`: 15 мин / 1 ч. *Готово:* `ALLOCATED` не освобождается. (хвост: seq-unknown-capture OQ2)
- [ ] **6.6-06** 🔍 `ALLOCATED` старше порога. *Готово:* только алерт и сверка.
- [ ] **6.6-07** 🔍 `SOLD` без билета: 5 / 30 мин. *Готово:* повторный выпуск.
- [ ] **6.6-08** 🔍 Необработанный webhook: 5 / 30 мин. *Готово:* повторная обработка.
- [ ] **6.6-09** 🔍 `VOID` не выполнен: 1 ч / 24 ч. *Готово:* повтор с исходным ID.
- [ ] **6.6-10** 🔍 `COMPENSATION_PENDING`: 15 мин / 1 ч. *Готово:* действие по состоянию платежа.
- [ ] **6.6-11** 🔍 Повторные проверки минимум 3 дня; `capture`/`void` до истечения authorization. *Готово:* конфигурация и тест.

### 6.7. E2E и сценарии

*Зависит от: 6.6 · задач: 18*

- [ ] **6.7-01** E2E RS: публикация → заказ → оплата → билет → валидация. *Готово:* зелёный в CI.
- [ ] **6.7-02** E2E GA quantity N. *Готово:* N проверенных билетов.
- [ ] **6.7-03** 🔍 Повторный прогон сц. 5, 6, 7, 8, 11 в полной сборке. *Готово:* зелёные.
- [ ] **6.7-04** 🔍 Падение Worker после успешной Activity (сц. 9). *Готово:* эффект один.
- [ ] **6.7-05** 🔍 Authorize после expiry → `VOID` (сц. 13). *Готово:* E2E.
- [ ] **6.7-06** 🔍 Падения после commit Booking и после hold (сц. 19, 20). *Готово:* E2E.
- [ ] **6.7-07** 🔍 Идемпотентность HTTP (сц. 21, 22). *Готово:* E2E.
- [ ] **6.7-08** 🔍 GA N units и N билетов (сц. 27). *Готово:* E2E.
- [ ] **6.7-09** 🔍 Падение после commit intent `pay` до Signal (сц. 30). *Готово:* команда доставлена.
- [ ] **6.7-10** 🔍 Падение relay (сц. 32). *Готово:* один эффект.
- [ ] **6.7-11** 🔍 Задержанный sweeper (сц. 34). *Готово:* `EXPIRED` после release.
- [ ] **6.7-12** 🔍 IDOR: чтение и оплата чужого Booking. *Готово:* отказ.
- [ ] **6.7-13** 🔍 IDOR: чужой Payment. *Готово:* отказ.
- [ ] **6.7-14** 🔍 IDOR: редактирование чужого Event и управление чужим инвентарём. *Готово:* отказ.
- [ ] **6.7-15** 🔍 Replay test на сохранённых историях Workflow. *Готово:* обязательный в CI.
- [ ] **6.7-16** Smoke и E2E в job после merge. *Готово:* падение блокирует продвижение образа.
- [ ] **6.7-17** k6: Booking create+hold ≥ 100 RPS, p99 ≤ 500 ms. *Готово:* предварительный отчёт.
- [ ] **6.7-18** k6: Ticket Validation ≥ 500 RPS, p99 ≤ 100 ms. *Готово:* предварительный отчёт.

### Приёмка спринта

- [ ] Путь от публикации до проверенного билета работает; GA N даёт N билетов.
- [ ] Ротация `key_id` и отсутствие PII в логах/traces проверены.
- [ ] Сценарии безопасности, IDOR и unknown outcomes зелёные.

---

## MVP: Спринт 7 — Этап 4a–4b. Отмены, возвраты, 3-D Secure

**Цель:** Конкурентные отмены, `RefundWorkflow` и полный 3-D Secure.

### 7.1. ADR-015

*Зависит от: 6.7 · задач: 4*

- [ ] **7.1-01** 🔍 ADR-015: полный возврат и `RefundWorkflow`. *Готово:* Accepted. (закрывает R-06) (хвост: state-inventory-rs OQ2) (хвост: state-inventory-ga OQ6) (хвост: state-reservation OQ2; R-29) (хвост: state-ticket OQ4; R-40) (хвост: seq-refund-vs-validation OQ3; R-40, R-60)
- [ ] **7.1-02** 🔍 ADR-015: таблица «фаза покупки × cancel → действие» по разделу 3.5.4. *Готово:* все фазы, включая issuance. (закрывает R-06) (хвост: state-ticket OQ4; R-40) (хвост: seq-refund-vs-validation OQ3; R-40, R-60)
- [ ] **7.1-03** 🔍 ADR-015: политика `USED` билета и ручных операций. *Готово:* Accepted. (закрывает R-06) (хвост: state-ticket OQ3; R-06) (хвост: seq-event-cancel OQ6; R-06) (хвост: seq-refund-vs-validation OQ4; R-06)
- [ ] **7.1-04** 🔍 ADR-015: отмена мероприятия и compensation unit. *Готово:* Accepted. (закрывает R-06) (хвост: seq-event-cancel OQ2, OQ3, OQ4, OQ8, OQ10; R-64, R-65)

### 7.2. Команда cancel

*Зависит от: 7.1 · задач: 8*

- [ ] **7.2-01** OpenAPI `POST /bookings/{id}/cancel`. *Готово:* `202`.
- [ ] **7.2-02** 🔍 Проверка владельца и idempotency. *Готово:* повтор безвреден.
- [ ] **7.2-03** 🔍 Optimistic lock по версии Booking при гонке `pay`/`cancel`. *Готово:* один порядок.
- [ ] **7.2-04** 🔍 До `CONFIRMED`: intent и `CANCEL_REQUESTED` одной транзакцией. *Готово:* outbox-команда.
- [ ] **7.2-05** 🔍 После `CONFIRMED`: команда `START_REFUND`, не Signal. *Готово:* тест.
- [ ] **7.2-06** Терминальный заказ возвращает текущий результат. *Готово:* тест.
- [ ] **7.2-07** 🔍 IDOR: отмена и возврат чужого Booking. *Готово:* отказ.
- [ ] **7.2-08** 🔍 Падение после commit intent `cancel` до Signal (сц. 30). *Готово:* доставлено.

### 7.3. Арбитраж в Booking Workflow

*Зависит от: 7.2 · задач: 8*

- [ ] **7.3-01** 🔍 Cancel до authorize → release hold, `CANCELLED`. *Готово:* тест.
- [ ] **7.3-02** 🔍 Cancel при unknown authorize или `REQUIRES_ACTION` → intent `VOID`, без release по предположению. *Готово:* тест.
- [ ] **7.3-03** 🔍 Cancel после authorize до capture → `VOID`, release только после результата. *Готово:* тест.
- [ ] **7.3-04** 🔍 Cancel при отправленном/unknown capture → `ALLOCATED` сохраняется (сц. 25). *Готово:* тест. (хвост: seq-unknown-capture OQ4) (хвост: seq-cancel-race OQ1; R-58)
- [ ] **7.3-05** 🔍 Capture успешен → сначала `SOLD`, затем refund. *Готово:* тест.
- [ ] **7.3-06** 🔍 Capture отклонён → void/release в допустимом порядке. *Готово:* тест. (хвост: seq-unknown-capture OQ1; R-56) (хвост: seq-cancel-race OQ3, OQ4; R-60) (хвост: seq-refund-vs-validation OQ2; R-62) (хвост: seq-event-cancel OQ7, OQ9; R-62, R-60) (хвост: seq-refund-vs-validation recovery; R-70)
- [ ] **7.3-07** 🔍 Cancel во время issuance → сначала результат issuance. *Готово:* нет параллельного потока.
- [ ] **7.3-08** 🔍 Переход в `CONFIRMED` только без intent отмены (сц. 33). *Готово:* 100 повторов.

### 7.4. RefundWorkflow

*Зависит от: 7.3 · задач: 12*

- [ ] **7.4-01** 🔍 Старт `refund-{bookingId}`, `REJECT_DUPLICATE`, проверка статуса Booking. *Готово:* второй не стартует.
- [ ] **7.4-02** 🔍 Activity: все билеты `ISSUED → CANCELLED` атомарно; есть `USED` → запрет. *Готово:* тест.
- [ ] **7.4-03** 🔍 Activity: PSP `refund` только после аннулирования, стабильный operation ID. *Готово:* retry безопасен.
- [ ] **7.4-04** 🔍 Unknown refund → inquiry по расписанию. *Готово:* билеты аннулированы, ресурс недоступен.
- [ ] **7.4-05** 🔍 Неуспешный refund → кейс, без автопродажи. *Готово:* тест.
- [ ] **7.4-06** 🔍 Успех → билеты `REFUNDED`. *Готово:* только из `CANCELLED`.
- [ ] **7.4-07** 🔍 Затем `returnToSale`: `AVAILABLE` или `BLOCKED`. *Готово:* оба случая. (хвост: state-inventory-rs OQ2) (хвост: state-inventory-ga OQ6)
- [ ] **7.4-08** 🔍 Компенсирующие ledger-проводки. *Готово:* баланс сходится.
- [ ] **7.4-09** 🔍 Финальный статус Booking и history. *Готово:* тест.
- [ ] **7.4-10** Алерт refund 1 ч, ручная очередь 24 ч. *Готово:* тест.
- [ ] **7.4-11** Detector невыполненного `REFUND`. *Готово:* создаёт кейс.
- [ ] **7.4-12** Аудит возврата. *Готово:* actor и reason.

### 7.5. 3-D Secure

*Зависит от: 6.7 · задач: 10*

- [ ] **7.5-01** 🔍 Хранить `REQUIRES_ACTION`, challenge ID, deadline. *Готово:* миграция. (хвост: seq-3ds-return OQ2) (хвост: seq-3ds-after-expiry OQ3)
- [ ] **7.5-02** 🔍 Deadline = `min(PSP deadline, hold_expires_at)`. *Готово:* граничный тест.
- [ ] **7.5-03** 🔍 `GET /payments/{id}`: `actionUrl` только при `REQUIRES_ACTION` и только владельцу. *Готово:* тест. (хвост: seq-3ds-return OQ3)
- [ ] **7.5-04** 🔍 `actionUrl` и секреты не попадают в Booking и логи. *Готово:* тест.
- [ ] **7.5-05** Return URL только перечитывает статус. *Готово:* оплату не подтверждает. (хвост: seq-3ds-return OQ3)
- [ ] **7.5-06** 🔍 Success page без webhook/status → не `CONFIRMED` (сц. 23). *Готово:* тест.
- [ ] **7.5-07** 🔍 Повторный callback не создаёт новый authorize. *Готово:* тест.
- [ ] **7.5-08** 🔍 Deadline истёк → `UNKNOWN`, release по TTL, intent `VOID`, `EXPIRED`. *Готово:* тест. (хвост: seq-3ds-return OQ4; R-57) (хвост: seq-3ds-after-expiry OQ1; R-57)
- [ ] **7.5-09** 🔍 Challenge после expiry → `VOID` (сц. 24). *Готово:* чужой резерв не тронут. (хвост: seq-3ds-return OQ4; R-57) (хвост: seq-3ds-after-expiry OQ1; R-57)
- [ ] **7.5-10** TTL hold не продлевается. *Готово:* тест.

### 7.6. Конкурентные тесты

*Зависит от: 7.4, 7.5 · задач: 6*

- [ ] **7.6-01** 🔍 Refund vs validation → один переход из `ISSUED` (сц. 14). *Готово:* 100 повторов.
- [ ] **7.6-02** 🔍 После возврата место продано повторно, новый билет (сц. 15). *Готово:* E2E.
- [ ] **7.6-03** 🔍 `USED` не возвращается автоматически (сц. 26). *Готово:* тест.
- [ ] **7.6-04** Прогон сц. 23, 24, 25, 33 в полной сборке. *Готово:* зелёные.
- [ ] **7.6-05** 🔍 Баланс Ledger после полных возвратов. *Готово:* mismatch = 0.
- [ ] **7.6-06** Replay-тесты историй обоих Workflow. *Готово:* зелёные.

### Приёмка спринта

- [ ] Гонка cancel/capture/refund/validation безопасна; отмену исполняет ровно один Workflow.
- [ ] 3-D Secure после expiry вызывает `VOID`, чужой резерв не затронут.
- [ ] Ledger сбалансирован после возвратов.

---

## MVP: Спринт 8 — Этап 4c. Отмена мероприятия, Operations, приёмка MVP

**Цель:** Массовая отмена, ручная reconciliation, fault injection, DR и sign-off.

### 8.1. ADR-016

*Зависит от: 7.6 · задач: 2*

- [ ] **8.1-01** 🔍 ADR-016: Admin API, `reconciliation_cases`, аудит. *Готово:* Accepted. (хвост: module-dependencies OQ1) (хвост: modules OQ1, OQ 9, OQ 11) (хвост: ownership OQ3)
- [ ] **8.1-02** 🔍 ADR-016: four-eyes: какие действия требуют второго лица. *Готово:* список действий. (хвост: modules OQ 12)

### 8.2. Отмена мероприятия

*Зависит от: 8.1 · задач: 16*

- [ ] **8.2-01** 🔍 Команда отмены в Catalog с проверкой владельца и idempotency. *Готово:* статус `CANCELLED`.
- [ ] **8.2-02** 🔍 Атомарное закрытие продаж в Inventory. *Готово:* новые hold/allocate отклонены.
- [ ] **8.2-03** 🔍 Release активных `HELD` идемпотентными командами. *Готово:* `ALLOCATED` не тронут.
- [ ] **8.2-04** 🔍 Таблица progress/checkpoint по заказам. *Готово:* одна строка на compensation unit.
- [ ] **8.2-05** 🔍 Постраничная выборка затронутых Booking через API модуля booking. *Готово:* без чужих таблиц.
- [ ] **8.2-06** 🔍 Workflow отмены с `continue-as-new` или пачками. *Готово:* история не растёт без границы.
- [ ] **8.2-07** 🔍 `CONFIRMED` → `START_REFUND` на каждый заказ. *Готово:* один `refund-{bookingId}`.
- [ ] **8.2-08** 🔍 Незавершённые authorize/capture доводятся до достоверного состояния. *Готово:* тест.
- [ ] **8.2-09** 🔍 Политика для `USED` билетов по ADR-015. *Готово:* тест.
- [ ] **8.2-10** 🔍 Ограничение параллелизма refund к PSP. *Готово:* тест лимита.
- [ ] **8.2-11** Возобновление только незавершённых. *Готово:* тест прерывания (сц. 17).
- [ ] **8.2-12** Повторный запуск без новых refund (сц. 29). *Готово:* тест на уровне заказа.
- [ ] **8.2-13** Прогресс и ошибки видны оператору. *Готово:* read API.
- [ ] **8.2-14** Алерт 1 ч / ручная очередь 24 ч. *Готово:* тест.
- [ ] **8.2-15** Detector мероприятия, застрявшего в `PUBLISHING` (5/30 мин) или отмене. *Готово:* создаёт кейс.
- [ ] **8.2-16** Аудит отмены. *Готово:* actor и reason.

### 8.3. Reconciliation cases

*Зависит от: 8.1 · задач: 13*

- [ ] **8.3-01** 🔍 Миграция `reconciliation_cases` со всеми полями раздела 3.12. *Готово:* статусы CHECK.
- [ ] **8.3-02** 🔍 Unique активный кейс на `(case_type, aggregate_id)`. *Готово:* повторный detector не дублирует.
- [ ] **8.3-03** 🔍 Переходы статусов `OPEN…RESOLVED`. *Готово:* unit-тест матрицы.
- [ ] **8.3-04** 🔍 Lease/optimistic lock. *Готово:* два worker выполняют действие один раз (сц. 28).
- [ ] **8.3-05** Подключить detectors из 6.6, 7.4, 8.2. *Готово:* кейсы в БД.
- [ ] **8.3-06** 🔍 Detector: Inventory hold без подтверждения в Booking. *Готово:* тест.
- [ ] **8.3-07** 🔍 Detector: payment captured, Booking не завершён. *Готово:* тест.
- [ ] **8.3-08** 🔍 Detector: прочие неизвестные статусы операций. *Готово:* тест.
- [ ] **8.3-09** 🔍 Detector: просроченный `HELD` не освобождён. *Готово:* тест.
- [ ] **8.3-10** 🔍 Detector: Ticket не соответствует Booking/Payment. *Готово:* тест.
- [ ] **8.3-11** 🔍 Detector: расхождение Ledger или PSP settlement. *Готово:* отчёт эмулятора сверяется.
- [ ] **8.3-12** 🔍 Detector: зависшая компенсация и невыполненный `VOID`. *Готово:* тест. (хвост: seq-unknown-authorize OQ3) (хвост: seq-unknown-capture OQ3)
- [ ] **8.3-13** Метрика `reconciliation_cases_open` и алерт с runbook. *Готово:* панель.

### 8.4. Admin API

*Зависит от: 8.3 · задач: 10*

- [ ] **8.4-01** OpenAPI operations: список, карточка, retry, resolve, quarantine. *Готово:* contract tests. (хвост: module-dependencies OQ1)
- [ ] **8.4-02** 🔍 Только `admin:operations`. *Готово:* негативные тесты.
- [ ] **8.4-03** 🔍 Обязательные reason и audit trail. *Готово:* без reason отказ.
- [ ] **8.4-04** 🔍 Действия только через публичные API владельцев. *Готово:* ArchUnit.
- [ ] **8.4-05** 🔍 Manual retry с исходным operation ID. *Готово:* тест.
- [ ] **8.4-06** 🔍 Four-eyes: инициатор ≠ подтверждающий. *Готово:* самоподтверждение отклонено.
- [ ] **8.4-07** 🔍 Запрет освобождать `ALLOCATED` при неизвестном платеже. *Готово:* тест.
- [ ] **8.4-08** 🔍 Блокировка и разблокировка пользователя (`user_restrictions`) с аудитом. *Готово:* тест.
- [ ] **8.4-09** Очередь chargeback/dispute для ручного разбора. *Готово:* тип кейса.
- [ ] **8.4-10** Проверить по разделу 8.4, что все перечисленные действия аудируются. *Готово:* чек-лист с тестами.

### 8.5. Fault injection

*Зависит от: 8.2, 8.4 · задач: 9*

- [ ] **8.5-01** Механизм управляемого kill после заданного commit. *Готово:* только в тестовой сборке.
- [ ] **8.5-02** 🔍 Kill API после каждого commit boundary. *Готово:* инварианты сохранены.
- [ ] **8.5-03** 🔍 Kill Worker после каждого commit boundary. *Готово:* инварианты сохранены.
- [ ] **8.5-04** 🔍 Temporal недоступен: новые и начатые процессы. *Готово:* контролируемое ожидание, восстановление.
- [ ] **8.5-05** 🔍 PSP недоступен или медленный. *Готово:* bulkhead держит, нет ложных отказов.
- [ ] **8.5-06** 🔍 Рестарт PostgreSQL под нагрузкой. *Готово:* нет потерянных подтверждённых операций.
- [ ] **8.5-07** 🔍 Compatible rollout новой версии Workflow при незавершённых процессах. *Готово:* replay зелёный.
- [ ] **8.5-08** Сц. 17, 28, 29 в полной сборке. *Готово:* зелёные.
- [ ] **8.5-09** Scheduled jobs: replay и fault injection. *Готово:* запускаются по расписанию.

### 8.6. DR и эксплуатация

*Зависит от: 8.5 · задач: 11*

- [ ] **8.6-01** Runbook PostgreSQL backup и PITR. *Готово:* шаги и команды.
- [ ] **8.6-02** 🔍 Настроить backup и WAL archive локального стенда. *Готово:* backup создаётся.
- [ ] **8.6-03** 🔍 Restore drill PostgreSQL на точку во времени. *Готово:* результат и время записаны.
- [ ] **8.6-04** 🔍 Restore drill Temporal persistence. *Готово:* незавершённый Workflow продолжается.
- [ ] **8.6-05** 🔍 Согласованность после restore: запустить reconciliation. *Готово:* расхождения разобраны.
- [ ] **8.6-06** Runbook восстановления command outbox. *Готово:* проверен.
- [ ] **8.6-07** Runbook reconciliation после partial failure Payment/Inventory. *Готово:* проверен.
- [ ] **8.6-08** 🔍 Проверить rollback приложения на expand/contract схеме. *Готово:* предыдущий образ работает.
- [ ] **8.6-09** 🔍 Release pipeline: продвижение того же digest с ручным approve. *Готово:* без пересборки.
- [ ] **8.6-10** Readiness/liveness и graceful shutdown API и Worker. *Готово:* Worker не берёт новые задачи.
- [ ] **8.6-11** Backup-секреты и TLS внешних соединений, внутренние порты не опубликованы. *Готово:* проверка compose.

### 8.7. Privacy и MVP Gate

*Зависит от: 8.6 · задач: 9*

- [ ] **8.7-01** 🔍 Retention matrix по категориям данных. *Готово:* заполнены все поля раздела 8.5.
- [ ] **8.7-02** 🔍 Удаление/анонимизация профиля без разрушения финансового аудита. *Готово:* тест.
- [ ] **8.7-03** Зафиксировать валюту, minor units, округление, комиссии, налоговые правила. *Готово:* в ADR-012.
- [ ] **8.7-04** Зафиксировать политику возврата `USED` и после начала мероприятия. *Готово:* в ADR-015.
- [ ] **8.7-05** Пройти все 10 пунктов раздела 20. *Готово:* решено или отложено с владельцем.
- [ ] **8.7-06** Пройти критерии раздела 17. *Готово:* ссылка на доказательство по каждому MVP-пункту.
- [ ] **8.7-07** NFR-отчёт с p95/p99/error rate. *Готово:* в репозитории.
- [ ] **8.7-08** Занести отклонения и риски в risk register. *Готово:* у каждого владелец.
- [ ] **8.7-09** Pre-release / legal sign-off. *Готово:* подписанный чек-лист.

### Приёмка спринта

- [ ] Прерванная отмена мероприятия возобновляется без повторных refund.
- [ ] Ручные операции защищены правами, аудитом и four-eyes.
- [ ] Backup/restore (PostgreSQL + Temporal) проверены на практике.
- [ ] Пункты раздела 20 для MVP зафиксированы.

---

## MVP: Спринт 8.5 — Буфер стабилизации (опционально)

**Цель:** Убрать шероховатости до Event-Driven инфраструктуры.

### 8.5.1. Стабилизация

*Зависит от: 8.7 · задач: 8*

- [ ] **8.5.1-01** Составить список техдолга спринтов 3–8 с приоритетами. *Готово:* один backlog.
- [ ] **8.5.1-02** Рефакторинг контрактов — по одной задаче на контракт из backlog. *Готово:* contract tests зелёные.
- [ ] **8.5.1-03** Убрать flaky-тесты. *Готово:* 20 прогонов подряд зелёные.
- [ ] **8.5.1-04** Докрутить дашборды по итогам fault injection. *Готово:* панели обновлены.
- [ ] **8.5.1-05** Проверить, что у каждого алерта есть runbook и бизнес-риск. *Готово:* автоматическая проверка.
- [ ] **8.5.1-06** Прогнать все MVP-сценарии 1–34, кроме 10, 12, 18 (им нужна Kafka). *Готово:* отчёт.
- [ ] **8.5.1-07** Повторить Inventory benchmark и сравнить с baseline. *Готово:* регрессий нет или объяснены.
- [ ] **8.5.1-08** Тег релиза MVP и CHANGELOG. *Готово:* digest записан.

---

## Release 1: Спринт 9 — Этап 5. Event-Driven Architecture

**Цель:** Kafka, Debezium, Apicurio, DLQ/replay и Notification без влияния на покупку.

### 9.1. ADR-017–018

*Зависит от: 8.7 · задач: 4*

- [ ] **9.1-01** 🔍 ADR-017: Protobuf evolution, message types, subject strategy, compatibility mode. *Готово:* Accepted. (закрывает R-08)
- [ ] **9.1-02** 🔍 ADR-017: topic, ключ, partitions, retention для каждого топика. *Готово:* таблица. (закрывает R-08)
- [ ] **9.1-03** 🔍 ADR-018: Debezium, CDC, Apicurio, replay, recovery. *Готово:* Accepted. (закрывает R-08)
- [ ] **9.1-04** 🔍 ADR-018: политика очистки Outbox с учётом CDC и аудита. *Готово:* Accepted. (закрывает R-08)

### 9.2. Контракты событий

*Зависит от: 9.1 · задач: 10*

- [ ] **9.2-01** Ревизия `.proto` MVP по каталогу событий. *Готово:* у каждого event type есть контракт.
- [ ] **9.2-02** `.proto` для `user.activity`. *Готово:* round-trip тест.
- [ ] **9.2-03** `.proto` для `fraud.decision`. *Готово:* round-trip тест.
- [ ] **9.2-04** `.proto` для `notification.request`. *Готово:* round-trip тест.
- [ ] **9.2-05** 🔍 `buf lint` в CI. *Готово:* нарушение роняет job.
- [ ] **9.2-06** 🔍 `buf breaking` относительно `main`. *Готово:* переиспользование номера поля ловится.
- [ ] **9.2-07** Producer фактов `user.activity`. *Готово:* не блокирует запрос.
- [ ] **9.2-08** Producer `fraud.decision` через outbox. *Готово:* одна транзакция с решением.
- [ ] **9.2-09** Producer `notification.request` через outbox. *Готово:* стабильный `notificationId`.
- [ ] **9.2-10** Резерв нескольких мест → событие по каждой позиции с версией агрегата. *Готово:* тест.

### 9.3. Инфраструктура Kafka

*Зависит от: 9.2 · задач: 18*

- [ ] **9.3-01** Kafka в compose profile. *Готово:* health.
- [ ] **9.3-02** 🔍 PostgreSQL `wal_level=logical`. *Готово:* проверено.
- [ ] **9.3-03** 🔍 Publication только на outbox-таблицы, replication slot, отдельная роль. *Готово:* минимальные права.
- [ ] **9.3-04** Kafka Connect с Debezium PostgreSQL connector. *Готово:* `RUNNING`.
- [ ] **9.3-05** 🔍 Outbox Event Router SMT: topic, key, headers, `traceparent`. *Готово:* тест содержимого сообщения.
- [ ] **9.3-06** 🔍 Apicurio Registry, авторегистрация в prod выключена. *Готово:* незарегистрированная схема отклоняется.
- [ ] **9.3-07** Публикация схем из CI с проверкой совместимости. *Готово:* до rollout producer.
- [ ] **9.3-08** 🔍 Кэш схем у producer/consumer; без схемы новая версия не ready. *Готово:* тест.
- [ ] **9.3-09** Топик `catalog.event.v1`, ключ `eventId`. *Готово:* создан кодом.
- [ ] **9.3-10** Топик `booking.lifecycle.v1`, ключ `bookingId`. *Готово:* создан.
- [ ] **9.3-11** Топик `inventory.reservation.v1`, ключ RS `(eventId, seatId)`, GA `(eventId, ticketTypeId)`. *Готово:* тест ключа.
- [ ] **9.3-12** Топик `payment.lifecycle.v1`, ключ `paymentId`. *Готово:* создан.
- [ ] **9.3-13** Топик `ticket.lifecycle.v1`, ключ `ticketId`. *Готово:* создан.
- [ ] **9.3-14** Топик `user.activity.v1`, ключ `userId`. *Готово:* создан.
- [ ] **9.3-15** Топик `fraud.decision.v1`, ключ `userId/requestId`. *Готово:* создан.
- [ ] **9.3-16** Топик `notification.request.v1`, ключ `notificationId`. *Готово:* создан.
- [ ] **9.3-17** 🔍 Проверить, что Payment polling relay не изменён и работает при CDC. *Готово:* нет двойного эффекта.
- [ ] **9.3-18** Trace через Kafka headers. *Готово:* один trace.

### 9.4. Retention и recovery

*Зависит от: 9.3 · задач: 9*

- [ ] **9.4-01** 🔍 Job очистки Outbox с учётом confirmed LSN и аудита. *Готово:* не удаляет непрочитанное.
- [ ] **9.4-02** 🔍 Тест очистки при остановленном Connect. *Готово:* строки сохранены.
- [ ] **9.4-03** Алерт WAL retained bytes. *Готово:* тест.
- [ ] **9.4-04** Алерт replication slot lag. *Готово:* тест.
- [ ] **9.4-05** Алерт connector/task status. *Готово:* тест.
- [ ] **9.4-06** Алерт `outbox_oldest_event_age` 1 / 10 мин. *Готово:* тест.
- [ ] **9.4-07** Метрики consumer lag, ISR, under-replicated. *Готово:* панель.
- [ ] **9.4-08** 🔍 Runbook восстановления replication slot после failover. *Готово:* отрепетирован.
- [ ] **9.4-09** 🔍 Миграция схемы outbox при работающем CDC. *Готово:* без потерь.

### 9.5. Inbox, DLQ, replay

*Зависит от: 9.3 · задач: 11*

- [ ] **9.5-01** Общий шаблон consumer inbox (unique `eventId`, одна транзакция с эффектом). *Готово:* переиспользуется.
- [ ] **9.5-02** 🔍 Offset commit только после обработки. *Готово:* тест падения.
- [ ] **9.5-03** Классификатор: transient, downstream unavailable. *Готово:* ограниченный retry с backoff.
- [ ] **9.5-04** 🔍 Invalid payload → DLQ. *Готово:* тест.
- [ ] **9.5-05** 🔍 Неизвестная/несовместимая schema → quarantine. *Готово:* тест.
- [ ] **9.5-06** Permanent business rejection → событие отказа. *Готово:* нет бесконечного retry.
- [ ] **9.5-07** Локальная L1-инвалидация кэша каталога по Kafka. *Готово:* TTL остаётся страховкой.
- [ ] **9.5-08** 🔍 Replay: выбор события, проверка payload, версии схемы и состояния aggregate. *Готово:* тест.
- [ ] **9.5-09** 🔍 Scope `dlq:replay` и аудит инициатора и результата. *Готово:* без scope отказ.
- [ ] **9.5-10** 🔍 Лимит массового replay. *Готово:* превышение отклоняется.
- [ ] **9.5-11** Runbook DLQ replay. *Готово:* проверен.

### 9.6. Notification Worker

*Зависит от: 9.5 · задач: 13*

- [ ] **9.6-01** Приложение Spring Boot Notification Worker. *Готово:* стартует отдельно.
- [ ] **9.6-02** Миграции: шаблоны с версиями, настройки каналов, delivery log, inbox. *Готово:* своя схема.
- [ ] **9.6-03** Consumer `notification.request.v1`. *Готово:* идемпотентен.
- [ ] **9.6-04** Email adapter с тестовым sink. *Готово:* письмо получено.
- [ ] **9.6-05** Telegram adapter с fake-сервером. *Готово:* сообщение получено.
- [ ] **9.6-06** Выбор канала по настройкам пользователя. *Готово:* тест.
- [ ] **9.6-07** Retries с exponential backoff и jitter. *Готово:* тест расписания.
- [ ] **9.6-08** DLQ по каждому каналу. *Готово:* тест.
- [ ] **9.6-09** Ограничение частоты отправки. *Готово:* тест.
- [ ] **9.6-10** Provider idempotency, где есть. *Готово:* ключ передаётся.
- [ ] **9.6-11** 🔍 Сценарий «отправлено, но результат не сохранён». *Готово:* поведение описано и протестировано.
- [ ] **9.6-12** 🔍 В логах нет email и телефона. *Готово:* тест.
- [ ] **9.6-13** Получение контакта получателя по минимально необходимым данным. *Готово:* решение о PII записано в ADR-018.

### 9.7. Тесты CDC и деградации

*Зависит от: 9.4, 9.6 · задач: 5*

- [ ] **9.7-01** 🔍 Многократная доставка одному consumer → один эффект (сц. 10). *Готово:* тест.
- [ ] **9.7-02** 🔍 Остановка и восстановление Debezium без пропусков (сц. 12). *Готово:* сверка id.
- [ ] **9.7-03** 🔍 Покупка при остановленной Kafka, outbox копится (сц. 18). *Готово:* E2E.
- [ ] **9.7-04** Нагрузка на hot partition по горячему `eventId`. *Готово:* отчёт.
- [ ] **9.7-05** Остановленный Notification Worker не влияет на покупку. *Готово:* тест.

### Приёмка спринта

- [ ] Покупка завершается при остановленной Kafka.
- [ ] CDC восстанавливается без потери подтверждённых rows; retention и slot failover проверены.
- [ ] Replay безопасен, аудируем и ограничен.

---

## Release 1: Спринт 10 — Этап 6. Performance Protection

**Цель:** Измерить полные профили; Admission Control и Redis только по результатам.

### 10.1. Стенд и профили k6

*Зависит от: 9.7 · задач: 13*

- [ ] **10.1-01** Описать стенд: CPU/RAM, экземпляры, версии, DB config, pools. *Готово:* документ.
- [ ] **10.1-02** Генератор данных: каталог, events, seats, GA, bookings. *Готово:* воспроизводим.
- [ ] **10.1-03** Catalog Load ≥ 3 000 RPS, p99 ≤ 50 ms: warm cache. *Готово:* отчёт.
- [ ] **10.1-04** Catalog Load: cold cache. *Готово:* отчёт.
- [ ] **10.1-05** Booking/Checkout ≥ 100 RPS, p99 ≤ 500 ms. *Готово:* отчёт.
- [ ] **10.1-06** Checkout completion: время до терминального статуса отдельно. *Готово:* отчёт.
- [ ] **10.1-07** Профиль с отменами и idempotency retries. *Готово:* отчёт.
- [ ] **10.1-08** Ticket Validation ≥ 500 RPS, p99 ≤ 100 ms: распределённые ID. *Готово:* отчёт.
- [ ] **10.1-09** Ticket Validation: массовое повторное сканирование. *Готово:* 0 двойных успехов.
- [ ] **10.1-10** Payment/Webhook: повторы, duplicate, out-of-order. *Готово:* инварианты целы.
- [ ] **10.1-11** Payment: медленный/недоступный PSP и unknown capture. *Готово:* отчёт.
- [ ] **10.1-12** Повтор Inventory-профилей hot event и hot seat. *Готово:* сравнение с baseline.
- [ ] **10.1-13** Burst-профиль с ramp-up и peak concurrency. *Готово:* отчёт.

### 10.2. Анализ и ADR-019–020

*Зависит от: 10.1 · задач: 6*

- [ ] **10.2-01** Разобрать slow queries и индексы. *Готово:* каждое изменение с замером до/после.
- [ ] **10.2-02** Настроить HikariCP от общей ёмкости PostgreSQL. *Готово:* замер.
- [ ] **10.2-03** Проверить hot `event_id`, vacuum и bloat. *Готово:* отчёт.
- [ ] **10.2-04** Оценить Virtual Threads по замерам. *Готово:* решение записано.
- [ ] **10.2-05** 🔍 ADR-019: performance profile, admission control, overload policy. *Готово:* решение по числам. (закрывает R-01, R-08)
- [ ] **10.2-06** 🔍 ADR-020: Redis none/Sentinel/Cluster и degradation policy. *Готово:* решение по числам. (закрывает R-08)

### 10.3. Admission Control (только если подтверждено)

*Зависит от: 10.2 · задач: 7*

- [ ] **10.3-01** 🔍 Модель Admission Token: user, event, срок, session, число использований. *Готово:* Accepted в ADR-019. (закрывает R-01)
- [ ] **10.3-02** 🔍 Выдача токена с контролируемой скоростью по `eventId`. *Готово:* тест.
- [ ] **10.3-03** 🔍 Лимит активных checkout-сессий. *Готово:* тест.
- [ ] **10.3-04** 🔍 Проверка токена в `POST /bookings`. *Готово:* чужой и повторный отклоняются.
- [ ] **10.3-05** 🔍 Отказ в допуске, если лимит нельзя проверить. *Готово:* тест.
- [ ] **10.3-06** 🔍 Токен не резервирует билет и не обходит Inventory. *Готово:* тест.
- [ ] **10.3-07** Метрика времени ожидания Waiting Room. *Готово:* отдельно от latency API.

### 10.4. Redis (только если подтверждено)

*Зависит от: 10.2 · задач: 7*

- [ ] **10.4-01** Redis в compose profile. *Готово:* health.
- [ ] **10.4-02** Distributed rate limiting. *Готово:* тест на двух экземплярах.
- [ ] **10.4-03** L2 cache каталога с TTL. *Готово:* hit ratio измерен.
- [ ] **10.4-04** Оперативный blocklist с TTL; долговременная запись в PostgreSQL. *Готово:* тест после flush Redis.
- [ ] **10.4-05** Метрики latency, memory, evictions, hot keys. *Готово:* панель.
- [ ] **10.4-06** 🔍 Degradation по endpoint: нет неограниченного допуска на горячее событие. *Готово:* тест.
- [ ] **10.4-07** Если Cluster: ключи Lua в одном slot и замер концентрации. *Готово:* отчёт.

### 10.5. GA buckets (только при доказанном contention)

*Зависит от: 10.2 · задач: 4*

- [ ] **10.5-01** 🔍 Миграция `event_inventory_buckets`. *Готово:* сумма по buckets = счётчику.
- [ ] **10.5-02** 🔍 Алгоритм распределения и перебора buckets. *Готово:* нет ложного `SOLD_OUT`.
- [ ] **10.5-03** 🔍 Изменение квоты и release по buckets. *Готово:* инвариант сохраняется.
- [ ] **10.5-04** Сравнительный benchmark. *Готово:* измеримый выигрыш, иначе откат.

### 10.6. Деградация

*Зависит от: 10.3, 10.4, 10.5 · задач: 3*

- [ ] **10.6-01** Redis недоступен под нагрузкой. *Готово:* инварианты целы.
- [ ] **10.6-02** Burst при включённом Admission Control. *Готово:* overselling = 0.
- [ ] **10.6-03** Runbooks overload и Redis restore. *Готово:* проверены.

### Приёмка спринта

- [ ] Целевые профили измерены и задокументированы.
- [ ] Деградация Redis не ломает инварианты и не открывает неограниченный допуск.

---

## Advanced: Спринт 11 — Этап 7. Analytics & AI

**Цель:** Потоковая аналитика и безопасный AI-консьерж вне критического пути.

### 11.1. ADR-021

*Зависит от: 10.6 · задач: 2*

- [ ] **11.1-01** 🔍 ADR-021: проекции ClickHouse/AI, security, retention. *Готово:* Accepted. (закрывает R-08) (хвост: seq-validation OQ5)
- [ ] **11.1-02** 🔍 ADR-021: лимиты токенов, стоимости, latency, параллелизма. *Готово:* конкретные значения.

### 11.2. ClickHouse

*Зависит от: 11.1 · задач: 12*

- [ ] **11.2-01** ClickHouse в compose profile. *Готово:* health.
- [ ] **11.2-02** Схема сырых событий с дедупликацией по `eventId`. *Готово:* повтор не удваивает.
- [ ] **11.2-03** Consumer с пакетной записью. *Готово:* тест batch.
- [ ] **11.2-04** Views и reserve attempts. *Готово:* запрос.
- [ ] **11.2-05** Успешные резервы и conversion funnel. *Готово:* запрос.
- [ ] **11.2-06** Authorize/capture success rate. *Готово:* запрос.
- [ ] **11.2-07** Booking abandonment. *Готово:* запрос.
- [ ] **11.2-08** Ticket issuance delay и validation counts. *Готово:* запрос.
- [ ] **11.2-09** Fraud decisions. *Готово:* запрос.
- [ ] **11.2-10** Дашборды аналитики. *Готово:* открываются.
- [ ] **11.2-11** Перестроение проекции из доступной retention. *Готово:* проверено.
- [ ] **11.2-12** Метрики insert/query latency. *Готово:* панель.

### 11.3. Поисковый индекс

*Зависит от: 11.1 · задач: 8*

- [ ] **11.3-01** Расширение `pgvector` и схема AI module. *Готово:* миграция.
- [ ] **11.3-02** Таблицы `event_documents`, `event_chunks`, embeddings, `conversation_metadata`. *Готово:* миграции.
- [ ] **11.3-03** Асинхронная индексация из `catalog.event.v1`. *Готово:* идемпотентна.
- [ ] **11.3-04** Удаление/обновление при снятии и отмене события. *Готово:* тест.
- [ ] **11.3-05** Full-text поиск. *Готово:* тест.
- [ ] **11.3-06** Vector поиск. *Готово:* тест.
- [ ] **11.3-07** Hybrid ranking. *Готово:* набор контрольных запросов.
- [ ] **11.3-08** Команда полного перестроения индекса. *Готово:* проверена.

### 11.4. LLM и чат

*Зависит от: 11.3 · задач: 6*

- [ ] **11.4-01** Интерфейс LLM provider adapter и fake-реализация. *Готово:* тесты без внешнего API.
- [ ] **11.4-02** Подключить провайдера через Spring AI, ключ из secret store. *Готово:* smoke test.
- [ ] **11.4-03** SSE endpoint чата с аутентификацией. *Готово:* поток приходит.
- [ ] **11.4-04** Отмена генерации при разрыве соединения. *Готово:* тест.
- [ ] **11.4-05** 🔍 Лимиты токенов и стоимости на пользователя. *Готово:* тест превышения.
- [ ] **11.4-06** 🔍 Timeout и лимит параллелизма. *Готово:* тест.

### 11.5. Tool Gateway

*Зависит от: 11.4 · задач: 9*

- [ ] **11.5-01** 🔍 Gateway: allowlist, timeout, лимит, проверка прав на каждый вызов. *Готово:* неизвестный tool отклонён.
- [ ] **11.5-02** 🔍 Миграция и запись `tool_call_audit`. *Готово:* запись на каждый вызов.
- [ ] **11.5-03** 🔍 `userId/sub` только из security context. *Готово:* подмена в аргументах игнорируется.
- [ ] **11.5-04** Tool `searchEvents`. *Готово:* contract test.
- [ ] **11.5-05** Tool `getEventDetails`. *Готово:* contract test.
- [ ] **11.5-06** 🔍 Tool `checkAvailability` только через Inventory API. *Готово:* тест.
- [ ] **11.5-07** 🔍 Tool `createBookingDraft`: только параметры, без hold и оплаты. *Готово:* тест.
- [ ] **11.5-08** 🔍 Tool `getBookingStatus` с проверкой владельца. *Готово:* чужой недоступен.
- [ ] **11.5-09** 🔍 Описания событий помечены как недоверенные данные. *Готово:* защита от prompt injection.

### 11.6. Изоляция и безопасность

*Зависит от: 11.2, 11.5 · задач: 6*

- [ ] **11.6-01** 🔍 IDOR-тесты tools. *Готово:* отказ.
- [ ] **11.6-02** 🔍 Набор prompt-injection тестов. *Готово:* нет запрещённых действий.
- [ ] **11.6-03** 🔍 Тест утечек через tool arguments и контекст. *Готово:* нет секретов и платёжных данных.
- [ ] **11.6-04** Остановка ClickHouse не влияет на покупку. *Готово:* E2E.
- [ ] **11.6-05** Недоступность AI/LLM/pgvector не влияет на каталог и покупку. *Готово:* E2E.
- [ ] **11.6-06** (Опционально) Fraud analytics и решение об extraction Fraud. *Готово:* записано.

### Приёмка спринта

- [ ] AI работает через Inventory API без прямого доступа к БД и в рамках лимитов.
- [ ] Отказ AI/ClickHouse не затрагивает checkout.

---

## Advanced: Спринт 12 — Этап 8. Production HA & Extraction

**Цель:** Production-топология, отказоустойчивость, решение о выделении сервисов.

### 12.1. ADR-022 и go/no-go

*Зависит от: 11.6 · задач: 9*

- [ ] **12.1-01** 🔍 Зафиксировать ожидаемую пиковую нагрузку и целевые SLO. *Готово:* по каждому контексту.
- [ ] **12.1-02** 🔍 ADR-022: RPO/RTO и допустимая потеря транзакций для Inventory и Ledger. *Готово:* Accepted. (закрывает R-02, R-08)
- [ ] **12.1-03** 🔍 ADR-022: PostgreSQL failover и replication mode. *Готово:* Accepted. (закрывает R-02, R-08)
- [ ] **12.1-04** Cost model топологии. *Готово:* таблица. (закрывает R-08)
- [ ] **12.1-05** 🔍 Go/no-go по `inventory` на основе замеров. *Готово:* решение с цифрами. (закрывает R-08, R-10)
- [ ] **12.1-06** 🔍 Go/no-go по `payment`. *Готово:* решение. (закрывает R-08, R-10)
- [ ] **12.1-07** 🔍 Go/no-go по `ticketing`. *Готово:* решение. (закрывает R-08, R-10)
- [ ] **12.1-08** 🔍 Бизнес-решения до production rollout: PSP и scope будущих релизов. *Готово:* решение записано в risk register либо осознанно отложено с владельцем. (закрывает R-05, R-07)
- [ ] **12.1-09** Финальная ревизия risk register перед production rollout. *Готово:* все открытые записи закрыты или осознанно отложены с владельцем.

### 12.2. Extraction (только при «go», повторить на каждый сервис)

*Зависит от: 12.1 · задач: 8*

- [ ] **12.2-01** 🔍 ADR выделения: deployment, БД, identity, балансировка. *Готово:* Accepted. (закрывает R-08)
- [ ] **12.2-02** `.proto` контракты в `contracts/proto/<context>/v1/`. *Готово:* `buf lint/breaking`.
- [ ] **12.2-03** 🔍 gRPC/HTTP адаптер за существующим application contract. *Готово:* contract tests.
- [ ] **12.2-04** 🔍 Deadlines, классификация unknown outcome. *Готово:* fault-тест.
- [ ] **12.2-05** 🔍 mTLS и allowlist вызывающих. *Готово:* чужой сервис отклонён.
- [ ] **12.2-06** 🔍 Отдельная БД: expand, копирование, сверка. *Готово:* расхождений 0.
- [ ] **12.2-07** 🔍 Переключение трафика и план отката. *Готово:* отрепетированы.
- [ ] **12.2-08** Health, SLO и дашборд нового сервиса. *Готово:* работают.

### 12.3. Kubernetes и Helm

*Зависит от: 12.1 · задач: 9*

- [ ] **12.3-01** Helm chart API. *Готово:* деплой в тестовый кластер.
- [ ] **12.3-02** Helm chart Worker. *Готово:* деплой.
- [ ] **12.3-03** Отдельный migration job. *Готово:* выполняется до rollout.
- [ ] **12.3-04** Readiness/liveness probes. *Готово:* тест.
- [ ] **12.3-05** Graceful shutdown при rolling update. *Готово:* нет потерянных операций.
- [ ] **12.3-06** Resource requests/limits. *Готово:* заданы по замерам.
- [ ] **12.3-07** 🔍 Network policies. *Готово:* внутренние порты недоступны извне.
- [ ] **12.3-08** 🔍 KMS/secret manager. *Готово:* секретов в манифестах нет.
- [ ] **12.3-09** TLS на ingress. *Готово:* проверено.

### 12.4. HA data layer

*Зависит от: 12.3 · задач: 7*

- [ ] **12.4-01** 🔍 PostgreSQL Primary/Standby. *Готово:* репликация и lag мониторятся.
- [ ] **12.4-02** 🔍 PITR в HA-окружении. *Готово:* restore проверен.
- [ ] **12.4-03** 🔍 Temporal HA persistence. *Готово:* отказ узла переживается.
- [ ] **12.4-04** 🔍 Kafka: 3 брокера, replication factor, `min.insync.replicas`. *Готово:* остановка одного без потерь.
- [ ] **12.4-05** Debezium distributed mode. *Готово:* failover worker.
- [ ] **12.4-06** Redis HA, если Redis введён. *Готово:* failover.
- [ ] **12.4-07** ClickHouse replication, только если нужна по нагрузке. *Готово:* решение записано.

### 12.5. DR и chaos

*Зависит от: 12.4 · задач: 9*

- [ ] **12.5-01** 🔍 Failover PostgreSQL. *Готово:* RPO/RTO измерены.
- [ ] **12.5-02** 🔍 Failback PostgreSQL. *Готово:* проверен.
- [ ] **12.5-03** 🔍 Восстановление replication slot после failover. *Готово:* без потерь.
- [ ] **12.5-04** Остановка брокера. *Готово:* инварианты целы.
- [ ] **12.5-05** Остановка Connect. *Готово:* догоняет.
- [ ] **12.5-06** Остановка Temporal. *Готово:* Workflow продолжаются.
- [ ] **12.5-07** 🔍 Ротация QR-ключей в HA. *Готово:* старые билеты валидны.
- [ ] **12.5-08** Сверить измеренные RPO/RTO и стоимость с целями. *Готово:* отчёт.
- [ ] **12.5-09** Обновить runbooks и SLO-дашборды. *Готово:* по каждому учению.

### Приёмка спринта

- [ ] Решение по extraction обосновано измерениями и cost model.
- [ ] Все controlled failure scenarios пройдены; инварианты сохраняются.
- [ ] Измеренные RPO/RTO и стоимость подтверждены.
