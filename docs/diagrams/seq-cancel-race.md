# Sequence Diagram: Cancel Race — arbitration before pay / after authorize / during capture / after CONFIRMED

<!-- Conventions: participant labels use plain words only (no brackets); participant
     short names are lowercase domain terms. Arrow labels are the operation/result
     on the wire. `Note` rows are shown in the Steps tables as "Note: ..."; they do
     not count as arrows. This document is design-only: no code is written here.
     Sources: docs/spec/v2_14.md §3.5.1, §3.5.3, §3.5.4, §4.4, §4.5, §11.2
     scenarios 25 and 33; docs/architecture/booking-transitions.md C1-C5, C9.
     Participants: Client, Booking, Booking Workflow, RefundWorkflow, Payment,
     PSP, Inventory, Ticketing. The durable Dispatcher is deliberately not drawn;
     see Notes. -->

## Introduction

Sprint 1, task 1.5-11. Draws the five cancel branches and their arbitration
against pay / authorize / capture / issuance. In every branch the first
committed intent wins: either the cancel intent is recorded in a Booking
transaction and delivered by the durable outbox, or pay proceeds on the
`CONFIRMED` guard. There is exactly one executor of cancellation, and
`UNKNOWN` is never treated as a reliable failure.

**Done when:** all five branches from the task brief are drawn; arbitration
is shown for cancel-vs-pay, cancel-vs-authorize, cancel-vs-capture and
cancel-vs-issuance; no branch releases `ALLOCATED` on `UNKNOWN`; the
post-`CONFIRMED` branch starts only `RefundWorkflow`; every
`[PROPOSED]` decision carries a gate; new open questions and risks are
recorded (see Open Questions).

## Arbitration

The same precondition applies to every branch below: the cancel intent is
written inside a Booking transaction together with the aggregate version
and an outbox entry; a pay arriving after the committed cancel intent is
rejected by the `CONFIRMED` guard and sees `202` with the current status.
The first committed intent wins; the loser never starts a parallel flow.

| Branch | First committed intent | Guard / mechanism | Winner | Sole executor | Loser sees |
|---|---|---|---|---|---|
| 1. Cancel before authorize | Cancel intent | `CONFIRMED` guard rejects later pay; hold released by Workflow | Cancel | Booking Workflow | `202` + current status, no `PAY_REQUESTED` |
| 2. Cancel with unknown authorize | Cancel intent | Reliable result required; `HELD` kept until TTL or reliable result | Cancel | Booking Workflow | `202` + current status; `VOID` only on reliable authorize success |
| 3. Cancel after authorize, before capture | Cancel intent | `VOID` only after reliable authorize; release only after reliable `VOID` | Cancel | Booking Workflow | `202` + current status; capture never starts |
| 4. Cancel during capture | Cancel intent | `ALLOCATED` kept on `UNKNOWN`; `SOLD` first, then refund on reliable capture success | Cancel | Booking Workflow | `202` + current status; `CONFIRMED` blocked |
| 5. Cancel after `CONFIRMED` | Cancel intent | `START_REFUND` in outbox; `WorkflowId = refund-{bookingId}`, `REJECT_DUPLICATE` | Cancel | RefundWorkflow | `202` + current status; no Signal to the finished Booking Workflow |

## 1. Cancel before authorize

```mermaid
sequenceDiagram
    participant Client
    participant Booking
    participant WF as Booking Workflow
    participant RefundWF as RefundWorkflow
    participant Payment
    participant PSP
    participant Inv as Inventory
    participant Ticketing
    Note over Client,Booking: Precondition: HELD, authorize not sent (spec section 3.5.4)
    Client->>Booking: POST /bookings/{id}/cancel — idempotency key
    Booking-->>Client: 202 — CANCEL_REQUESTED or current status
    Note over Booking: Booking transaction: cancel intent + version + outbox entry, no release yet
    WF->>Inv: release(reservationId) — cancel before authorize
    Inv-->>WF: AVAILABLE — HELD to AVAILABLE
    WF->>Booking: CANCELLED — cancel completed
    Booking-->>WF: CANCELLED — units deactivated
    Note over WF: Exactly one executor: the running Booking Workflow, later pay is rejected by the CONFIRMED guard
```

