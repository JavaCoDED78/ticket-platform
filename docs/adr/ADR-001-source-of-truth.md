# ADR-001: Source of truth, module ownership and PostgreSQL schemas on MVP

| Field | Value |
| --- | --- |
| Number | ADR-001 |
| Status | Accepted |
| Date | 2026-12-29 |
| Stage | 0 |

## Context

The spec requires a Modular Monolith on MVP (§2.1, lines 105–124): one deployable API application and a separate Temporal Worker process, with bounded contexts as logical modules with explicit public interfaces and their own data models. §2.1 (line 109) allows one PostgreSQL cluster and one physical database for local development, with each module owning a separate schema; in production, physical database separation is allowed without changing domain contracts. §2.2 (lines 126–142) fixes the authoritative owner for each data category and states that cache, Temporal history, events, analytics and vector stores do not replace transactional sources of truth. §6.1–§6.6 (lines 1017–1099) list the tables per store, but use inconsistent names — "Catalog DB", "Inventory schema", "Booking schema", "Payment schema", "Ticketing schema", "Fraud DB" — and list no tables for the `operations` module. §3.8 (line 633) places Fraud inside Booking behind a separate interface and a separate schema, an exception to the one-module-one-schema rule. §3.12 (line 740) makes `operations` a read/admin orchestrator that calls owner-module public APIs and never changes foreign tables directly; §6.7.1 (line 1127) allows reconciliation cases to live either with the owner of the detected aggregate or in a separate operational schema. §16 (line 2121) registers this ADR ("Source of truth, module ownership и схема PostgreSQL на MVP") and requires it to be accepted before dependent behaviour is implemented.

This ADR implements Sprint 1 task 1.6-01. It decides schema names and topology, the `fraud` and `operations` schemas, source-of-truth rules, and the verifiable enforcement rules for ArchUnit and migrations. The detailed 43-row table inventory stays in `docs/architecture/ownership.md` (task 1.3-05) and is referenced here, not duplicated.

## Options

### 1. Schema names and physical topology

- **A (chosen).** One physical PostgreSQL database on MVP with seven lowercase schemas: `catalog`, `inventory`, `booking`, `fraud`, `payment`, `ticketing`, `operations`. Production may split physical databases without changing domain contracts (§2.1, line 109). Matches the `[PROPOSED]` normalization in `docs/architecture/ownership.md` and the seven schemas expected by task 2.4-04.
- **B (rejected).** Keep the spec's mixed names ("Catalog DB", "Fraud DB") or add prefixes. Breaks the already-written `ownership.md` / `modules.md` and has no benefit.
- **C (rejected).** A separate physical database per module from the start. Premature: §2.1 explicitly allows one cluster/database on the early stage and defers physical separation until proven necessary.

### 2. The `operations` schema

- **A (chosen).** Create the `operations` schema empty: no tables, no `outbox_events`, no idempotency table, no audit table. `operations` reads and commands only through owner-module public APIs (§3.12, line 740); `audit_reference` in the case model (§3.12, line 766) is a reference to a record kept by the owner. Physical placement of `reconciliation_cases` is deferred to ADR-016 (§6.7.1, line 1127 allows owner-aggregate storage or a separate operational schema).
- **B (rejected).** Create `operations.reconciliation_cases` and an operations audit table now. This makes `operations` the owner of case records, contradicting §3.12 (detection workers belong to the data-owner modules) and pre-deciding ADR-016.
- **C (rejected).** Do not create the `operations` schema until ADR-016. Conflicts with task 2.4-04, which expects seven schemas on a clean database.

### 3. The `fraud` schema

- **A (chosen).** `booking` owns two schemas, `booking` and `fraud`. `fraud` holds exactly the four §6.6 tables (`fraud_decisions`, `fraud_rules`, `user_restrictions`, `audit_events`); no `outbox_events` and no idempotency table, as §6.6 lists none. Only the internal fraud component of `booking` reads or writes `fraud.*`; other modules reach fraud only through the internal `FraudCheck` interface (§3.8, line 633; §2.5, line 193).
- **B (rejected).** A seventh module. Contradicts the six-module layout (§13, lines 1693–1699) and §3.8.
- **C (rejected).** Fraud tables inside the `booking` schema. Contradicts §3.8's separate-schema requirement.

