<!-- Conventions: living document for Sprint 1 diagram task 1.5-02 (docs/plan/superpowers/sprint1_agent_tasks.md lines 917-951; docs/plan/sprints_v2_14.md line 110). Every message cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: General Admission happy path only — one booking_item, one ticketTypeId, quantity N — from POST /bookings to CONFIRMED, plus the EXPIRED/CANCELLED unit-deactivation exits drawn as alt branches. Multi-item bookings, durable-start detail (1.5-03), the Payment-result relay (1.5-04), 3-D Secure (1.5-09), unknown outcomes (1.5-07, 1.5-08) and cancel races (1.5-11) are deliberately not drawn; they are referenced from Notes and Open Questions. Decisions fixed for this diagram: D1 — the nine participants of task 1.5-01, reused unchanged (§4.3: "Процесс аналогичен Reserved Seating"); D2 — deactivation is an alt branch of the main diagram, not a second diagram; D3 — one booking_item (one ticketTypeId, quantity N), multi-item is a [PROPOSED] generalization in Notes; D4 — only PENDING is a specified unit status, deactivation wording follows §3.4.2; D5 — each issuance carries both ticketIssuanceId and unit_id (bookingItemUnitId); D6 — GA hold/allocate/confirmSold move quantity n between the five counters of state-inventory-ga.md; D7 — file structure mirrors seq-purchase-rs.md. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Sequence Diagram: General Admission Purchase with `booking_item_units`

This document implements Sprint 1 task 1.5-02 (docs/plan/superpowers/sprint1_agent_tasks.md lines 917-951; docs/plan/sprints_v2_14.md line 110): a `sequenceDiagram` of the General Admission purchase showing the transaction that creates N `booking_item_units`, the transaction boundaries, and the deactivation of units on `EXPIRED`/`CANCELLED`. Done-when criteria, verbatim: «показана транзакция создания N units», «Видны границы транзакции и деактивация units при EXPIRED/CANCELLED». The diagram relies on docs/spec/v2_14.md sections §3.4.2 (GA quota counter, units), §3.4.3 (inventory states), §3.4.4 (hold TTL), §3.5.1 (durable creation, `workflow_command_outbox`, Dispatcher), §3.5.2 (purchase API), §3.5.3 (pay, authorize/allocate/capture, issuance), §3.6.1 (Payment operations and idempotency), §3.7 (GA issuance), §4.3 (the GA purchase and invariant), §5.1–§5.5 (status lists and invariants), §6.2–§6.5 (inventory, booking, payment and ticketing schemas), §7.1 (who calls whom) and §11.2 scenario 27. Vocabulary follows docs/architecture/glossary.md; the state machines drawn here are the projections of tasks 1.4-01 (Booking) and 1.4-05 (Inventory GA), and this diagram invents no transition those tasks do not already draw. The GA quota granularity per `(eventId, ticketTypeId)` is an accepted decision, recorded in `docs/architecture/risks.md` as R-13.

