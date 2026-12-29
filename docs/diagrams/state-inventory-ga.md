<!-- Conventions: living document for Sprint 1 diagram task 1.4-05 (docs/plan/superpowers/sprint1_agent_tasks.md lines 686-718). Every state and transition cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: the General Admission counter model only — one quota row per (event_id, ticket_type_id) (§3.4.2 line 348, §6.2 line 1033); Reserved Seating seats are task 1.4-04 and reservation states (including CANCELLED from an early release) are task 1.4-06, so neither is drawn here. The five labels are counter buckets that coexist simultaneously, not mutually exclusive states of one aggregate: an arrow moves a quantity between two buckets, it does not move the whole quota. Command names follow the sprint plan (task 3.3-02) and are [PROPOSED] until that task fixes the DTO vocabulary; the spec itself names only hold, allocate and release (§7.1 line 1170) and confirm (§5.3 line 972). Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# General Admission Inventory State Diagram (Counter Model)

This document implements Sprint 1 task 1.4-05 (docs/plan/superpowers/sprint1_agent_tasks.md lines 686-718; docs/plan/sprints_v2_14.md line 98): a `stateDiagram-v2` of the General Admission inventory in terms of counters, with every transition showing which counters change, quota increase and decrease described separately, and the capacity invariant applied per ticket type. Done-when criteria, verbatim: «для каждого перехода указано, какие счётчики меняются», «Каждый переход сохраняет сумму, кроме изменения TOTAL_CAPACITY», «Инвариант вместимости выполняется отдельно для каждого типа билета». The diagram relies on docs/spec/v2_14.md sections §3.4.2 (GA quota counter), §3.4.3 (logical states and transitions), §3.4.4 (hold TTL and expiry ownership), §3.4.4.1 (sales close and quota change), §3.4.6 (initialization and capacity invariant), §3.5.3 (authorize/allocate/capture order), §3.5.4 (cancel arbitration), §4.3 (GA purchase and invariant), §4.4 (unknown payment outcome), §4.5 (cancel and refund), §5.3 (Inventory command checks) and §5.5 (GA capacity invariant). Vocabulary follows docs/architecture/glossary.md (Hold, Allocation, Sale, Block, Release, Return to sale); the RS/GA model is canonicalized in ADR-002 (sprint task 1.6-02). The GA quota granularity per `(eventId, ticketTypeId)` is an accepted decision, recorded in `docs/architecture/risks.md` as R-13.

```mermaid
stateDiagram-v2
    direction LR

    [*] --> AVAILABLE : initialize - publication creates quota idempotently by (eventId, version), AVAILABLE = TOTAL_CAPACITY, others 0

    AVAILABLE --> HELD : hold - available_quantity >= requested_quantity, sales open, reservationId + quantity
    AVAILABLE --> BLOCKED : block - administrative command, quantity from AVAILABLE only

    HELD --> ALLOCATED : allocate - authorize confirmed, reservationId match, hold still valid, sales open
    HELD --> AVAILABLE : release - expiry: still HELD, reservationId match, hold_expires_at <= database_now()
    HELD --> AVAILABLE : release - cancel before authorize: still HELD, reservationId match

    ALLOCATED --> SOLD : confirmSold - capture confirmed
    ALLOCATED --> AVAILABLE : release - capture reliably failed
    ALLOCATED --> AVAILABLE : release - VOID of authorize succeeded, after authorize and before capture

    SOLD --> AVAILABLE : returnToSale - refund succeeded, all tickets annulled, sales open
    SOLD --> BLOCKED : returnToSale - compensation succeeded, ticket annulled, sales closed

    BLOCKED --> AVAILABLE : unblock - administrative command
```

Quota changes (rows 13 and 14 of the transition table) are capacity adjustments on `TOTAL_CAPACITY`, not transitions between counter buckets, so they are deliberately not drawn as arrows here — see the Quota changes section below.

## Counters

The state is a vector per `(event_id, ticket_type_id)`: `(AVAILABLE, HELD, ALLOCATED, SOLD, BLOCKED; TOTAL_CAPACITY)`. All five buckets coexist at any moment; `TOTAL_CAPACITY` is the capacity of the pair, not a sixth bucket. All counters are non-negative (§3.4.6 line 430, §5.5 line 991). The five buckets are the closed §3.4.3 list (lines 362-366), repeated in §5.3 (lines 966-970) — no counter outside the list is drawn.

