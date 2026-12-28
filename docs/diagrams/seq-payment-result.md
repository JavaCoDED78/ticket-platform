<!-- Conventions: living document for Sprint 1 diagram task 1.5-04 (docs/plan/superpowers/sprint1_agent_tasks.md lines 980-1008; docs/plan/sprints_v2_14.md line 112). Every message cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: the durable return of a Payment result to Booking — Payment `outbox_events`, polling relay, Booking input adapter and `booking_inbox`, `workflow_command_outbox`, Command Dispatcher, Signal. The PSP call that produced the result (tasks 1.5-01, 1.5-07, 1.5-08) and the Workflow reaction after the Signal are deliberately not drawn; they are referenced from the closing Note. Decisions fixed for this diagram: D1 — exactly five participants (Payment, Relay, Booking, Dispatcher, Workflow); D2 — one generic `PAYMENT_RESULT` for any operation type, the payload carries the type; D3 — one repeat branch per link, drawn sequentially after the main line; D4 — the inbox is drawn as `booking_inbox` (variant A, accepted, pending ADR-010, risks.md R-14); D5 — relay progress marking is not drawn, only `FOR UPDATE SKIP LOCKED` and a [PROPOSED] note; D6 — no terminal-status check before a `PAYMENT_RESULT` Signal (the spec fixes the check only for `START`). Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Sequence Diagram: Payment Result via Relay, Booking Inbox, Command Outbox and Signal

This document implements Sprint 1 task 1.5-04 (docs/plan/superpowers/sprint1_agent_tasks.md lines 980-1008; docs/plan/sprints_v2_14.md line 112): a `sequenceDiagram` of the Payment-result return path from §2.5 — Payment `outbox_events`, polling relay, Booking input adapter and inbox, `workflow_command_outbox`, Command Dispatcher, Signal — with a repeat delivery shown on every link. Done-when criteria, verbatim: «совпадает с разделом 2.5», «Нет зависимости payment → booking; Kafka отсутствует». The diagram relies on docs/spec/v2_14.md sections §2.4 (delivery semantics), §2.5 (critical/non-critical path, relay), §3.5.1 (durable commands, Dispatcher, Signal), §3.6.1 (payment operations), §6.3–§6.4 (Booking and Payment schemas), §7.2 (transactional outbox) and §7.5 (inbox and consumer idempotency). Vocabulary follows docs/architecture/glossary.md (Worker role, relay); the `PAYMENT_RESULT` command is row-level input to the Booking state machines of tasks 1.4-01/1.4-02, and this diagram invents no Booking transition those tasks do not already draw.

```mermaid
sequenceDiagram
    participant Payment
    participant Relay as Polling Relay (Worker)
    participant Booking
    participant Dispatcher as Command Dispatcher
    participant Workflow as Booking Workflow

    Note over Payment: Commit boundary 1 — one Payment transaction: state change and outbox_events write
    Payment->>Payment: record result — state change, outbox_events (eventId, event_type, aggregate_id, aggregate_version, payload)
    Relay->>Payment: poll outbox_events — FOR UPDATE SKIP LOCKED
    Payment->>Relay: event — eventId, payload (paymentId, paymentOperationId, operation type, result)
    Relay->>Booking: deliver to input adapter — eventId, PAYMENT_RESULT
    Note over Booking: Commit boundary 2 — one Booking transaction: booking_inbox insert by eventId and PAYMENT_RESULT in workflow_command_outbox
    Booking->>Booking: record — booking_inbox (eventId unique), PAYMENT_RESULT (command_id, sequence, input reference = eventId)
    Dispatcher->>Booking: read durable PAYMENT_RESULT — command_id, lease, attempt_count
    Dispatcher->>Workflow: Signal PAYMENT_RESULT — command_id
    Workflow->>Dispatcher: Signal received — command_id
    Dispatcher->>Booking: mark PAYMENT_RESULT processed — status, dispatched_at, attempt_count

    alt repeat poll — relay re-reads the same event
        Relay->>Payment: re-poll — FOR UPDATE SKIP LOCKED
        Payment->>Relay: same event — eventId
    end
    alt repeat delivery — relay delivers the same eventId again
        Relay->>Booking: deliver again — eventId
        Booking->>Booking: inbox hit — eventId already recorded, no new command
    end
    alt repeat dispatch — lease expired or worker crashed before marking processed
        Dispatcher->>Booking: re-read PAYMENT_RESULT — lease_until expired, attempt_count++
        Dispatcher->>Workflow: Signal PAYMENT_RESULT again — same command_id
        Workflow->>Dispatcher: duplicate dropped — same command_id
        Dispatcher->>Booking: mark processed — after duplicate check
    end
    alt concurrent duplicate Signal — second Dispatcher instance
        Dispatcher->>Workflow: Signal PAYMENT_RESULT — same command_id
        Workflow->>Dispatcher: duplicate dropped — command_id already seen
    end
    Note over Workflow: Workflow continues — allocate, capture, confirmSold, or compensation by operation type (tasks 1.5-01, 1.5-07, 1.5-08)
```

