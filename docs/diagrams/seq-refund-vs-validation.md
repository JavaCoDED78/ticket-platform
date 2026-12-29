# Sequence Diagram: Refund vs Validation — exactly one exit from `ISSUED`

<!-- Conventions: participant labels use plain words only (no brackets); participant
     short names are lowercase domain terms. Arrow labels are the operation/result
     on the wire. `Note` rows are shown in the Steps tables as "Note: ..."; they do
     not count as arrows. This document is design-only: no code is written here.
     Sources: docs/spec/v2_14.md §3.5.4, §3.7, §4.5, §4.6, §5.4, §5.5, §11.2
     scenarios 14 and 26; docs/architecture/booking-transitions.md rows 17, 18,
     C5; docs/diagrams/state-ticket.md rows 2, 3, 4.
     Participants: Scanner, Client, Booking, RefundWorkflow, Ticketing, Payment,
     PSP, Inventory. The durable Dispatcher is deliberately not drawn; see Notes. -->

## Introduction

Sprint 1, task 1.5-12. Draws the race between ticket validation and the
post-`CONFIRMED` refund for the same order. Validation and annulment are two
competing exits from `ISSUED`; both are conditional atomic updates on the
same ticket row, so exactly one commits — the first committed transition wins,
regardless of arrival order. Annulment is order-level: it requires that no
ticket of the order is `USED`, and it moves all `ISSUED` tickets to
`CANCELLED` before any refund is sent. A `USED` ticket never gets an automatic
refund.

**Done when:** both orders are drawn (scan first, annulment first); exactly
one transition leaves `ISSUED` in each order; a `USED` ticket blocks the
automatic refund; `REFUNDED` is reachable only from `CANCELLED`; `CANCELLED`
for the Booking is set only after a successful refund; every `[PROPOSED]`
decision carries a gate; new open questions and risks are recorded (see Open
Questions).

## Arbitration

The precondition for both orders is `CONFIRMED`, `SOLD`, tickets `ISSUED`,
and the Booking Workflow finished. The cancel intent is written inside a
Booking transaction together with the aggregate version and a `START_REFUND`
outbox entry; the Dispatcher starts `RefundWorkflow`
(`WorkflowId = refund-{bookingId}`, `REJECT_DUPLICATE`), never a Signal to the
finished Booking Workflow. From there the race is decided inside Ticketing by
the commit order of the two conditional atomic transitions.

| Order | First committed transition | Guard / mechanism | Winner | Loser sees | Booking outcome |
|---|---|---|---|---|---|
| 1. Scan first | `ISSUED -> USED` | Annulment order-level check "no `USED`" fails | Scanner | `RefundWorkflow`: annulment blocked, no ticket moves | Stays `CANCEL_REQUESTED`, manual policy only |
| 2. Annulment first | `ISSUED -> CANCELLED` (all order tickets, atomically) | Validation guard `status = ISSUED` fails | `RefundWorkflow` | Scanner: domain refusal, no `ACCEPTED` | `CANCELLED` only after a successful refund |

## 1. Scan first — validation wins

```mermaid
sequenceDiagram
    participant Scanner
    participant Client
    participant Booking
    participant RefundWF as RefundWorkflow
    participant Ticketing
    participant Payment
    participant PSP
    participant Inv as Inventory
    Note over Scanner,Ticketing: Precondition: CONFIRMED, SOLD, tickets ISSUED, Booking Workflow finished (spec section 3.5.4, 4.5)
    Scanner->>Ticketing: validate(ticket token, gateId, deviceId) — conditional atomic ISSUED to USED
    Ticketing-->>Scanner: ACCEPTED — ISSUED to USED, only the winner
    Note over Ticketing: Result audited: time, gate and device ID, outcome (spec section 4.6, 3.7)
    Client->>Booking: POST /bookings/{id}/cancel — idempotency key
    Booking-->>Client: 202 — CANCEL_REQUESTED
    Note over Booking: Booking transaction: CANCEL_REQUESTED + START_REFUND in outbox, aggregate version
    Note over Booking,RefundWF: Dispatcher starts RefundWorkflow, WorkflowId refund-{bookingId}, REJECT_DUPLICATE, no Signal to the finished Booking Workflow
    RefundWF->>Ticketing: check no USED ticket — atomic order-level check
    Ticketing-->>RefundWF: USED ticket found — annulment blocked, no ticket moves
    Note over RefundWF: Automatic refund blocked: Booking stays CANCEL_REQUESTED, other ISSUED tickets stay ISSUED, manual policy only
```