```mermaid
sequenceDiagram
    participant Client
    participant API as REST adapter (API)
    participant Booking
    participant Dispatcher as Command Dispatcher
    participant Workflow as Booking Workflow
    participant Inventory
    participant Payment
    participant PSP
    participant Ticketing

    Client->>API: POST /bookings — eventId, ticketTypeId, quantity N, Idempotency-Key
    Note over API,Booking: Commit boundary 1 — one Booking transaction
    API->>Booking: durable create — HOLD_PENDING, bookingId, reservationId (pre-generated), booking_item snapshot, N booking_item_units PENDING, request hash, START in workflow_command_outbox
    API->>Client: 202 Accepted — bookingId, statusUrl
    Dispatcher->>Booking: read durable START — command_id, workflowId = bookingId
    Dispatcher->>Workflow: start Workflow — WorkflowIdReusePolicy = REJECT_DUPLICATE
    activate Workflow
    Workflow->>Workflow: Fraud Check — ALLOW
    Workflow->>Inventory: hold(reservationId, bookingId, eventId, ticketTypeId, quantity N, offer version) — idempotency key
    Note over Inventory: one local transaction, conditional atomic update available_quantity >= requested_quantity, counter update last after flush: AVAILABLE -N, HELD +N
    Inventory->>Workflow: hold confirmed
    Workflow->>Booking: fix HELD + immutable price snapshot
    Client->>API: GET /bookings/{id}
    API->>Client: HELD — hold_expires_at / TTL remaining

    alt EXPIRED — hold_expires_at reached, release confirmed by the Inventory sweeper
        Workflow->>Inventory: release state check by reservationId — sweeper-owned conditional release
        Inventory->>Workflow: release confirmed — HELD -N, AVAILABLE +N
        Workflow->>Booking: EXPIRED — deactivate all N units (cancelled/inactive) [PROPOSED]
    else CANCELLED — cancel before authorize, or RESERVATION_CANCELLED from an early release
        Workflow->>Booking: CANCELLED — deactivate all N units (cancelled/inactive) [PROPOSED], no hold retry
    else Happy path — pay
        Client->>API: POST /bookings/{id}/pay — Idempotency-Key
        Note over API,Booking: Commit boundary 2 — one Booking transaction
        API->>Booking: record intent — PAYMENT_PENDING, PAY_REQUESTED in workflow_command_outbox
        API->>Client: 202 Accepted — current status
        Dispatcher->>Workflow: Signal PAY_REQUESTED — command_id
        Workflow->>Payment: AUTHORIZE — paymentId [PROPOSED], paymentOperationId (authorize), idempotency key, amount in minor units
        activate Payment
        Payment->>PSP: authorize — SENT recorded before the call, call outside any DB transaction
        PSP->>Payment: authorize confirmed — verified webhook / status inquiry only
        Payment->>Workflow: AUTHORIZED — authorize operation SUCCEEDED
        deactivate Payment
        Workflow->>Inventory: allocate(reservationId, bookingId, authorize paymentOperationId) — hold still valid, sales open: HELD -N, ALLOCATED +N
        Inventory->>Workflow: ALLOCATED
        Workflow->>Payment: CAPTURE — paymentOperationId (capture, distinct), after confirmed ALLOCATED
        activate Payment
        Payment->>PSP: capture — SENT recorded before the call
        PSP->>Payment: capture confirmed — verified webhook / status inquiry
        Payment->>Workflow: CAPTURED — capture operation SUCCEEDED
        deactivate Payment
        Workflow->>Inventory: confirmSold(reservationId, bookingId, capture paymentOperationId) — ALLOCATED -N, SOLD +N
        Inventory->>Workflow: SOLD
        loop one ticket per active unit (N)
            Workflow->>Ticketing: issue — ticketIssuanceId (per unit), unit_id (bookingItemUnitId), eventId + ticketTypeId
            Ticketing->>Workflow: ISSUED — ticketId
        end
        Workflow->>Booking: all N issuance confirmed — CONFIRMED only after SOLD + all issuance
    end
    deactivate Workflow
    Client->>API: GET /bookings/{id}
    API->>Client: status per branch — CONFIRMED / EXPIRED / CANCELLED
    Note over Booking: after CONFIRMED, Booking outbox_events initiates non-critical notifications / analytics asynchronously — their failure does not roll back the purchase
```

## Steps