### Steps — Cancel before authorize

1. Note: Precondition: HELD, authorize not sent (spec section 3.5.4)
2. Client->>Booking: POST /bookings/{id}/cancel — idempotency key
3. Booking-->>Client: 202 — CANCEL_REQUESTED or current status
4. Note: Booking transaction: cancel intent + version + outbox entry, no release yet
5. WF->>Inv: release(reservationId) — cancel before authorize
6. Inv-->>WF: AVAILABLE — HELD to AVAILABLE
7. WF->>Booking: CANCELLED — cancel completed
8. Booking-->>WF: CANCELLED — units deactivated
9. Note: Exactly one executor: the running Booking Workflow, later pay is rejected by the CONFIRMED guard
## 2. Cancel with unknown authorize

```mermaid
sequenceDiagram
    participant Client
    participant Booking
    participant WF as Booking Workflow
    participant RefundWF as RefundWorkflow
    participant Payment
    participant PSP
    participant Inv as Inventory
    participant Ticketing
    Note over Client,Booking: Precondition: PAYMENT_PENDING or REQUIRES_ACTION, authorize UNKNOWN, HELD (spec section 3.5.4)
    Client->>Booking: POST /bookings/{id}/cancel — idempotency key
    Booking-->>Client: 202 — CANCEL_REQUESTED or current status
    Note over Booking: Booking transaction: cancel intent recorded, no release on assumption
    Payment->>WF: UNKNOWN — inquiry or webhook pending, same paymentOperationId
    Note over Inv: HELD stays until TTL expiry or a reliable result, no release on UNKNOWN
    alt Late authorize success
        PSP-->>Payment: authorize success confirmed late
        Payment->>Payment: execute VOID intent — new paymentOperationId for the void
        Payment->>PSP: VOID
        PSP-->>Payment: VOID succeeded — reliably confirmed
        Payment->>WF: VOIDED — no allocate, no capture
        WF->>Booking: CANCELLED — cancel completed on reliable result
    else Reliable refusal
        PSP-->>Payment: reliable failure
        Payment->>Payment: mark FAILED — no VOID needed
        Payment->>WF: FAILED — reliable result
        WF->>Booking: CANCELLED — cancel completed on reliable result
    end
    Note over WF,Inv: If the hold expires first, the sweeper releases by TTL and Booking lands EXPIRED, the VOID intent is kept (see seq-3ds-after-expiry)
```

### Steps — Cancel with unknown authorize

1. Note: Precondition: PAYMENT_PENDING or REQUIRES_ACTION, authorize UNKNOWN, HELD (spec section 3.5.4)
2. Client->>Booking: POST /bookings/{id}/cancel — idempotency key
3. Booking-->>Client: 202 — CANCEL_REQUESTED or current status
4. Note: Booking transaction: cancel intent recorded, no release on assumption
5. Payment->>WF: UNKNOWN — inquiry or webhook pending, same paymentOperationId
6. Note: HELD stays until TTL expiry or a reliable result, no release on UNKNOWN
7. PSP-->>Payment: authorize success confirmed late
8. Payment->>Payment: execute VOID intent — new paymentOperationId for the void
9. Payment->>PSP: VOID
10. PSP-->>Payment: VOID succeeded — reliably confirmed
11. Payment->>WF: VOIDED — no allocate, no capture
12. WF->>Booking: CANCELLED — cancel completed on reliable result
13. PSP-->>Payment: reliable failure
14. Payment->>Payment: mark FAILED — no VOID needed
15. Payment->>WF: FAILED — reliable result
16. WF->>Booking: CANCELLED — cancel completed on reliable result
17. Note: If the hold expires first, the sweeper releases by TTL and Booking lands EXPIRED, the VOID intent is kept (see seq-3ds-after-expiry)
## 3. Cancel after authorize, before capture

