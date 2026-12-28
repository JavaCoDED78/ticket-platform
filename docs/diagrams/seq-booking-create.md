<!-- Conventions: living document for Sprint 1 diagram task 1.5-03 (docs/plan/superpowers/sprint1_agent_tasks.md lines 950-978; docs/plan/sprints_v2_14.md line 111). Every message cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: durable Booking creation and Workflow start only — POST /bookings, the one Booking transaction, 202, Dispatcher, start, and the two repeats (duplicate POST, repeat START / AlreadyStarted). Fraud Check, Inventory hold and everything after the start (tasks 1.5-01, 1.5-02) are deliberately not drawn; they are referenced from the closing Note. Decisions fixed for this diagram: D1 — the diagram stops at start confirmation and marking the command processed; D2 — exactly five participants (Client, API, Booking, Dispatcher, Workflow); D3 — 202 returns immediately after Commit boundary 1, before the Dispatcher picks the command up, as in tasks 1.5-01 and 1.5-02; D4 — type-neutral core, GA booking_item_units are a conditional element of the same transaction; D5 — both repeat layers are drawn as alt branches; D6 — the pre-start terminal-status check is drawn, terminal handling and Temporal retention stay [PROPOSED] with named gates. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Sequence Diagram: Booking Creation, `workflow_command_outbox` and Workflow Start

This document implements Sprint 1 task 1.5-03 (docs/plan/superpowers/sprint1_agent_tasks.md lines 950-978; docs/plan/sprints_v2_14.md line 111): a `sequenceDiagram` of durable Booking creation — `POST`, the Booking transaction, the `202` response, the Command Dispatcher, the Workflow start, and the repeat `START` with `AlreadyStarted`. Done-when criteria, verbatim: «отмечены commit boundaries», «Нет Signal или старта прямо из REST-обработчика». The diagram relies on docs/spec/v2_14.md sections §3.5.1 (durable creation, `workflow_command_outbox`, Dispatcher), §3.5.2 (purchase API), §5.1 (Booking status list), §6.3 (Booking schema), §6.7.1 (idempotency) and §11.2 scenario 19. Vocabulary follows docs/architecture/glossary.md; the Booking transitions drawn here are rows 1–2 of `docs/diagrams/state-booking.md`, and this diagram invents no transition those tasks do not already draw.

```mermaid
sequenceDiagram
    participant Client
    participant API as REST adapter (API)
    participant Booking
    participant Dispatcher as Command Dispatcher
    participant Workflow as Booking Workflow

    Client->>API: POST /bookings — eventId, items (seatIds or ticketTypeId + quantity N), Idempotency-Key
    alt repeat POST — same Idempotency-Key and request hash
        API->>Booking: check booking_idempotency — (scope, idempotency_key, request hash)
        Booking->>API: stored result — bookingId, statusUrl
        API->>Client: 202 Accepted (stored) — bookingId, statusUrl
    else first POST
        Note over API,Booking: Commit boundary 1 — one Booking transaction: HOLD_PENDING, (GA) N booking_item_units PENDING, reservationId, request hash, START in workflow_command_outbox
        API->>Booking: durable create — HOLD_PENDING, bookingId, reservationId (pre-generated), request hash, START in workflow_command_outbox
        API->>Client: 202 Accepted — bookingId, statusUrl, HOLD_PENDING
        Dispatcher->>Booking: read durable START — command_id, workflowId = bookingId, lease, attempt_count
        Dispatcher->>Booking: check Booking status — not terminal
        Note over Dispatcher,Booking: terminal Booking — no start, command handling [PROPOSED] (Open Question 1)
        Dispatcher->>Workflow: start Workflow — workflowId = bookingId, WorkflowIdReusePolicy = REJECT_DUPLICATE
        Workflow->>Dispatcher: start confirmed
        Dispatcher->>Booking: mark START processed — status, dispatched_at, attempt_count
        alt repeat START — lease expired or worker crashed after start
            Dispatcher->>Booking: re-read START — lease_until expired, attempt_count++
            Dispatcher->>Workflow: start Workflow again — workflowId = bookingId, REJECT_DUPLICATE
            Workflow->>Dispatcher: AlreadyStarted
            Dispatcher->>Booking: check existing Workflow and Booking status
            Dispatcher->>Booking: mark START processed — after check
        end
    end
    Note over Workflow: Workflow continues — Fraud Check, then Inventory hold (tasks 1.5-01, 1.5-02)
```