Every arrow in the mermaid block above has exactly one row here, and vice versa — 36 arrows, plus the closing outbox Note as row 37. Booking transitions are rows 1, 2, 4 and 8 of `docs/diagrams/state-booking.md`; Inventory transitions are rows 2, 4 and 7 of `docs/diagrams/state-inventory-ga.md`; Payment Operation transitions are rows 1–3 of `docs/diagrams/state-payment-operation.md` (per operation type); the Ticket entry is row 1 of `docs/diagrams/state-ticket.md`.

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| 1 | Client → API | `POST /bookings` — eventId, ticketTypeId, quantity N, `Idempotency-Key` | Purchase request, one booking_item | §3.5.1 (line 444); §3.5.2 (line 468); §4.3 (line 842) |
| 2 | API → Booking | durable create — `HOLD_PENDING`, `bookingId`, `reservationId` (pre-generated), booking_item snapshot, N `booking_item_units` `PENDING`, request hash, `START` in `workflow_command_outbox` | Commit boundary 1: `reservationId` is stored before any Inventory call; N units are created in the same transaction as the Booking; the command is durable, not a Signal from the REST handler | §3.5.1 (line 445); §3.4.2 (line 354); §3.7 (line 621); §6.3 (lines 1056, 1062, 1064) |
| 3 | API → Client | `202 Accepted` — `bookingId`, `statusUrl` | The client does not wait for the hold | §3.5.1 (line 450); §3.5.2 (line 468) |
| 4 | Dispatcher → Booking | read durable `START` — `command_id`, `workflowId = bookingId` | Dispatcher uses lease/conditional update and marks the command processed only after Temporal confirms | §3.5.1 (lines 446, 460, 462) |
| 5 | Dispatcher → Workflow | start Workflow — `REJECT_DUPLICATE` | A repeat start with the same Workflow ID creates no second business process | §3.5.1 (lines 446, 462) |
| 6 | Workflow → Workflow | Fraud Check — `ALLOW` | Internal to the Booking module (§3.8); only `ALLOW` proceeds to `hold`. `REVIEW`/`DENY` are not drawn (Open Questions 3) | §3.5.1 (line 447); §3.8 (line 633) |
| 7 | Workflow → Inventory | `hold(reservationId, bookingId, eventId, ticketTypeId, quantity N, offer version)` — idempotency key | One atomic conditional update against the quota of the item's type: `available_quantity >= requested_quantity`; reservation, command and outbox are flushed first, the counter update is the last action of the transaction | §3.4.2 (lines 348, 352, 356); §3.5.1 (line 447); §7.1 (line 1170); `state-inventory-ga.md` row 2 |
| 8 | Inventory → Workflow | hold confirmed | `AVAILABLE -N`, `HELD +N` for the `(eventId, ticketTypeId)` pair; repeat with the same ID and payload returns the stored result | §3.4.3 (line 368); §3.4.2 (line 356); §3.5.1 (line 448) |
| 9 | Workflow → Booking | fix `HELD` + immutable price snapshot | Price, currency, fees and offer version are frozen for this hold | §3.5.1 (line 449); §6.3 (line 1062) |
| 10 | Client → API | `GET /bookings/{id}` | Status polling | §3.5.2 (line 469) |
| 11 | API → Client | `HELD` — `hold_expires_at` / TTL remaining | Client learns the hold is active before paying | §3.5.1 (line 450); §3.4.4 (line 384) |
| 12 | Workflow → Inventory | release state check by `reservationId` — sweeper-owned conditional release | Expiry is owned by the Inventory sweeper; the Workflow waits for the deadline and then queries Inventory. Release is conditional: still `HELD`, `reservationId` match, `hold_expires_at <= database_now()` | §3.4.4 (lines 388, 392, 396); `state-inventory-ga.md` row 5 |
| 13 | Inventory → Workflow | release confirmed — `HELD -N`, `AVAILABLE +N` | Only a confirmed release moves the counter; TTL alone never does | §3.4.4 (lines 392, 396); §4.3 (line 848); `state-inventory-ga.md` row 5 |
| 14 | Workflow → Booking | `EXPIRED` — deactivate all N units (cancelled/inactive) [PROPOSED] | Deactivated units are not passed to Ticketing; `EXPIRED` is set only after the confirmed release | §3.4.2 (line 354); §4.3 (line 842); §3.4.4 (line 396); `state-booking.md` row 5 |
| 15 | Workflow → Booking | `CANCELLED` — deactivate all N units (cancelled/inactive) [PROPOSED], no hold retry | Covers cancel before authorize and the `RESERVATION_CANCELLED` refusal from an early release; units are marked cancelled | §3.5.1 (line 449); §4.3 (line 842); `state-booking.md` rows 3, 6 |
| 16 | Client → API | `POST /bookings/{id}/pay` — `Idempotency-Key` | Pay intent; allowed only at `HELD` with TTL remaining at least the §3.13 minimum | §3.5.3 (line 478); §3.5.2 (line 470) |
| 17 | API → Booking | record intent — `PAYMENT_PENDING`, `PAY_REQUESTED` in `workflow_command_outbox` | Commit boundary 2; a repeat Signal creates no second payment | §3.5.3 (line 479); §3.5.1 (line 456) |
| 18 | API → Client | `202 Accepted` — current status | The intent is durable before the Workflow acts | §3.5.2 (line 470) |
| 19 | Dispatcher → Workflow | Signal `PAY_REQUESTED` — `command_id` | The Signal comes only from the Dispatcher, never from the REST handler | §3.5.3 (line 479); §3.5.1 (line 456) |
| 20 | Workflow → Payment | `AUTHORIZE` — `paymentId` `[PROPOSED]`, `paymentOperationId` (authorize), idempotency key, amount in minor units | One operation record, created before the PSP call; `paymentId` creation is not fixed by the spec (Open Questions 1) | §3.5.3 (line 480); §3.6.1 (lines 544, 546) |
| 21 | Payment → PSP | authorize — `SENT` recorded before the call, call outside any DB transaction | No external call inside a transaction; a transport timeout would be `UNKNOWN`, never `FAILED` | §3.6.1 (line 544); §3.6.1 (line 548) |
| 22 | PSP → Payment | authorize confirmed — verified webhook / status inquiry only | A browser return is not proof of payment; the source of truth is a signed webhook or server-to-server inquiry | §3.5.3 (line 482) |
| 23 | Payment → Workflow | `AUTHORIZED` — authorize operation `SUCCEEDED` | Only a reliably confirmed authorize continues | §3.5.3 (line 483) |
| 24 | Workflow → Inventory | `allocate(reservationId, bookingId, authorize paymentOperationId)` — hold still valid, sales open: `HELD -N`, `ALLOCATED +N` | Conditional transition: `reservationId` match, hold not expired, sales open; exactly one of expiry/allocate wins | §3.4.4 (line 390); §3.5.3 (line 483); `state-inventory-ga.md` row 4 |
| 25 | Inventory → Workflow | `ALLOCATED` | The quantity no longer expires by TTL | §3.4.3 (line 364) |
| 26 | Workflow → Payment | `CAPTURE` — `paymentOperationId` (capture, distinct), after confirmed `ALLOCATED` | Capture is a separate operation record from authorize | §3.5.3 (line 484); §3.6.1 (line 544) |
| 27 | Payment → PSP | capture — `SENT` recorded before the call | Same no-call-in-transaction rule as authorize | §3.6.1 (line 544) |
| 28 | PSP → Payment | capture confirmed — verified webhook / status inquiry | Only a confirmed capture moves Inventory | §3.5.3 (line 485) |
| 29 | Payment → Workflow | `CAPTURED` — capture operation `SUCCEEDED` | Capture reliably confirmed | §3.5.3 (line 485) |
| 30 | Workflow → Inventory | `confirmSold(reservationId, bookingId, capture paymentOperationId)` — `ALLOCATED -N`, `SOLD +N` | Idempotent `confirm` command; whole reservation quantity only | §3.5.3 (line 485); §5.3 (line 972); `state-inventory-ga.md` row 7 |
| 31 | Inventory → Workflow | `SOLD` | Sale is fixed only on a confirmed capture | §3.4.3 (line 368); §4.3 (line 842) |
| 32 | Workflow → Ticketing | `issue` per active unit — `ticketIssuanceId` (per unit), `unit_id` (`bookingItemUnitId`), `eventId` + `ticketTypeId` | One ticket per active unit; idempotency applies separately to each unit; at most one active ticket per `booking_item_unit_id` | §3.7 (lines 610, 621); §6.5 (line 1090); §7.1 (line 1172) |
| 33 | Ticketing → Workflow | `ISSUED` — `ticketId` per unit | N units → N unique tickets (§11.2 scenario 27) | §3.7 (line 621); §5.5 (line 1001) |
| 34 | Workflow → Booking | all N issuance confirmed — `CONFIRMED` only after `SOLD` + all issuance | `CONFIRMED` requires a confirmed capture, `SOLD` and issuance of every unit | §3.5.3 (line 486); §5.5 (line 1005); `state-booking.md` row 8 |
| 35 | Client → API | `GET /bookings/{id}` | Final status polling | §3.5.2 (line 469) |
| 36 | API → Client | status per branch — `CONFIRMED` / `EXPIRED` / `CANCELLED` | Terminal happy-path outcome is `CONFIRMED`; the `alt` branches end in `EXPIRED` or `CANCELLED` | §5.1 (line 929); §4.3 (line 842) |
| 37 | Booking (Note) | outbox initiates non-critical notifications / analytics asynchronously | Non-critical contour; its failure does not roll back the purchase | §4.2 (line 836) |