```mermaid
sequenceDiagram
    participant Client
    participant Booking
    participant WF as Booking Workflow
    participant RefundWF as RefundWorkflow
    participant Payment
    participant PSP
    participant Inv as Inventory
    participant Ticketing
    Note over Client,Booking: Precondition: authorize reliably succeeded, ALLOCATED, capture not sent (spec section 3.5.3)
    Client->>Booking: POST /bookings/{id}/cancel — idempotency key
    Booking-->>Client: 202 — CANCEL_REQUESTED or current status
    Note over Booking: Booking transaction: cancel intent recorded, capture must not start
    WF->>Payment: VOID — own paymentOperationId, linked to the authorize
    Payment->>PSP: void
    PSP-->>Payment: VOID succeeded — reliably confirmed
    Payment->>WF: VOIDED
    WF->>Inv: release(reservationId) — only after reliable VOID
    Inv-->>WF: AVAILABLE — ALLOCATED to AVAILABLE
    WF->>Booking: CANCELLED — cancel completed
    Booking-->>WF: CANCELLED — units deactivated
    Note over WF: Exactly one executor: the running Booking Workflow
```

### Steps — Cancel after authorize, before capture

1. Note: Precondition: authorize reliably succeeded, ALLOCATED, capture not sent (spec section 3.5.3)
2. Client->>Booking: POST /bookings/{id}/cancel — idempotency key
3. Booking-->>Client: 202 — CANCEL_REQUESTED or current status
4. Note: Booking transaction: cancel intent recorded, capture must not start
5. WF->>Payment: VOID — own paymentOperationId, linked to the authorize
6. Payment->>PSP: void
7. PSP-->>Payment: VOID succeeded — reliably confirmed
8. Payment->>WF: VOIDED
9. WF->>Inv: release(reservationId) — only after reliable VOID
10. Inv-->>WF: AVAILABLE — ALLOCATED to AVAILABLE
11. WF->>Booking: CANCELLED — cancel completed
12. Booking-->>WF: CANCELLED — units deactivated
13. Note: Exactly one executor: the running Booking Workflow
## 4. Cancel during capture — three outcomes

```mermaid
sequenceDiagram
    participant Client
    participant Booking
    participant WF as Booking Workflow
    participant RefundWF as RefundWorkflow
    participant Payment
    participant PSP
    participant Inv as Inventory
    participant Ticketing
    Note over Client,Booking: Precondition: ALLOCATED, capture sent, CAPTURE UNKNOWN (spec section 3.5.4)
    Client->>Booking: POST /bookings/{id}/cancel — idempotency key
    Booking-->>Client: 202 — CANCEL_REQUESTED or current status
    Note over Booking: Booking transaction: cancel intent recorded, ALLOCATED kept
    Payment->>WF: CAPTURE outcome UNKNOWN — same paymentOperationId
    Note over Inv: ALLOCATED kept, no expiry, no release on UNKNOWN
    alt Capture reliably confirmed
        Payment->>WF: CAPTURE SUCCEEDED
        WF->>Inv: confirmSold(reservationId) — guard: capture confirmed
        Inv-->>WF: SOLD — ALLOCATED to SOLD first
        Note over WF: CONFIRMED blocked: cancel intent is recorded, no re-entry to issuance
        WF->>Ticketing: check issuance result — no parallel flow
        Ticketing-->>WF: issuance result known — annul issued tickets before refund if any
        WF->>Payment: REFUND — own paymentOperationId, linked to the capture
        Payment->>PSP: refund
        PSP-->>Payment: REFUND SUCCEEDED
        Payment->>WF: REFUNDED
        WF->>Booking: CANCELLED — only after SOLD, refund and annulment
    else Capture reliably failed
        Payment->>WF: CAPTURE FAILED
        Note over WF: Compensation order [PROPOSED]: VOID then release (R-56)
        WF->>Payment: VOID — own paymentOperationId
        Payment->>PSP: void
        PSP-->>Payment: VOID SUCCEEDED
        WF->>Inv: release(reservationId) — after reliable failure and VOID
        Inv-->>WF: AVAILABLE — ALLOCATED to AVAILABLE
        WF->>Booking: CANCELLED — compensation completed, pre-CONFIRMED only
    else Still UNKNOWN
        Payment->>PSP: getOperationStatus — representative inquiry on the section 3.13 schedule
        PSP-->>Payment: still unknown
        Note over WF: Booking stays CANCEL_REQUESTED, ALLOCATED kept, escalate per reconciliation thresholds
    end
```

