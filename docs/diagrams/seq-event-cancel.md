# Sequence Diagram: Cancel event with resume — each payment compensated once

<!-- Conventions: participant labels use plain words only (no brackets); participant
     short names are lowercase domain terms. Arrow labels are the operation/result
     on the wire. `Note` rows are shown in the Steps tables as "Note: ..."; they do
     not count as arrows. This document is design-only: no code is written here.
     Sources: docs/spec/v2_14.md §3.3, §3.4.4.1, §3.4.6, §3.6.1, §4.5, §4.8,
     §3.13, §11.2 scenarios 17 and 29; docs/diagrams/state-event.md rows 4-5.
     Participants: Organizer, API, Catalog, Inventory, CancelEventWorkflow,
     Booking, RefundWorkflow, Ticketing, Payment, PSP, Notification. The
     CancelEventWorkflow name, its WorkflowId and its start mechanism are
     [PROPOSED] (Open Question 2); the durable Dispatcher is shown only as a
     Note, as in seq-refund-vs-validation.md. -->

## Introduction

Sprint 1, task 1.5-14. Draws cancellation of one event that is already
`ON_SALE`: Catalog fixes the cancellation and Inventory atomically closes
sales, unfinished authorize/capture are brought to a reliable state, then
each order is compensated as one independent unit — unused tickets annulled
before refund, refunds under a PSP parallelism limit — and buyers are
notified. The second block draws the interrupted run: the process resumes
after a failure and re-runs only unfinished units, with no repeated refund.

**Done when:** checkpoints are marked; there is no one big transaction for
the whole event; a repeated launch creates no repeated refund; every
`[PROPOSED]` decision carries a gate; new open questions and risks are
recorded (see Open Questions).

## 1. Main run — close sales, settle, compensate per order

```mermaid
sequenceDiagram
    participant Organizer
    participant API
    participant Catalog
    participant Inv as Inventory
    participant CEWF as CancelEventWorkflow
    participant Booking
    participant RefundWF as RefundWorkflow
    participant Ticketing
    participant Payment
    participant PSP
    participant Notification
    Note over Organizer,Notification: Precondition: event ON_SALE, sales open (spec section 4.8)
    Organizer->>API: cancel event request — initiator [PROPOSED] (R-43)
    API->>Catalog: cancel command
    Note over Catalog: Catalog fixes the cancellation — CANCELLED set immediately [PROPOSED] (R-41), no giant transaction
    Catalog->>Inv: close sales — atomic event_sales_state change
    Inv-->>Catalog: sales closed — new hold/allocate rejected
    Inv->>Inv: release current HELD — separate idempotent commands
    Note over Catalog,CEWF: Dispatcher starts CancelEventWorkflow — WorkflowId cancel-event-{eventId}, REJECT_DUPLICATE [PROPOSED] (Open Question 2)
    CEWF->>Payment: settle unfinished authorize/capture — inquiry to a reliable state
    Payment->>PSP: inquiry — same paymentOperationId
    PSP-->>Payment: reliable result — success or reliable failure
    Payment-->>CEWF: settled — unknown capture stays ALLOCATED until reconciliation
    Note over CEWF,Inv: Unknown capture keeps the resource ALLOCATED/unavailable — no release before a reliable outcome
    loop one compensation unit per order
        CEWF->>RefundWF: start RefundWorkflow for a CONFIRMED order — WorkflowId refund-{bookingId}
        RefundWF->>Ticketing: annul unused tickets — check no USED, ISSUED to CANCELLED before refund
        Ticketing-->>RefundWF: annulled — no USED ticket
        RefundWF->>Payment: REFUND — own paymentOperationId, under PSP parallelism limit
        Payment->>PSP: refund — subject to PSP parallelism limit
        PSP-->>Payment: REFUND SUCCEEDED
        Payment-->>RefundWF: REFUNDED
        RefundWF->>Ticketing: confirm refund success — CANCELLED to REFUNDED
        Ticketing-->>RefundWF: REFUNDED — only from CANCELLED
        RefundWF->>Booking: CANCELLED — only after successful refund
        Booking-->>RefundWF: CANCELLED — units deactivated
        Note over CEWF: checkpoint written for this order — done units are not re-run
    end
    Note over CEWF: USED ticket blocks automatic refund — manual policy only (R-06)
    Note over Inv: Refunded resource SOLD to BLOCKED — sales are closed, caller [PROPOSED] (R-62)
    CEWF->>Notification: notify buyers — async, not a completion gate [PROPOSED]
    Note over CEWF: Run complete — progress and errors visible to the operator
```