| Counter | Meaning | Spec evidence |
| --- | --- | --- |
| `AVAILABLE` | Quantity free for purchase | §3.4.3 (line 362) |
| `HELD` | Quantity temporarily held during checkout/authorization; TTL-bound, no extension in MVP; includes expired reservations not yet released | §3.4.3 (line 363); §3.4.4 (line 384); §4.3 (line 848) |
| `ALLOCATED` | Quantity allocated against a confirmed payment authorization; cannot expire automatically | §3.4.3 (line 364) |
| `SOLD` | Quantity whose payment is confirmed and whose sale is recorded | §3.4.3 (line 365) |
| `BLOCKED` | Quantity excluded from sale by an administrative command; no TTL | §3.4.3 (line 366) |
| `TOTAL_CAPACITY` | Capacity of the `(eventId, ticketTypeId)` pair; changed only by initialization and quota-change commands | §3.4.4.1 (line 402); §3.4.6 (lines 427, 430) |

Terminality is [PROPOSED] (see Open Questions 5): the spec enumerates no terminal set for Inventory, and every bucket has an outgoing transition, so there are deliberately no `[*]` sinks.

## Transitions

Common guard, applying to every row below: transitions run as conditional update/CAS-like operations checking the current status, version and `reservationId` (§3.4.3 line 378); all commands additionally check status, `reservationId`, `bookingId`, offer version and transition admissibility (§5.3 line 972), and `release`, `allocate`, `confirm` and `cancel` are idempotent commands (§5.3 line 972). A reservation stores `quantity`, `reservationId`, `bookingId`, deadline, offer version and state (§3.4.2 line 356); a repeat with the same `reservationId` and payload returns the previously stored result (§3.4.2 line 356, §3.5.1 line 448). In the delta column, `n` is the reservation quantity fixed at `hold` and `d` is the quota delta. Every bucket-transition arrow in the mermaid block above has exactly one row here, and vice versa — 12 arrows for 12 bucket transitions. Rows 13 and 14 (quota increase/decrease) are capacity adjustments without arrows, described separately in the Quota changes section. Rows 5, 6, 8 and 9 split one §3.4.3 bullet into two arrows by cause/guard, so the same `(from, to)` pair legitimately appears twice.