### 4. Sources of truth and projections

- **A (chosen).** Only PostgreSQL module schemas are sources of truth (§2.2). `inventory.event_offers` and `inventory.event_sales_state` are a versioned projection owned by Inventory; Catalog remains the source for publication data (§2.2, line 132; §6.2, lines 1035–1036). Outbox journals (§7.2), Redis, Temporal, ClickHouse and pgvector are projections, journals or execution material, never sources of truth.
- **B (rejected).** Catalog owns the offer/sales state. Contradicts §2.2, line 132.
- **C (rejected).** Redis as a source of truth for availability or the fraud blocklist. Contradicts §2.2, line 136 and §6.6, line 1099.

### 5. Enforcement of the prohibitions

- **A (chosen).** A verifiable rule table (see Decision): ArchUnit for import/entity boundaries, a PostgreSQL catalog query for cross-schema foreign keys, and migration review for schema scoping. Gates: Sprint 2 tasks 2.3-03, 2.3-04, 2.3-05, 2.4-05, 2.4-09, 2.4-11.
- **B (rejected).** Manual review only. Not repeatable and not gateable in CI.
- **C (rejected).** Database roles and `search_path` alone. Useful as a complement, but does not catch import or entity leaks.

### 6. Migrations

- **A (chosen).** Each module owns its own migration history; a migration touches only its own schema (§13: "у каждого модуля собственная schema/migrations"); changes follow expand/contract. The migration tool (Flyway or Liquibase) is deferred to ADR-007 / task 2.4-01, which owns that choice.
- **B (rejected).** One shared migration history. Couples modules and makes per-schema ownership unenforceable.
- **C (rejected).** Choose the migration tool in this ADR. Duplicates ADR-007.

## Decision

1. **Seven schemas, one owner each.** On MVP there is one PostgreSQL database with schemas `catalog`, `inventory`, `booking`, `fraud`, `payment`, `ticketing`, `operations`. The first five correspond to the five modules with §6.1–§6.5 tables; `fraud` is owned by `booking` (exception, see 3); `operations` is created empty (see 2). Schema creation is task 2.4-04; the §6.7 AI DB is out of scope and is not created here.

| Schema | Owner | Tables on MVP | Source |
| --- | --- | --- | --- |
| `catalog` | catalog | 9 (§6.1) | `docs/architecture/ownership.md` rows 1–9 |
| `inventory` | inventory | 9 (§6.2) | rows 10–18 |
| `booking` | booking | 7 (§6.3) | rows 19–25 |
| `fraud` | booking (internal fraud component) | 4 (§6.6) | rows 40–43 |
| `payment` | payment | 9 (§6.4) | rows 26–34 |
| `ticketing` | ticketing | 5 (§6.5) | rows 35–39 |
| `operations` | operations | 0 | this ADR; placement of `reconciliation_cases` deferred to ADR-016 |