### Steps — Scan first

1. Note: Precondition: CONFIRMED, SOLD, tickets ISSUED, Booking Workflow finished (spec section 3.5.4, 4.5)
2. Scanner->>Ticketing: validate(ticket token, gateId, deviceId) — conditional atomic ISSUED to USED
3. Ticketing-->>Scanner: ACCEPTED — ISSUED to USED, only the winner
4. Note: Result audited: time, gate and device ID, outcome (spec section 4.6, 3.7)
5. Client->>Booking: POST /bookings/{id}/cancel — idempotency key
6. Booking-->>Client: 202 — CANCEL_REQUESTED
7. Note: Booking transaction: CANCEL_REQUESTED + START_REFUND in outbox, aggregate version
8. Note: Dispatcher starts RefundWorkflow, WorkflowId refund-{bookingId}, REJECT_DUPLICATE, no Signal to the finished Booking Workflow
9. RefundWF->>Ticketing: check no USED ticket — atomic order-level check
10. Ticketing-->>RefundWF: USED ticket found — annulment blocked, no ticket moves
11. Note: Automatic refund blocked: Booking stays CANCEL_REQUESTED, other ISSUED tickets stay ISSUED, manual policy only

## 2. Annulment first — refund path wins

```mermaid
sequenceDiagram
    participant Scanner
    participant Client
    participant Booking
    participant RefundWF as RefundWorkflow
    participant Ticketing
    participant Payment
    participant PSP
    participant Inv as Inventory
    Note over Client,Booking: Precondition: CONFIRMED, SOLD, tickets ISSUED, Booking Workflow finished (spec section 3.5.4, 4.5)
    Client->>Booking: POST /bookings/{id}/cancel — idempotency key
    Booking-->>Client: 202 — CANCEL_REQUESTED
    Note over Booking: Booking transaction: CANCEL_REQUESTED + START_REFUND in outbox, aggregate version
    Note over Booking,RefundWF: Dispatcher starts RefundWorkflow, WorkflowId refund-{bookingId}, REJECT_DUPLICATE, no Signal to the finished Booking Workflow
    RefundWF->>Ticketing: check no USED ticket — atomic order-level check, annul all ISSUED to CANCELLED before refund
    Ticketing-->>RefundWF: no USED ticket — all ISSUED to CANCELLED
    Scanner->>Ticketing: validate(ticket token, gateId, deviceId) — conditional atomic ISSUED to USED
    Ticketing-->>Scanner: domain refusal — ticket no longer ISSUED [PROPOSED] exact code (R-61)
    Note over Ticketing: Exactly one exit from ISSUED committed: the annulment. No re-issue, no second active ticket
    alt Refund reliably succeeded
        RefundWF->>Payment: REFUND — own paymentOperationId, linked to the capture
        Payment->>PSP: refund
        PSP-->>Payment: REFUND SUCCEEDED
        Payment->>RefundWF: REFUNDED
        RefundWF->>Ticketing: confirm refund success — CANCELLED to REFUNDED
        Ticketing-->>RefundWF: REFUNDED — only from CANCELLED
        RefundWF->>Booking: CANCELLED — only after successful refund
        Booking-->>RefundWF: CANCELLED — units deactivated
        Note over Inv: Return to sale after refund and annulment: SOLD to AVAILABLE if sales open, else BLOCKED — caller [PROPOSED] (R-62)
    else Refund UNKNOWN or reliably failed
        RefundWF->>Payment: REFUND — own paymentOperationId, linked to the capture
        Payment->>PSP: refund
        PSP-->>Payment: outcome UNKNOWN or reliably failed — same paymentOperationId
        Note over Ticketing: Tickets stay CANCELLED, resource stays unavailable until the case is resolved (R-60, R-40)
        Note over Booking: Booking stays CANCEL_REQUESTED — CANCELLED only after a successful refund
    end
```