### Steps — Cancel during capture

1. Note: Precondition: ALLOCATED, capture sent, CAPTURE UNKNOWN (spec section 3.5.4)
2. Client->>Booking: POST /bookings/{id}/cancel — idempotency key
3. Booking-->>Client: 202 — CANCEL_REQUESTED or current status
4. Note: Booking transaction: cancel intent recorded, ALLOCATED kept
5. Payment->>WF: CAPTURE outcome UNKNOWN — same paymentOperationId
6. Note: ALLOCATED kept, no expiry, no release on UNKNOWN
7. Payment->>WF: CAPTURE SUCCEEDED
8. WF->>Inv: confirmSold(reservationId) — guard: capture confirmed
9. Inv-->>WF: SOLD — ALLOCATED to SOLD first
10. Note: CONFIRMED blocked: cancel intent is recorded, no re-entry to issuance
11. WF->>Ticketing: check issuance result — no parallel flow
12. Ticketing-->>WF: issuance result known — annul issued tickets before refund if any
13. WF->>Payment: REFUND — own paymentOperationId, linked to the capture
14. Payment->>PSP: refund
15. PSP-->>Payment: REFUND SUCCEEDED
16. Payment->>WF: REFUNDED
17. WF->>Booking: CANCELLED — only after SOLD, refund and annulment
18. Payment->>WF: CAPTURE FAILED
19. Note: Compensation order [PROPOSED]: VOID then release (R-56)
20. WF->>Payment: VOID — own paymentOperationId
21. Payment->>PSP: void
22. PSP-->>Payment: VOID SUCCEEDED
23. WF->>Inv: release(reservationId) — after reliable failure and VOID
24. Inv-->>WF: AVAILABLE — ALLOCATED to AVAILABLE
25. WF->>Booking: CANCELLED — compensation completed, pre-CONFIRMED only
26. Payment->>PSP: getOperationStatus — representative inquiry on the section 3.13 schedule
27. PSP-->>Payment: still unknown
28. Note: Booking stays CANCEL_REQUESTED, ALLOCATED kept, escalate per reconciliation thresholds
## 5. Cancel after `CONFIRMED`

```mermaid
sequenceDiagram
    participant Client
    participant Booking
    participant WF as Booking Workflow
    participant RefundWF as RefundWorkflow
    participant Payment
    participant PSP
    participant Inv as Inventory
    participant Ticketing
    Note over Client,Booking: Precondition: CONFIRMED, SOLD, tickets ISSUED, Booking Workflow finished (spec section 3.5.4)
    Client->>Booking: POST /bookings/{id}/cancel — idempotency key
    Booking-->>Client: 202 — CANCEL_REQUESTED or current status
    Note over Booking: Booking transaction: CANCEL_REQUESTED + START_REFUND in outbox, aggregate version
    Note over Booking,RefundWF: Dispatcher starts RefundWorkflow, WorkflowId refund-{bookingId}, REJECT_DUPLICATE, no Signal to the finished Booking Workflow
    alt No ticket USED
        RefundWF->>Ticketing: check no USED ticket — atomic order-level check
        Ticketing-->>RefundWF: no USED ticket — annul all ISSUED to CANCELLED before refund
        RefundWF->>Payment: REFUND — own paymentOperationId, linked to the capture
        Payment->>PSP: refund
        PSP-->>Payment: REFUND SUCCEEDED
        Payment->>RefundWF: REFUNDED
        RefundWF->>Booking: CANCELLED — only after successful refund
        Booking-->>RefundWF: CANCELLED — tickets REFUNDED, Inventory may return to sale if open
    else Any ticket USED
        RefundWF->>Ticketing: check no USED ticket — atomic order-level check
        Ticketing-->>RefundWF: USED ticket found — annulment blocked
        Note over Ticketing: Automatic refund blocked, Booking stays CANCEL_REQUESTED, manual policy only
    end
```