2. **Source of truth is PostgreSQL only.** Every §2.2 data category has exactly one authoritative schema owner (mapping in `docs/architecture/ownership.md`, "Source-of-truth mapping"). Inventory owns the offer/sales projection; outbox journals are durable logs of the domain change written in the same transaction, not independent state (§7.2, lines 1201–1203). Redis, Temporal, ClickHouse and pgvector are never sources of truth.
3. **`fraud` exception.** `booking` owns two schemas. `fraud` is read/written only by booking's internal fraud component; no other module reads `fraud.*`, and no cross-schema JOIN or FK involves `fraud` (§2.1, lines 114–115).
4. **`operations` is an orchestrator, not an owner.** It owns no domain tables, no outbox and no audit table. It reads and commands only through owner-module public APIs; direct SQL against foreign schemas is forbidden (§3.12, lines 740, 758, 770). `reconciliation_cases` placement is an open question for ADR-016.
5. **Cross-module references are IDs only.** No cross-module SQL JOINs, no cross-schema foreign keys, no shared JPA entities (§2.1, lines 114–116; §6.8, line 1138). Inter-module references are stored as IDs and validated through the owner's public contract (§2.1, line 115). A module touches its own tables only through its own persistence layer (§2.1, line 113).
6. **Local transactions only.** A module's transaction covers only its own schema and never a network, PSP or other-module call (§2.1, lines 119–120; §6.8, lines 1139–1140). `spring.jpa.open-in-view=false` and `spring.jpa.hibernate.ddl-auto=validate`; schema changes only via versioned migrations (§6.8, line 1135).
7. **Per-module migration ownership.** Each module has its own migration history and migrates only its own schema; changes use expand/contract. Tool choice is ADR-007.
8. **Pending addition, not counted here.** `booking_inbox` (variant A, `event_id` PK in the `booking` schema, accepted in task 1.3-05) is required by §2.5 and §7.5 but is absent from §6.3; it is formalized in ADR-010 and migration 4.8-11 (R-14) and is not part of the 43-row inventory until then.

### Verifiable rules

| Rule | Statement | Enforcement | Gate |
| --- | --- | --- | --- |
| OWN-01 | A module imports from another module only its `api/` package; no `persistence/` or `domain/` imports | ArchUnit | Sprint 2, task 2.3-03 |
| OWN-02 | JPA entities do not leave the owning module | ArchUnit | Sprint 2, task 2.3-04 |
| OWN-03 | API/Worker applications do not depend on module `persistence` packages | ArchUnit | Sprint 2, task 2.3-05 |
| OWN-04 | No foreign key references a table in another schema | PostgreSQL catalog query over `information_schema` / `pg_constraint` | Sprint 2, task 2.4-11 |
| OWN-05 | Each module migrates only its own schema, with its own history | Separate migration locations; clean-DB migration test | Sprint 2, tasks 2.4-05, 2.4-09 |
| OWN-06 | `operations` executes no SQL against `catalog.*`, `inventory.*`, `booking.*`, `fraud.*`, `payment.*`, `ticketing.*` | Code review + ArchUnit (OWN-01/OWN-03) | Sprint 2, tasks 2.3-03, 2.3-05; behaviour ADR-016 |
| OWN-07 | `fraud.*` is accessed only from booking's internal fraud component | ArchUnit package rule + code review | Sprint 2, task 2.3-03; Sprint 5, tasks 5.10-02, 5.11-03 |
| OWN-08 | Schema creation creates exactly the seven schemas above | Migration test on a clean database | Sprint 2, task 2.4-04 |

## Consequences

Positive: one unambiguous owner per schema and per table; the `fraud` and `operations` boundaries are fixed before any code; ArchUnit and migration checks can be written against concrete rules instead of prose. Negative: `booking` is the only module with two schemas, so package rules must distinguish booking's public `api/` from its internal fraud component; `operations` has no persistence of its own, so every admin read must go through an owner query API, which ADR-016 must define. Follow-ups left open by this ADR: `reconciliation_cases` placement and operations audit storage (ADR-016, R-75); the `FraudCheck` contract shape, idempotency key and retry behaviour (tasks 5.10-02 / 5.11-03, R-76); `booking_inbox` (ADR-010, R-14); migration tool (ADR-007). Status sync of the resolved OQs (ownership OQ2, modules OQ8) in `docs/architecture/ownership.md` and `docs/architecture/modules.md` is out of this task's file boundary and remains a follow-up after acceptance.

## Constraints