### Steps — Annulment first

1. Note: Precondition: CONFIRMED, SOLD, tickets ISSUED, Booking Workflow finished (spec section 3.5.4, 4.5)
2. Client->>Booking: POST /bookings/{id}/cancel — idempotency key
3. Booking-->>Client: 202 — CANCEL_REQUESTED
4. Note: Booking transaction: CANCEL_REQUESTED + START_REFUND in outbox, aggregate version
5. Note: Dispatcher starts RefundWorkflow, WorkflowId refund-{bookingId}, REJECT_DUPLICATE, no Signal to the finished Booking Workflow
6. RefundWF->>Ticketing: check no USED ticket — atomic order-level check, annul all ISSUED to CANCELLED before refund
7. Ticketing-->>RefundWF: no USED ticket — all ISSUED to CANCELLED
8. Scanner->>Ticketing: validate(ticket token, gateId, deviceId) — conditional atomic ISSUED to USED
9. Ticketing-->>Scanner: domain refusal — ticket no longer ISSUED [PROPOSED] exact code (R-61)
10. Note: Exactly one exit from ISSUED committed: the annulment. No re-issue, no second active ticket
11. RefundWF->>Payment: REFUND — own paymentOperationId, linked to the capture
12. Payment->>PSP: refund
13. PSP-->>Payment: REFUND SUCCEEDED
14. Payment->>RefundWF: REFUNDED
15. RefundWF->>Ticketing: confirm refund success — CANCELLED to REFUNDED
16. Ticketing-->>RefundWF: REFUNDED — only from CANCELLED
17. RefundWF->>Booking: CANCELLED — only after successful refund
18. Booking-->>RefundWF: CANCELLED — units deactivated
19. Note: Return to sale after refund and annulment: SOLD to AVAILABLE if sales open, else BLOCKED — caller [PROPOSED] (R-62)
20. RefundWF->>Payment: REFUND — own paymentOperationId, linked to the capture
21. Payment->>PSP: refund
22. PSP-->>Payment: outcome UNKNOWN or reliably failed — same paymentOperationId
23. Note: Tickets stay CANCELLED, resource stays unavailable until the case is resolved (R-60, R-40)
24. Note: Booking stays CANCEL_REQUESTED — CANCELLED only after a successful refund

## Operation IDs

Every arrow that changes money, inventory or ticket state carries its own
stable business ID. Repeats with the same ID and the same hash return the
stored result; a different hash is a conflict (spec §3.5.4, §4.5).

| Operation | Business ID | Notes |
|---|---|---|
| Cancel intent | `bookingId` + idempotency key | `CONFIRMED -> CANCEL_REQUESTED` in one Booking transaction |
| Refund workflow | `WorkflowId = refund-{bookingId}` | `START_REFUND`, `REJECT_DUPLICATE` |
| Validation | `ticketId` / `ticketIssuanceId` | Token looked up by hash; one `ISSUED -> USED` per ticket |
| Ticket annulment | `ticketIssuanceId`, `bookingItemUnitId` | All order tickets, atomically, before refund |
| Refund | `paymentOperationId` (refund) | Own ID, linked to the original capture |
| Return to sale | `reservationId` | Caller `[PROPOSED]` (R-62) |

## Commit boundaries

1. **Booking intent transaction** — `CONFIRMED -> CANCEL_REQUESTED` plus
   `START_REFUND` outbox entry and aggregate version commit atomically
   (spec §3.5.4, §4.5).
2. **Validation** — the conditional atomic `ISSUED -> USED` commits only
   while the ticket is `ISSUED`; only the winner gets `ACCEPTED`, the result
   is audited with time and gate/device ID (spec §4.6, §3.7).
3. **Annulment before refund** — the order-level check "no ticket of the
   order is `USED`" and the `ISSUED -> CANCELLED` transition of all order
   tickets commit in one Ticketing transaction, before the refund call
   (spec §4.5).