## Steps

Every arrow in the mermaid block above has exactly one row here, and vice versa — 16 arrows, plus the closing Workflow Note as row 17. The two intermediate Notes (commit boundary, terminal guard) are annotations on rows 5 and 8, not arrows.

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| 1 | Client → API | `POST /bookings` — eventId, items, `Idempotency-Key` | Purchase request; owner check applies to every mutating request | §3.5.1 (line 444); §3.5.2 (line 474) |
| 2 | API → Booking | check `booking_idempotency` — `(scope, idempotency_key, request hash)` | Duplicate POST with the same key and hash returns the stored result and creates no new command; same key with a different hash is a conflict and creates no new effect | §6.7.1 (line 1125); §6.3 (line 1058) |
| 3 | Booking → API | stored result — `bookingId`, `statusUrl` | The stored response is returned, not a new Booking | §6.7.1 (line 1125) |
| 4 | API → Client | `202 Accepted` (stored) — `bookingId`, `statusUrl` | The client reuses the original booking; no second `START` exists | §3.5.2 (line 468); §6.7.1 (line 1125) |
| 5 | API → Booking | durable create — `HOLD_PENDING`, `bookingId`, `reservationId` (pre-generated), request hash, `START` in `workflow_command_outbox` | Commit boundary 1: one Booking transaction writes the order, `reservationId` and the durable command together; for GA it also writes N `booking_item_units` in `PENDING`. The command is durable, not a Signal from the REST handler | §3.5.1 (lines 445, 456); §6.3 (lines 1059, 1062); §3.4.2 (line 354) |
| 6 | API → Client | `202 Accepted` — `bookingId`, `statusUrl`, `HOLD_PENDING` | The client does not wait for the Dispatcher or the hold; `HELD` arrives via GET/polling or notification | §3.5.1 (line 450); §3.5.2 (line 468) |
| 7 | Dispatcher → Booking | read durable `START` — `command_id`, `workflowId = bookingId`, lease, `attempt_count` | Dispatcher uses lease/conditional update, sends commands of one Booking in creation order, and marks a record processed only after Temporal confirms | §3.5.1 (lines 446, 460) |
| 8 | Dispatcher → Booking | check Booking status — not terminal | Before start the Dispatcher checks the Booking status: a terminal order is never started again. The terminal set itself is [PROPOSED] (Open Question 1) | §3.5.1 (line 462); §5.1 (lines 929-943) |
| 9 | Dispatcher → Workflow | start Workflow — `workflowId = bookingId`, `REJECT_DUPLICATE` | A repeat start with the same Workflow ID creates no second business process | §3.5.1 (lines 446, 462) |
| 10 | Workflow → Dispatcher | start confirmed | Temporal confirmation is the precondition for marking the command processed | §3.5.1 (line 460) |
| 11 | Dispatcher → Booking | mark `START` processed — `status`, `dispatched_at`, `attempt_count` | Conditional update of the outbox row, only after confirmation; a crash between confirmation and marking leads to the repeat branch, not to a second Workflow | §3.5.1 (line 460); §11.2 scenario 19 (line 1570) |
| 12 | Dispatcher → Booking | re-read `START` — `lease_until` expired, `attempt_count++` | Records with an expired lease are picked up by another instance or after restart; this covers a crash after commit but before start (scenario 19) and after a confirmed start whose marking was lost | §3.5.1 (line 460); §11.2 scenario 19 (line 1570) |
| 13 | Dispatcher → Workflow | start Workflow again — `workflowId = bookingId`, `REJECT_DUPLICATE` | The repeat is a start attempt, not a Signal and not a new command | §3.5.1 (lines 446, 462) |
| 14 | Workflow → Dispatcher | `AlreadyStarted` | `REJECT_DUPLICATE` rejects the second start while the Workflow ID is still within Temporal retention | §3.5.1 (line 462) |
| 15 | Dispatcher → Booking | check existing Workflow and Booking status | After `AlreadyStarted` the command is treated as processed only after checking the existing Workflow | §3.5.1 (line 462) |
| 16 | Dispatcher → Booking | mark `START` processed — after check | Same conditional update as row 11; exactly one Workflow exists for this `bookingId` | §3.5.1 (lines 460, 462) |
| 17 | Workflow (Note) | Workflow continues — Fraud Check, then Inventory hold | Boundary of this diagram: the next steps are drawn in tasks 1.5-01 and 1.5-02 | §3.5.1 (line 447) |