- PostgreSQL is the source of truth for inventory and money; Redis is never authoritative (§2.2, line 136; §6.6, line 1099).
- No overselling: at most one active owner per `(event_id, seat_id)`; GA invariant `AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY` per `(event_id, ticket_type_id)` (§5.5; §6.2, line 1033).
- Unknown payment outcome is not failure: capture `UNKNOWN` keeps inventory `ALLOCATED`; authorize `UNKNOWN` may expire by TTL and a late success is `VOID`ed (§4.4; §3.12, line 772).
- Idempotency records physically belong to the owning module; there is no shared idempotency table (§6.7.1, line 1113).
- No external HTTP/gRPC/PSP calls inside a database transaction (§2.1, lines 119–120).
- Extraction of a module into a service requires its own ADR and does not change domain invariants (§2.1, line 122; §13, line 1772).

## Migration / Rollback

This ADR is greenfield: no production data exists, so the first migrations only create the seven schemas (task 2.4-04) and per-module histories (task 2.4-05). No data migration, backfill or dual-write is introduced by this ADR. Later schema changes must use expand/contract: add the new shape, migrate reads/writes, then remove the old shape in a separate migration. Rollback of the schema-creation step is dropping the created schemas on a clean database; the empty `operations` schema can be dropped only while it has no tables — once ADR-016 assigns it tables, rollback follows that ADR's expand/contract plan. A schema rename after acceptance would require a new migration and a superseding note in this ADR, never a silent rename.

## Verification Tests

To be implemented (none exist yet — this task is documentation only):

- Sprint 2, task 2.3-03: ArchUnit test that a module imports from another module only its `api/` package (OWN-01, OWN-07).
- Sprint 2, task 2.3-04: ArchUnit test that JPA entities do not leave the owning module (OWN-02).
- Sprint 2, task 2.3-05: ArchUnit test that applications do not depend on module `persistence` packages (OWN-03).
- Sprint 2, task 2.4-04: migration test asserting exactly the seven schemas on a clean database (OWN-08).
- Sprint 2, task 2.4-05: separate migration location/history per module (OWN-05).
- Sprint 2, task 2.4-11: SQL catalog test failing on any cross-schema foreign key (OWN-04).
- Sprint 2, task 2.4-09: migration test on a clean database (OWN-05).

Documentation checks performed for this ADR: schema table above lists 7 schemas and 43 §6.1–§6.6 tables (9+9+7+9+5+4) matching `docs/architecture/ownership.md`; `operations` and `fraud` have no `outbox_events` row in §6.1–§6.6; §6.7 (AI DB) is excluded.

## Owner

developer (default owner per template).

## Confirmed Requirements and Temporary Assumptions

Confirmed requirements (spec-fixed, §-cited):

- Modular Monolith, one cluster/database allowed early, one schema per module (§2.1, lines 107–109).
- No cross-module reads/writes, no cross-module SQL JOINs, no cross-schema FKs, no shared JPA entities, ID-only references validated via public contracts (§2.1, lines 113–117; §6.8, line 1138).
- §2.2 source-of-truth ownership table (§2.2, lines 128–140).
- §6.1–§6.6 table inventory (§6.1–§6.6, lines 1017–1099).
- Fraud inside Booking, separate interface and schema (§3.8, line 633; §2.5, line 193).
- `operations` is a read/admin orchestrator via public APIs, no direct SQL (§3.12, lines 740, 758, 770).
- Reconciliation case placement may be owner-aggregate storage or a separate operational schema (§6.7.1, line 1127).
- Versioned migrations only; `ddl-auto=validate`, `open-in-view=false` (§6.8, line 1135).
- ADR accepted before dependent behaviour (§16, line 2117).

Temporary assumptions (decisions of this ADR, pending Accepted; not spec text):

- Lowercase schema names `catalog`, `inventory`, `booking`, `fraud`, `payment`, `ticketing`, `operations` (Option 1A).
- `operations` schema is created empty and owns no tables until ADR-016 (Option 2A).
- `fraud` has no `outbox_events` and no idempotency table, derived from their absence in §6.6 (Option 3A).
- `event_inventory_buckets` (§6.2, line 1034) is created only on proven contention; whether it ships in the first migration is a Sprint 3 migration decision, not an ownership one.