4. **Refund** — sent only after annulment, with its own `paymentOperationId`
   linked to the original capture (spec §4.5).
5. **Ticket `REFUNDED`** — only from `CANCELLED`, only on a reliably
   successful refund (spec §4.5, §5.4).
6. **Booking `CANCELLED`** — only after a successful refund; Inventory
   returns to sale only after the refund and the annulment (spec §4.5).

## Invariants

- Exactly one transition leaves `ISSUED` per ticket: `ISSUED -> USED` or
  `ISSUED -> CANCELLED`. The first committed transition wins.
- `USED` has no automatic exit: a `USED` ticket is never auto-refunded, and
  one `USED` ticket blocks annulment of the whole order.
- Annulment is all-or-nothing per order and happens before the refund;
  partial annulment and partial refunds are out of MVP scope (spec §4.5).
- `REFUNDED` is reachable only from `CANCELLED`; there is no
  `ISSUED -> REFUNDED` transition.
- Post-`CONFIRMED`, `CANCELLED` is set only after a successful refund; a
  failed or `UNKNOWN` refund leaves the Booking in `CANCEL_REQUESTED` and
  the tickets in `CANCELLED`.
- `UNKNOWN` is not a failure: the same `paymentOperationId` is used for
  inquiry and retry.
- Exactly one executor post-`CONFIRMED`: `RefundWorkflow`.
- Inventory stays `SOLD` until the refund and the annulment are confirmed.

## Mapping

| Order | booking-transitions.md | State machines |
|---|---|---|
| 1. Scan first | rows 17, 18, C5 | `state-ticket.md` rows 2, 3; `state-booking.md` |
| 2. Annulment first | rows 17, 18, C5 | `state-ticket.md` rows 3, 4; `state-booking.md` |

Predecessors: 1.5-11 (`seq-cancel-race.md` branch 5) and 1.4-09
(`state-ticket.md`). Scenarios §11.2 №14 (return vs scan, exactly one exit
from `ISSUED`) and №26 (refund vs validation, `USED` not auto-refunded) are
covered by orders 1 and 2.

## Notes

- Dispatcher is omitted from the diagrams (decision D2 in `seq-cancel-race.md`); the durable channel is `workflow_command_outbox` -> Dispatcher -> Start (spec §3.5.1). Both orders show the Dispatcher only as a Note.
- Both orders are drawn generically for Reserved Seating and General Admission: a GA order of quantity `N` has `N` tickets, the race is per ticket, the annulment guard is per order (spec §3.7, §5.5).
- No code is written here; this document is a design input for ADR-010 (task 4.8-02), ADR-015 (task 7.1-03) and tasks 6.2-01, 7.3-06.

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Booking intent transaction — `CONFIRMED → CANCEL_REQUESTED` plus `START_REFUND` outbox entry and aggregate version, atomically (§3.5.4, §4.5) | After commit, before annulment / validation race | Booking Workflow | Re-reads `CANCEL_REQUESTED` by `bookingId` + version; no second intent is written | Version guard | Exactly one refund intent per `bookingId` |
| 2 | Validation winner — conditional atomic `ISSUED → USED`, only the winner gets `ACCEPTED` (§4.6, §3.7) | After `USED` commit, before audit | Ticketing | Re-checks by `ticket_id`: already `USED`, a repeat validation is rejected read-only (§3.7 lines 616, 625) | Conditional guard on `ticket_id` + version | At most one `USED` per ticket (§3.7 line 625; §11.2 scenario 11) |
| 3 | Annulment before refund — order-level "no ticket of the order is `USED`" check and `ISSUED → CANCELLED` for all order tickets in one Ticketing transaction (§4.5) | After annulment commit, before the refund call | Booking Workflow | Resumes the refund from the committed annulment by `bookingId`; annulment is the precondition (§4.5 line 890) | Atomic Ticketing transaction; `USED` blocks annulment | Annulment before refund, all tickets atomically |
| 4 | Refund — sent only after annulment, own `paymentOperationId` linked to the original capture (§4.5) | After `REFUND_SENT`, before PSP call / result | Payment | Inquiry by the same refund `paymentOperationId`; timeout → `UNKNOWN`, never `FAILED` (§3.6.1 lines 546, 548; §4.5 line 893) | Own refund `paymentOperationId` + idempotency key | Refund only after annulment |
| 5 | Ticket `REFUNDED` — only from `CANCELLED`, only on a reliably successful refund (§4.5, §5.4) | After `REFUNDED`, before Booking `CANCELLED` | Booking Workflow | Re-reads the ticket state; validation against a `REFUNDED` ticket is rejected read-only (§3.7 lines 613, 616) | Terminal `REFUNDED` state | `REFUNDED` never returns to `ISSUED` |
| 6 | Booking `CANCELLED` — only after a successful refund; Inventory returns to sale only after refund and annulment (§4.5) | After refund success, before `CANCELLED` | Booking Workflow | Re-applies `CANCELLED` on the same `bookingId` once the refund is confirmed (§3.5.4 line 509; §5.1 line 943) | Same `bookingId`; `CANCELLED` terminal | No `CANCELLED` without a successful refund |
| — | Transaction rolls back (no commit) | Before any commit | Caller | No intent / annulment / refund record exists; the order is retried from the decision point (§4.5) | Same `bookingId` / `ticket_id` | No partial annulment |

