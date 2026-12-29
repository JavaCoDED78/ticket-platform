<!-- Conventions: living document for Sprint 1 diagram task 1.5-08 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1118-1147). Every state and transition cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: the purchase path for Reserved Seating (per seat) and General Admission (per quota counter unit) from a confirmed allocate through a capture whose result is unknown (§4.4.2) — the no-cancel case only. Cancel arriving while the capture is unknown is drawn by task 1.5-11; Ticketing issuance after SOLD is task 1.5-01. The diagram relies on docs/spec/v2_14.md sections §3.4.3 (seat/counter states), §3.5.3 (authorize → allocate → capture order), §3.5.4 (capture timeout and cancel during unknown capture), §3.6.1 (operation states, idempotency), §3.6.3 (webhook inbox), §3.6.4 (ledger on completed operations), §3.12 (reconciliation cases), §3.13 (timeouts, unknown-result check schedule, escalation thresholds), §4.4.2 (unknown capture), §4.5 (compensation), §5.2 (payment flow, no regression), §5.5 (invariants) and §11.2 scenario 7. State machines referenced: docs/diagrams/state-inventory-rs.md (rows 7, 8), docs/diagrams/state-payment.md, docs/diagrams/state-payment-operation.md (rows 5, 7, 8), docs/architecture/booking-transitions.md (rows 12, 13, 21). Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Sequence: unknown capture (task 1.5-08)

This document implements Sprint 1 task 1.5-08 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1118-1147; docs/plan/sprints_v2_14.md line 116): a `sequenceDiagram` of the purchase path from a confirmed `allocate` through a capture timeout to a reliable resolution — success or refusal — with the resource staying `ALLOCATED` for the whole unknown period (§4.4.2, §11.2 scenario 7). Done-when criteria, verbatim: «ресурс остаётся `ALLOCATED`». The diagram relies on the sections listed in the header comment. Vocabulary follows docs/architecture/glossary.md (Allocation, Sale, Release); the RS/GA model is canonicalized in ADR-002 (sprint task 1.6-02). Command names follow the sprint plan (task 3.3-02, sprint plan line 314) and are [PROPOSED] until that task fixes the DTO vocabulary.

```mermaid
sequenceDiagram
    participant PSP as Payment Service Provider (PSP)
    participant Payment as Payment Module
    participant WF as Booking Workflow
    participant Inv as Inventory Module

    Note over Payment,WF: Precondition: allocate confirmed, resource ALLOCATED, CAPTURE operation created with its own operationId. CAPTURE(paymentOperationId) follows §3.5.3 (line 484) and §4.4.2 (line 867)
    WF->>Payment: CAPTURE(paymentOperationId)
    Payment->>PSP: capture (operationId, idempotency key)
    PSP-->>Payment: timeout / no response
    Payment->>WF: CAPTURE outcome UNKNOWN (same operationId, no new operation created)
    Note over Inv: Resource stays ALLOCATED, no expiry, no release on UNKNOWN (lines 870, 876)
    Payment->>PSP: getOperationStatus(operationId) - representative inquiry
    PSP-->>Payment: still unknown
    Note over Payment: §3.13 schedule: 10 s, 30 s, 1, 2, 5 min, then every 15 min, alert 15 min, manual queue 1 h, webhook may resolve at any time (lines 792, 796-799)
    alt Capture reliably confirmed (inquiry or webhook)
        Payment->>WF: CAPTURE SUCCEEDED (paymentOperationId)
        WF->>Inv: confirmSold(reservationId) - guard: capture confirmed
        Inv-->>WF: SOLD
        Note over WF,Inv: Issuance and Booking CONFIRMED are out of scope here (task 1.5-01, §3.5.3 line 486)
    else Capture reliably failed (inquiry or webhook)
        Payment->>WF: CAPTURE FAILED (paymentOperationId)
        Note over Payment,WF: Compensation starts: VOID of the authorize, then release. Order is [PROPOSED] - Open Question 1
        WF->>Payment: VOID (own operationId, linked to the authorize)
        Payment->>PSP: void (operationId)
        PSP-->>Payment: VOID SUCCEEDED
        WF->>Inv: release(reservationId) - guard: capture reliably failed, or VOID succeeded
        Inv-->>WF: AVAILABLE
        Note over WF: Booking follows booking-transitions rows 12 and 21 [PROPOSED]: COMPENSATION_PENDING, then CANCELLED
    end
```

## Invariants

