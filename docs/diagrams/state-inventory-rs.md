<!-- Conventions: living document for Sprint 1 diagram task 1.4-04 (docs/plan/superpowers/sprint1_agent_tasks.md lines 656-684). Every state and transition cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: the Reserved Seating seat state machine only — one seat, keyed by (event_id, seat_id) (§3.4.1 line 335); General Admission counters are task 1.4-05 and reservation states (including CANCELLED from an early release) are task 1.4-06, so neither is drawn here. Command names follow the sprint plan (task 3.3-02, sprint plan line 314) and are [PROPOSED] until that task fixes the DTO vocabulary; the spec itself names only hold, allocate, sold and release (§7.1 line 1170) and confirm (§5.3 line 972). Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Reserved Seating Inventory State Diagram

This document implements Sprint 1 task 1.4-04 (docs/plan/superpowers/sprint1_agent_tasks.md lines 656-684; docs/plan/sprints_v2_14.md line 97): a `stateDiagram-v2` of the Reserved Seating seat state machine with all five statuses, every transition labeled by command and guard, and all compensatory and administrative transitions from §3.4.3. Done-when criteria, verbatim: «все переходы раздела 3.4.3», «Есть все компенсационные и административные переходы из 3.4.3». The diagram relies on docs/spec/v2_14.md sections §3.4.1 (seat entity, atomic multi-seat hold), §3.4.3 (states and transitions), §3.4.4 (hold TTL, conditional release, expiry/allocate race), §3.4.4.1 and §3.4.6 (sales close), §3.5.3 (authorize/allocate/capture order), §4.2 (Reserved Seating purchase), §4.4 (unknown payment outcome), §4.5 (cancel and refund), §5.3 (Inventory command checks) and §5.5 (one active owner per seat). Vocabulary follows docs/architecture/glossary.md (Hold, Allocation, Sale, Block, Release, Return to sale); the RS/GA model is canonicalized in ADR-002 (sprint task 1.6-02).

```mermaid
stateDiagram-v2
    direction LR

    [*] --> AVAILABLE : initialize - publication creates inventory idempotently by (eventId, version)

    AVAILABLE --> HELD : hold - all selected seats AVAILABLE, sales open, idempotency key + reservationId
    AVAILABLE --> BLOCKED : block - administrative command, business rules

    HELD --> ALLOCATED : allocate - authorize confirmed, reservationId match, hold still valid, sales open
    HELD --> AVAILABLE : release - expiry: still HELD, reservationId match, hold_expires_at <= database_now()
    HELD --> AVAILABLE : release - cancel before authorize: still HELD, reservationId match

    ALLOCATED --> SOLD : confirmSold - capture confirmed
    ALLOCATED --> AVAILABLE : release - capture reliably failed
    ALLOCATED --> AVAILABLE : release - VOID of authorize succeeded

    SOLD --> AVAILABLE : returnToSale - refund succeeded, all tickets annulled, sales open
    SOLD --> BLOCKED : returnToSale - compensation succeeded, ticket annulled, sales closed

    BLOCKED --> AVAILABLE : unblock - administrative command, business rules
```

## States

All five rows are the closed §3.4.3 list (lines 362-366), repeated in §5.3 (lines 966-970) — no status outside the list is drawn. Terminality is [PROPOSED] (see Open Questions 3): the spec enumerates no terminal set for Inventory, and every state has an outgoing transition, so there are deliberately no `[*]` sinks.

| Status | Meaning | Spec evidence |
| --- | --- | --- |
| `AVAILABLE` | Available for purchase | §3.4.3 (line 362) |
| `HELD` | Temporarily held while checkout/authorization is in progress; TTL-bound, no extension in MVP | §3.4.3 (line 363); §3.4.4 (line 384) |
| `ALLOCATED` | Allocated against a confirmed payment authorization; cannot expire automatically | §3.4.3 (line 364) |
| `SOLD` | Payment confirmed, sale recorded | §3.4.3 (line 365) |
| `BLOCKED` | Seat excluded from sale by an administrative command; no TTL | §3.4.3 (line 366) |

## Transitions

Common guard, applying to every row below: transitions run as conditional update/CAS-like operations checking the current status, `version` and `reservationId` (§3.4.3 line 378); all commands additionally check status, `reservationId`, `bookingId`, offer version and transition admissibility (§5.3 line 972), and `release`, `allocate`, `confirm` and `cancel` are idempotent commands (§5.3 line 972). Command names are [PROPOSED] with gate task 3.3-02 (sprint plan line 314), except `hold`, `allocate` and `release`, which §7.1 line 1170 also names. Every arrow in the mermaid block above has exactly one row here, and vice versa — 12 transitions (11 between states plus initialization). Rows 4, 5, 7 and 8 split one §3.4.3 bullet into two arrows by cause/guard, so the same `(from, to)` pair legitimately appears twice.

