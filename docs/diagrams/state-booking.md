<!-- Conventions: living document for Sprint 1 diagram task 1.4-01 (docs/plan/superpowers/sprint1_agent_tasks.md lines 548-583). Every state and transition cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: public Booking statuses only (§5.1); guards, side effects and the forbidden-transition list are task 1.4-02, concurrency arbitration is task 1.4-03, and the canonical transition table is ADR-010 (§5.1 line 943) — this diagram is a [PROPOSED] synthesis from the §3.5/§4.x narratives until then. Accepted decisions with priority over the spec text: the hold status is named HELD, HOLD_ACTIVE is not used (§3.5.1, §4.2 — risks.md R-11, resolved); return after CONFIRMED follows CONFIRMED → CANCEL_REQUESTED → CANCELLED, with no separate refund status, and CANCELLED is set only after a successful refund (§3.5.4, §4.5 — risks.md R-12, resolved). Diagram-local ambiguities go to the Open Questions section at the bottom, not inline; project-level risks are registered in docs/architecture/risks.md. -->
# Booking State Diagram

This document implements Sprint 1 task 1.4-01 (docs/plan/superpowers/sprint1_agent_tasks.md lines 548-583; docs/plan/sprints_v2_14.md line 94): a `stateDiagram-v2` of the Booking public state machine with all 11 statuses, every transition labeled by the event that causes it, and terminal statuses marked. Done-when criteria, verbatim: «все статусы раздела 5.1 достижимы», «Нет статусов вне списка 5.1», «HOLD_ACTIVE отсутствует; путь возврата из CONFIRMED показан». The diagram relies on docs/spec/v2_14.md sections §3.4.4 (hold TTL and expiry ownership), §3.5.1 (durable creation and hold), §3.5.2 (purchase API), §3.5.3 (payment and user action), §3.5.4 (concurrent cancel and arbitration), §3.8 (fraud decisions), §3.13 (unknown-outcome checks and escalation), §4.2 (Reserved Seating purchase), §4.3 (General Admission purchase), §4.4 (unknown payment outcome), §4.5 (cancel and refund) and §5.1 (the closed public status list). Scope boundaries — deliberately NOT drawn here: hidden workflow phases (`FRAUD_CHECK_PENDING`, `CAPTURE_PENDING`, `TICKET_ISSUANCE_PENDING` and similar — §5.1 line 941), Inventory, Payment and Ticket state machines (tasks 1.4-04 to 1.4-09), guards and side effects per transition (task 1.4-02), concurrency winners (task 1.4-03) and sequence flows (block 1.5). Vocabulary follows docs/architecture/glossary.md (Booking, Hold, Release, Compensation unit); the canonical transition table is deferred to ADR-010 (§5.1 line 943), so transitions synthesized from narrative text are marked [PROPOSED] with a named gate.