| # | From | Command | To | Δ counters | Guard | Initiator | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `[*]` | `initialize` | `AVAILABLE` | `AVAILABLE = TOTAL_CAPACITY`, `HELD = ALLOCATED = SOLD = BLOCKED = 0` | Publication command; idempotent by `(eventId, version)`; a repeat does not duplicate quotas | Catalog → Inventory | [PROPOSED] — basis §3.4.6 (line 425), §7.1 (line 1173); gate: ADR-002, task 1.6-02 |
| 2 | `AVAILABLE` | `hold` | `HELD` | `AVAILABLE -n`, `HELD +n` | Conditional atomic update with `available_quantity >= requested_quantity`; sales open; reservation, command and outbox flushed before the counter update as the last action of the transaction (§3.4.2 line 352) | Booking Workflow → Inventory | [SPECIFIED] §3.4.2 (lines 348, 352, 356); §3.4.3 (line 368); §7.1 (line 1170) |
| 3 | `AVAILABLE` | `block` | `BLOCKED` | `AVAILABLE -n`, `BLOCKED +n` (`n` = blocked quantity) | Administrative command only, business rules; only from `AVAILABLE` | Administrative command (issuer not fixed — Open Questions 7) | [SPECIFIED] §3.4.3 (line 376); command name [PROPOSED], gate task 3.3-02; partial GA block: sprint task 3.4-11 |
| 4 | `HELD` | `allocate` | `ALLOCATED` | `HELD -n`, `ALLOCATED +n` | Reliable authorize success; `reservationId` match; hold still valid (TTL against database time); sales open. Exactly one of expiry/allocate wins | Booking Workflow → Inventory | [SPECIFIED] §3.4.4 (line 390); §3.5.3 (line 483); §4.2 (line 832) |
| 5 | `HELD` | `release` | `AVAILABLE` | `HELD -n`, `AVAILABLE +n` | Expiry: still `HELD`, `reservationId` match, `hold_expires_at <= database_now()` | Inventory sweeper (owner of hold expiry) | [SPECIFIED] §3.4.3 (line 372); §3.4.4 (lines 388, 392) |
| 6 | `HELD` | `release` | `AVAILABLE` | `HELD -n`, `AVAILABLE +n` | Cancel before authorize: still `HELD`, `reservationId` match | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 372); §4.5 (line 884) |
| 7 | `ALLOCATED` | `confirmSold` | `SOLD` | `ALLOCATED -n`, `SOLD +n` | Capture reliably confirmed | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 368); §3.5.3 (line 485); §4.2 (line 834); command name [PROPOSED], gate task 3.3-02 |
| 8 | `ALLOCATED` | `release` | `AVAILABLE` | `ALLOCATED -n`, `AVAILABLE +n` | Capture reliably failed; never on an unknown outcome | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 373); §4.5 (line 889) |
| 9 | `ALLOCATED` | `release` | `AVAILABLE` | `ALLOCATED -n`, `AVAILABLE +n` | `VOID` of authorize succeeded after authorize but before capture; release only after a reliable `VOID` result | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 373); §3.5.4 (line 503); §4.5 (line 886) |
| 10 | `SOLD` | `returnToSale` | `AVAILABLE` | `SOLD -n`, `AVAILABLE +n` | Refund succeeded, all active tickets annulled (none `USED`), sales open | RefundWorkflow → Inventory | [SPECIFIED] §3.4.3 (line 374); §4.5 (lines 888, 890); command name [PROPOSED], gate task 3.3-02 |
| 11 | `SOLD` | `returnToSale` | `BLOCKED` | `SOLD -n`, `BLOCKED +n` | Successful compensation and ticket annulment, sales closed | RefundWorkflow → Inventory | [PROPOSED] — basis §3.4.3 (line 375), §4.5 (line 888); "compensation" vs refund not distinguished — Open Questions 6 |
| 12 | `BLOCKED` | `unblock` | `AVAILABLE` | `BLOCKED -n`, `AVAILABLE +n` | Administrative command only, business rules | Administrative command (issuer not fixed — Open Questions 7) | [SPECIFIED] §3.4.3 (line 376); command name [PROPOSED], gate task 3.3-02 |
| 13 | `AVAILABLE` | quota increase | `AVAILABLE` | `AVAILABLE +d`, `TOTAL_CAPACITY +d` (`d > 0`) | Addresses one `(eventId, ticketTypeId)` pair; new `TOTAL_CAPACITY` above the old one | Catalog → Inventory | [SPECIFIED] §3.4.4.1 (line 402), §3.4.6 (line 427); input semantics (absolute value vs delta) [PROPOSED] — Open Questions 2 |
| 14 | `AVAILABLE` | quota decrease | `AVAILABLE` | `AVAILABLE -d`, `TOTAL_CAPACITY -d` (`d > 0`) | Addresses one `(eventId, ticketTypeId)` pair; touches only `AVAILABLE`; rejected if the new `TOTAL_CAPACITY` falls below `HELD + ALLOCATED + SOLD + BLOCKED` (equivalently, if `AVAILABLE < d`) | Catalog → Inventory | [SPECIFIED] §3.4.4.1 (line 402), §3.4.6 (line 427); input semantics (absolute value vs delta) [PROPOSED] — Open Questions 2 |

Rows 5 and 6 share the `(HELD, AVAILABLE)` pair (expiry vs cancel); rows 8 and 9 share `(ALLOCATED, AVAILABLE)` (capture failure vs `VOID`). The transition table counts arrows, not pairs: 14 rows, of which 12 are drawn as arrows and 2 (rows 13-14) are arrow-less quota adjustments. Rows 2, 4, 5, 6, 7, 8, 9 and 10 move exactly the reservation quantity `n` fixed at `hold` between two buckets; rows 3 and 12 move a blocked quantity; rows 13 and 14 change `TOTAL_CAPACITY` itself.

## Quota changes

Quota changes are capacity adjustments on one `(eventId, ticketTypeId)` pair, not reservations: no `reservationId`, no TTL, no `hold_expires_at`. They never touch `HELD`, `ALLOCATED`, `SOLD` or `BLOCKED` and never move quantity between buckets — only `AVAILABLE` and `TOTAL_CAPACITY` change, together, by the same amount:

- **Increase (row 13):** `TOTAL_CAPACITY' = TOTAL_CAPACITY + d`, `AVAILABLE' = AVAILABLE + d`. The added quantity becomes available immediately; it is not parked in `BLOCKED`.
- **Decrease (row 14):** `TOTAL_CAPACITY' = TOTAL_CAPACITY - d`, `AVAILABLE' = AVAILABLE - d`. The decrease is taken from `AVAILABLE` only. If `AVAILABLE < d` — equivalently, if the new `TOTAL_CAPACITY` would fall below `HELD + ALLOCATED + SOLD + BLOCKED` — the command is rejected and no counter changes (§3.4.4.1 line 402). An active hold, allocation, sale or block is never cancelled by a quota decrease.