## Steps

Every arrow in the mermaid block above has exactly one row here, and vice versa — 19 arrows, plus the closing Workflow Note as row 20. The two Commit-boundary Notes are annotations on rows 1 and 5, not arrows.

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| 1 | Payment → Payment | record result — state change, `outbox_events` (`eventId`, `event_type`, `aggregate_id`, `aggregate_version`, `payload`) | Commit boundary 1: the Payment state change and the outbox event are one local transaction; the payload carries `paymentId`, `paymentOperationId`, operation type and result | §2.5 (line 184); §7.2 (lines 1203, 1207–1215); §6.4 (line 1076) |
| 2 | Relay → Payment | poll `outbox_events` — `FOR UPDATE SKIP LOCKED` | The polling relay in the Worker reads Payment's outbox; the lock-skipping poll is mandatory already at MVP | §2.5 (line 185); §7.2 (line 1217) |
| 3 | Payment → Relay | event — `eventId`, payload | The event is delivered with its stable identity; no `Payment → Booking` call exists | §2.5 (lines 182, 185) |
| 4 | Relay → Booking | deliver to input adapter — `eventId`, `PAYMENT_RESULT` | The relay passes the event to Booking's input adapter at the Worker wiring level, not as a code dependency | §2.5 (lines 185, 189) |
| 5 | Booking → Booking | record — `booking_inbox` (`eventId` unique), `PAYMENT_RESULT` (`command_id`, sequence, input reference = `eventId`) | Commit boundary 2: inbox insert and command record are one Booking transaction, so a duplicate delivery finishes without a second effect | §2.5 (line 186); §3.5.1 (line 456); §7.5 (lines 1287–1289) |
| 6 | Dispatcher → Booking | read durable `PAYMENT_RESULT` — `command_id`, lease, `attempt_count` | The Dispatcher picks the durable command by lease/conditional update and sends commands of one Booking in creation order | §3.5.1 (line 460) |
| 7 | Dispatcher → Workflow | Signal `PAYMENT_RESULT` — `command_id` | The Signal comes only from the Dispatcher, never from the REST handler or the relay | §2.5 (line 187); §3.5.1 (line 456) |
| 8 | Workflow → Dispatcher | Signal received — `command_id` | Receipt is the precondition for marking the command processed | §3.5.1 (line 460) |
| 9 | Dispatcher → Booking | mark `PAYMENT_RESULT` processed — `status`, `dispatched_at`, `attempt_count` | Conditional update of the outbox row only after Temporal confirmation | §3.5.1 (line 460) |
| 10 | Relay → Payment | re-poll — `FOR UPDATE SKIP LOCKED` | A crash after the read but before delivery leaves the event visible to the next poll; dedup is downstream, not at the poll | §7.2 (line 1217); §2.4 (line 168) |
| 11 | Payment → Relay | same event — `eventId` | At-least-once: the same `eventId` may be delivered more than once, exactly-once is not claimed | §2.4 (lines 168, 170) |
| 12 | Relay → Booking | deliver again — `eventId` | The second delivery reaches the same input adapter with the same identity | §2.5 (line 185) |
| 13 | Booking → Booking | inbox hit — `eventId` already recorded, no new command | Unique `eventId` insert fails, the transaction finishes without a second `PAYMENT_RESULT` command | §2.5 (line 186); §7.5 (lines 1287–1288) |
| 14 | Dispatcher → Booking | re-read `PAYMENT_RESULT` — `lease_until` expired, `attempt_count++` | Records with an expired lease are picked up by another instance or after restart | §3.5.1 (line 460) |
| 15 | Dispatcher → Workflow | Signal `PAYMENT_RESULT` again — same `command_id` | The repeat is a re-dispatch of the same durable command, not a new command | §3.5.1 (line 460) |
| 16 | Workflow → Dispatcher | duplicate dropped — same `command_id` | The Workflow drops a repeated Signal by `command_id` and produces no second effect | §3.5.1 (line 460) |
| 17 | Dispatcher → Booking | mark processed — after duplicate check | Same conditional update as row 9; exactly one `PAYMENT_RESULT` command exists for this `eventId` | §3.5.1 (line 460) |
| 18 | Dispatcher → Workflow | Signal `PAYMENT_RESULT` — same `command_id` | A second Dispatcher instance may dispatch concurrently before either marks the record processed | §3.5.1 (line 460) |
| 19 | Workflow → Dispatcher | duplicate dropped — `command_id` already seen | Same drop rule as row 16; the winner is the first dispatch the Workflow accepts | §3.5.1 (line 460) |
| 20 | Workflow (Note) | Workflow continues — allocate, capture, confirmSold, or compensation by operation type | Boundary of this diagram: the reaction to `PAYMENT_RESULT` is drawn in tasks 1.5-01, 1.5-07 and 1.5-08 | §2.5 (line 187); §3.5.1 (line 456) |