### Steps — Cancel after `CONFIRMED`

1. Note: Precondition: CONFIRMED, SOLD, tickets ISSUED, Booking Workflow finished (spec section 3.5.4)
2. Client->>Booking: POST /bookings/{id}/cancel — idempotency key
3. Booking-->>Client: 202 — CANCEL_REQUESTED or current status
4. Note: Booking transaction: CANCEL_REQUESTED + START_REFUND in outbox, aggregate version
5. Note: Dispatcher starts RefundWorkflow, WorkflowId refund-{bookingId}, REJECT_DUPLICATE, no Signal to the finished Booking Workflow
6. RefundWF->>Ticketing: check no USED ticket — atomic order-level check
7. Ticketing-->>RefundWF: no USED ticket — annul all ISSUED to CANCELLED before refund
8. RefundWF->>Payment: REFUND — own paymentOperationId, linked to the capture
9. Payment->>PSP: refund
10. PSP-->>Payment: REFUND SUCCEEDED
11. Payment->>RefundWF: REFUNDED
12. RefundWF->>Booking: CANCELLED — only after successful refund
13. Booking-->>RefundWF: CANCELLED — tickets REFUNDED, Inventory may return to sale if open
14. RefundWF->>Ticketing: check no USED ticket — atomic order-level check
15. Ticketing-->>RefundWF: USED ticket found — annulment blocked
16. Note: Automatic refund blocked, Booking stays CANCEL_REQUESTED, manual policy only

## Operation IDs

Every arrow that changes money, inventory or ticket state carries its own
stable business ID. Repeats with the same ID and the same hash return the
stored result; a different hash is a conflict (spec §3.5.4, §4.4).

| Operation | Business ID | Notes |
|---|---|---|
| Cancel intent | `bookingId` + idempotency key | First committed intent wins (Arbitration) |
| Hold release | `reservationId` | Branches 1, 3, 4 (failure outcome) |
| Authorize | `paymentOperationId` (authorize) | Branches 2, 3 |
| `VOID` | `paymentOperationId` (void) | New ID, linked to the authorize or capture |
| Capture | `paymentOperationId` (capture) | Branch 4 |
| `confirmSold` | `reservationId` | Branch 4, reliable capture success only |
| Refund | `paymentOperationId` (refund) | Branches 4 (success), 5 |
| Refund workflow | `WorkflowId = refund-{bookingId}` | Branch 5, `REJECT_DUPLICATE` |
| Ticket annulment | `ticketIssuanceId`, `bookingItemUnitId` | Branches 4 (success), 5 |

`paymentId` is used only as the Payment aggregate key and is
`[PROPOSED]` until ADR-004 (task 1.6-04).

## Commit boundaries

1. **Booking intent transaction** — cancel intent, aggregate version and
   outbox entry commit atomically in every branch (spec §3.5.1, §3.5.4).
2. **Inventory release** — only on a reliable result (reliable `VOID` or
   reliable refusal), never on `UNKNOWN` (spec §4.5).
3. **`VOID` reliable result** — only after a reliable authorize success
   (branch 2) or a reliable capture failure (branch 4).
4. **`confirmSold`** — `ALLOCATED -> SOLD` happens before any refund when
   capture is reliably confirmed (branch 4, spec §3.5.4).
5. **`START_REFUND` transaction** — `CONFIRMED -> CANCEL_REQUESTED`
   plus outbox entry; `CANCELLED` only after a successful refund
   (branch 5, spec §3.5.4, §4.5).
6. **Ticket annulment before refund** — `ISSUED -> CANCELLED` atomically
   before the refund call, and only when no ticket is `USED`
   (branch 5, spec §4.5).

## Invariants

- First committed intent wins; the loser is rejected by a guard and sees
  `202` with the current status, never a second parallel flow.
