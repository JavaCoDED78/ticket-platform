# AGENTS.md — Highload Ticket & Event Platform + AI Operations

## Source of Truth

- **Spec:** `docs/spec/v2_14.md` (архитектура, инварианты, сценарии §11.2)
- **Sprint Plan:** `docs/plan/sprints_v2_14.md` (текущий спринт, exit criteria)
- **ADRs:** `docs/adr/ADR-001` .. `ADR-022` (принимать ДО реализации зависимого поведения)

## Architecture & Module Boundaries

- **Type:** Modular Monolith (`applications/ticket-platform-api` + `applications/ticket-platform-worker`).
- **Modules:** `catalog`, `inventory`, `booking`, `payment`, `ticketing`, `operations`.
- **Hard Rules:**
  - Each module owns its own PostgreSQL schema; NO cross-module SQL JOINs, NO cross-schema FK constraints, NO shared JPA entities.
  - Modules communicate only via typed public application interfaces (`api/`), DTO/command/result. Never import another module's `persistence/` or `domain/`.
  - `domain/` MUST NOT depend on Spring, JPA, REST, Temporal, or messaging.
  - `spring.jpa.open-in-view=false`, `spring.jpa.hibernate.ddl-auto=validate`. Schema changes only via versioned migrations (Flyway/Liquibase, expand/contract).
  - No external HTTP/gRPC/PSP calls inside a database transaction.

## Hard Business Invariants (Never Violate)

- **PostgreSQL** is the source of truth for inventory and money. Redis is never authoritative.
- **No overselling:** Reserved Seating — max 1 active owner per `(event_id, seat_id)`; General Admission — `AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY`.
- **Unknown payment outcome != failure:**
  - `capture UNKNOWN` → inventory stays `ALLOCATED` until reconciled.
  - `authorize UNKNOWN` → `HELD` may expire by TTL; late successful authorize → `VOID`.
- **Idempotency:** Every mutating command uses its stable business ID (`bookingId`, `reservationId`, `paymentId`, `paymentOperationId`, `ticketIssuanceId`, `bookingItemUnitId`). Duplicate key + same hash returns stored result; different hash returns conflict.
- **Delivery:** at-least-once + idempotent consumers. No cross-system exactly-once claims.
- **Critical path isolation:** AI, ClickHouse, Notifications, and Kafka are NOT synchronous dependencies of checkout.

## Build, Test & Commands

- `./gradlew check` — build, unit tests, ArchUnit
- `./gradlew test` — unit + Testcontainers (PostgreSQL only, NO H2)
- `./gradlew :applications:ticket-platform-api:bootRun`
- `./gradlew :applications:ticket-platform-worker:bootRun`

## Workflow & Restrictions for Agent

1. Work on **one dependent task at a time**. Before editing code, state: target sprint/ADR, files to change, and affected invariants (§11.2 scenarios).
2. **Forbidden without explicit developer approval:** modifying acceptance tests, ArchUnit rules, accepted ADRs, CI workflows, or pushing directly to `main`.
3. **PR Definition of Done:** code + migrations (expand/contract) + unit/Testcontainers tests + updated docs/OpenAPI/Mermaid/ADR in the same PR.
4. Never log or trace secrets, access tokens, QR raw tokens, payment credentials, or full PII.

## Plan Alignment Protocol

When I ask to align on a short plan, hold off on edits until it is approved.

1. Study the task and the code. Figure out everything that can be learned from the project files on your own.
2. Propose 4–8 concrete decisions. One short statement per item.
3. Start with the decisions that the others depend on most.
4. Put justifications and alternatives (A, B, C) into collapsible blocks, or show them on request.
5. If I answer "3b", accept items 1 and 2, and pick variant B for item 3. Assume I have not read anything beyond that. Reconsider the remaining decisions in light of the correction. Handle other number-and-letter combinations the same way.
6. On "accept", take all proposals; on "implement", proceed to implementation.