## Operation IDs

Every command is tied to the stable business IDs of §3.5.5 (lines 515–524) and §4.2 (line 838). A repeat of any command returns the stored result and creates no new business effect (§5.5 line 995).

| ID | Created by / when | Scope | Repeat behaviour | Status |
|---|---|---|---|---|
| `bookingId` | Booking, in the `HOLD_PENDING` transaction (row 2) | One order | Repeat `POST /bookings` with the same key and hash returns the stored result; different hash is a conflict | [SPECIFIED] §3.5.1 (line 445); §3.5.2 (line 474) |
| `reservationId` | Booking, before the first Inventory call (row 2); unchanged across retries | One Inventory reservation (one quota, one quantity) | Repeat `hold` with the same ID and payload returns the stored result; after a `release` no new `hold` with this ID is possible | [SPECIFIED] §3.5.1 (lines 445, 449); §3.4.2 (line 356); §5.5 (line 993) |
| `workflowId` | Dispatcher, at Workflow start (row 5); `workflowId = bookingId` | One Booking Workflow | `REJECT_DUPLICATE`; `AlreadyStarted` is treated as processed after checking the existing Workflow | [SPECIFIED] §3.5.1 (line 462) |
| `command_id` | Booking, in `workflow_command_outbox` with the status change (rows 2, 17) | One durable command (`START`, `PAY_REQUESTED`, …) | Workflow drops a repeated Signal by `command_id` | [SPECIFIED] §3.5.1 (lines 456, 460) |
| `bookingItemUnitId` (`unit_id`) | Booking, in the `HOLD_PENDING` transaction (row 2), one per unit of quantity | One `booking_item_units` row, unique `(booking_item_id, unit_number)` | Stable business reference for Ticketing; a repeat issuance by the same unit creates no duplicate | [SPECIFIED] §6.3 (line 1064); §3.5.5 (line 522); §3.7 (line 621) |
| `paymentId` | **Not fixed by the spec** — drawn at the `AUTHORIZE` call (row 20) | One payment | Not fixed; a repeat must not create a new payment identity | [PROPOSED] — basis §3.5.5 (line 519); gate ADR-004 (task 1.6-04), ADR-014 (task 5.1-03); risks.md R-31, R-34 |
| `paymentOperationId` (authorize) | Payment, before the PSP call (row 20) | One `AUTHORIZE` external action | Same key + hash returns the stored result; a transport timeout never creates a new ID | [SPECIFIED] §3.6.1 (lines 544, 548) |
| `paymentOperationId` (capture) | Payment, before the PSP call (row 26) | One `CAPTURE` external action, distinct from authorize | Unique constraints exclude a repeat capture by one operation ID | [SPECIFIED] §3.6.1 (line 544) |
| `ticketIssuanceId` | Booking Workflow → Ticketing, per unit (row 32) | One unit's issuance; unique with `booking_item_unit_id` | Repeat issuance by the same ID returns the stored result; at most one active ticket per `booking_item_unit_id` | [SPECIFIED] §3.7 (lines 610, 621); §6.5 (line 1090) |
| `Idempotency-Key` | Client, on every mutating request (rows 1, 16) | HTTP API level | Same key + identical request hash → stored result; same key + different hash → conflict | [SPECIFIED] §3.5.2 (line 474) |

