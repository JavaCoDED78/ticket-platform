<!-- Conventions: living document for Sprint 1 diagram task 1.3-03 (docs/plan/superpowers/sprint1_agent_tasks.md lines 389-417). Every node and relationship cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Mermaid edge labels use the compact citation form §x.y LN; prose and tables use the full form §x.y (line N). Verbatim «…» quotes reproduce the cited spec or brief text character-by-character, including inline-code backticks; a terminal sentence punctuation mark (period, colon, semicolon) may be omitted at the end of a quote. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: module/component-level dependencies of the six business modules (catalog, inventory, booking, payment, ticketing, operations) plus the Worker-level relay wiring; this document complements docs/diagrams/c4-container.md (task 1.3-02), which explicitly defers module dependencies to task 1.3-03 (docs/diagrams/c4-container.md line 1). Deliberately out of scope: later-release infrastructure (Redis, Kafka, ClickHouse — §1.4 lines 94-95; §12.2 lines 1664-1666), fraud internals beyond the dashed sub-node (task 1.3-06), sync/async classification of edges (task 1.3-04), operations boundary details (task 1.3-07), databases/Temporal/external systems (container level — docs/diagrams/c4-container.md). Diagram-local ambiguities go to the Open Questions section at the bottom, not inline; project-level risks are registered in docs/architecture/risks.md. -->

# Module Dependency Diagram (Six Modules)

This document implements Sprint 1 task 1.3-03 (docs/plan/superpowers/sprint1_agent_tasks.md lines 389-417; docs/plan/sprints_v2_14.md line 84): it shows the dependencies of the six business modules — catalog, inventory, booking, payment, ticketing, operations — pointing only through public module APIs, with the return path of the Payment result to Booking drawn separately as Worker-level relay wiring. Done-when criteria, verbatim: «в графе нет циклов, нет `payment → booking`» and «Граф без циклов; у каждой стрелки указана причина» (docs/plan/superpowers/sprint1_agent_tasks.md lines 410-411; docs/plan/sprints_v2_14.md line 84). The diagram relies on docs/spec/v2_14.md sections §2.1 (module boundaries and dependency rules), §2.2 (data ownership), §2.4 (delivery semantics), §2.5 (critical path, relay, fraud placement), §3.5.1 (durable booking creation and workflow_command_outbox), §3.8 (fraud as an internal component of Booking), §3.12 (reconciliation and the operations module), §6.8 (data access rules), §7.1 (synchronous interfaces — the authoritative caller→owner map), §8.4 (audit), §13 (repository architecture and dependency rules), §14.1 (runtime roles) and §16 (ADR table). Scope boundaries — deliberately NOT drawn here: later-release infrastructure (Redis, Kafka, ClickHouse — §1.4 lines 94-95; §12.2 lines 1664-1666); fraud internals beyond the dashed sub-node (boundary formalization is task 1.3-06); sync/async classification of edges (task 1.3-04 builds the caller→owner→operations table); operations boundary details (task 1.3-07); databases, Temporal and external systems (container level — docs/diagrams/c4-container.md, task 1.3-02).