Whether the command carries the new absolute `TOTAL_CAPACITY` or the delta `d` is not fixed by the spec — see Open Questions 2. The formulas above are stated in deltas so both input forms map onto them.

## Invariant

For every pair `(event_id, ticket_type_id)`, separately (§3.4.6 line 430; §4.3 lines 844-846; §5.5 line 989):

```
AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY
```

and all five counters are non-negative (§3.4.6 line 430; §5.5 line 991). Rows 2-12 preserve the sum exactly (one bucket `-n`, another `+n`, `TOTAL_CAPACITY` unchanged); only rows 1, 13 and 14 change `TOTAL_CAPACITY`, each with the matching `AVAILABLE` change. The additional `SOLD + ALLOCATED + HELD <= TOTAL_CAPACITY` (§4.3 line 852) is a consequence of the sum plus non-negativity (`AVAILABLE + BLOCKED >= 0`), not an independent constraint. The invariant is evaluated per pair: one type being sold out (`AVAILABLE = 0`) says nothing about any other type of the same event. `HELD` includes expired reservations until the release transaction commits, so TTL alone never changes the sum or any counter (§3.4.4 line 392, §4.3 line 848).

## Forbidden transitions

Drawn as explicit non-transitions — no arrow, no row:

- **Partial moves.** `hold`, `allocate`, `confirmSold`, `release` and `returnToSale` moving less than the reservation quantity `n`. The spec fixes a single quantity per reservation and full-order refund in MVP (§3.4.2 line 356; §4.5 line 893); whole-quantity-only movement is [PROPOSED] — Open Questions 1.
- `HELD` → `HELD` (TTL extension). TTL is 10 minutes by default, without extension in MVP (§3.4.4 line 384).
- `ALLOCATED` → `AVAILABLE` on an unknown capture or authorize outcome. Unknown capture keeps the quantity `ALLOCATED` (§4.4.2 lines 869-876; §3.13 line 796); automatic release on an unknown financial result is forbidden (§4.4.2 line 876). `ALLOCATED` expiry by TTL is likewise forbidden (§3.4.3 line 364).
- `HELD`, `ALLOCATED` or `SOLD` → `BLOCKED` by the `block` command. The spec allows `AVAILABLE ↔ BLOCKED` only (§3.4.3 line 376); whether `ALLOCATED → BLOCKED` is rejected is not fixed — Open Questions 4 (R-24). (`SOLD → BLOCKED` by `returnToSale` when sales are closed is row 11, a different command.)
- Quota decrease touching `HELD`, `ALLOCATED`, `SOLD` or `BLOCKED`, and any quota change moving quantity between buckets other than `AVAILABLE` (§3.4.4.1 line 402).
- `AVAILABLE` → `ALLOCATED`/`SOLD`, `HELD` → `SOLD`, `BLOCKED` → `HELD`/`ALLOCATED`/`SOLD`: the main path is `AVAILABLE → HELD → ALLOCATED → SOLD` (§3.4.3 line 368); no shortcut or regression is fixed.
- `hold`/`allocate` after sales close (§3.4.4.1 line 400; §3.4.6 line 428).
- `release` for an unknown `reservationId`: no counter changes. Inventory creates a reservation in status `CANCELLED` instead (§3.4.3 line 380); a later `hold` with that ID is rejected with `RESERVATION_CANCELLED`. That reservation-level machine is task 1.4-06 (`state-reservation.md`).
- Late successful authorize after the hold was released or expired: `VOID`, no counter movement, the reservation is not restored (§3.4.4 line 394; §4.4.1 lines 861-863). The quantity already returned to `AVAILABLE` at release and may belong to another reservation.

## Notes