## Commit boundaries

Only three durable commit points appear on the happy path:

1. **Booking creation (row 2)** — one Booking transaction writes `HOLD_PENDING`, the booking_item snapshot, all N `booking_item_units` in `PENDING`, `reservationId`, request hash and the `START` command. If this transaction rolls back, no unit and no command exists; if it commits, the units exist before any Inventory call.
2. **Inventory hold (row 7)** — one local Inventory transaction. Reservation, command and outbox are flushed first; the counter update (`AVAILABLE -N`, `HELD +N`) is the last action, with the row lock held to commit (§3.4.2 line 352). The Booking-side `HELD` fix (row 9) is a separate Booking transaction and may be restored by retrying with the same `reservationId`.
3. **Pay intent (row 17)** — one Booking transaction writes `PAYMENT_PENDING` and `PAY_REQUESTED`; the Signal is delivered only by the Dispatcher.

PSP calls (rows 21, 27) run outside any database transaction with `SENT` recorded first. No external HTTP/gRPC/PSP call happens inside a database transaction.

## Units

`booking_item_units` are identity records, not capacity. For one booking_item with `quantity = N`, exactly N rows are created in `PENDING` in the creation transaction (row 2), each with a unique `(booking_item_id, unit_number)` and a stable `unit_id` (§6.3 line 1064). Availability is counted only by the quota counter of the item's `(eventId, ticketTypeId)` (§3.4.2 line 354; §4.3 line 854); the units never move a counter. On `EXPIRED` or `CANCELLED` all N units are deactivated (cancelled/inactive) and none is passed to Ticketing (rows 14, 15). After a confirmed sale, Ticketing issues exactly one ticket per active unit (rows 32–33), so `quantity N` yields exactly N units and N unique tickets (§11.2 scenario 27; §5.5 line 1001).