| Invariant | Evidence |
|---|---|
| The resource stays `ALLOCATED` while the capture result is unknown | §4.4.2 (lines 869-870); §3.13 (line 772); §5.5 (line 997); §11.2 scenario 7 (line 1558) |
| No release on an unknown result; `ALLOCATED` never expires automatically | §4.4.2 (line 876); §3.4.3 (line 364) |
| A timeout never creates a new operation ID; the same operation is checked, including on manual retry | §3.6.1 (line 548); §3.12 (line 770); §7.1.2 (line 1188) |
| `SOLD` only on a reliably confirmed capture; `AVAILABLE` only on a reliably failed capture or a successful `VOID` | §3.4.3 (lines 368, 373); §3.5.3 (line 485) |
| The inquiry schedule and escalation thresholds for `capture` `UNKNOWN` | §3.13 (lines 792, 796-799); §5.8-04, §6.6-05 |
| No ledger posting on an `UNKNOWN` outcome; the ledger is append-only, one posting per business operation | §3.6.4 (lines 580, 596, 602) |
| A stale webhook must not regress a resolved operation | §5.2 (line 962) |

## Mapping

| Diagram element | State machine | Spec |
|---|---|---|
| `ALLOCATED` precondition and freeze | state-inventory-rs (rows 7, 8 guard) | §3.5.3 (line 483); §4.4.2 (lines 869-870) |
| `CAPTURE` `SENT` → `UNKNOWN` on timeout | state-payment-operation (row 5) | §3.13 (lines 787-788); §4.4.2 (lines 867-870) |
| `UNKNOWN` → `RECONCILIATION_REQUIRED` escalation | state-payment-operation (row 6) | §3.13 (lines 792, 796-799) — entry threshold [PROPOSED], Open Question 2 |
| `confirmSold` → `SOLD` | state-inventory-rs (row 7) | §3.4.3 (line 368); §3.5.3 (line 485) |
| `release` → `AVAILABLE` after reliable failure / `VOID` | state-inventory-rs (row 8) | §3.4.3 (line 373); §4.5 (lines 886, 889) |
| `VOID` of the authorize | state-payment-operation (Mapping: `VOID` → `SENT` / `SUCCEEDED`, lines 126-127) | §3.6.1 (line 552); §4.5 (line 889); §3.5.4 (line 506) — order [PROPOSED], Open Question 1 |
| Booking `COMPENSATION_PENDING` → `CANCELLED` | booking-transitions (rows 12, 21) | §3.5.4 (line 506); §4.5 (lines 886, 889) — [PROPOSED], gate ADR-010 |

## Notes

- **One representative inquiry.** The `getOperationStatus` arrow is one check on the §3.13 schedule (line 792): 10 s, 30 s, 1, 2 and 5 minutes after the lost response, then every 15 minutes; the automatic checks continue across the reconciliation window, which covers at least 3 days of webhook redeliveries (§3.13 line 807). The PSP call timeout is 30 s and the business deadline for `authorize`, `capture`, `void` and `refund` is 35 s (§3.13 lines 787-788). A trusted webhook may resolve the operation at any time instead (§4.4.2 line 872; §3.6.3 line 556).
- **Escalation changes who looks, not the landings.** Beyond the §3.13 thresholds the capture `UNKNOWN` raises an alert at 15 minutes and enters the manual queue at 1 hour (§3.13 line 797); the operation moves to `RECONCILIATION_REQUIRED` (entry threshold [PROPOSED], Open Question 2) and a reconciliation case may be opened (§3.12 line 770), but opening the case does not cancel automatic checks (§3.12 line 772). The resource still stays `ALLOCATED` until a reliable outcome.
- **Naming.** `PENDING_RECONCILIATION` (§4.4.2 line 869) is treated as an alias for capture-phase `UNKNOWN`; the diagram draws only `UNKNOWN` / `RECONCILIATION_REQUIRED`, as state-payment-operation.md does (Open Questions 1).
- **General Admission.** The same shape applies per quota counter unit for the concrete `(eventId, ticketTypeId)`: the counter unit stays in the `ALLOCATED` bucket, and `confirmSold` / `release` move it to `SOLD` / `AVAILABLE` under the same guards (§3.4.3 lines 364, 368, 373; §5.5 line 997).
- **No-cancel case only.** If a cancel arrives while the capture is unknown, the cancel intent is recorded and `ALLOCATED` is kept (§3.5.4 line 504; §4.5 line 887); the resolution then fixes `SOLD` first or runs compensation. That race is task 1.5-11 — see Open Question 4.

## Out of scope

- Cancel arriving while the capture is unknown (cancel intent, `CANCEL_REQUESTED`, `SOLD`-first or compensation after resolution) — task 1.5-11, sprint task 7.3-04.
- Ticket issuance and `Booking` → `CONFIRMED` after `SOLD` — task 1.5-01 (§3.5.3 line 486).
- `authorize` unknown handling — task 1.5-07 (docs/diagrams/seq-unknown-authorize.md).
- Refund after a successful capture — §4.5; task 1.5-12.
- Manual reconciliation work queue and `reconciliation_cases` — §3.12; sprint tasks 8.3-01, 8.3-12.

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