- **No terminal counters [PROPOSED].** Every bucket has an outgoing transition (rows 2-14), so the diagram has no `[*]` sinks. The spec enumerates no terminal set for Inventory; the absence of sinks is an interpretation, gated on ADR-002 (task 1.6-02) — see Open Questions 5.
- **Projection, not an exclusive state.** All five counters coexist for the pair; an arrow moves `n` units between two buckets. Reading `AVAILABLE → HELD` as "the quota becomes held" is wrong — it means `n` units move, the rest of the vector is untouched.
- **No overselling by construction.** `hold` is a conditional atomic update (`available_quantity >= requested_quantity`) against the authoritative PostgreSQL counter, and the counter update is the last action of the transaction after reservation, command and outbox are flushed (§3.4.2 lines 348, 352). Redis is not authoritative and is not an overselling guard (§3.4 line 322).
- **`booking_item_units` are not counters.** For each accepted Booking item with `quantity = N`, Booking creates `N` units in `PENDING` in its own transaction; they are identity records for unique ticket issuance, deactivated on `EXPIRED`/`CANCELLED`, and availability is still counted only by the quota of the item's type (§3.4.2 line 354; §4.3 line 854). Ticketing issues one ticket per active unit after a confirmed sale (§4.3 line 842).
- **Unknown outcomes draw no arrows.** Unknown authorize: `HELD` may expire by TTL and a late success ends in `VOID` (§4.4.1 lines 861-863). Unknown capture: the quantity stays `ALLOCATED` until inquiry or a trusted webhook resolves the operation (§4.4.2 lines 869-874).
- **Sales close is a guard, not a counter.** Closing sales atomically changes `event_sales_state` first, after which new `hold`/`allocate` are rejected; active `HELD` quantity is released by separate idempotent commands and `ALLOCATED` is not released automatically on an unknown result (§3.4.4.1 line 400; §3.4.6 line 428). The sales state lives in `event_sales_state`, outside this diagram.
- **Single counter row on MVP.** Buckets/shards (`event_inventory_buckets`) are introduced only if a load test proves contention with a measurable win (§3.4.2 line 350; §6.2 line 1034). This diagram describes the single-row counter; bucketing, if ever adopted, must preserve the same deltas and invariant.
- **Out of scope here, by design:** Reserved Seating seats (task 1.4-04), reservation states (task 1.4-06), Payment and Ticket machines (tasks 1.4-07 to 1.4-09), sequence flows (block 1.5) and the canonical DTO vocabulary (task 3.3-02).

## Open Questions

1. **Whole-quantity movement only?** The spec fixes one `quantity` per reservation (§3.4.2 line 356) and full-order refund in MVP (§4.5 line 893), but never states that `allocate`, `release`, `confirmSold` and `returnToSale` must move the entire `n`. Partial moves are drawn as forbidden [PROPOSED]. Gate: ADR-002 (sprint task 1.6-02) and Sprint 3 tasks 3.6-02..3.6-06. Registered in `docs/architecture/risks.md` as R-27.
2. **Quota-change input and republication.** Is a quota command absolute (new `TOTAL_CAPACITY`) or a delta `d`, and does a new publication version re-initialize the row or act as a quota change? §3.4.4.1 line 402 and §3.4.6 line 427 fix only the effect on `AVAILABLE`. Gate: ADR-002 (sprint task 1.6-02) and tasks 3.4-02, 3.4-06, 3.4-07. Registered in `docs/architecture/risks.md` as R-28.
3. **Partial `BLOCKED` and unblock under closed sales.** Sprint task 3.4-11 fixes only that blocking part of a GA quota preserves the sum invariant; the granularity of a blocked quantity and whether `unblock` returns quantity to `AVAILABLE` even when sales are closed are not fixed. Gate: sprint task 3.4-11.
4. **Is `block` rejected from `ALLOCATED`?** §3.4.3 line 376 allows only `AVAILABLE ↔ BLOCKED`; task 3.4-10 (sprint plan line 337) rejects block from `HELD`/`SOLD` but is silent on `ALLOCATED`. Same question as for seats in task 1.4-04. Gate: sprint task 3.4-10. Registered in `docs/architecture/risks.md` as R-24.
5. **Terminal set.** No counter is drawn terminal (see Notes). The spec enumerates no terminal set for Inventory; whether any bucket should ever be treated as a sink is left to ADR-002. Gate: ADR-002, sprint task 1.6-02. Registered in `docs/architecture/risks.md` as R-25.
6. **`SOLD → BLOCKED` (row 11): is "compensation" the same as a successful refund?** §3.4.3 line 375 says "после успешной компенсации", while §4.5 line 888 describes the refund chain (refund succeeded, tickets annulled, sales closed). Row 11 reads the two as one path as [PROPOSED]. Gate: ADR-015 (sprint task 7.1-01) and task 7.4-07.
7. **Who issues `block`/`unblock` and through which channel?** §3.4.3 line 376 fixes only "administrative command under business rules". Cross-reference: `docs/architecture/glossary.md` Open Questions 4. Gate: sprint task 3.4-10.