## Invariant

For the pair `(event_id, ticket_type_id)`, separately:

```
AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY
```

All five counters are non-negative (§3.4.6 line 430; §4.3 lines 844–848; §5.5 line 989). Every transition drawn here preserves the sum: `hold` moves N from `AVAILABLE` to `HELD` (row 7), `allocate` moves N from `HELD` to `ALLOCATED` (row 24), `confirmSold` moves N from `ALLOCATED` to `SOLD` (row 30), and the `EXPIRED` release moves N back from `HELD` to `AVAILABLE` (row 13). `HELD` includes expired reservations until the release transaction commits, so TTL alone never changes a counter (§3.4.4 line 392; §4.3 line 848). Unit creation, deactivation and issuance (rows 2, 14, 15, 32–33) never change any counter.

## Notes

- **One item, one quota.** The diagram draws a single booking_item with one `ticketTypeId` and quantity N. The spec fixes N units "for each accepted Booking item" (§3.4.2 line 354) but does not fix how a multi-item Booking maps to `reservationId` / hold calls — see Open Questions 2.
- **Payment results return without `Payment → Booking`.** The `Workflow → Payment` arrows are typed application-interface calls (§7.1 line 1171). The durable return of a payment result to Booking follows §2.5: Payment writes `outbox_events` in one transaction, a polling relay passes it to the Booking input adapter, Booking idempotently (inbox by `eventId`) records `PAYMENT_RESULT` in `workflow_command_outbox`, and the Dispatcher Signals the Workflow. That path is drawn in full in task 1.5-04, not here (decision D1 of task 1.5-01).
- **No `HOLD_ACTIVE`.** The hold status is `HELD` (risks.md R-11, resolved). The hold TTL is 10 minutes by default, without extension in MVP (§3.4.4 line 384); pay requires at least 5 minutes of TTL remaining (§3.13 line 783).
- **No 3-D Secure on the main line.** §3.5.3 allows a challenge, but its confirmation is still only a verified webhook or status inquiry (rows 22, 28); the challenge flow is task 1.5-09 / 1.5-10.
- **Fraud is internal.** Fraud Check runs inside the Booking module before any Inventory effect (§3.8 line 633); only `ALLOW` is drawn. `REVIEW`/`DENY` behaviour is not fixed (Open Questions 3).
- **PostgreSQL is the source of truth.** Inventory and money state live in PostgreSQL (§3.4, §2.2); Kafka is not required to complete a purchase and Redis plays no role in the final availability decision (§2.5 lines 180, 191). Neither appears in the diagram.
- **Out of scope here, by design:** multi-item bookings, durable-start detail (1.5-03), the relay (1.5-04), release-before-hold (1.5-05), expiry/allocate race (1.5-06), unknown authorize/capture (1.5-07, 1.5-08), 3-D Secure (1.5-09, 1.5-10), cancel arbitration (1.5-11).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Booking creation — `HOLD_PENDING`, N `booking_item_units` `PENDING`, `reservationId`, request hash, `START` | After commit, before Dispatcher dispatch | Command Dispatcher | Picks up the durable `START` by lease; marks processed only after Temporal confirms (§3.5.1 lines 446, 460) | `workflowId = bookingId`, `REJECT_DUPLICATE` | Exactly one Workflow per `bookingId` (§11.2 scenario 19) |
| 2 | Inventory `hold` — counter update `AVAILABLE -N`, `HELD +N` last, lock held to commit | After hold commit, before Booking `HELD` fix | Booking Workflow | Retries the `HELD` fix by the same `reservationId`; hold is not re-issued (§3.4.2 line 352; §3.5.1 line 449) | Same `reservationId` + idempotency key; repeat `hold` returns stored result (§3.4.2 line 356) | `AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY` (§4.3) |
| 3 | Booking `HELD` fix + price snapshot | After fix, before `pay` | Client / API (status poll) | `GET /bookings/{id}` re-reads the committed status (§3.5.2 line 469) | Read only | No second Booking for the same `bookingId` |
| 4 | Pay intent — `PAYMENT_PENDING`, `PAY_REQUESTED` | After commit, before Signal | Command Dispatcher | Dispatches by lease; Workflow drops a repeat Signal by `command_id` (§3.5.1 line 460) | Same `command_id` | No second payment from a repeat Signal |
| 5 | `EXPIRED` / `CANCELLED` — deactivate all N units (alt branches) | After confirmed release / cancel decision, before unit deactivation commit | Booking Workflow | Re-applies the deactivation on the same `bookingId`; units are deactivated only after a confirmed release (§3.4.4 line 396) | Same `bookingId`; deactivated units never reach Ticketing | `EXPIRED` only after confirmed release |
| 6 | Authorize `SENT` / capture `SENT` (distinct `paymentOperationId` each) | After `SENT`, before/during PSP call | Payment | Inquiry by the same `paymentOperationId` on the §3.13 schedule; timeout → `UNKNOWN` (§3.6.1 line 548) | No new ID on timeout | `allocate` only on reliable authorize; `SOLD` only on confirmed capture |
| 7 | Inventory `allocate` — `HELD -N`, `ALLOCATED +N` | After `ALLOCATED`, before `capture` | Booking Workflow | Continues to `capture` on the confirmed `ALLOCATED` (§3.4.4 line 390) | Guard: `HELD`, `reservationId`, hold valid, sales open | Exactly one of expiry/`allocate` wins |
| 8 | `confirmSold` — `ALLOCATED -N`, `SOLD +N` | After `SOLD`, before issuance | Booking Workflow | Proceeds to issuance on the confirmed `SOLD`; `confirmSold` is idempotent (§5.3 line 972) | `reservationId` + capture `paymentOperationId` | Sale fixed only on confirmed capture |
| 9 | Ticket issuance per unit — `ticketIssuanceId` + `unit_id` per unit | After some units issued, before all N | Booking Workflow | Retries issuance only for unissued units by the same `ticketIssuanceId` / `unit_id` (§3.7 lines 610, 621) | At most one active ticket per `booking_item_unit_id` | Quantity N → exactly N unique tickets (§11.2 scenario 27) |
| 10 | Booking `CONFIRMED` — only after `SOLD` + all N issuance | After commit | — (terminal) | Status poll re-reads it (§5.1 line 934) | Requires `SOLD` + all issuance (§3.5.3 line 486) | No `CONFIRMED` without capture + `SOLD` + issuance |