## Operation IDs

| ID | Created by / when | Scope | Repeat behaviour | Status |
|---|---|---|---|---|
| `eventId` | Payment, in the `outbox_events` write (row 1) | One outbox event | Same `eventId` re-delivered → inbox hit, no new command (rows 12–13) | [SPECIFIED] §7.2 (line 1207); §2.5 (line 186) |
| `paymentId` | Not fixed by the spec — carried in the payload (row 3) | One payment | Not fixed; a repeat must not create a new payment identity | [PROPOSED] — basis §3.5.5 (line 519); gate ADR-004 (task 1.6-04), ADR-014 (task 5.1-03); risks.md R-31, R-34 |
| `paymentOperationId` | Payment, before the PSP call (row 1) | One `AUTHORIZE` / `CAPTURE` / `VOID` / `REFUND` external action | Same key + hash returns the stored result; a transport timeout never creates a new ID | [SPECIFIED] §3.6.1 (lines 544, 548) |
| `command_id` | Booking, in `workflow_command_outbox` with the inbox insert (row 5) | One durable command (`PAYMENT_RESULT`) | Workflow drops a repeated Signal by `command_id`; a repeat dispatch is handled by lease/conditional update | [SPECIFIED] §3.5.1 (lines 456, 460) |
| `workflowId` | Dispatcher, at Workflow start (task 1.5-03); `workflowId = bookingId` | One Booking Workflow | `REJECT_DUPLICATE` at start; `PAYMENT_RESULT` Signals target the already-running Workflow | [SPECIFIED] §3.5.1 (line 462) |

## Commit boundaries

There are exactly two durable commit points in this diagram:

1. **Payment result (row 1)** — one Payment transaction writes the state change and the `outbox_events` row together (§2.5 line 184, §7.2 line 1203). If it rolls back, no event exists; if it commits, the event is durable before any relay poll. The PSP call that produced the result runs outside any database transaction (task 1.5-01).
2. **Booking inbox + command (row 5)** — one Booking transaction inserts the `eventId` into `booking_inbox` and records `PAYMENT_RESULT` in `workflow_command_outbox` (§2.5 line 186, §3.5.1 line 456, §7.5 lines 1287–1289). The inbox insert is the dedup point: a duplicate delivery fails the unique constraint and finishes without a second command. `booking_inbox` itself is the accepted variant A (risks.md R-14, pending ADR-010) — §6.3 lists no such table yet.

Marking `PAYMENT_RESULT` processed (rows 9, 17) is a conditional update of the outbox row after Temporal confirmation (§3.5.1 line 460), not a third Booking transaction. Relay polling and relay progress are not commit points in this diagram (Open Question 1).

## Relay invariant

If Commit boundary 1 committed, the event is durable and the relay will eventually deliver it — at-least-once, with every consumer idempotent (§2.4 line 168); no cross-system exactly-once guarantee is claimed (§2.4 line 170). The return path contains no `Payment → Booking` code dependency (§2.5 line 182): Payment writes its own schema, the relay wires the modules at the Worker application level, Booking records the command idempotently by `eventId`, and the Dispatcher Signals the Workflow. The path is mandatory at MVP and is not migrated to Kafka after CDC (§2.5 line 189); Kafka is not required to complete a purchase (§2.5 line 180), so no Kafka participant or arrow appears. Relay and Dispatcher lag are observable through `outbox_oldest_event_age` and `workflow_command_outbox_lag` with alerts (§3.5.1 line 460) — a silent stall is not allowed.

## Notes