```mermaid
flowchart TB
    subgraph MODULES["Modules — Modular Monolith: six modules, each with its own schema and public API (§2.1, §13)"]
        subgraph BOOKING["booking"]
            booking["booking"]
            fraud["fraud<br/>Rule Engine: internal interface,<br/>own schema"]
            booking -.->|"internal interface call<br/>(§3.8 L633)"| fraud
        end
        catalog["catalog"]
        inventory["inventory"]
        payment["payment"]
        ticketing["ticketing"]
        operations["operations<br/>read/admin orchestrator (§3.12 L740)"]
    end

    api["API Application<br/>external REST edge layer (§13 L1691)"]
    worker["Worker Application<br/>Temporal Workers, Command Dispatcher,<br/>relay host (§13 L1692)"]
    relay["Relay<br/>Worker wiring component —<br/>not a module, not a code dependency (§2.5 L189)"]

    %% --- Module code dependencies (solid; public APIs only; acyclic) ---
    catalog -->|"publication, quotas, prices, sales closing<br/>(§7.1 L1173)"| inventory
    booking -->|"hold, allocate, sold, release, availability<br/>(§7.1 L1170)"| inventory
    booking -->|"authorize/capture/void/refund/status<br/>(§7.1 L1171)"| payment
    booking -->|"issue/cancel/lookup<br/>(§7.1 L1172)"| ticketing
    operations -->|"reconciliation cases stuck in PUBLISHING/cancel;<br/>audit: prices/quotas, publication/cancel<br/>(§3.12 L756; §8.4 L1372-1373)"| catalog
    operations -->|"stale ALLOCATED; expired HELD not released<br/>(§3.12 L748-749)"| inventory
    operations -->|"booking created but hold incomplete;<br/>user block/unblock<br/>(§3.12 L744; §8.4 L1374)"| booking
    operations -->|"captured-but-incomplete, unknown status, ledger discrepancy,<br/>unexecuted VOID/REFUND; refund audit<br/>(§3.12 L746-747, L753, L755; §8.4 L1377)"| payment
    operations -->|"SOLD without ticket; ticket/booking mismatch;<br/>issuance/cancel/validation audit<br/>(§3.12 L750-751; §8.4 L1378)"| ticketing

    %% --- Application wiring to module public APIs (context) ---
    api -->|"REST adapter: event search and management<br/>(§7.1 L1165)"| catalog
    api -->|"REST adapter: checkout, status, cancel<br/>(§7.1 L1166)"| booking
    api -->|"REST adapter: allowed read/organizer operations<br/>(§7.1 L1167)"| inventory
    api -->|"REST adapter: ticket validation<br/>(§7.1 L1168)"| ticketing
    api -->|"PSP webhook adapter: verification and durable save<br/>(§7.1 L1169)"| payment
    worker -->|"hosts Booking Workflow and Activities<br/>(§2.5 L180; §13 L1765)"| booking
    worker -->|"Activity adapters call Inventory public API<br/>(§13 L1765)"| inventory
    worker -->|"Activity adapters call Payment public API<br/>(§13 L1765)"| payment
    worker -->|"Activity adapters call Ticketing public API<br/>(§13 L1765)"| ticketing

    %% --- Relay: two-hop Payment-result wiring in the Worker (dashed; NOT module edges) ---
    payment -.->|"wiring, not code dependency: relay polls Payment outbox_events<br/>(§2.5 L184-185, L189)"| relay
    relay -.->|"wiring, not code dependency: event to Booking input adapter;<br/>PAYMENT_RESULT into workflow_command_outbox<br/>(§2.5 L185-186, L189)"| booking

    classDef moduleDef fill:#e8f0fe,stroke:#3b6fd4,color:#1a2b4c;
    classDef internalDef fill:#ffffff,stroke:#3b6fd4,stroke-dasharray:5 5,color:#1a2b4c;
    classDef appDef fill:#fef7e0,stroke:#c79a00,color:#4a3a00;
    classDef wiringDef fill:#fce8e6,stroke:#c5221f,stroke-dasharray:5 5,color:#5c0f0e;
    class catalog,inventory,booking,payment,ticketing,operations moduleDef;
    class fraud internalDef;
    class api,worker appDef;
    class relay wiringDef;
    style MODULES fill:#f8f9fa,stroke:#9aa0a6;
    style BOOKING fill:#ffffff,stroke:#3b6fd4;
```

*Footnotes:*

- *No inventory→catalog edge is drawn. Inventory owns «Действующие offer и статус продаж» as a «версионированная проекция Catalog» (§2.2, line 132), but the projection is populated by Catalog→Inventory commands (§7.1, line 1173), not by Inventory calling Catalog; cross-module references are stored as IDs and validated via the owner's public contract (§2.1, line 115). Data ownership and code dependency are different things — the graph shows code dependencies only.*
- *The Relay node is a wiring component of the Worker application, not a module and not a module-to-module edge: «Relay связывает модули на уровне wiring приложения Worker» (§2.5, line 189). The dashed payment→relay→booking path is the two-hop delivery of the Payment result (§2.5, lines 184-186); the solid graph deliberately contains no payment-to-booking edge, because «Результат Payment возвращается в Booking без обратной зависимости `Payment → Booking`» (§2.5, line 182).*
- *Caller nuance for booking→inventory / booking→payment / booking→ticketing: §7.1 names the caller as «Booking Workflow» (lines 1170-1172). The code dependency belongs to the booking module — «booking/ # Workflow orchestration + Fraud rules» (§13, line 1696) — and executes as Activities inside the Worker application: «Temporal Worker обращается к тем же интерфейсам» (§2.5, line 180); «Worker application зависит от публичных API и Workflow/Activity adapters» (§13, line 1765); Workflow code does not access JPA directly and transactions open inside Activities (§13, line 1760; §6.8, line 1140). The edge is drawn at module granularity; the runtime host is the Worker.*
- *PSP webhook adapter placement: §13 (line 1760) allows the REST adapter either in the corresponding module or in the API application; §3.6.3 does not fix the location. The diagram follows the c4-container.md reading — webhook reception at the API Application, edge API→payment (§7.1, line 1169) — see Open Questions 2.*
- *The fraud sub-node marks the internal component only; its interface, schema and boundary formalization is task 1.3-06 (§3.8, line 633).*
- *The per-module enumeration of Worker→module edges is a diagram choice (Open Questions 3): §13 (line 1765) states the Worker dependency on public APIs without enumerating modules.*