- Exactly one executor per cancellation: Booking Workflow pre-`CONFIRMED`,
  RefundWorkflow post-`CONFIRMED`.
- `UNKNOWN` is not a failure: `HELD` keeps only its TTL, `ALLOCATED`
  never expires and is never released on `UNKNOWN`.
- `VOID` only on a reliable authorize success; release only on a reliable
  `VOID` or reliable refusal.
- On reliable capture success: `SOLD` first, then refund; `CONFIRMED`
  never happens when a cancel intent is recorded.
- Post-`CONFIRMED`: `CANCELLED` only after a successful refund; a `USED`
  ticket blocks automatic refund.
- `CONFIRMED` is conditional on no recorded cancel intent (spec §3.5.3).
- Terminal states do not regress; `CANCELLED` is reached exactly once
  per branch.

## Mapping

| Branch | booking-transitions.md | State machines |
|---|---|---|
| 1. Cancel before authorize | row 6, C1 | `state-booking.md`, `state-inventory-rs.md` (release) |
| 2. Cancel with unknown authorize | rows 11, 16, C2 | `state-payment-operation.md`, `state-booking.md` |
| 3. Cancel after authorize, before capture | row 11, C3 | `state-payment.md`, `state-inventory-rs.md` (release) |
| 4. Cancel during capture | success: rows 11, 26, C4, C9; failure: rows 12, 19, 21; still unknown: rows 13, 20 | `state-inventory-rs.md` (`confirmSold`, release) |
| 5. Cancel after `CONFIRMED` | rows 17, 18, C5 | `state-booking.md`, `state-ticket.md` |

Predecessors: 1.5-07 (`seq-unknown-authorize.md`), 1.5-08
(`seq-unknown-capture.md`), 1.5-10 (`seq-3ds-after-expiry.md`). Scenarios
§11.2 №25 (cancel vs capture, `ALLOCATED` kept) and №33 (`cancel` competing
with the transition to `CONFIRMED` — exactly one Workflow executes the
cancel) are covered by branches 4 and 5.

## Notes

- Dispatcher is omitted from the diagrams (decision D2); the durable
  channel is `workflow_command_outbox` -> Dispatcher -> Signal/Start
  (spec §3.5.1). Branch 5 shows the Dispatcher only as a Note.
- All branches are drawn generically for Reserved Seating and General
  Admission; GA counters move through the same `release`/`confirmSold`
  operations (spec §4.4).
- Cancel during issuance is not a separate block: the Workflow first
  learns the issuance result, then refund/`VOID` and ticket annulment
  (spec §3.5.4). Full refund vs validation is task 1.5-12.
- No code is written here; this document is a design input for
  ADR-004 (1.6-04), ADR-010 (4.8-02) and tasks 7.3-04, 7.3-06, 5.13-10.

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Booking intent transaction — cancel intent, aggregate version and outbox entry commit atomically in every branch (§3.5.1, §3.5.4) | After commit, before Inventory/Payment compensation | Booking Workflow | Re-reads the committed intent by `bookingId` + version and runs only the branch the intent prescribes (§3.5.4) | Aggregate version guard; duplicate `cancel` re-uses `requestId` (§3.5.4 line 497) | Exactly one of cancel / capture wins (§11.2 scenario 25) |
| 2 | Inventory `release` — only on a reliable result (reliable `VOID` or reliable refusal), never on `UNKNOWN` (§4.5) | After release commit, before `VOID` / final state | Booking Workflow | Re-queries by `reservationId`; compensates only on a confirmed release (§3.4.3 line 372) | Guard: `HELD`, `reservationId` | No compensation on `UNKNOWN` |
| 3 | `VOID` reliable result — only after a reliable authorize success or a reliable capture failure (§3.5.4) | After decision, before/during `VOID` | Payment | Re-checks `VOID` by its own `paymentOperationId`; repeat returns the stored result (§3.6.1 lines 544, 552) | Distinct void ID linked to the authorize | `VOID` only on a reliable outcome |
| 4 | `confirmSold` — `ALLOCATED → SOLD` before any refund when capture is reliably confirmed (§3.5.4) | After `SOLD`, before `START_REFUND` | Booking Workflow | Continues to the refund path on the confirmed `SOLD`; `confirmSold` is idempotent (§5.3 line 972) | `reservationId` + capture `paymentOperationId` | Sale fixed before any refund |
| 5 | `START_REFUND` transaction — `CONFIRMED → CANCEL_REQUESTED` plus outbox entry; `CANCELLED` only after a successful refund (§3.5.4, §4.5) | After commit, before annulment | Booking Workflow | Re-reads `CANCEL_REQUESTED` and proceeds to annulment; no second intent is written (§3.5.4) | Version guard | `CANCELLED` only after a successful refund |
| 6 | Ticket annulment before refund — `ISSUED → CANCELLED` atomically for all order tickets, only when no ticket is `USED` (§4.5) | After annulment, before the refund call | Booking Workflow | Re-reads the annulled state by `bookingId`; the refund follows only the committed annulment (§4.5 line 890) | Atomic Ticketing transaction; `USED` blocks annulment | Annulment before refund, all tickets atomically |
| — | Transaction rolls back (no commit) | Before any commit | Booking Workflow | No intent / release / annulment exists; the branch is re-evaluated from the committed state (§3.5.4) | Same `bookingId` / `requestId` | No partial compensation |