- **Generic result, typed payload.** One `PAYMENT_RESULT` command type serves authorize, capture, void and refund results; the operation type and `paymentOperationId` travel in the payload. The `event_type` vocabulary itself is not fixed by the spec (Open Question 4).
- **Relay is wiring, not a module.** The polling relay runs inside the Worker application and is not a module-to-module code dependency (docs/diagrams/module-dependencies.md); it reads Payment's `outbox_events` and calls Booking's input adapter only.
- **No terminal check here.** §3.5.1 (line 462) fixes the pre-start status check for `START` only; whether a `PAYMENT_RESULT` Signal is checked against a terminal Booking is Open Question 3, not drawn.
- **Unknown outcomes are not drawn.** A reliable result is the only case here; `UNKNOWN` / `RECONCILIATION_REQUIRED` resolution by inquiry or webhook belongs to tasks 1.5-07 and 1.5-08, and the resource stays `HELD` (released only by TTL) or `ALLOCATED` until a reliable result.
- **Out of scope here, by design:** the PSP call and webhook/inquiry confirmation (1.5-01, 1.5-07, 1.5-08), Fraud Check and Inventory hold (1.5-01), durable Booking creation and Workflow start (1.5-03), cancel arbitration (1.5-11).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Payment result — state change + `outbox_events` row in one Payment transaction | After commit, before relay poll | Polling Relay | Re-polls `outbox_events` with `FOR UPDATE SKIP LOCKED`; the event is durable and visible to the next poll (§7.2 line 1217; §2.5 line 185) | Same `eventId`; at-least-once, no exactly-once claim (§2.4) | No `Payment → Booking` dependency; Kafka not required (§2.5) |
| 2 | Booking inbox + command — `booking_inbox` insert by `eventId` + `PAYMENT_RESULT` in `workflow_command_outbox` | After commit, before Dispatcher dispatch | Command Dispatcher | Dispatches the durable `PAYMENT_RESULT` by lease; expired lease is picked up after restart (§3.5.1 line 460) | Unique `eventId` in inbox — duplicate delivery finishes without a second command (§2.5 line 186) | Exactly one `PAYMENT_RESULT` command per `eventId` |
| 3 | `PAYMENT_RESULT` marked processed (conditional update after Temporal confirmation) | After Signal receipt, before marking | Command Dispatcher | Re-dispatches the same `command_id`; the Workflow drops the duplicate and confirms again, then marking proceeds (§3.5.1 line 460) | Same `command_id` | No second effect from a repeated Signal |
| — | Transaction rolls back (no commit) | Before any commit | Payment / Booking respectively | The state change and its outbox/inbox row are one transaction — both are absent; the source retries by `paymentOperationId` / `eventId` | Stable IDs only | No half-recorded result |

Relay progress marking / storage is not fixed (Open Question 1, risks.md R-49): recovery here relies on the inbox dedup point, not on relay progress.

## Open Questions

1. **Relay progress marking and storage (risks.md R-49, new).** §7.2 (line 1217) fixes `FOR UPDATE SKIP LOCKED` polling and that relay progress is stored separately from the CDC position, but names no progress table, field or marking rule — so this diagram draws no "mark progress" arrow and deduplication happens only at the Booking inbox. Gate: ADR-010 (task 4.8-01).
2. **Physical `booking_inbox` table (risks.md R-14, accepted, pending ADR-010).** §6.3 lists no inbox table although §2.5 (line 186) and §7.5 (lines 1287–1289) require one; the developer accepted variant A (`booking_inbox` in the booking schema, `event_id` PK) in task 1.3-05. Drawn here as [ACCEPTED — pending ADR-010]; formalization in ADR-010 (task 4.8-01) and migration 4.8-11.
3. **Terminal guard before a `PAYMENT_RESULT` Signal (risks.md R-50, new).** §3.5.1 (line 462) fixes the pre-start terminal-status check for `START` only; no text fixes whether the Dispatcher checks the Booking status before dispatching `PAYMENT_RESULT` to a terminal Booking. Gate: ADR-010 (task 4.8-02), behaviour task 4.10-04.
4. **`event_type` vocabulary for payment-result events.** §7.2 (lines 1205–1215) fixes the outbox fields but names no `event_type` values for Payment results; this diagram uses the generic `PAYMENT_RESULT` command type with the operation type in the payload. Doc-local. Gate: ADR-014 (task 5.1-03).
5. **Signal confirmation semantics for marking processed.** §3.5.1 (line 460) fixes that the Dispatcher marks a record processed only after Temporal confirmation, but does not name what confirmation a `PAYMENT_RESULT` Signal returns (rows 8, 16, 19 draw receipt/duplicate-drop as the confirmation). Doc-local. Gate: ADR-010 (task 4.8-01).
6. **Replenishment rule (restated from sibling convention).** New ambiguities found by later tasks are appended to this section, each with a named gate; project-level risks and deviations are registered in `docs/architecture/risks.md`.