```mermaid
stateDiagram-v2
    direction LR

    [*] --> HOLD_PENDING : POST /bookings - durable create, START in workflow_command_outbox

    HOLD_PENDING --> HELD : Inventory hold confirmed
    HOLD_PENDING --> CANCELLED : RESERVATION_CANCELLED - release before hold, no retry
    HOLD_PENDING --> CANCELLED : Fraud DENY - no hold retry
    HOLD_PENDING --> FAILED : other domain refusal, retry/clarification exhausted

    HELD --> PAYMENT_PENDING : POST /bookings/{id}/pay - PAY_REQUESTED, TTL remaining at least minimum
    HELD --> EXPIRED : hold_expires_at reached and release confirmed
    HELD --> CANCEL_REQUESTED : cancel before authorize

    PAYMENT_PENDING --> REQUIRES_ACTION : PSP requires 3-D Secure challenge
    PAYMENT_PENDING --> CONFIRMED : authorize + allocate + capture + SOLD + issuance confirmed
    PAYMENT_PENDING --> FAILED : reliable decline or reliable failure after void/release
    PAYMENT_PENDING --> EXPIRED : deadline reached and release confirmed
    PAYMENT_PENDING --> CANCEL_REQUESTED : cancel during payment
    PAYMENT_PENDING --> COMPENSATION_PENDING : reliable capture failure, compensation started
    PAYMENT_PENDING --> RECONCILIATION_REQUIRED : unknown outcome beyond reconciliation thresholds

    REQUIRES_ACTION --> PAYMENT_PENDING : challenge confirmed via webhook or inquiry
    REQUIRES_ACTION --> EXPIRED : deadline reached and release confirmed
    REQUIRES_ACTION --> CANCEL_REQUESTED : cancel during challenge

    CONFIRMED --> CANCEL_REQUESTED : cancel after CONFIRMED - START_REFUND

    CANCEL_REQUESTED --> CANCELLED : cancel completed or refund succeeded
    CANCEL_REQUESTED --> COMPENSATION_PENDING : capture sent or unknown, compensation after reliable result
    CANCEL_REQUESTED --> RECONCILIATION_REQUIRED : unknown outcome unresolved beyond thresholds

    COMPENSATION_PENDING --> CANCELLED : compensation completed
    COMPENSATION_PENDING --> RECONCILIATION_REQUIRED : outcome still unknown after compensation attempt

    RECONCILIATION_REQUIRED --> CONFIRMED : resolved capture success, no cancel intent, SOLD + issuance confirmed
    RECONCILIATION_REQUIRED --> CANCEL_REQUESTED : resolved outcome with cancel intent recorded
    RECONCILIATION_REQUIRED --> FAILED : resolved reliable failure, no cancel intent
    RECONCILIATION_REQUIRED --> COMPENSATION_PENDING : resolved reliable capture failure, compensation started
    RECONCILIATION_REQUIRED --> CANCELLED : resolved, no money taken, cancel intent, release confirmed

    CANCELLED --> [*]
    EXPIRED --> [*]
    FAILED --> [*]

    classDef terminal fill:#fce8e6,stroke:#c5221f,color:#5c0f0e
    class CANCELLED,EXPIRED,FAILED terminal
```

## States

All 11 rows are the closed §5.1 list (lines 929-939) — no status outside the list is drawn. Terminality is [PROPOSED] (see Open Questions 2): the spec fixes that terminal statuses do not regress (§5.1 line 943) but does not enumerate them; the three `[*]` states above follow from §3.5.4 (the Booking Workflow ends at a terminal outcome including `CONFIRMED`, line 495) together with the post-`CONFIRMED` refund path (lines 497, 509).

| Status | Meaning | Terminal | Spec evidence |
| --- | --- | --- | --- |
| `HOLD_PENDING` | Created durably; `reservationId`, items, idempotency record and `START` command stored in one transaction; hold not yet confirmed | No | §3.5.1 (line 445); §4.2 (line 826) |
| `HELD` | Inventory hold confirmed; price snapshot stored; client may pay | No | §3.5.1 (line 449); §4.2 (line 829) |
| `PAYMENT_PENDING` | Pay intent recorded (`PAY_REQUESTED`); authorize/capture in progress, hidden phases in history | No | §3.5.3 (lines 479-480); §5.1 (line 941) |
| `REQUIRES_ACTION` | PSP requires a 3-D Secure challenge; only a verified webhook/inquiry proves the result | No | §3.5.3 (lines 481-482); §3.13 (line 784) |
| `CONFIRMED` | `SOLD` and issuance of all units confirmed; the Booking Workflow ends here, but a later cancel starts `RefundWorkflow` | No | §3.5.3 (line 486); §3.5.4 (lines 495, 497, 509) |
| `CANCEL_REQUESTED` | Cancel accepted and recorded; execution still in progress (pre-`CONFIRMED` by Booking Workflow, post-`CONFIRMED` by `RefundWorkflow`) | No | §3.5.2 (line 471); §3.5.4 (lines 495-497, 509) |
| `CANCELLED` | Cancel completed (pre-`CONFIRMED`) or refund succeeded (post-`CONFIRMED`); units deactivated | Yes | §3.5.1 (line 449); §3.5.4 (line 509); §4.3 (line 842) |
| `EXPIRED` | Hold released by Inventory after `hold_expires_at`; set only after a confirmed release | Yes | §3.4.4 (line 396); §3.5.3 (line 491) |
| `FAILED` | Reliable failure after compensation/void-release steps; no further automatic recovery | Yes | [PROPOSED] — §4.4.1 (line 863); gate: ADR-010, task 4.8-02 |
| `COMPENSATION_PENDING` | Compensation (void/release/refund) started and not yet completed; resource handling depends on the payment state | No | §3.13 (line 802); §4.4.2 (line 874) |
| `RECONCILIATION_REQUIRED` | Unknown outcome unresolved beyond the §3.13 thresholds; waiting for inquiry/webhook/reconciliation | No | §3.13 (lines 796-797); §4.4.2 (lines 869-873) |