### Steps — Main run

1. Note: Precondition: event ON_SALE, sales open (spec section 4.8)
2. Organizer->>API: cancel event request — initiator [PROPOSED] (R-43)
3. API->>Catalog: cancel command
4. Note: Catalog fixes the cancellation — CANCELLED set immediately [PROPOSED] (R-41), no giant transaction
5. Catalog->>Inv: close sales — atomic event_sales_state change
6. Inv-->>Catalog: sales closed — new hold/allocate rejected
7. Inv->>Inv: release current HELD — separate idempotent commands
8. Note: Dispatcher starts CancelEventWorkflow — WorkflowId cancel-event-{eventId}, REJECT_DUPLICATE [PROPOSED] (Open Question 2)
9. CEWF->>Payment: settle unfinished authorize/capture — inquiry to a reliable state
10. Payment->>PSP: inquiry — same paymentOperationId
11. PSP-->>Payment: reliable result — success or reliable failure
12. Payment-->>CEWF: settled — unknown capture stays ALLOCATED until reconciliation
13. Note: Unknown capture keeps the resource ALLOCATED/unavailable — no release before a reliable outcome
14. CEWF->>RefundWF: start RefundWorkflow for a CONFIRMED order — WorkflowId refund-{bookingId}
15. RefundWF->>Ticketing: annul unused tickets — check no USED, ISSUED to CANCELLED before refund
16. Ticketing-->>RefundWF: annulled — no USED ticket
17. RefundWF->>Payment: REFUND — own paymentOperationId, under PSP parallelism limit
18. Payment->>PSP: refund — subject to PSP parallelism limit
19. PSP-->>Payment: REFUND SUCCEEDED
20. Payment-->>RefundWF: REFUNDED
21. RefundWF->>Ticketing: confirm refund success — CANCELLED to REFUNDED
22. Ticketing-->>RefundWF: REFUNDED — only from CANCELLED
23. RefundWF->>Booking: CANCELLED — only after successful refund
24. Booking-->>RefundWF: CANCELLED — units deactivated
25. Note: checkpoint written for this order — done units are not re-run
26. Note: USED ticket blocks automatic refund — manual policy only (R-06)
27. Note: Refunded resource SOLD to BLOCKED — sales are closed, caller [PROPOSED] (R-62)
28. CEWF->>Notification: notify buyers — async, not a completion gate [PROPOSED]
29. Note: Run complete — progress and errors visible to the operator

## 2. Resume — only unfinished units

```mermaid
sequenceDiagram
    participant Organizer
    participant API
    participant Catalog
    participant CEWF as CancelEventWorkflow
    participant Booking
    participant RefundWF as RefundWorkflow
    participant Payment
    participant PSP
    participant Ticketing
    Note over Organizer,Ticketing: Precondition: run interrupted after a checkpoint — sales already closed, CANCELLED already fixed
    Organizer->>API: repeat cancel-event launch — same eventId
    API->>Catalog: cancel command — repeat
    Note over Catalog: Sales already closed and CANCELLED already fixed — no re-close, no second state
    Note over Catalog,CEWF: Dispatcher resumes CancelEventWorkflow — same WorkflowId cancel-event-{eventId}, REJECT_DUPLICATE [PROPOSED]
    CEWF->>Booking: read checkpoints — done, pending and failed units
    Booking-->>CEWF: progress — done units are skipped
    Note over CEWF: Only unfinished units are resumed — done orders are not reprocessed
    CEWF->>RefundWF: resume unfinished order only — same WorkflowId refund-{bookingId}
    RefundWF->>Payment: REFUND — same paymentOperationId, no duplicate refund
    Payment->>PSP: refund
    PSP-->>Payment: REFUND SUCCEEDED
    Payment-->>RefundWF: REFUNDED
    RefundWF->>Booking: CANCELLED — only after successful refund
    Booking-->>RefundWF: CANCELLED
    Note over CEWF: checkpoint written — unit done, no repeat refund
```

### Steps — Resume