Who resumes the refund after a crash between the annulment commit and `REFUND_SENT` is not fixed — risks.md R-70. Validation after `REFUNDED` is a read-only rejection, not a recovery path.

## Open Questions

1. **Loser code for a scan of a `CANCELLED`/`REFUNDED` ticket.** §4.6 fixes `ALREADY_USED` or another domain refusal but names no code for a ticket that left `ISSUED` by annulment. Drawn as `[PROPOSED]` domain refusal. Gate: task 1.7-05, task 6.2-01. Recorded as R-61.
2. **Caller of return to sale post-`CONFIRMED`.** §7.1 lists `Booking Workflow -> Inventory` commands but not `RefundWorkflow`; §3.4.3 and §4.5 fix only the `SOLD -> AVAILABLE` / `SOLD -> BLOCKED` conditions. Drawn as a Note with `[PROPOSED]` caller. Gate: ADR-010 (task 4.8-02), task 7.3-06. Recorded as R-62.
3. **Refund `UNKNOWN` or reliably failed after annulment.** Tickets stay `CANCELLED` and the resource stays unavailable until the case is resolved; the resolver and the escalation threshold are not fixed. Gate: ADR-010 (task 4.8-02), ADR-004 (task 1.6-04), ADR-015 (tasks 7.1-01, 7.1-02). Cross-reference R-60, R-40.
4. **Manual policy for a `USED` ticket.** Exceptions require a separate organizer/event policy and a manual operation with audit; no target status, guard or initiator is fixed. No arrow leaves `USED`. Gate: ADR-015 (task 7.1-03). Cross-reference R-06.
5. **Issuance incomplete at cancel time.** This diagram assumes tickets are already `ISSUED` (post-`CONFIRMED`); a cancel racing issuance itself is `seq-cancel-race.md` branch 4. Gate: ADR-010 (task 4.8-02). Cross-reference R-59.
6. **Guard mechanism form.** The conditional atomic update is fixed as behaviour (§4.6, §3.7), but its exact form (`WHERE status = 'ISSUED'` vs row lock) is `[PROPOSED]`. Gate: task 6.2-01.

## Traceability

| Task | Item |
|---|---|
| 1.5-12 | Refund vs validation, two orders, exactly one exit from `ISSUED` |
| 1.4-09 | Ticket state machine, race from `ISSUED` (`state-ticket.md`) |
| 1.5-11 | Cancel after `CONFIRMED`, `RefundWorkflow` start (branch 5) |
| 1.7-05 | Ticketing OpenAPI draft: `ACCEPTED`/`ALREADY_USED` codes |
| 6.2-01 | Ticket transition matrix unit test |
| 4.8-02 | ADR-010: canonical Booking transitions |
| 7.1-03 | ADR-015: `USED`-ticket policy |
| 7.3-06 | Refund `UNKNOWN` / failed after annulment |