## Transitions

Every arrow in the mermaid block above has exactly one row here, and vice versa — 29 transitions plus 3 terminal `[*]` ends. Rows 23–29 record the exits that task 1.4-02 fixed as [PROPOSED] (see Open Questions); guards and side effects are in `docs/architecture/booking-transitions.md`.

| # | From | To | Event | Status |
| --- | --- | --- | --- | --- |
| 1 | `[*]` | `HOLD_PENDING` | `POST /bookings` — durable create, `START` in `workflow_command_outbox` | [SPECIFIED] §3.5.1 (line 445); §4.2 (line 826) |
| 2 | `HOLD_PENDING` | `HELD` | Inventory `hold` confirmed after Fraud Check | [SPECIFIED] §3.5.1 (lines 447-449) |
| 3 | `HOLD_PENDING` | `CANCELLED` | `RESERVATION_CANCELLED` — release ran before hold; no `hold` retry; units cancelled | [SPECIFIED] §3.5.1 (line 449) |
| 4 | `HELD` | `PAYMENT_PENDING` | `POST /bookings/{id}/pay` — `PAY_REQUESTED`, remaining TTL at least the §3.13 minimum | [SPECIFIED] §3.5.3 (lines 478-480); §3.13 (line 783) |
| 5 | `HELD` | `EXPIRED` | `hold_expires_at` reached and Inventory release confirmed | [SPECIFIED] §3.4.4 (line 396) |
| 6 | `HELD` | `CANCEL_REQUESTED` | Cancel before authorize; release is executed by Inventory | [SPECIFIED] §3.5.4 (line 501) |
| 7 | `PAYMENT_PENDING` | `REQUIRES_ACTION` | PSP requires 3-D Secure; `actionUrl` only from Payment | [SPECIFIED] §3.5.3 (lines 481-482) |
| 8 | `PAYMENT_PENDING` | `CONFIRMED` | Authorize, allocate, capture, `SOLD` and issuance of all units confirmed (composite; hidden phases per §5.1 line 941) | [SPECIFIED] §3.5.3 (lines 483-486); §4.2 (lines 832-835) |
| 9 | `PAYMENT_PENDING` | `FAILED` | Reliable decline or reliable failure after void/release | [PROPOSED] — basis §4.4.1 (line 863), §3.5.4 (line 506); gate: ADR-010, task 4.8-02 |
| 10 | `PAYMENT_PENDING` | `EXPIRED` | Deadline reached and release confirmed | [SPECIFIED] §3.5.3 (line 491); §4.4.1 (line 862) |
| 11 | `PAYMENT_PENDING` | `CANCEL_REQUESTED` | Cancel during payment, including unknown authorize/capture; no release on assumption | [SPECIFIED] §3.5.4 (lines 502-504) |
| 12 | `PAYMENT_PENDING` | `COMPENSATION_PENDING` | Reliable capture failure; compensation started | [PROPOSED] — basis §4.4.2 (line 874), §3.13 (line 802); gate: ADR-010, tasks 4.8-02 / 5.13-10 |
| 13 | `PAYMENT_PENDING` | `RECONCILIATION_REQUIRED` | Unknown authorize/capture beyond the §3.13 check schedule and thresholds | [PROPOSED] — basis §3.13 (lines 796-797); gate: ADR-010, task 4.8-02 |
| 14 | `REQUIRES_ACTION` | `PAYMENT_PENDING` | Challenge confirmed by verified webhook or status inquiry; payment continues | [PROPOSED] — basis §3.5.3 (lines 482-484); gate: ADR-010, task 4.8-02 |
| 15 | `REQUIRES_ACTION` | `EXPIRED` | Deadline (min of challenge deadline and `hold_expires_at`) reached and release confirmed; `VOID` intent kept | [SPECIFIED] §3.5.3 (lines 489-491) |
| 16 | `REQUIRES_ACTION` | `CANCEL_REQUESTED` | Cancel during `REQUIRES_ACTION` | [SPECIFIED] §3.5.4 (line 502) |
| 17 | `CONFIRMED` | `CANCEL_REQUESTED` | Cancel after `CONFIRMED` — `START_REFUND`, not a Signal to the finished Workflow | [SPECIFIED] §3.5.4 (lines 497, 509) |
| 18 | `CANCEL_REQUESTED` | `CANCELLED` | Cancel completed before `CONFIRMED`, or refund succeeded after `CONFIRMED`; post-`CONFIRMED` only after a successful refund | [SPECIFIED] §3.5.4 (line 509); §4.5 (lines 880-893) |
| 19 | `CANCEL_REQUESTED` | `COMPENSATION_PENDING` | Capture sent or unknown, pre-`CONFIRMED` only; compensation only after a reliable result, `ALLOCATED` kept meanwhile | [PROPOSED] — basis §3.5.4 (lines 504-506); gate: ADR-010, task 4.8-02 |
| 20 | `CANCEL_REQUESTED` | `RECONCILIATION_REQUIRED` | Unknown capture/authorize unresolved beyond thresholds | [PROPOSED] — basis §3.13 (lines 796-797); gate: ADR-010, task 4.8-02 |
| 21 | `COMPENSATION_PENDING` | `CANCELLED` | Compensation completed (pre-`CONFIRMED` only: void/release) | [PROPOSED] — basis §3.13 (line 802); gate: ADR-010, task 4.8-02 |
| 22 | `COMPENSATION_PENDING` | `RECONCILIATION_REQUIRED` | Outcome still unknown after a compensation attempt | [PROPOSED] — basis §4.4.2 (lines 869-873); gate: ADR-010, task 4.8-02 |
| 23 | `HOLD_PENDING` | `FAILED` | Other domain refusal (not `RESERVATION_CANCELLED`); retry/clarification by `reservationId` exhausted | [PROPOSED] — basis §3.5.1 (line 449); gate: ADR-010, task 4.8-02; behaviour task 5.11-07 |
| 24 | `HOLD_PENDING` | `CANCELLED` | Fraud `DENY`; no `hold`, no retry | [PROPOSED] — basis §3.8 (lines 645-647); gate: task 5.10-09 (R-15) |
| 25 | `RECONCILIATION_REQUIRED` | `CONFIRMED` | Resolved capture success, no cancel intent, `SOLD` and issuance confirmed | [PROPOSED] — basis §4.4.2 (lines 873-874), §3.5.3 (line 486); gate: ADR-010, task 4.8-02 |
| 26 | `RECONCILIATION_REQUIRED` | `CANCEL_REQUESTED` | Reliable resolution with a cancel intent recorded; `SOLD` fixed first if capture succeeded | [PROPOSED] — basis §3.5.4 (lines 497, 505), §4.5 (line 888); gate: ADR-010, task 4.8-02 |
| 27 | `RECONCILIATION_REQUIRED` | `FAILED` | Resolved reliable failure, no cancel intent, void/release completed | [PROPOSED] — basis §4.4.1 (line 863), §4.4.2 (line 874); gate: ADR-010, task 4.8-02 |
| 28 | `RECONCILIATION_REQUIRED` | `COMPENSATION_PENDING` | Resolved reliable capture failure (pre-`CONFIRMED`); compensation started | [PROPOSED] — basis §4.4.2 (line 874), §3.13 (line 802); gate: ADR-010, task 4.8-02 |
| 29 | `RECONCILIATION_REQUIRED` | `CANCELLED` | Resolved, no money taken, cancel intent, release confirmed | [PROPOSED] — basis §3.5.4 (lines 501-502), §4.5 (line 884); gate: ADR-010, task 4.8-02 |