Who retries after a crash between an Inventory commit (rows 2, 7, 8) and the next Booking/Payment step is drawn here as the Booking Workflow — risks.md R-66.

## Open Questions

This task found no project-level gap beyond the entries below: `docs/architecture/risks.md` (R-13 already resolved) was reviewed; Open Questions 2 and 4 are registered there as new entries R-45 and R-46; the rest reuse existing risks or the sibling diagram's Open Questions.

1. **`paymentId` creation point (risks.md R-31, R-34).** Inherited from task 1.5-01. The diagram draws `paymentId` at the `AUTHORIZE` call (row 20) as [PROPOSED]. Gate: ADR-004 (task 1.6-04), ADR-014 (task 5.1-03), migrations 5.2-01/5.2-02.
2. **Multi-item Booking: hold mapping (risks.md R-45, new).** §3.4.2 fixes N units per accepted Booking item, but §3.5.1 stores one `reservationId` per Booking and §4.3 describes one atomic hold. Not fixed: one `hold` per item under one `reservationId`, one `hold` per item with separate reservation records, or a single reservation with multiple `inventory_reservation_items` (§6.2 line 1040). The diagram draws the single-item case only. Gate: ADR-002 (task 1.6-02), Sprint 3 tasks 3.6-02..3.6-06.
3. **Fraud `REVIEW` / `DENY` (risks.md R-15, R-16).** Inherited from task 1.5-01. Only `ALLOW` is drawn (row 6). Gate: task 5.10-09 (🔍), timeout value task 5.10-07, unavailability policy task 5.10-08.
4. **Unit deactivation status vocabulary (risks.md R-46, new).** §3.4.2 and §4.3 say only "cancelled/inactive"; §3.7 names no unit status other than `PENDING`. Rows 14 and 15 therefore use the spec wording as [PROPOSED], not an enum. Gate: ADR-002 (task 1.6-02), Sprint 3 unit model tasks.
5. **Issuance entry guard (risks.md R-39).** §3.7 line 610 fixes only "after confirmed conditions" and §7.1 line 1172 names Booking Workflow as the caller; the per-unit order and the `ticketIssuanceId` ↔ `unit_id` mapping are [PROPOSED] (rows 32–33). Gate: tasks 6.2-05, 6.2-06 and ADR-010 (task 4.8-02).
6. **Replenishment rule (restated from sibling convention).** New ambiguities found by later tasks are appended to this section, each with a named gate; project-level risks and deviations are registered in `docs/architecture/risks.md`.