## Nodes

The six modules are grouped as the Modular Monolith module set (§2.1, line 107; §13, line 1686); API Application, Worker Application and Relay are context nodes outside the module boundary. All rows are [SPECIFIED] unless marked otherwise.

| Element | Type | What it is | Spec evidence |
| --- | --- | --- | --- |
| catalog | Module | Catalog bounded context: events, venues, publication prices; owns its schema; interacts only through its public api/ package | §2.1 (lines 107, 109, 113); §2.2 (line 130); §13 (lines 1694, 1751) |
| inventory | Module | Inventory: owner of seat status and quota; holds the versioned projection of Catalog offers («Действующие offer и статус продаж»); owns its schema | §2.1 (lines 107, 109); §2.2 (lines 131-132); §13 (line 1695) |
| booking | Module | Booking: owner of order state and client checkout; hosts Workflow orchestration and the fraud Rule Engine; owns its schema (plus a separate fraud schema) | §2.1 (lines 107, 109); §2.2 (line 133); §3.8 (line 633); §13 (line 1696) |
| fraud | Internal component (dashed sub-node inside the booking boundary) | MVP Rule Engine without ML: an internal component of Booking behind a separate interface and separate data schema; decisions ALLOW/REVIEW/DENY; hard timeout with explicit policy | §3.8 (lines 633, 645-647); §2.5 (line 193); §13 (line 1696). Boundary formalization: task 1.3-06 |
| payment | Module | Payment: payment attempts, PSP operations and financial postings (Ledger); PSP adapter; owns its schema and its outbox_events | §2.2 (line 134); §2.5 (line 184); §13 (line 1697) |
| ticketing | Module | Ticketing: owner of issued tickets and the fact of use; owns its schema | §2.2 (line 135); §13 (line 1698) |
| operations | Module | Operations: read/admin orchestrator only — authorization, audit, four-eyes control; Admin API / reconciliation case views; calls owner-module commands via their public APIs and never modifies foreign tables | §3.12 (lines 740, 758, 770); §13 (line 1699) |
| API Application | Application (context node) | Deployable external REST API: edge layer, security, runtime wiring (applications/ticket-platform-api); depends on public module APIs but not on repositories/entities; does not own domain tables | §2.1 (line 107); §13 (lines 1691, 1764); §6.8 (line 1131); §14.1 (line 1843) |
| Worker Application | Application (context node) | Separate Temporal Worker runtime process: Temporal Workers, Command Dispatcher, Payment-event relay host, webhook inbox handler, reconciliation jobs (applications/ticket-platform-worker); depends on public APIs and Workflow/Activity adapters | §2.1 (line 107); §2.5 (line 180); §13 (lines 1692, 1765); §14.1 (line 1844) |
| Relay | Wiring component (context node; not a module) | Polling relay inside the Worker application wiring: reads Payment outbox_events and passes the event to Booking's input adapter; mandatory at MVP, not migrated to Kafka after CDC | §2.5 (lines 184-186, 189); §13 (line 1692) |

## Relationships

Every arrow in the mermaid block above has exactly one row here, and vice versa — 21 rows for 21 arrows: 9 module code dependencies, 1 internal booking→fraud call (dashed), 5 API-application edges, 4 Worker-application edges, 2 dashed relay-wiring hops. Solid edges are module code dependencies (through public APIs only) and application→module API dependencies; dashed edges are the internal booking→fraud call and the relay wiring, which §2.5 (line 189) places at the wiring level of the Worker application (drawn as not a module code dependency; see Open Questions 4).