1. Note: Precondition: run interrupted after a checkpoint — sales already closed, CANCELLED already fixed
2. Organizer->>API: repeat cancel-event launch — same eventId
3. API->>Catalog: cancel command — repeat
4. Note: Sales already closed and CANCELLED already fixed — no re-close, no second state
5. Note: Dispatcher resumes CancelEventWorkflow — same WorkflowId cancel-event-{eventId}, REJECT_DUPLICATE [PROPOSED]
6. CEWF->>Booking: read checkpoints — done, pending and failed units
7. Booking-->>CEWF: progress — done units are skipped
8. Note: Only unfinished units are resumed — done orders are not reprocessed
9. CEWF->>RefundWF: resume unfinished order only — same WorkflowId refund-{bookingId}
10. RefundWF->>Payment: REFUND — same paymentOperationId, no duplicate refund
11. Payment->>PSP: refund
12. PSP-->>Payment: REFUND SUCCEEDED
13. Payment-->>RefundWF: REFUNDED
14. RefundWF->>Booking: CANCELLED — only after successful refund
15. Booking-->>RefundWF: CANCELLED
16. Note: checkpoint written — unit done, no repeat refund

## Operation IDs

Every arrow that changes money, inventory, ticket or Booking state carries
its own stable business ID. A repeat with the same ID returns the stored
result; a repeat launch re-runs only unfinished units.

| Operation | Business ID | Notes |
|---|---|---|
| Cancel command | `eventId` + idempotency key [PROPOSED] | Catalog fixes the cancellation (§4.8 line 915) |
| CancelEventWorkflow | `WorkflowId = cancel-event-{eventId}` [PROPOSED] | `REJECT_DUPLICATE` [PROPOSED] — Open Question 2 |
| Close sales | `eventId` | Atomic `event_sales_state` change (§3.4.4.1 line 400) |
| HELD release | `reservationId` | Separate idempotent commands (§3.4.4.1 line 400; §3.4.6 line 428) |
| Settle unfinished | `paymentOperationId` | Inquiry, never a new operation ID (§3.6.1 line 552) |
| RefundWorkflow | `WorkflowId = refund-{bookingId}` | Per CONFIRMED order (§3.5.4 line 495; §4.5 line 895) |
| Refund | `paymentOperationId` (refund) | Own ID, linked to the original capture; same ID on resume |
| Ticket annulment | `ticketIssuanceId`, `bookingItemUnitId` | All order tickets, atomically, before refund (§4.5 line 890) |
| Checkpoint | `(eventId, bookingId)` [PROPOSED] | Storage and owner — Open Question 3 |

## Commit boundaries / checkpoints

1. **Catalog fixation** — Catalog fixes the cancellation; `CANCELLED` is
   set immediately as [PROPOSED] (R-41). No Inventory or money state
   changes in this step (§4.8 line 915).
2. **Sales close** — Inventory atomically changes `event_sales_state`;
   only after that do new hold/allocate get rejected (§3.4.4.1 line 400;
   §3.4.6 line 428). This is a checkpoint: a resume does not re-close.
3. **HELD release** — current `HELD` go to a safe release by separate
   idempotent commands (§4.8 line 915; §3.4.4.1 line 400). `ALLOCATED` is
   not released automatically on an unknown payment result.
4. **Settle unfinished** — unfinished authorize/capture are brought to a
   reliable state by inquiry on the same `paymentOperationId`. An unknown
   capture leaves the resource `ALLOCATED`/unavailable until
   reconciliation (§4.8 line 916).
5. **Per-order checkpoint** — one order is one independent compensation
   unit: annul unused tickets before refund, then refund under the PSP
   parallelism limit, then write the checkpoint (§4.5 line 895; §4.8
   lines 917, 919). A failure resumes only unfinished units (§11.2
   scenario 17, line 1568; scenario 29, line 1580). No one big transaction
   covers the whole event.
6. **Notification** — buyers are notified after compensation
   (§4.8 line 918); notification is async and is not a completion gate
   [PROPOSED] — Open Question 8.

## Invariants

- Exactly one compensation unit per order; a done unit is never re-run,
  so each payment is compensated once (§4.5 line 895; §11.2 scenario 17,
  line 1568; scenario 29, line 1580).
- No one big transaction for the whole event: every checkpoint boundary
  above commits separately (§4.5 line 895).
- Sales close is atomic first, then new hold/allocate are rejected
  (§3.4.4.1 line 400; §3.4.6 line 428).
- Unknown capture keeps the resource `ALLOCATED`/unavailable until
  reconciliation; unknown is not failure (§4.8 line 916).