## Notes

- **`RECONCILIATION_REQUIRED` exits are recorded in task 1.4-02 (rows 25–29, [PROPOSED]).** Resolution is direct by outcome — `CONFIRMED`, `CANCEL_REQUESTED`, `FAILED`, `COMPENSATION_PENDING` or `CANCELLED` — with cancel-intent precedence; there is no return to `PAYMENT_PENDING`. The exact entry threshold and the `RECONCILIATION_REQUIRED` + hold-expiry landing remain Open Questions 1 and 4 below. Reconciliation covers at least 3 days of webhook redeliveries (§3.13 line 807).
- **`CONFIRMED` is not terminal.** The transition into `CONFIRMED` is conditional — only if no cancel intent is recorded (§3.5.4 line 497). A reliable capture success with a pending cancel fixes `SOLD` first and then runs the refund path; it does not re-enter `CONFIRMED` (§4.5). There is therefore no `CANCEL_REQUESTED → CONFIRMED` arrow.
- **`EXPIRED` is set only after a confirmed release** (§3.4.4 line 396; §3.5.3 line 491) — never at TTL expiry alone. Inventory keeps an expired-but-unreleased reservation in `HELD` until the release transaction commits (§3.4.4 line 392; §4.3 line 848).
- **Unknown outcomes do not move the Booking backwards or forwards on assumption.** Unknown capture keeps Inventory `ALLOCATED` (§4.4.2 line 870); unknown authorize keeps a `VOID` intent (§3.4.4 line 396). The Booking stays in `PAYMENT_PENDING`/`CANCEL_REQUESTED` (or escalates to `RECONCILIATION_REQUIRED` by thresholds) until inquiry or a trusted webhook resolves the operation.
- **Idempotent repeats and stale webhooks draw no arrows.** Terminal statuses do not regress because of repeated commands or webhooks (§5.1 line 943); Payment never regresses from an old webhook (§5.2 line 962). Repeats with the same business ID return the stored result (§3.5.5).
- **`CANCEL_REQUESTED` names both a command and a status.** The `workflow_command_outbox` command type `CANCEL_REQUESTED` (§3.5.1 line 456) is the durable record of the cancel request; the public status of the same name is what the client polls (§3.5.2 line 471). Edge 17 uses the command `START_REFUND` after `CONFIRMED`, because the Booking Workflow has already finished (§3.5.4 line 495).
- **Hold naming.** The hold status is `HELD` (risks.md R-11); the superseded `HOLD_ACTIVE` wording from early §3.5.1/§4.2 text is not used as a status anywhere in this document. On `EXPIRED` and `CANCELLED`, `booking_item_units` are deactivated (§4.3 line 842; §3.5.1 line 449).
- **Out of scope here, by design:** guards (TTL, aggregate version, conditional updates) and side effects (outbox, units, Inventory, Payment) — task 1.4-02; concurrency winners — task 1.4-03; canonical table — ADR-010 (§5.1 line 943).