Cancel-initiator / compensation-initiator ownership is [PROPOSED] (Open Question 3) — recovery follows the drawn `Booking Workflow` actor, not a fixed owner.

## Open Questions

1. **Unknown authorize + cancel intent vs TTL expiry.** When the cancel
   intent is committed but the hold expires before a reliable authorize
   result, does Booking land `CANCEL_REQUESTED` or `EXPIRED`? C2 allows
   both. Gate: ADR-010 (4.8-02), task 7.3-04. Recorded as R-58.
2. **Capture success with cancel intent but issuance incomplete.** What
   Booking status holds while the issuance result is pending before the
   refund path? Row 26 is `[PROPOSED]`. Gate: ADR-010 (4.8-02), task
   1.5-12. Recorded as R-59.
3. **Refund `UNKNOWN` post-`CONFIRMED` after annulment.** Tickets are
   already `CANCELLED` but the refund outcome is unknown; who resolves
   the case and when does Booking escalate to `RECONCILIATION_REQUIRED`?
   Gate: ADR-010 (4.8-02), task 7.3-06. Recorded as R-60.
4. **Compensation order on reliable capture failure.** `VOID` then
   release vs release then `VOID` is `[PROPOSED]` here (R-56). Gate:
   ADR-004 (1.6-04), tasks 7.3-06, 5.13-10. Cross-reference only.
5. **Reconciliation entry threshold.** When does `CANCEL_REQUESTED` with
   `UNKNOWN` escalate to `RECONCILIATION_REQUIRED`? Gate: ADR-010
   (4.8-02). Cross-reference R-20, R-30.
6. **Loser contract for a guard-failing pay.** The exact HTTP status and
   body for a pay rejected after a committed cancel intent is not fixed
   here. Gate: task 1.7-03. Cross-reference R-23.

## Traceability

| Task | Item |
|---|---|
| 1.5-11 | Five cancel branches, arbitration, exactly one executor |
| 1.5-07 | Unknown authorize, late `VOID` (branch 2) |
| 1.5-08 | Unknown capture, `ALLOCATED` freeze (branch 4) |
| 1.5-10 | Hold expiry with `UNKNOWN` (branch 2 expiry Note) |
| 1.5-12 | Refund vs validation, issuance race (branch 5, Notes) |
| 1.6-04 | ADR-004: authorize/capture, unknown results |
| 4.8-02 | ADR-010: canonical Booking transitions |
| 7.3-04 | Cancel during unknown capture, scenario 25 |
| 7.3-06 | Capture refusal -> `VOID`/release order |
| 5.13-10 | Capture refusal -> `VOID`/release, `COMPENSATION_PENDING` |