| From | To | What the connection does | Reason/citation | Status |
| --- | --- | --- | --- | --- |
| catalog | inventory | Solid. Catalog sends publication, quota, price and sales-closing commands to Inventory's public API; this is also the path that populates Inventory's versioned offer projection | §7.1 (line 1173): Catalog → Inventory — publication, quotas, prices, sales closing; projection ownership §2.2 (line 132) | [SPECIFIED] |
| booking | inventory | Solid. Booking Workflow — booking-module code executed as Activities inside the Worker — calls Inventory's public API: hold, allocate, sold, release, availability | §7.1 (line 1170); caller nuance: §13 (line 1696), §13 (line 1765), §2.5 (line 180), §6.8 (line 1140) | [SPECIFIED] |
| booking | payment | Solid. Same caller nuance: authorize/capture/void/refund/status against Payment's public API; PSP network calls execute in Activities, never inside a DB transaction | §7.1 (line 1171); §13 (lines 1696, 1765); §2.5 (line 180); §2.1 (line 119); §6.8 (line 1139) | [SPECIFIED] |
| booking | ticketing | Solid. Same caller nuance: issue/cancel/lookup against Ticketing's public API | §7.1 (line 1172); §13 (lines 1696, 1765); §2.5 (line 180) | [SPECIFIED] |
| operations | catalog | Solid. Admin/reconciliation commands to Catalog's public API: recover events stuck in PUBLISHING or cancel; audit of price/quota changes and publication/cancel actions | Generic rule: read/admin orchestrator calling owner-module commands via public APIs — §3.12 (line 740); Admin API → Reconciliation via data owners — §7.1 (line 1174); check «мероприятие застряло в `PUBLISHING` или отмене» — §3.12 (line 756); audit items «изменения цен и квот», «публикация и отмена мероприятий» — §8.4 (lines 1372-1373). Per-module fan-out is derived — Open Questions 1 | [PROPOSED] |
| operations | inventory | Solid. Reconciliation commands via Inventory's public API: Inventory ALLOCATED too long, expired HELD not released (safe release only) | §3.12 (lines 740, 748-749); §7.1 (line 1174). Fan-out derived — Open Questions 1 | [PROPOSED] |
| operations | booking | Solid. Admin/reconciliation commands via Booking's public API: booking created but hold incomplete/not found; user block/unblock actions | §3.12 (lines 740, 744); §8.4 (line 1374): «блокировки и разблокировки пользователей»; §7.1 (line 1174). Fan-out derived — Open Questions 1 | [PROPOSED] |
| operations | payment | Solid. Reconciliation/financial-admin commands via Payment's public API: Payment captured but Booking incomplete; unknown Payment/operation status; Ledger or PSP settlement discrepancy; unexecuted VOID/REFUND intent; refund and financial-corrections audit; four-eyes for manual financial corrections | §3.12 (lines 740, 746-747, 753, 755, 770); §8.4 (line 1377): «возвраты и финансовые корректировки»; §7.1 (line 1174). Fan-out derived — Open Questions 1 | [PROPOSED] |
| operations | ticketing | Solid. Admin/reconciliation commands via Ticketing's public API: SOLD inventory without an issued ticket; ticket issued with mismatched Booking/Payment; audit of issuance, cancel and use of tickets | §3.12 (lines 740, 750-751); §8.4 (line 1378): «выпуск, отмена и использование билетов»; §7.1 (line 1174). Fan-out derived — Open Questions 1 | [PROPOSED] |
| booking | fraud | Dashed, internal. Booking Workflow calls the fraud Rule Engine through its separate internal interface; fraud is not a separate module at MVP | «MVP реализует Rule Engine без ML как внутренний модуль Booking за отдельным интерфейсом и отдельной схемой данных» — §3.8 (line 633); decisions ALLOW/REVIEW/DENY — §3.8 (lines 645-647); §2.5 (line 193); §13 (line 1696) | [SPECIFIED] |
| api | catalog | Solid (context). REST adapter: event search and catalog management | §7.1 (line 1165); API application depends on public module APIs — §13 (line 1764) | [SPECIFIED] |
| api | booking | Solid (context). REST adapter: checkout, status, cancel; durable commands are recorded in the booking transaction, never sent as a direct Signal from the REST handler | §7.1 (line 1166); §13 (line 1764); §3.5.1 (line 456) | [SPECIFIED] |
| api | inventory | Solid (context). REST adapter: only allowed read/organizer operations; reserve is executed by Booking Workflow, not by the REST adapter | §7.1 (line 1167); §13 (line 1764) | [SPECIFIED] |
| api | ticketing | Solid (context). REST adapter: ticket validation | §7.1 (line 1168); §13 (line 1764) | [SPECIFIED] |
| api | payment | Solid (context). PSP webhook adapter: signature verification and durable save into provider_webhook_inbox; 2xx returned only after the durable save | §7.1 (line 1169): PSP webhook adapter → Payment, verification and durable save; §3.6.3 (lines 567-571); placement nuance §13 (line 1760) — Open Questions 2 | [SPECIFIED] |
| worker | booking | Solid (context). Worker hosts the Booking Workflow definitions and Activities (workflowId = bookingId) and depends on the booking public API | §13 (line 1765); §2.5 (line 180); §3.5.1 (line 446); Worker duties — §14.1 (line 1844) | [SPECIFIED] |
| worker | inventory | Solid (context). Activity adapters call Inventory's public API on behalf of the Booking Workflow | §13 (line 1765) (generic rule); per-module enumeration derived from §7.1 (line 1170) + §2.5 (line 180) — granularity is Open Questions 3 | [SPECIFIED] |
| worker | payment | Solid (context). Activity adapters call Payment's public API (authorize/capture/void/refund/status execution paths; PSP calls inside Activities, never inside a DB transaction) | §13 (line 1765); §7.1 (line 1171); §6.8 (lines 1139-1140) — enumeration is Open Questions 3 | [SPECIFIED] |
| worker | ticketing | Solid (context). Activity adapters call Ticketing's public API | §13 (line 1765); §7.1 (line 1172) — enumeration is Open Questions 3 | [SPECIFIED] |
| payment | relay | Dashed (wiring, not a code dependency). Polling relay in the Worker reads Payment's outbox_events — written in the same transaction as the Payment state change — and prepares to hand the event to Booking | «Relay связывает модули на уровне wiring приложения Worker» — §2.5 (lines 184-185, 189); outbox written in one transaction with the business change — §6.8 (line 1152); at-least-once + idempotent consumers — §2.4 (line 168) | [SPECIFIED] |
| relay | booking | Dashed (wiring, not a code dependency). Relay passes the event to Booking's input adapter; Booking idempotently (inbox by eventId) records the PAYMENT_RESULT command into workflow_command_outbox; the Command Dispatcher later sends the Signal to the Workflow | §2.5 (lines 185-186, 189); §3.5.1 (line 456): workflow_command_outbox is the single durable command channel including PAYMENT_RESULT, direct Signal from a REST handler forbidden; idempotent inbox — §2.4 (line 168) | [SPECIFIED] |