| # | From | Command | To | Guard | Initiator | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `[*]` | `initialize` | `AVAILABLE` | Publication command; idempotent by `(eventId, version)`; a repeat does not duplicate seats | Catalog → Inventory | [PROPOSED] — basis §3.4.6 (line 425), §7.1 (line 1173); gate: ADR-002, task 1.6-02 |
| 2 | `AVAILABLE` | `hold` | `HELD` | All selected seats `AVAILABLE` in one local transaction, rows in stable order, all-or-nothing, sales open; idempotency key and `reservationId` | Booking Workflow → Inventory | [SPECIFIED] §3.4.1 (lines 337, 341-344); §3.4.3 (line 368); §7.1 (line 1170) |
| 3 | `AVAILABLE` | `block` | `BLOCKED` | Administrative command only, business rules | Administrative command (issuer not fixed — Open Questions 5) | [SPECIFIED] §3.4.3 (line 376); command name [PROPOSED], gate task 3.3-02 |
| 4 | `HELD` | `allocate` | `ALLOCATED` | Reliable authorize success; `reservationId` match; hold still valid; sales open. Exactly one of expiry/allocate wins | Booking Workflow → Inventory | [SPECIFIED] §3.4.4 (line 390); §3.5.3 (line 483); §4.2 (line 832) |
| 5 | `HELD` | `release` | `AVAILABLE` | Expiry: still `HELD`, `reservationId` match, `hold_expires_at <= database_now()` | Inventory sweeper (owner of hold expiry) | [SPECIFIED] §3.4.3 (line 372); §3.4.4 (lines 386, 388) |
| 6 | `HELD` | `release` | `AVAILABLE` | Cancel before authorize: still `HELD`, `reservationId` match | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 372); §4.5 (line 884) |
| 7 | `ALLOCATED` | `confirmSold` | `SOLD` | Capture reliably confirmed | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 368); §3.5.3 (line 485); §4.2 (line 834); command name [PROPOSED], gate task 3.3-02 |
| 8 | `ALLOCATED` | `release` | `AVAILABLE` | Capture reliably failed, or `VOID` of authorize succeeded; never on an unknown outcome | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 373); §4.5 (lines 886, 889) |
| 9 | `ALLOCATED` | `release` | `AVAILABLE` | `VOID` of authorize succeeded after the hold was released/expired; a late successful authorize does not restore the reservation | Payment (VOID intent) → Inventory | [SPECIFIED] §3.4.3 (line 373); §3.4.4 (line 394); §4.4.1 (line 863) |
| 10 | `SOLD` | `returnToSale` | `AVAILABLE` | Refund succeeded, all active tickets annulled, sales open | RefundWorkflow → Inventory | [SPECIFIED] §3.4.3 (line 374); §4.5 (line 888); command name [PROPOSED], gate task 3.3-02 |
| 11 | `SOLD` | `returnToSale` | `BLOCKED` | Successful compensation and ticket annulment, sales closed | RefundWorkflow → Inventory | [PROPOSED] — basis §3.4.3 (line 375), §4.5 (line 888); "compensation" vs refund not distinguished — Open Questions 2 |
| 12 | `BLOCKED` | `unblock` | `AVAILABLE` | Administrative command only, business rules | Administrative command (issuer not fixed — Open Questions 5) | [SPECIFIED] §3.4.3 (line 376); command name [PROPOSED], gate task 3.3-02 |

Rows 8 and 9 share the `(ALLOCATED, AVAILABLE)` pair with different guards (capture failure vs `VOID`); rows 5 and 6 share `(HELD, AVAILABLE)` (expiry vs cancel). The transition table counts arrows, not pairs: 12 rows, 12 arrows.

## Forbidden transitions

Drawn as explicit non-transitions — no arrow, no row:

- `HELD`, `ALLOCATED` or `SOLD` → `BLOCKED` by the `block` command. The spec allows `AVAILABLE ↔ BLOCKED` only (§3.4.3 line 376); the sprint plan rejects block from `HELD`/`SOLD` (task 3.4-10, sprint plan line 337). Whether `ALLOCATED → BLOCKED` is rejected is not fixed — Open Questions 1. (`SOLD → BLOCKED` by `returnToSale` when sales are closed is row 11, a different command.)
- `HELD` → `HELD` (TTL extension). TTL is 10 minutes by default, without extension in MVP (§3.4.4 line 384).
- `ALLOCATED` → `AVAILABLE` on an unknown capture or authorize outcome. Unknown capture keeps the resource `ALLOCATED` (§4.4.2 line 870; §3.13 line 772); automatic release on an unknown financial result is forbidden (§4.4.2 line 876).
- `ALLOCATED` → `HELD`, `SOLD` → `HELD`/`ALLOCATED`, `BLOCKED` → `HELD`/`ALLOCATED`/`SOLD`, `AVAILABLE` → `ALLOCATED`/`SOLD`, `HELD` → `SOLD`: the main path is `AVAILABLE → HELD → ALLOCATED → SOLD` (§3.4.3 line 368); no shortcut or regression is fixed.
- `ALLOCATED` expiry by TTL: `ALLOCATED` cannot expire automatically (§3.4.3 line 364).

## Notes

- **No terminal states [PROPOSED].** Every state has an outgoing transition (rows 2-12), so the diagram has no `[*]` sinks. The spec enumerates no terminal set for Inventory; the absence of sinks is an interpretation, gated on ADR-002 (task 1.6-02) — see Open Questions 3.
- **One active owner per seat.** For each `(event_id, seat_id)` there is at most one active owner; one seat cannot belong to two reservations (§5.5 line 985). The diagram is the per-seat projection: `hold` is atomic over the whole selected set (stable order, one local transaction, all-or-nothing) (§3.4.1 lines 341-344), so a single-seat arrow never implies a partial multi-seat hold.
- **TTL alone changes nothing.** A release commits only under the §3.4.4 line 388 conditions; an expired but unreleased reservation stays `HELD` until the release transaction commits (§3.4.4 line 392, §4.3 line 848). Symmetrically, `ALLOCATED` never expires on its own.
- **Unknown outcomes draw no arrows.** Unknown authorize: `HELD` may expire by TTL and a late success ends in `VOID` (§4.4.1 lines 861-863). Unknown capture: the seat stays `ALLOCATED` until inquiry or a trusted webhook resolves the operation (§4.4.2 lines 869-874).
- **Sales close is a guard, not a state.** After sales close, new `hold`/`allocate` are rejected and active `HELD` seats are released by idempotent sweeper/cancel commands; `ALLOCATED` is not released automatically on an unknown result (§3.4.4.1 line 400; §3.4.6 line 428). The sales state lives in `event_sales_state`, outside this diagram.
- **`CANCELLED` is not a seat state.** A `release` for an unknown `reservationId` creates a reservation in status `CANCELLED` without changing seats (§3.4.3 line 380); a later `hold` with that ID is rejected with `RESERVATION_CANCELLED`. That reservation-level machine is task 1.4-06 (`state-reservation.md`) — deliberately not drawn here.
- **Out of scope here, by design:** GA counters and the capacity invariant (task 1.4-05), reservation states (task 1.4-06), Payment and Ticket machines (tasks 1.4-07 to 1.4-09), sequence flows (block 1.5) and the canonical DTO vocabulary (task 3.3-02).

## Open Questions

1. **Is `block` rejected from `ALLOCATED`?** §3.4.3 line 376 allows only `AVAILABLE ↔ BLOCKED`; task 3.4-10 (sprint plan line 337) rejects block from `HELD`/`SOLD` but is silent on `ALLOCATED`. Gate: sprint task 3.4-10. Registered in `docs/architecture/risks.md` as R-24.
2. **`SOLD → BLOCKED` (row 11): is "compensation" the same as a successful refund?** §3.4.3 line 375 says "после успешной компенсации", while §4.5 line 888 describes the refund chain (refund succeeded, tickets annulled, sales closed). Row 11 reads the two as one path as [PROPOSED]. Gate: ADR-015 (sprint task 7.1-01) and task 7.4-07.
3. **Terminal set.** No state is drawn terminal (see Notes). The spec enumerates no terminal set for Inventory; whether `SOLD`/`BLOCKED` should ever be treated as sinks is left to ADR-002. Gate: ADR-002, sprint task 1.6-02. Registered in `docs/architecture/risks.md` as R-25.
4. **`reservation_id`/`version` lifecycle on return to `AVAILABLE`.** §3.4.1 lists `reservation_id`, `hold_expires_at` and `version` as seat fields, but no transition fixes clearing or resetting them when a seat returns to `AVAILABLE`. Gate: ADR-002 (sprint task 1.6-02) and task 3.3-02. Registered in `docs/architecture/risks.md` as R-26.
5. **Who issues `block`/`unblock` and through which channel?** §3.4.3 line 376 fixes only "administrative command under business rules". Cross-reference: `docs/architecture/glossary.md` Open Questions 4. Gate: sprint task 3.4-10.