- Annulment happens before refund, all tickets of the order atomically,
  and only when no ticket is `USED` (§4.5 line 890; §4.8 line 917).
- `REFUNDED` is reachable only from `CANCELLED`; Booking `CANCELLED` is
  set only after a successful refund (§4.5 line 890).
- Refunds run under a PSP parallelism limit (§3.6.1 line 550; §4.8
  line 917); the numeric value is not fixed — Open Question 4.
- An unfinished cancellation is visible to the operator and escalates
  after 1 h, with a manual queue at 24 h (§3.13 line 804).

## Mapping

| Part | `state-event.md` | Spec |
|---|---|---|
| `ON_SALE → SALES_CLOSED` | Row 4 | §3.4.4.1 line 400; §3.4.6 line 428 |
| `SALES_CLOSED → CANCELLED` | Row 5 | §4.8 lines 915, 917 |
| Close sales, HELD release | Row 4 | §4.8 line 915 |
| Settle unfinished authorize/capture | Row 5 | §4.8 line 916 |
| Per-order compensation unit | Row 5 | §4.5 line 895; §4.8 line 917 |
| Resume without repeated refund | Row 5 | §4.8 line 919; §11.2 scenario 17, line 1568; scenario 29, line 1580 |

Predecessor: 1.4-10 (`state-event.md`). Successor: 1.5-16
(recovery table for this diagram after each commit).

## Notes

- **Generic for Reserved Seating and General Admission.** The diagram
  draws one representative CONFIRMED order; a GA order of quantity `N`
  has `N` tickets and one unit, annulled atomically before its refund
  (§3.7; §4.5 line 890).
- **No Kafka, Redis or ClickHouse.** Cancellation is a mass Temporal
  Workflow with durable checkpoints (§4.5 line 895); notifications are
  async and never a synchronous dependency of compensation.
- **No code is written here;** this document is a design input for
  ADR-015 (tasks 7.1-01…7.1-04) and ADR-010 (tasks 4.8-01, 4.8-02).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Catalog fixation — `CANCELLED` set immediately [PROPOSED] (R-41), no Inventory/money state change (§4.8 line 915) | After fixation, before sales close | Dispatcher / CancelEventWorkflow | Re-issues the cancel command with the same `eventId`; a repeat finds sales already closed / `CANCELLED` already fixed and does not re-close (§4.8 line 915) | `eventId` + idempotency key; `WorkflowId = cancel-event-{eventId}`, `REJECT_DUPLICATE` [PROPOSED] | No giant transaction for the whole event (§4.5 line 895) |
| 2 | Sales close — atomic `event_sales_state` change; new `hold`/`allocate` rejected (§3.4.4.1 line 400) | After close commit, before `HELD` release | CancelEventWorkflow | Resumes from the checkpoint state; a resume does not re-close (§3.4.4.1 line 400) | Atomic close; repeat close is a no-op | Sales close is atomic first (§11.2 scenario 29) |
| 3 | `HELD` release — separate idempotent commands per reservation (§4.8 line 915) | After some releases, before settle | CancelEventWorkflow | Re-issues `release` by `reservationId` for unreleased reservations; `ALLOCATED` is never released on an unknown result (§4.8 line 916) | Guard: `HELD`, `reservationId`; idempotent commands | No release on `UNKNOWN` |
| 4 | Settle unfinished — inquiry to a reliable state on the same `paymentOperationId` (§4.8 line 916) | After settle, before compensation units | CancelEventWorkflow | Re-inquires by `paymentOperationId`; an unknown capture stays `ALLOCATED`/unavailable until reconciliation (§4.8 line 916) | Same `paymentOperationId`, never a new ID | Unknown is not failure |
| 5 | Per-order compensation unit — annul unused tickets, refund under PSP parallelism limit, checkpoint write (§4.5 line 895) | After annulment / refund, before checkpoint | CancelEventWorkflow | Resumes only unfinished units from the checkpoint list; done units are skipped, `RefundWorkflow` resumes with the same `WorkflowId = refund-{bookingId}` and same refund `paymentOperationId` (§4.8 line 919) | Checkpoint `(eventId, bookingId)` [PROPOSED]; no `USED` ticket annulled | Each payment compensated once (§11.2 scenario 17) |
| 6 | Notification — async, not a completion gate (§4.8 line 918) | After run complete, before delivery | Notification (async) | Delivery is asynchronous and independent of the compensation commits | Not a gate | No synchronous notification dependency |
| — | Transaction rolls back (no commit) | Before any commit | CancelEventWorkflow | No checkpoint exists for the unit; it is re-processed from the run state (§4.8 line 919) | Same `eventId` / `bookingId` | No partial compensation unit |