## Architectural invariants (spec-derived; the graph must not distort them)

- **Public APIs only.** Modules interact through an application facade/port with DTO/command/result, never through another module's repository; direct read/write of another module's tables and cross-module SQL JOINs are forbidden; cross-schema FK constraints are forbidden; shared JPA entities and shared business services are forbidden (§2.1, lines 113-117; §7.1, line 1161; §13, line 1766).
- **Acyclic module dependencies, ArchUnit-checked.** Dependencies point to public module APIs; cyclic dependencies are forbidden and checked by ArchUnit (§2.1, line 118; §13, line 1767). The solid module subgraph is acyclic — a valid topological order is: operations, catalog, booking, fraud, inventory, payment, ticketing.
- **No reverse Payment→Booking dependency.** The Payment result returns to Booking without a reverse code dependency (§2.5, line 182): outbox event → polling relay → Booking input adapter → idempotent inbox → workflow_command_outbox → Signal (§2.5, lines 184-187; §3.5.1, line 456). The graph contains no solid payment-to-booking edge; the dashed relay path is wiring, not code dependency (§2.5, line 189).
- **At-least-once + idempotent consumers.** «Для Outbox relay, Kafka и CDC используется модель at-least-once. Каждый consumer обязан быть идемпотентным» (§2.4, line 168); Booking deduplicates by eventId (§2.5, line 186); no cross-system exactly-once claims (§2.4, line 170).
- **operations never touches foreign tables.** Read/admin orchestrator only; commands via owner-module public APIs; «Reconciliation не переписывает чужие таблицы и не исправляет данные прямым SQL» (§3.12, lines 740, 758); operators work through a protected Admin API with admin:operations scope, reason + audit trail, four-eyes control for manual financial corrections, and manual retry reuses the original operation ID (§3.12, line 770).
- **Applications depend on public APIs, not on persistence.** The API application depends on public module APIs but not on repositories/entities; the Worker application depends on public APIs and Workflow/Activity adapters (§13, lines 1764-1765); API/Worker applications do not own domain tables (§6.8, line 1131); JPA entities do not leave the module (§13, line 1769).
- **Local transaction boundaries.** A module transaction must not cover a network call, a PSP call or long work of another module (§2.1, lines 119-120); external HTTP/gRPC calls and PSP requests are not executed inside a DB transaction; Workflow code does not access the DB — transactions open inside Activities through application services (§6.8, lines 1139-1140).
- **Cross-module references are IDs.** Stored as IDs and validated via the owner's public contract (§2.1, line 115).
- **fraud stays inside booking at MVP.** «MVP реализует Rule Engine без ML как внутренний модуль Booking за отдельным интерфейсом и отдельной схемой данных» (§3.8, line 633); hard timeout with an explicit ALLOW/REVIEW/DENY policy (§2.5, line 193; §3.8, lines 645-647); extraction only after proven need, via ADR (§2.1, line 122; §13, line 1772).
- **Critical path context.** «Client → API Application → Booking Workflow → Inventory → Payment → Inventory confirmation → Ticketing» (§2.5, line 178); Kafka is not required to complete a purchase (§2.5, line 180); the relay path is mandatory at MVP and is not migrated to Kafka after CDC (§2.5, line 189).
- **Extraction requires ADR; no empty future modules.** Module extraction is formalized by ADR and does not change domain invariants (§2.1, line 122; §13, line 1772); the module set contains no empty modules for the future (§13, line 1686).