## Operation IDs

| ID | Created by / when | Scope | Repeat behaviour | Status |
|---|---|---|---|---|
| `bookingId` | Booking, in the `HOLD_PENDING` transaction (row 5) | One order | Repeat `POST /bookings` with the same key and hash returns the stored result; different hash is a conflict | [SPECIFIED] §3.5.1 (line 445); §6.7.1 (line 1125) |
| `reservationId` | Booking, before the first Inventory call (row 5); unchanged across retries | One Inventory hold | Stored in `bookings` before any Inventory call; repeat `hold` with the same ID and payload returns the stored result | [SPECIFIED] §3.5.1 (lines 445, 454); §6.3 (line 1062) |
| `command_id` | Booking, in `workflow_command_outbox` with the status change (row 5) | One durable command (`START`, `PAY_REQUESTED`, …) | Workflow drops a repeated Signal by `command_id`; a repeat start is handled by `REJECT_DUPLICATE` / `AlreadyStarted` | [SPECIFIED] §3.5.1 (lines 456, 460) |
| `workflowId` | Dispatcher, at Workflow start (row 9); `workflowId = bookingId` | One Booking Workflow | `REJECT_DUPLICATE`; `AlreadyStarted` is treated as processed after checking the existing Workflow | [SPECIFIED] §3.5.1 (line 462) |
| `bookingItemUnitId` (`unit_id`) | Booking, in the `HOLD_PENDING` transaction (row 5), one per GA unit | One `booking_item_units` row, unique `(booking_item_id, unit_number)` | Stable business reference for Ticketing; a repeat issuance by the same unit creates no duplicate. GA only — Reserved Seating has no units | [SPECIFIED] §6.3 (line 1064) |
| `Idempotency-Key` | Client, on every mutating request (row 1) | HTTP API level, scoped by user/tenant + operation type | Same key + identical request hash → stored result; same key + different hash → conflict | [SPECIFIED] §3.5.2 (line 474); §6.7.1 (line 1125) |

## Commit boundaries

There is exactly one durable commit point in this diagram:

1. **Booking creation (row 5)** — one Booking transaction writes `HOLD_PENDING`, `bookingId`, `reservationId`, request hash, the `START` command in `workflow_command_outbox`, and, for GA, all N `booking_item_units` in `PENDING`. If the transaction rolls back, no order and no command exist; if it commits, the command exists before any Inventory call and before any Workflow start. The command's sequence number is the first one for this Booking [PROPOSED] — §3.5.1 (line 458) fixes only that a per-Booking sequence number exists. Gate: ADR-010 (task 4.8-01).

Marking `START` processed (rows 11, 16) is a conditional update of the outbox row after Temporal confirmation (§3.5.1 line 460), not a second Booking transaction. No external call — Temporal start, Inventory, PSP — happens inside a database transaction. The `202` (row 6) is returned after Commit boundary 1 and before the Dispatcher picks the command up: the response is durable, the Workflow start is not on the request path.

## Durable-start invariant

If Commit boundary 1 committed, a `START` command exists and the Dispatcher will eventually dispatch it — a crash after commit but before start (scenario 19, §11.2 line 1570) is recovered from `workflow_command_outbox`, not from client retry. If Commit boundary 1 rolled back, no command exists and the client retry creates the first one. Exactly one Booking Workflow exists per `bookingId`: `workflowId = bookingId` with `REJECT_DUPLICATE`, plus the pre-start terminal-status check, plus the `AlreadyStarted` check. `START` is a start, not a Signal: no Signal is sent from the REST handler, and the Dispatcher is the only sender of starts and Signals (§3.5.1 lines 456, 460).

## Notes