Checkpoint storage and owner are [PROPOSED] (Open Question 3, risks.md R-65) — recovery assumes a durable per-order checkpoint; a crash before the first checkpoint re-processes from the run start. Mass Workflow identity is [PROPOSED] (Open Question 2, risks.md R-64).

## Open Questions

1. **Initiator of the cancel command.** §4.8 names Catalog for the
   fixation but not whether the command comes from the organizer or from
   admin/operations. Drawn as `Organizer` with initiator `[PROPOSED]`.
   Gate: task 1.7-01. Re-confirmed from `state-event.md` Open Question 3
   — recorded as R-43.
2. **Mass workflow identity and start.** §4.5 line 895 calls it a mass
   Workflow but names no workflow name, `WorkflowId`, reuse policy or
   start mechanism. Drawn as `[PROPOSED]` `CancelEventWorkflow`,
   `WorkflowId = cancel-event-{eventId}`, `REJECT_DUPLICATE`, started via
   the Dispatcher. Gate: ADR-010 (task 4.8-01), ADR-015 (task 7.1-04).
   Recorded as R-64.
3. **Checkpoint storage and owner.** §4.5 line 895 and §4.8 line 919 fix
   checkpoint/progress and operator visibility but name no table, schema
   or owner. Drawn as a per-order checkpoint `(eventId, bookingId)`
   `[PROPOSED]`. Gate: ADR-015 (task 7.1-04), ADR-010 (task 4.8-01).
   Recorded as R-65.
4. **PSP parallelism limit value.** §3.6.1 line 550 fixes a parallelism
   limit and rate limit on the PSP adapter (Semaphore or dedicated
   Temporal Task Queue) but no numeric value. Drawn as a limit with no
   number. Gate: ADR-015 (task 7.1-04), ADR-004 (task 1.6-04).
5. **Moment `CANCELLED` is set.** Drawn as set immediately at fixation,
   terminal, with compensation afterwards, as accepted in
   `state-event.md`. Gate: task 1.7-01. Re-confirmed from
   `state-event.md` Open Question 1 — recorded as R-41.
6. **USED tickets in a compensated order.** §4.8 line 917 and §4.5
   line 891 fix only that a used ticket gets no automatic refund and
   that exceptions need an approved policy. Drawn as a Note with no
   arrow. Gate: ADR-015 (tasks 7.1-03, 7.1-04). Cross-reference R-06.
7. **Return to sale after refund when sales are closed.** §3.4.3 line
   375 fixes `SOLD → BLOCKED` after successful compensation and
   annulment when sales are closed; the caller is not fixed. Drawn as a
   Note with `[PROPOSED]` caller. Gate: ADR-010 (task 4.8-02),
   task 7.3-06. Cross-reference R-62.
8. **Notification channel and failure handling.** §4.8 line 918 fixes
   only that buyers receive notifications. Drawn as an async arrow that
   is not a completion gate `[PROPOSED]`. Gate: ADR-015 (task 7.1-04).
9. **Settling unfinished orders with an unknown refund.** Tickets stay
   `CANCELLED` and the resource stays unavailable until the case is
   resolved; the resolver and escalation are not fixed. Gate: ADR-010
   (task 4.8-02), ADR-004 (task 1.6-04). Cross-reference R-60, R-40.
10. **Order enumeration source.** Which component lists the orders of
    an event for compensation is not named. Drawn as a Booking read
    `[PROPOSED]`. Gate: ADR-015 (task 7.1-04), ADR-010 (task 4.8-01).

## Traceability

| Task | Item |
|---|---|
| 1.5-14 | Cancel event with resume, no repeated refund |
| 1.4-10 | Event state machine, rows 4-5 (`state-event.md`) |
| 1.5-12 | Per-order annulment before refund (`seq-refund-vs-validation.md`) |
| 1.5-16 | Recovery table for this diagram after each commit |
| 7.1-04 | ADR-015: event cancellation and compensation unit |
| 4.8-01 | ADR-010: Workflow, command outbox, relay, signals |
| 4.8-02 | ADR-010: canonical Booking transitions |
| 1.7-01 | Catalog OpenAPI draft: cancel contract |
