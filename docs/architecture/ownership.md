<!-- Conventions: living document for Sprint 1 task 1.3-05 (docs/plan/superpowers/sprint1_agent_tasks.md lines 448-479; docs/plan/sprints_v2_14.md line 86). Every row and claim cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Verbatim «…» quotes reproduce the cited spec or brief text character-by-character, including inline-code backticks; a terminal sentence punctuation mark (period, colon, semicolon) may be omitted at the end of a quote — this normalization is intentional, so reviewers should not re-flag allowed terminal-punctuation drops. Phrases coined by this document never go inside «…»; they use straight quotes and are attributed to this document. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate: a sprint task, an ADR, or developer acceptance of this document). Scope: the §2.2 source-of-truth table and the §6.1–§6.6 table inventory (43 table rows, one row per spec-listed table). Deliberately out of scope: §6.7 AI DB tables (outside the brief's 6.1–6.6 range; §2.2 AI row is noted as out of scope), fraud internals (task 1.3-06), operations boundary details (task 1.3-07), caller→owner interfaces (docs/architecture/modules.md, task 1.3-04). The booking inbox required by §2.5/§7.5 is NOT in the §6.3 list and is therefore NOT counted in the 43; variant A (`booking_inbox` in the booking schema) was accepted by the developer for task 1.3-05 and is documented separately in "Accepted addition: booking inbox (variant A, pending ADR-010)". PostgreSQL schema names are [PROPOSED] (gate: ADR-001). Document-local ambiguities go to the Open Questions section at the bottom; project-level gaps are registered in docs/architecture/risks.md (R-14 — accepted, pending ADR-010). -->

# Data Ownership Table (Spec §2.2 and §6.1–§6.6)

This document implements Sprint 1 task 1.3-05 (docs/plan/superpowers/sprint1_agent_tasks.md lines 448-479; docs/plan/sprints_v2_14.md line 86): it transfers the §2.2 source-of-truth table and the §6.1–§6.6 table inventory into `docs/architecture/ownership.md`. Done-when criteria, verbatim: «у каждой таблицы один владелец» and «Каждая таблица из 6.1–6.6 встречается ровно один раз» (docs/plan/superpowers/sprint1_agent_tasks.md lines 472-473; docs/plan/sprints_v2_14.md line 86).

Spec sections relied upon: §2.1 (lines 105-124, module ownership rules), §2.2 (lines 126-142, source-of-truth table), §2.3 (lines 144-164, consistency), §2.5 (lines 174-196, relay and inbox), §6.1–§6.6 (lines 1017-1099, table inventory), §6.7.1 (lines 1111-1127, idempotency and reconciliation-case storage), §6.8 (lines 1129-1153, data access), §7.2 (lines 1201-1231, outbox), §7.5 (lines 1283-1292, inbox). Supporting sections: §3.12 (lines 738-772, reconciliation cases), §3.8 (lines 629-652, fraud placement), §13 (lines 1684-1772, repository layout).

Schema names: the spec names the stores inconsistently — «Catalog DB» (§6.1, line 1017), «Inventory schema» (§6.2, line 1031), «Booking schema» (§6.3, line 1052), «Payment schema» (§6.4, line 1066), «Ticketing schema» (§6.5, line 1082), «Fraud DB» (§6.6, line 1092). This document uses the normalized lowercase names `catalog`, `inventory`, `booking`, `payment`, `ticketing`, `fraud` — [PROPOSED], gate: ADR-001 «Source of truth, module ownership и схема PostgreSQL на MVP» (§16, line 2121; sprint plan line 127, task 1.6-01). The `outbox_events` table appears once per schema (5 rows total); uniqueness is judged on the qualified `schema.table` name, not the bare table name.

Counting rule: the main table below has exactly 43 rows — §6.1: 9, §6.2: 9, §6.3: 7, §6.4: 9, §6.5: 5, §6.6: 4. Every §6.1–§6.6 table appears exactly once. The accepted `booking_inbox` (§2.5/§7.5, variant A) is deliberately excluded from this count until the §6.3 amendment in ADR-010; see "Accepted addition: booking inbox (variant A, pending ADR-010)".

## Ownership table (§6.1–§6.6, 43 rows)

| # | Table (`schema.table`) | Module (owner) | Schema | Source of truth? | Spec evidence |
| --- | --- | --- | --- | --- | --- |
| 1 | `catalog.events` | catalog | `catalog` | Yes | [SPECIFIED] §6.1 (line 1019) |
| 2 | `catalog.venues` | catalog | `catalog` | Yes | [SPECIFIED] §6.1 (line 1020) |
| 3 | `catalog.event_venue_config` | catalog | `catalog` | Yes | [SPECIFIED] §6.1 (line 1021) |
| 4 | `catalog.seating_sections` | catalog | `catalog` | Yes | [SPECIFIED] §6.1 (line 1022) |
| 5 | `catalog.seating_rows` | catalog | `catalog` | Yes | [SPECIFIED] §6.1 (line 1023) |
| 6 | `catalog.seats_catalog` | catalog | `catalog` | Yes | [SPECIFIED] §6.1 (line 1024) |
| 7 | `catalog.event_prices` | catalog | `catalog` | Yes | [SPECIFIED] §6.1 (line 1025) |
| 8 | `catalog.organizer_event_permissions` | catalog | `catalog` | Yes | [SPECIFIED] §6.1 (line 1026) |
| 9 | `catalog.outbox_events` | catalog | `catalog` | No — durable event journal (§7.2); domain change is the source | [SPECIFIED] §6.1 (line 1027); §7.2 (lines 1201-1210) |
| 10 | `inventory.event_inventory` | inventory | `inventory` | Yes — GA counters per `(event_id, ticket_type_id)` | [SPECIFIED] §6.2 (line 1033) |
| 11 | `inventory.event_inventory_buckets` | inventory | `inventory` | Conditional — only on proven contention | [SPECIFIED] §6.2 (line 1034): «только при доказанном contention» |
| 12 | `inventory.event_sales_state` | inventory | `inventory` | Projection — versioned projection of Catalog (§2.2 line 132) | [SPECIFIED] §6.2 (line 1035); §2.2 (line 132) |
| 13 | `inventory.event_offers` | inventory | `inventory` | Projection — versioned offer versions, populated by Catalog→Inventory commands (§7.1 line 1173) | [SPECIFIED] §6.2 (line 1036); §2.2 (line 132) |
| 14 | `inventory.event_seats` | inventory | `inventory` | Yes — Reserved Seating seat status | [SPECIFIED] §6.2 (line 1037) |
| 15 | `inventory.inventory_reservations` | inventory | `inventory` | Yes — reservation header | [SPECIFIED] §6.2 (line 1038) |
| 16 | `inventory.inventory_reservation_items` | inventory | `inventory` | Yes — seat IDs or GA quantity/units | [SPECIFIED] §6.2 (line 1039) |
| 17 | `inventory.inventory_commands` | inventory | `inventory` | Yes — idempotency / request hash / result | [SPECIFIED] §6.2 (line 1040) |
| 18 | `inventory.outbox_events` | inventory | `inventory` | No — durable event journal (§7.2) | [SPECIFIED] §6.2 (line 1041); §7.2 (lines 1201-1210) |
| 19 | `booking.bookings` | booking | `booking` | Yes — order state, stable `reservation_id` | [SPECIFIED] §6.3 (line 1054) |
| 20 | `booking.booking_items` | booking | `booking` | Yes — immutable price/offer snapshot | [SPECIFIED] §6.3 (line 1055) |
| 21 | `booking.booking_item_units` | booking | `booking` | Yes — one row per quantity unit; Ticketing issuance reference | [SPECIFIED] §6.3 (line 1056) |
| 22 | `booking.booking_status_history` | booking | `booking` | Yes — status history | [SPECIFIED] §6.3 (line 1057) |
| 23 | `booking.booking_idempotency` | booking | `booking` | Yes — HTTP-level idempotency records | [SPECIFIED] §6.3 (line 1058) |
| 24 | `booking.workflow_command_outbox` | booking | `booking` | Yes — durable Temporal command channel | [SPECIFIED] §6.3 (line 1059); §3.5.1 (line 456) |
| 25 | `booking.outbox_events` | booking | `booking` | No — durable event journal (§7.2) | [SPECIFIED] §6.3 (line 1060); §7.2 (lines 1201-1210) |
| 26 | `payment.payment_attempts` | payment | `payment` | Yes | [SPECIFIED] §6.4 (line 1068) |
| 27 | `payment.payment_operations` | payment | `payment` | Yes — authorize/capture/void/refund operations | [SPECIFIED] §6.4 (line 1069) |
| 28 | `payment.provider_webhook_inbox` | payment | `payment` | Yes — durable webhook inbox | [SPECIFIED] §6.4 (line 1070); §3.6.3 (lines 570-571) |
| 29 | `payment.ledger_accounts` | payment | `payment` | Yes — Ledger | [SPECIFIED] §6.4 (line 1071) |
| 30 | `payment.ledger_transactions` | payment | `payment` | Yes — Ledger | [SPECIFIED] §6.4 (line 1072) |
| 31 | `payment.ledger_entries` | payment | `payment` | Yes — append-only Ledger entries | [SPECIFIED] §6.4 (line 1073); §6.8 (line 1151) |
| 32 | `payment.payment_idempotency` | payment | `payment` | Yes — payment idempotency records | [SPECIFIED] §6.4 (line 1074) |
| 33 | `payment.payment_cancel_intents` | payment | `payment` | Yes — cancel/void intents | [SPECIFIED] §6.4 (line 1075) |
| 34 | `payment.outbox_events` | payment | `payment` | No — durable event journal (§7.2); read by the polling relay | [SPECIFIED] §6.4 (line 1076); §2.5 (line 184) |
| 35 | `ticketing.tickets` | ticketing | `ticketing` | Yes | [SPECIFIED] §6.5 (line 1084) |
| 36 | `ticketing.ticket_validation_log` | ticketing | `ticketing` | Yes | [SPECIFIED] §6.5 (line 1085) |
| 37 | `ticketing.ticket_issuance_requests` | ticketing | `ticketing` | Yes | [SPECIFIED] §6.5 (line 1086) |
| 38 | `ticketing.ticket_status_history` | ticketing | `ticketing` | Yes | [SPECIFIED] §6.5 (line 1087) |
| 39 | `ticketing.outbox_events` | ticketing | `ticketing` | No — durable event journal (§7.2) | [SPECIFIED] §6.5 (line 1088); §7.2 (lines 1201-1210) |
| 40 | `fraud.fraud_decisions` | booking (internal fraud component) | `fraud` | Yes — within the fraud schema | [SPECIFIED] §6.6 (line 1094); §3.8 (line 633) |
| 41 | `fraud.fraud_rules` | booking (internal fraud component) | `fraud` | Yes — within the fraud schema | [SPECIFIED] §6.6 (line 1095) |
| 42 | `fraud.user_restrictions` | booking (internal fraud component) | `fraud` | Yes — within the fraud schema | [SPECIFIED] §6.6 (line 1096) |
| 43 | `fraud.audit_events` | booking (internal fraud component) | `fraud` | Yes — within the fraud schema | [SPECIFIED] §6.6 (line 1097) |

*Footnotes:*

1. *One owner per table.* Every row above has exactly one module owner and one schema. Cross-module references are stored as IDs and validated via the owner's public contract (§2.1, line 115); no cross-schema FK constraints (§2.1, line 115); no cross-module SQL JOINs (§2.1, line 114); no shared JPA entities (§2.1, line 116); API/Worker applications own no domain tables (§6.8, line 1131).
2. *fraud is not a seventh module.* Fraud lives inside `booking` behind a separate interface and a separate `fraud` schema (§3.8, line 633; §2.5, line 193); the four `fraud.*` rows are owned by the booking module's internal fraud component. Boundary formalization is task 1.3-06.
3. *Catalog does not own seat occupancy.* Catalog stores the seat schema/description (`seats_catalog`), but actual occupancy state is in Inventory (§6.1, line 1029; §2.2, line 131).

## Source-of-truth mapping (§2.2)

| # | Data (§2.2) | Authoritative owner | Where it lives in §6.1–§6.6 | Source of truth? |
| --- | --- | --- | --- | --- |
| 1 | Мероприятия, площадки, цены публикации | Catalog module / Catalog schema | `catalog.events`, `catalog.venues`, `catalog.event_venue_config`, `catalog.seating_sections`, `catalog.seating_rows`, `catalog.seats_catalog`, `catalog.event_prices`, `catalog.organizer_event_permissions` | Yes |
| 2 | Статус места и квота | Inventory module / Inventory schema | `inventory.event_seats`, `inventory.event_inventory`, `inventory.inventory_reservations`, `inventory.inventory_reservation_items` | Yes |
| 3 | Действующие offer и статус продаж | Inventory module (версионированная проекция Catalog) | `inventory.event_offers`, `inventory.event_sales_state` | Projection — Inventory owns the projection, Catalog remains the source for publication data |
| 4 | Состояние заказа и клиентского checkout | Booking module / Booking schema | `booking.bookings`, `booking.booking_items`, `booking.booking_item_units`, `booking.booking_status_history`, `booking.booking_idempotency`, `booking.workflow_command_outbox` | Yes |
| 5 | Платёжные попытки, операции PSP и финансовые проводки | Payment module / Payment schema | `payment.payment_attempts`, `payment.payment_operations`, `payment.ledger_accounts`, `payment.ledger_transactions`, `payment.ledger_entries`, `payment.payment_idempotency`, `payment.payment_cancel_intents`, `payment.provider_webhook_inbox` | Yes |
| 6 | Выпущенные билеты и факт использования | Ticketing module / Ticketing schema | `ticketing.tickets`, `ticketing.ticket_validation_log`, `ticketing.ticket_issuance_requests`, `ticketing.ticket_status_history` | Yes |
| 7 | Оперативный cache/rate limit/lease | Redis, only when the corresponding stage is enabled | No §6.1–§6.6 table | No — explicitly not a source of truth (§2.2, line 136) |
| 8 | Выполнение долгоживущих процессов | Temporal | No §6.1–§6.6 table | No — execution/recovery material, not domain state (§2.2, line 137) |
| 9 | Доменная история для интеграций | Transactional Outbox of the owning module | `catalog.outbox_events`, `inventory.outbox_events`, `booking.outbox_events`, `payment.outbox_events`, `ticketing.outbox_events` | No — durable journal; the domain change written in the same transaction is the source (§7.2, line 1203) |
| 10 | Потоковая аналитика | ClickHouse, as a recoverable projection (extension) | No §6.1–§6.6 table | No — recoverable projection (§2.2, line 139) |
| 11 | Семантический индекс | AI module + pgvector, as a recoverable projection (extension) | §6.7 (lines 1101–1109) — outside this task's §6.1–§6.6 range | No — recoverable projection (§2.2, line 140) |

## Projections that are not sources of truth

- **Inventory offer/sales projection** (`inventory.event_offers`, `inventory.event_sales_state`) — versioned projection of Catalog, populated by Catalog→Inventory commands (§7.1, line 1173); Inventory owns the projection, not the publication source data (§2.2, line 132).
- **Outbox journals** (5 × `outbox_events`) — durable event logs written in the same local ACID transaction as the domain change (§7.2, lines 1201–1203); they are not edited independently and are cleaned only under a retention policy (§7.2, lines 1227–1231).
- **Redis blocklist** (fraud) — operational projection of sanctions, not the sole long-term store (§6.6, line 1099; §3.8, line 651).
- **ClickHouse / pgvector** — recoverable projections (§2.2, lines 139–140); eventual consistency is acceptable for analytics and AI indexes (§2.3, lines 155–162).
- **Catalog read models/caches** — eventual consistency (§2.3, line 157).

## Accepted addition: booking inbox (variant A, pending ADR-010)

§2.5 (line 186) requires Booking to record a `PAYMENT_RESULT` command idempotently «inbox по `eventId`», and §7.5 (lines 1287–1291) requires a consumer that changes its own DB to insert `eventId` into an inbox with a unique constraint in the same transaction as the business change. §6.3 lists no such table — the only named inboxes in §6.1–§6.6 are `payment.provider_webhook_inbox` (row 28) and the idempotency tables. This was a project-level gap: registered as R-14 in `docs/architecture/risks.md`. The developer accepted variant A for task 1.3-05; variants B and C are retained below as rejected alternatives:

- **A (accepted).** Add `booking_inbox` to the `booking` schema: `event_id` PK, `received_at`, reference to the recorded `workflow_command_outbox` command. Directly follows §2.5 line 186 and §7.5. Requires a §6.3 amendment and a migration; formalization: ADR-010 «Booking Workflow, command outbox, relay, signals, cancellation arbitration и versioning» (§16, line 2130; task 4.8-01) and migration task 4.8-11.
- **B (rejected).** Deduplicate via a unique index on `booking.workflow_command_outbox` by `input_reference = event_id`. No new table, but conflates "event accepted" with "command dispatched": a relay retry before dispatch is indistinguishable from a duplicate delivery after dispatch.
- **C (rejected).** Reuse `booking.booking_idempotency` with `scope = payment_result`. §6.7.1 (line 1113) reserves idempotency tables for the three idempotency levels (HTTP / Workflow commands / external effects), while §7.5 inbox semantics (`eventId` insert in the same transaction as the business change) is a consumer-dedup mechanism, not an HTTP request record.

The main table above stays at the spec's 43 rows until ADR-010 amends §6.3; the `booking_inbox` row is then added as row 44 of the booking schema.

## Gap: operations / reconciliation cases

§6.1–§6.6 contain no tables for the `operations` module. §3.12 (lines 762–772) defines a `reconciliation_cases` model, and §6.7.1 (line 1127) allows reconciliation cases to be stored "у владельца обнаруживаемого агрегата либо в отдельной operational schema", with actions only through the data owner's API. The physical placement is therefore open and is not invented here; gate: task 1.3-07 (operations boundary) and ADR-016 «Admin API, reconciliation cases, audit и four-eyes control» (§16, line 2136). The operations module itself owns no domain tables in this task's scope; it is a read/admin orchestrator calling owner-module public APIs (§3.12, line 740).

## Open Questions

1. **[ACCEPTED — pending ADR-010] Booking inbox storage.** §6.3 has no inbox table despite §2.5/§7.5 requiring one. The developer accepted variant A (`booking_inbox` in the booking schema, `event_id` PK) for task 1.3-05; B and C are rejected (see "Accepted addition"). Formalization: ADR-010 (task 4.8-01) and migration 4.8-11. Registered as R-14 in `docs/architecture/risks.md`.
2. **[PROPOSED] PostgreSQL schema names.** The spec uses «Catalog DB» / «schema» / «Fraud DB» inconsistently; this document normalizes to `catalog`, `inventory`, `booking`, `payment`, `ticketing`, `fraud`. Gate: ADR-001 (task 1.6-01).
3. **[PROPOSED] `reconciliation_cases` placement.** Owner-aggregate schema vs. separate operational schema (§6.7.1, line 1127). Gate: task 1.3-07; ADR-016.
4. **Conditional table `inventory.event_inventory_buckets`.** Included as a spec-listed row (§6.2, line 1034) but created only on proven contention; whether it ships in the first migration is a migration-level decision, not an ownership one. Gate: Inventory migration tasks (Sprint 3).
5. **Replenishment rule (restated from sibling convention).** New ambiguities found by later tasks are appended to this section, each with a named gate; project-level risks and deviations are registered in `docs/architecture/risks.md`.
