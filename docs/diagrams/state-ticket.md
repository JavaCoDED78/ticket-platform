<!-- Conventions: living document for Sprint 1 diagram task 1.4-09 (docs/plan/superpowers/sprint1_agent_tasks.md lines 816-844). Every state and transition cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: one ticket record (one ticketId, one ticketIssuanceId, one seat or one booking_item_unit) only — the §5.4 ticket status machine. Booking, Payment and Inventory states are deliberately not drawn here; they appear only as entry guards and downstream effects. The ticket status REFUNDED is a Ticketing status, distinct from the Payment-flow status of the same name (§5.2). Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Ticket State Diagram

This document implements Sprint 1 task 1.4-09 (docs/plan/superpowers/sprint1_agent_tasks.md lines 816-844; docs/plan/sprints_v2_14.md line 102): a `stateDiagram-v2` of one Ticket for `ISSUED`, `USED`, `CANCELLED` and `REFUNDED`, showing that validation and refund compete for the exit from `ISSUED`. Done-when criteria, verbatim: «`USED` не переходит в `CANCELLED` автоматически», «REFUNDED достижим только из CANCELLED». The diagram relies on docs/spec/v2_14.md sections §3.7 (issuance and validation, uniqueness), §4.5 (cancel and refund policy), §4.6 (validation), §4.8 (event cancellation), §5.4 (ticket status list and ordering), §5.5 (ticket and validation invariants), §6.5 (the `tickets` record and uniqueness constraints) and §7.1 (who calls Ticketing). Vocabulary follows docs/architecture/glossary.md (ticket, booking item unit, return to sale); the ticket transition matrix is deferred to task 6.2-01, so synthesized details are marked [PROPOSED] with a named gate.

```mermaid
stateDiagram-v2
    direction LR

    [*] --> ISSUED : issuance after confirmed sale

    ISSUED --> USED : validate, conditional atomic update
    ISSUED --> CANCELLED : annul all order tickets before refund

    CANCELLED --> REFUNDED : successful refund confirmed

    USED --> [*]
    REFUNDED --> [*]

    classDef terminal fill:#fce8e6,stroke:#c5221f,color:#5c0f0e
    class USED,REFUNDED terminal
```

## States

All four rows are the §5.4 list (lines 976-979), repeated at §3.7 line 613. No status outside that list is drawn. In particular there is no pre-`ISSUED` ticket status: `PENDING` in the spec is the state of a `booking_item_unit` in Booking (§3.7 line 621), and `TICKET_ISSUANCE_PENDING` is a workflow detail, not a ticket status (§5.1 line 941). Terminality is [PROPOSED]: §5.4 and §3.7 enumerate no terminal set — `USED` and `REFUNDED` are drawn terminal because §5.4 line 981 fixes the only orderings (`ISSUED → USED` one-time, `ISSUED → CANCELLED → REFUNDED`) and the done-when criteria forbid an automatic exit from `USED` and any entry into `REFUNDED` except from `CANCELLED`; `CANCELLED` is deliberately not terminal — a failed or unknown refund leaves the ticket annulled until the case is resolved (§4.5 line 890) — see Open Questions 1.

| Status | Meaning | Terminal | Spec evidence |
| --- | --- | --- | --- |
| `ISSUED` | Ticket issued for one seat (Reserved Seating) or one `booking_item_unit` (General Admission), after confirmed Booking/Payment/Inventory conditions; unique `ticketId` and stable `ticketIssuanceId` | No | §3.7 (lines 610-612, 619, 621); §5.4 (line 976); entry guard [PROPOSED] — Open Questions 2 |
| `USED` | Validated once at a gate/device by the conditional atomic transition from `ISSUED`; the only successful validation for this ticket | Yes | §3.7 (lines 616, 625); §4.6 (lines 901-903); §5.4 (lines 977, 981); §5.5 (line 1003); terminality [PROPOSED] — Open Questions 1 |
| `CANCELLED` | Annulled before a refund is sent, when no ticket of the order is `USED`; stays annulled on a failed or unknown refund until the case is resolved | No | §4.5 (line 890); §4.8 (line 917); §5.4 (line 978); non-terminal by §4.5 line 890 |
| `REFUNDED` | Refund reliably successful; reached only from `CANCELLED`, never directly from `ISSUED` | Yes | §4.5 (line 890); §5.4 (lines 979, 981); terminality [PROPOSED] — Open Questions 1 |

## Transitions

Every arrow in the mermaid block above has exactly one row here, and vice versa — 4 transitions plus 2 terminal `[*]` ends. Rows 2 and 3 are the two competing exits from `ISSUED`; exactly one of them can commit for a given ticket (see Race).