## Open Questions

This task found no project-level gap: docs/architecture/risks.md (entries R-01..R-13) was reviewed and left unchanged; all ambiguities below are diagram-local.

1. **[PROPOSED] Per-module operations fan-out.** §3.12 (line 740) and §7.1 (line 1174) fix the generic rule — operations is a read/admin orchestrator that calls owner-module commands through their public APIs — but the per-module reason mapping (which §3.12 checks and §8.4 audit items drive each of the five edges) is a derivation from those lists, not an enumerated spec table. Gate: ADR-016 «Admin API, reconciliation cases, audit и four-eyes control» (§16, line 2136; sprint plan line 1012, task 8.1-01; admin operations contract — sprint plan line 1058, task 8.4-01) or developer acceptance of this document.
2. **[PROPOSED] PSP webhook adapter placement.** §13 (line 1760) allows the REST adapter either in the payment module or in the API application; §3.6.3 (lines 565-577) does not fix the location. The diagram follows the c4-container.md reading (webhook reception at the API Application; edge API→payment, §7.1, line 1169). The edge direction holds under either placement — the API application depends on the payment public API for webhook handling (§13, line 1764) — so only the code placement is open. Gate: developer acceptance of this document; ADR-014 «Webhook inbox, PSP operation state и reconciliation» (§16, line 2134; sprint plan line 599, task 5.1-03) when accepted.
3. **[PROPOSED] Worker→module edge granularity.** §13 (line 1765) states the Worker dependency on public APIs without enumerating modules; the diagram draws per-module edges to booking, inventory, payment and ticketing — the modules the Workflow/Activity path touches (§7.1, lines 1170-1172; §2.5, line 180). An aggregated single edge (Worker → module set) is an acceptable alternative. Gate: developer acceptance of this document; ADR-003 «Modular Monolith, API/Worker runtime roles и criteria для extraction» (§16, line 2123; sprint plan line 132, task 1.6-03) when accepted.
4. **[PROPOSED] Acyclicity criterion vs dashed relay wiring.** The done-when criterion «в графе нет циклов» (docs/plan/superpowers/sprint1_agent_tasks.md, line 410) is read here as: no cycles in the module code-dependency graph (solid edges) — exactly what §2.1 (line 118) and §13 (line 1767) forbid and ArchUnit checks. The dashed relay edges carry the label "wiring, not code dependency" — the diagram's reading of §2.5 (line 189) («Relay связывает модули на уровне wiring приложения Worker»), recorded as [PROPOSED] in this Open Question; the edges intentionally close a runtime data-flow loop: the booking→payment command path and the payment→relay→booking result path together form the request/result loop the spec mandates (§2.5, lines 182-187). A strictly literal reading that includes wiring edges would make the criterion unsatisfiable while also showing the relay, which the same task requires («Отдельно показать relay: связь payment и booking собирается в Worker», docs/plan/superpowers/sprint1_agent_tasks.md, line 402). Resolution recorded here; Gate: developer acceptance of this document; ADR-010 «Booking Workflow, command outbox, relay, signals, cancellation arbitration и versioning» (§16, line 2130; sprint plan line 532, task 4.8-01) when accepted.
5. **Replenishment rule (restated from sibling convention).** New ambiguities found by later tasks are appended to this section, each with a named gate; project-level risks and deviations are registered in docs/architecture/risks.md.