## Open Questions

This task found no project-level gap beyond the three registered below: docs/architecture/risks.md (R-11, R-12 already resolved) was reviewed; Open Questions 1, 2 and 4 are also registered there as R-17, R-18 and R-19 respectively, with plan tails in docs/plan/sprints_v2_14.md. Task 1.4-02 recorded [PROPOSED] working exits for all of them (docs/architecture/booking-transitions.md rows 23–29); they stay [PROPOSED] until ADR-010.

1. **[PROPOSED] Exits from `RECONCILIATION_REQUIRED` and entry guards** (risks.md R-17, R-20). Rows 25–29 in `booking-transitions.md` fix direct exits by resolved outcome with cancel-intent precedence. Still open: the exact entry threshold (§3.13 check schedule vs status flip) and the `RECONCILIATION_REQUIRED` + hold-expiry landing. Gate: ADR-010 «Booking Workflow, command outbox, relay, signals, cancellation arbitration и versioning» (sprint task 4.8-02, canonical transition table).
2. **[PROPOSED] Terminal set** (risks.md R-18). `CANCELLED`, `EXPIRED` and `FAILED` are drawn terminal and `CONFIRMED` non-terminal; task 1.4-02 confirmed this set in the transition table and the forbidden-transition list. The spec still enumerates no terminal set. Gate: ADR-010, task 4.8-02.
3. **[PROPOSED] Fraud `REVIEW`/`DENY` exits from `HOLD_PENDING`.** Row 24 draws `DENY → CANCELLED` (no hold, no retry) and `REVIEW` is recorded as a no-op in `booking-transitions.md` (no hold, no status change); both are [PROPOSED] drafts from docs/architecture/modules.md. Gate: sprint task 5.10-09 (R-15).
4. **[PROPOSED] `HOLD_PENDING` exits for other domain refusals** (risks.md R-19, R-21). Row 23 draws other domain refusals (and unknown hold results after clarification) to `FAILED` once retry/clarification by `reservationId` is exhausted. The retry count and workflow deadline are not fixed. Gate: ADR-010, task 4.8-02; sprint task 5.11-07.
5. **Replenishment rule (restated from sibling convention).** New ambiguities found by later tasks are appended to this section, each with a named gate; project-level risks and deviations are registered in docs/architecture/risks.md.