| # | From | To | Event / command | Guard | Initiator | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `[*]` | `ISSUED` | Issuance of one ticket per seat or per `booking_item_unit` | Only after confirmed Booking/Payment/Inventory conditions (§3.7 line 610); repeat issuance by the same `ticketIssuanceId` creates no duplicate (§3.7 line 614); `CONFIRMED` only after issuance of all order units (§5.5 line 1005). Exact moment and caller order are [PROPOSED] | Booking Workflow → Ticketing `issue` (§7.1 line 1172) | [PROPOSED] — basis §3.7 (lines 610-611, 621); §5.5 (line 1005); gate: tasks 6.2-05, 6.2-06 and ADR-010, task 4.8-02; Open Questions 2 |
| 2 | `ISSUED` | `USED` | Validation by a scanner | Conditional atomic update: the transition commits only while the ticket is `ISSUED`; exactly one request wins, the rest get `ALREADY_USED` or another domain refusal (§4.6 lines 901-903); result audited with time and gate/device ID (§3.7 line 617) | Scanner → REST adapter → Ticketing (§7.1 line 1168) | [SPECIFIED] §3.7 (lines 616, 625); §4.6 (lines 901-903); §5.4 (line 981); §5.5 (line 1003) |
| 3 | `ISSUED` | `CANCELLED` | Annulment before refund | Atomic order-level check: no ticket of the order is `USED`, then all `ISSUED` tickets of the order move to `CANCELLED` before the refund is sent (§4.5 line 890); event cancellation uses the same annul-then-refund order per compensation unit (§4.8 line 917). If any ticket of the order is `USED`, the annulment is blocked | RefundWorkflow after `CONFIRMED` (§4.5 line 880) or event-cancellation mass workflow (§4.8 line 917) | [SPECIFIED] §4.5 (line 890); §4.8 (line 917); §5.4 (line 981) |
| 4 | `CANCELLED` | `REFUNDED` | Successful refund confirmed | Only on a reliably successful refund; a failed or unknown refund leaves the ticket in `CANCELLED` and the resource unavailable until the case is resolved (§4.5 line 890). Retry semantics after a failed or unknown refund are [PROPOSED] | Payment refund result → Ticketing | [SPECIFIED] basis §4.5 (line 890); §5.4 (line 981); retry semantics [PROPOSED] — Open Questions 4 |

Row 3 records the done-when criterion «`USED` не переходит в `CANCELLED` автоматически»: the annulment guard refuses the whole order as soon as one ticket is `USED`, and no automatic arrow leaves `USED`. Row 4 records «REFUNDED достижим только из CANCELLED»: `REFUNDED` has exactly one incoming arrow, and `CANCELLED` has no `[*]` sink.

## Race: validation vs refund from `ISSUED`

Both exits from `ISSUED` are conditional atomic updates on the same row, so exactly one commits — the same rule §11.2 states for scenario 14 (lines 1565) and scenario 26 (line 1577):

- **Scan wins.** The validation commits first (`ISSUED → USED`, row 2). The later annulment sees a `USED` ticket and is refused: the whole order stays un-refunded automatically, because the guard of row 3 requires that no ticket of the order is `USED` (§4.5 line 890). A `USED` ticket is not auto-refunded (§4.5 line 891).
- **Annulment wins.** All `ISSUED` tickets of the order commit to `CANCELLED` first (row 3). The later scan finds no `ISSUED` ticket and gets a domain refusal; only after a successful refund do the tickets move to `REFUNDED` (row 4).

Two parallel scanners are the same race on one ticket: at most one `ISSUED → USED` succeeds, the other gets `ALREADY_USED` (§3.7 line 625; §4.6 line 903; §11.2 scenario 11, line 1562). The full sequence is drawn in task 1.5-12.

## Uniqueness guards (Reserved Seating vs General Admission)

One machine, two uniqueness regimes. Both guard the §5.5 invariant that one `booking_item_unit` and one reserved seat cannot produce more than one active ticket (line 1001):

| Mode | Key | Rule |
| --- | --- | --- |
| Reserved Seating | `event_id + seat_id` | At most one active ticket per seat (§3.7 line 619; §6.5 line 1090) |
| General Admission | `booking_item_unit_id` | Exactly one ticket per unit; quantity `N` yields `N` independent tickets (§3.7 line 621; §11.2 scenario 27, line 1578) |
| Both | `ticket_issuance_id + booking_item_unit_id` | Repeat issuance returns the stored result, no duplicate (§6.5 line 1090; §3.7 line 614) |

Partial unique indexes enforce the active-ticket rules; their exact form is fixed in the PostgreSQL migrations (§6.5 line 1090; tasks 6.1-05, 6.1-06).