† Commit points derived from the diagram steps and §3.6.1/§4.4.2 — this file had no `## Commit boundaries` section; derivation is provisional pending ADR-004 (task 1.6-04). See risks.md R-67.

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1† | Capture `SENT` — operation created with its own `paymentOperationId`, `SENT` recorded before the PSP call | After `SENT`, before/during PSP call | Payment | Re-check by `getOperationStatus` on the same `paymentOperationId`; a timeout never creates a new ID (§3.6.1 line 548, §3.13 line 792) | Same `paymentOperationId` + idempotency key; no resend of `capture` | No duplicate capture (§11.2 scenario 7) |
| 2† | `UNKNOWN` mark on timeout | After `UNKNOWN`, before first inquiry | Payment (inquiry schedule) | Inquiry on the §3.13 schedule: 10 s, 30 s, 1, 2, 5 min, then every 15 min; webhook may resolve at any time (§3.13 line 792; §4.4.2 line 872) | Same `paymentOperationId`; `UNKNOWN` is not `FAILED` | Resource stays `ALLOCATED` (§4.4.2 lines 869–870) |
| 3† | Reliable result record — `SUCCEEDED` / `FAILED` from webhook inbox or inquiry, with Outbox Event in one Payment transaction | After result record, before Workflow learns it | Payment relay → Booking inbox → Dispatcher | At-least-once relay (§2.5); Booking records `PAYMENT_RESULT` idempotently by `eventId`; Dispatcher Signals by `command_id` (§2.5 lines 184–187) | `eventId` unique in inbox; Workflow drops repeat Signal by `command_id` | No second effect from a duplicate delivery (§2.4) |
| 4† | `confirmSold` → `SOLD` (success branch) | After capture `SUCCEEDED`, before `confirmSold` | Booking Workflow | Retry `confirmSold` by `reservationId` + capture `paymentOperationId`; only a reliably confirmed capture moves Inventory (§3.5.3 line 485) | Idempotent `confirm` command (§5.3 line 972) | `SOLD` only on confirmed capture (§11.2 scenario 7) |
| 5† | `VOID` of the authorize — own `paymentOperationId`, `SENT` before the PSP call (failure branch) | After reliable capture failure, before/during `VOID` | Payment | Re-check `VOID` by its own `paymentOperationId`; inquiry by the same ID (§3.6.1 line 552) | Distinct `paymentOperationId` linked to the authorize; own idempotency key | Compensation only on reliable failure (§4.5) |
| 6† | `release` → `AVAILABLE` (failure branch) | After `VOID` succeeded / capture reliably failed, before `release` | Booking Workflow | Retry `release` by `reservationId` with the guard: capture reliably failed or `VOID` succeeded (§3.4.3 line 373) | Conditional guard on status + `reservationId`; repeat returns stored result | No release on `UNKNOWN`; `ALLOCATED` never expires (§4.4.2 line 876) |

Escalation does not change the landings: alert at 15 min, manual queue at 1 h for `capture` `UNKNOWN` (§3.13 line 797); opening a reconciliation case does not cancel automatic checks (§3.12 line 772). Who owns the inquiry after the manual queue takes over is not fixed — Open Question 3, risks.md R-72.

## Open Questions

1. **Compensation order on a reliable capture failure.** §3.5.4 (line 506) and §4.5 (line 889) fix `void`/`release` compensations but not their order, and §3.4.3 (line 373) allows `release` on a reliably failed capture alone. The diagram draws [PROPOSED] `VOID` of the authorize first, then `release`; whether the `VOID` is required at all, and whether `release` may precede it, is not fixed. Gate: ADR-004 (task 1.6-04) and task 5.13-10. Registered in `docs/architecture/risks.md` as R-56.
2. **Booking status during `capture` `UNKNOWN` and the `RECONCILIATION_REQUIRED` entry threshold.** §4.4.2 fixes the inventory freeze but no Booking status for the unknown period, and §3.13 fixes thresholds without a status-flip moment. The diagram keeps Booking off the main line and leaves the `COMPENSATION_PENDING` landing to booking-transitions rows 12 and 21 [PROPOSED]. Gate: ADR-010 (task 4.8-02), tasks 5.13-11 and 6.6-05. Re-confirms `docs/architecture/risks.md` R-20 and R-30.
3. **Who owns the inquiry after escalation.** §3.13 (line 797) fixes the 15 min alert and 1 h manual queue for `capture` `UNKNOWN`, and §3.12 (line 772) fixes that opening a reconciliation case does not cancel automatic checks, but no section fixes who owns the checks after the manual queue takes over. Gate: ADR-004 (task 1.6-04) and task 8.3-12.
4. **Cancel intent recorded before the capture resolves.** §3.5.4 (line 504) and §4.5 (line 887) fix that `ALLOCATED` is kept, but the ordering of the recorded cancel intent against a later success (`SOLD` first, then refund) or failure (compensation) is [PROPOSED] in booking-transitions rows 19 and 26. Gate: ADR-010 (task 4.8-02) and task 1.5-11.