- **Type-neutral core.** Reserved Seating and General Admission share the creation protocol of §3.5.1; only the input (seat set vs `ticketTypeId` + quantity) and the conditional N units differ. Multi-item GA hold mapping is not fixed (risks.md R-45, gate ADR-002) and is not drawn here.
- **Dispatcher is a Worker runtime.** The Command Dispatcher runs in the Worker Application (§3.5.1 line 460), not in the REST handler; lag is observable through `workflow_command_outbox_lag` and `outbox_oldest_event_age` with alerts — a silent stall is not allowed.
- **Transient errors are retried, not marked.** The Dispatcher retries temporary errors and keeps `attempt_count`, `next_attempt_at` and `last_error` on the row (§3.5.1 lines 458, 460); only Temporal confirmation marks the command processed.
- **No `HOLD_ACTIVE`.** The created order is `HOLD_PENDING`, then `HELD` after the hold (risks.md R-11, resolved; tasks 1.5-01, 1.5-02).
- **Out of scope here, by design:** Fraud Check and Inventory hold (1.5-01, 1.5-02), the Payment-result relay (1.5-04), release-before-hold and expiry/allocate races (1.5-05, 1.5-06), unknown authorize/capture (1.5-07, 1.5-08), 3-D Secure (1.5-09, 1.5-10), cancel arbitration (1.5-11).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Booking creation — `HOLD_PENDING`, `bookingId`, `reservationId`, request hash, `START` in `workflow_command_outbox` (GA: N `booking_item_units` `PENDING`) | After commit, before Dispatcher dispatch | Command Dispatcher | Picks up the durable `START` by lease/conditional update; expired `lease_until` is picked up by another instance or after restart (§3.5.1 line 460) | `workflowId = bookingId`, `REJECT_DUPLICATE`; repeat start → `AlreadyStarted`, then check existing Workflow (§3.5.1 line 462) | Exactly one Workflow per `bookingId`; no command without commit (§11.2 scenario 19) |
| 2 | `START` marked processed (conditional update after Temporal confirmation) | After confirmation, before marking | Command Dispatcher | Re-reads the unmarked record after lease expiry, retries the start, gets `AlreadyStarted`, checks the existing Workflow, then marks (§3.5.1 lines 460, 462) | Same `command_id`; processed only after confirmation | No second business process for one `bookingId` |
| — | Transaction rolls back (no commit) | Before any commit | Client | Retries `POST /bookings` with the same `Idempotency-Key`; no order and no command exist (§6.7.1 line 1125) | Same key + hash → stored result; different hash → conflict | No partial order (§3.5.1 line 445) |

Terminal-Booking handling of the `START` record is not fixed (Open Question 1, risks.md R-48) and is not drawn as a recovery path here.

## Open Questions

1. **Terminal handling of a `START` record (risks.md R-48).** The terminal set itself (`CANCELLED`, `EXPIRED`, `FAILED`; `CONFIRMED` non-terminal) was decided in task 1.4-02 (risks.md R-18) and is canonical in ADR-010, so row 8 draws the pre-start check against that set. What §3.5.1 (line 462) does not fix is the handling of the `START` record itself when the Booking is already terminal — mark processed, drop, or leave for another command. Gate: task 4.10-04, ADR-010 (task 4.8-02).
2. **Temporal retention value (risks.md R-47, new).** §3.5.1 (line 462) fixes `REJECT_DUPLICATE` only within Temporal retention and names no duration. After retention expires the policy no longer rejects a duplicate start, so the pre-start status check (row 8) is the only remaining guard, and its handling for a terminal Booking is Open Question 1. Gate: tasks 4.10-03, 4.10-05, ADR-010 (task 4.8-01).
3. **Lease and retry schedule values.** §3.5.1 (lines 458, 460) fixes the fields (`lease_until`, `next_attempt_at`, `attempt_count`) and the expired-lease pickup, but no lease duration or backoff schedule. Doc-local: no state-machine semantics are affected, the values belong to the Dispatcher implementation. Gate: tasks 4.10-08, 4.10-09.
4. **Replenishment rule (restated from sibling convention).** New ambiguities found by later tasks are appended to this section, each with a named gate; project-level risks and deviations are registered in `docs/architecture/risks.md`.
