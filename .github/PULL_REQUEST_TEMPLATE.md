## Description
<!--
Describe the change and why it is needed. Reference the sprint task id (for example
1.4-02) and the spec section it implements (`docs/spec/v2_14.md`). Keep the PR
focused on ONE problem and ONE outcome.
-->

## Task
- [ ] Task id and sprint (`docs/plan/superpowers/`)
- [ ] One problem, one outcome

## Tests
- [ ] Unit tests for the changed behavior (state transitions, invariants, boundaries)
- [ ] Negative / failure / recovery path covered where relevant (unknown payment outcome, compensation, idempotent repeat)
- [ ] Integration test for PostgreSQL / Temporal Testcontainers where relevant (no H2)
- [ ] `./gradlew check` (build, unit tests, ArchUnit) runs and passes

## Architecture review
<!--
Review the architectural impact before opening the PR. Applies to code, config,
migrations and contract changes; mark N/A only when a dimension is genuinely out
of scope for this change. Reference the hard rules in `AGENTS.md` and the spec
sections (`docs/spec/v2_14.md`).
-->
- [ ] **Module ownership** — the change stays within its owning module's schema, repositories and internal packages; no cross-module SQL JOINs, cross-schema FKs or shared JPA entities; inter-module communication goes through the typed public `api/` only; no new dependency cycle (ArchUnit); `domain/` stays free of Spring, JPA, REST, Temporal and messaging.
- [ ] **Inventory invariants** — no overselling: Reserved Seating keeps at most one active owner per `(event_id, seat_id)`; General Admission keeps `AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY`.
- [ ] **Unknown payment outcome** — unknown is not failure: `capture UNKNOWN` keeps the resource `ALLOCATED` until reconciliation; on `authorize UNKNOWN` the `HELD` hold may expire by TTL and a late successful authorize is voided.
- [ ] **Idempotency** — every mutating command uses its stable business id; a duplicate key with the same hash returns the stored result, a different hash returns a conflict.
- [ ] **Delivery** — at-least-once with idempotent consumers via outbox/inbox; no cross-system exactly-once claims.
- [ ] **Transactions & schema** — no external HTTP/gRPC/PSP calls inside a database transaction; schema changes only via versioned expand/contract migrations; `ddl-auto=validate`, `open-in-view=false`.
- [ ] **Critical path isolation** — AI, ClickHouse, Notifications and Kafka are not synchronous dependencies of checkout.
- [ ] **Redis role** — Redis is never authoritative; if used it holds only cache or short-lived coordination, never inventory or money state.
- [ ] **Audit & security** — state-changing admin/ops actions are audited append-only; no secrets, QR raw tokens, payment credentials or full PII in logs, traces, code or examples.
- [ ] **ADR required?** new module dependency, persistence/migration change, contract change or invariant change → yes / no: __________

## Documentation
<!--
Spec §13.2: documentation changes in the same PR as the behavior it describes.
-->
- [ ] Docs (`docs/`) updated or `N/A`
- [ ] CHANGELOG updated or `N/A`
- [ ] External API → OpenAPI, examples and domain errors updated or `N/A`
- [ ] Module API → comments and contract tests updated or `N/A`
- [ ] Event → Protobuf contract and event catalog updated or `N/A`
- [ ] State → Mermaid state diagram and transition table updated or `N/A`
- [ ] DB schema → migration and data description updated or `N/A`
- [ ] Failure handling → runbook, alert and reconciliation policy updated or `N/A`
- [ ] Architectural decision → ADR written before implementation or `N/A`

## Verification
<!--
Paste the exact commands run and their real outcome. State PASS / FAIL / not-run.
Never report a build, test or container as passing unless it actually ran.
-->