## Idempotency and repeats

Repeats are not drawn as self-loops; they return the stored result or a domain refusal without moving state. Issuance is idempotent per `ticketIssuanceId` and per `booking_item_unit_id` (§3.7 lines 614, 621). Validation repeats and parallel scans return `ALREADY_USED` or another domain refusal (§4.6 line 903). Annulment and refund carry their own idempotency keys, each refund operation linked to the original capture (§4.5 line 893). Every validation result is audited in `ticket_validation_log` (§3.7 line 617; §6.5 line 1085), and status changes are recorded in `ticket_status_history` (§6.5 line 1087).

## Forbidden transitions

Drawn as explicit non-transitions — no arrow, no row:

- `ISSUED → REFUNDED`. `REFUNDED` is reachable only from `CANCELLED` (§5.4 line 981).
- `USED → CANCELLED` or `USED → REFUNDED` automatically. A used ticket is not auto-refunded; exceptions require a separate organizer/event policy and a manual operation with audit (§4.5 line 891; §4.8 line 917).
- `CANCELLED → USED`, `CANCELLED → ISSUED`, `REFUNDED → *`, `USED → ISSUED`. No regression from `USED` or `REFUNDED`; a re-sold seat or GA position needs a new issuance, not a move of the old ticket (§5.4 line 981).
- `CANCELLED → [*]`. `CANCELLED` is not terminal: a failed or unknown refund leaves the ticket annulled until the case is resolved (§4.5 line 890).
- A second active ticket for the same seat or `booking_item_unit_id` (§3.7 lines 615, 619, 621; §5.5 line 1001).
- Partial annulment or partial refund in MVP. MVP supports the full order refund only; partial GA-unit and seat refunds are a later extension (§4.5 line 893).

## Notes

- **One record, one ticket.** The diagram is the `tickets` record in the `ticketing` schema (§6.5 line 1084); a GA order of quantity `N` produces `N` such records, each with its own lifecycle drawn here.
- **`REFUNDED` is two statuses, not one.** Payment `REFUNDED` (§5.2) and Ticket `REFUNDED` (§5.4) belong to different aggregates and are set by different modules; the ticket moves only on a reliably successful refund operation (row 4).
- **No external calls inside a transaction.** Validation and annulment are local conditional updates in Ticketing; the refund itself is a Payment operation sent outside the Ticketing transaction.
- **Token format is out of scope here.** QR token entropy, version, hash or `jti`, signing keys and rotation belong to ADR-013 (§3.7 line 623; tasks 6.1-01, 6.1-02).
- **Out of scope here, by design:** the Booking, Payment, Payment Operation, Inventory and Event machines (tasks 1.4-01…1.4-08, 1.4-10), the refund-vs-validation sequence (task 1.5-12) and the Ticketing OpenAPI draft (task 1.7-05).

## Open Questions

1. **Terminal set (risks.md R-38).** `USED` and `REFUNDED` are drawn terminal as [PROPOSED]; §5.4 and §3.7 enumerate no terminal set. `CANCELLED` is deliberately left non-terminal on the basis of §4.5 line 890, but whether it can ever leave `CANCELLED` other than by row 4 is not fixed. Gate: task 6.2-01 (domain transitions, transition-matrix unit test) and migration 6.1-04.
2. **Entry guard for `[*]` → `ISSUED` (risks.md R-39).** §3.7 line 610 fixes only that issuance happens after confirmed Booking/Payment/Inventory conditions and §7.1 line 1172 names Booking Workflow as the caller of `issue`, but neither fixes the exact moment (after `confirmSold`, per unit, in which transaction) nor the partial-issuance behaviour. Row 1 is [PROPOSED]. Gate: tasks 6.2-05, 6.2-06 and ADR-010 (task 4.8-02).
3. **Manual policy for a `USED` ticket (risks.md R-06).** §4.5 line 891 allows exceptions only via a separate organizer/event policy and a manual operation with audit, and §4.8 line 917 defers used tickets on event cancellation to the approved policy, but neither names a target status, guard or initiator. No arrow leaves `USED`. Gate: ADR-015 (task 7.1-03).
4. **Failed or unknown refund from `CANCELLED` (risks.md R-40).** §4.5 line 890 fixes that the ticket stays annulled and the resource unavailable until the case is resolved, but not whether a later successful retry of the same refund (same operation ID or a new one) moves the ticket to `REFUNDED`, or whether the annulment is final for that refund attempt. No arrow is drawn. Gate: ADR-004 (task 1.6-04) and ADR-015 (tasks 7.1-01, 7.1-02).
