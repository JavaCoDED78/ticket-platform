<!-- Conventions: living document for Sprint 1 diagram task 1.4-06 (docs/plan/superpowers/sprint1_agent_tasks.md lines 720-751). Every state and transition cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: the Inventory reservation header only — one record per `reservation_id` in `inventory_reservations` (§6.2 line 1038), common to Reserved Seating (seat items) and General Admission (quantity). The resource/counter states it mirrors are drawn in tasks 1.4-04 and 1.4-05 and are deliberately not re-drawn here: `AVAILABLE` and `BLOCKED` are resource states, never reservation states. The brief's lowercase "released" is canonicalized as the reservation status `RELEASED` (see Open Questions 1). Command names follow the sprint plan (task 3.3-02) and are [PROPOSED] until that task fixes the DTO vocabulary; the spec itself names only hold, allocate, sold and release (§7.1 line 1170) and confirm (§5.3 line 972). Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Reservation State Diagram

This document implements Sprint 1 task 1.4-06 (docs/plan/superpowers/sprint1_agent_tasks.md lines 720-751; docs/plan/sprints_v2_14.md line 99): a `stateDiagram-v2` of the Inventory reservation, including `CANCELLED` created by an early `release` for an unknown `reservationId`, and the rejected `hold` that follows it. Done-when criteria, verbatim: «повторный hold из `CANCELLED` запрещён», «Из CANCELLED нет пути в HELD». The diagram relies on docs/spec/v2_14.md sections §3.4.2 (reservation record and repeat semantics), §3.4.3 (resource states, compensatory transitions, release-before-hold protocol), §3.4.4 (hold TTL, conditional release, expiry/allocate race, VOID obligation), §3.4.4.1 (sales close), §3.5.1 (durable `reservationId`, `RESERVATION_CANCELLED` handling), §3.5.3 (authorize/allocate/capture order), §4.5 (cancel and refund policy), §5.3 (Inventory command checks and idempotency), §5.5 (no new hold after release), §6.2 (`inventory_reservations` header) and §11.2 scenario 31. Vocabulary follows docs/architecture/glossary.md (Hold, Allocation, Sale, Release, Return to sale); the RS/GA model is canonicalized in ADR-002 (sprint task 1.6-02).

```mermaid
stateDiagram-v2
    direction LR

    [*] --> HELD : hold - resource AVAILABLE, sales open, reservationId + bookingId, idempotency key
    [*] --> CANCELLED : release - unknown reservationId, tombstone, no seats or counters change

    HELD --> ALLOCATED : allocate - authorize confirmed, reservationId match, hold still valid, sales open
    HELD --> RELEASED : release - expiry: still HELD, reservationId match, hold_expires_at <= database_now()
    HELD --> RELEASED : release - cancel before authorize: still HELD, reservationId match

    ALLOCATED --> SOLD : confirmSold - capture confirmed
    ALLOCATED --> RELEASED : release - capture reliably failed
    ALLOCATED --> RELEASED : release - VOID of authorize succeeded

    SOLD --> RELEASED : returnToSale - refund succeeded, all tickets annulled, sales open
    SOLD --> RELEASED : returnToSale - compensation succeeded, ticket annulled, sales closed

    RELEASED --> [*]
    CANCELLED --> [*]
```

## States

The reservation header is a single aggregate keyed by `reservation_id` (unique, §6.2 line 1043), storing `booking_id`, `reservation_id`, `status`, `hold_expires_at` and offer version (§6.2 line 1038); for GA it additionally stores `quantity` (§3.4.2 line 356). `HELD`, `ALLOCATED` and `SOLD` mirror the resource/counter states of §3.4.3 (lines 363-365) as seen from the owning reservation; the other two statuses exist only at reservation level. The closed five-status set, the name `RELEASED` and the absence of an initial `PENDING`/`CREATED` state are [PROPOSED] — the spec enumerates no status list for `inventory_reservations` (see Open Questions 1).

| Status | Meaning | Spec evidence |
| --- | --- | --- |
| `HELD` | Reservation accepted: the resource is held for checkout/authorization under a TTL (default 10 minutes, no extension in MVP) | §3.4.3 (line 363); §3.4.4 (line 384) |
| `ALLOCATED` | Reservation allocated against a confirmed payment authorization; cannot expire automatically | §3.4.3 (line 364) |
| `SOLD` | Capture confirmed and the sale recorded for this reservation | §3.4.3 (line 365); §3.5.3 (line 485) |
| `RELEASED` | Reservation closed by a `release` after it was accepted, or by `returnToSale` after `SOLD`; the resource has been returned to sale or blocked | [PROPOSED] — basis §3.4.3 (lines 372-375), §5.5 (line 993); gate: ADR-002, task 1.6-02 |
| `CANCELLED` | Tombstone created by a `release` for a `reservationId` that was never held; the `reservationId` is burned and can never be held | §3.4.3 (line 380) |

`RELEASED` and `CANCELLED` are terminal: both have a `[*]` sink and no outgoing arrow (see Forbidden transitions). `HELD`, `ALLOCATED` and `SOLD` are non-terminal. Terminality of `RELEASED`/`CANCELLED` is [PROPOSED] except for the `CANCELLED` no-exit rule, which is fixed by the done-when criteria and §5.5 (line 993).

## Transitions

Common guard, applying to every row below: transitions run as conditional update/CAS-like operations checking the current status, version and `reservationId` (§3.4.3 line 378); all commands additionally check status, `reservationId`, `bookingId`, offer version and transition admissibility (§5.3 line 972), and `release`, `allocate`, `confirm` and `cancel` are idempotent commands (§5.3 line 972). `reservationId` is saved in Booking before the first Inventory call and is unchanged across retries (§3.5.1 lines 445, 454; §5.5 line 993). Every arrow in the mermaid block above has exactly one row here, and vice versa — 12 arrows: 10 between states (plus two entry arrows from `[*]`) and 2 sinks. Rows 4, 5, 7 and 8 split one §3.4.3 bullet into two arrows by cause/guard, so the same `(from, to)` pair legitimately appears twice; rows 9 and 10 both land in `RELEASED` but return the resource to different states (`AVAILABLE` vs `BLOCKED`).

| # | From | Command | To | Guard | Initiator | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `[*]` | `hold` | `HELD` | Resource `AVAILABLE` (all selected seats, or `available_quantity >= requested_quantity` for GA), sales open, idempotency key and `reservationId`; sets `hold_expires_at` | Booking Workflow → Inventory | [SPECIFIED] §3.4.1 (lines 337, 341-344); §3.4.2 (lines 348, 356); §3.4.3 (line 368); §7.1 (line 1170) |
| 2 | `[*]` | `release` | `CANCELLED` | `reservationId` unknown; no seat or counter change; tombstone only | Any `release` caller (sweeper, Workflow, compensation path) | [SPECIFIED] §3.4.3 (line 380) |
| 3 | `HELD` | `allocate` | `ALLOCATED` | Reliable authorize success; `reservationId` match; hold still valid; sales open. Exactly one of expiry/allocate wins | Booking Workflow → Inventory | [SPECIFIED] §3.4.4 (line 390); §3.5.3 (line 483); §7.1 (line 1170) |
| 4 | `HELD` | `release` | `RELEASED` | Expiry: still `HELD`, `reservationId` match, `hold_expires_at <= database_now()` | Inventory sweeper (owner of hold expiry) | [SPECIFIED] §3.4.3 (line 372); §3.4.4 (lines 386, 388) |
| 5 | `HELD` | `release` | `RELEASED` | Cancel before authorize: still `HELD`, `reservationId` match | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 372); §4.5 (line 884) |
| 6 | `ALLOCATED` | `confirmSold` | `SOLD` | Capture reliably confirmed | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 368); §3.5.3 (line 485); §7.1 (line 1170); command name [PROPOSED], gate task 3.3-02 |
| 7 | `ALLOCATED` | `release` | `RELEASED` | Capture reliably failed; never on an unknown outcome | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 373); §4.5 (line 889) |
| 8 | `ALLOCATED` | `release` | `RELEASED` | `VOID` of authorize succeeded after authorize but before capture; only after a reliable `VOID` result | Booking Workflow → Inventory | [SPECIFIED] §3.4.3 (line 373); §4.5 (line 886) |
| 9 | `SOLD` | `returnToSale` | `RELEASED` | Refund succeeded, all active tickets annulled, sales open; resource returns to `AVAILABLE` | RefundWorkflow → Inventory | [PROPOSED] — basis §3.4.3 (line 374), §4.5 (line 888); gate: ADR-002, task 1.6-02; command name [PROPOSED], gate task 3.3-02 |
| 10 | `SOLD` | `returnToSale` | `RELEASED` | Successful compensation and ticket annulment, sales closed; resource returns to `BLOCKED` | RefundWorkflow → Inventory | [PROPOSED] — basis §3.4.3 (line 375), §4.5 (line 888); gate: ADR-002, task 1.6-02; command name [PROPOSED], gate task 3.3-02 |
| 11 | `RELEASED` | — | `[*]` | Terminal: no outgoing transition; a new `hold` with the same `reservationId` is impossible | — | [PROPOSED] — basis §5.5 (line 993); gate: ADR-002, task 1.6-02 |
| 12 | `CANCELLED` | — | `[*]` | Terminal: no outgoing transition; a later `hold` is rejected with `RESERVATION_CANCELLED` | — | [SPECIFIED] §3.4.3 (line 380); §5.5 (line 993) |

Rows 9 and 10 are the reservation-level projection of the resource transitions `SOLD → AVAILABLE` (sales open) and `SOLD → BLOCKED` (sales closed) in §3.4.3 (lines 374-375): the reservation leaves `SOLD` in both cases, only the resource landing differs. Whether the reservation itself should stay in `SOLD` after `returnToSale` is open (Open Questions 2).

## Early release (release before hold)

The `[*] → CANCELLED` arrow (row 2) is the protocol of §3.4.3 (line 380) and §11.2 scenario 31 (line 1582): a `release` for an unknown `reservationId` is not a no-op. Inventory creates a reservation tombstone in status `CANCELLED` without changing seats or counters, and a subsequent `hold` with that ID is rejected with the domain result `RESERVATION_CANCELLED`. The tombstone stores only the `reservationId` and the fact of cancellation: it has no seats or quantity, no `hold_expires_at` and no known `booking_id` (the release may arrive before any `hold` was attempted; see Open Questions 4). A repeat `release` for the same ID returns the stored result and creates nothing new.

**Concurrency.** Competing `hold` and `release` are serialized by the unique constraint on `reservation_id`: both commands first insert or block the reservation record (§3.4.3 line 380). Exactly one of them wins the insert; the loser then reads the committed state and applies the guard above — a `hold` that loses to a `release` sees `CANCELLED` and is rejected, a `release` that loses to a `hold` sees `HELD` and releases it normally (rows 4-5). No retry of `hold` is allowed after `RESERVATION_CANCELLED`.

**Downstream effect.** The Workflow does not retry `hold` on `RESERVATION_CANCELLED` and moves Booking straight to `CANCELLED`, marking `booking_item_units` cancelled (§3.5.1 line 449). Other refusals or unknown results are retried/clarified by `reservationId` instead. The sequence flow of this case is task 1.5-05 (`seq-release-before-hold.md`).

## Idempotency and repeats

Repeats are not drawn as self-loops; they return the stored result without moving state. This section is the complete repeat contract for the reservation header; the general idempotency invariant is §5.5 (line 995).

| Repeat | Result | Spec evidence |
| --- | --- | --- |
| `hold` with the same `reservationId` and the same payload | Stored result returned; no second hold, no second resource movement | §3.4.2 (line 356); §3.5.1 (line 448) |
| `hold` with the same `reservationId` and a different payload | Conflict; no state change | §3.5.1 (line 448); §5.5 (line 995) |
| `release` for an already `RELEASED` or `CANCELLED` reservation | Stored result returned; idempotent | §5.3 (line 972); §3.4.3 (line 380) |
| `hold` after `CANCELLED` (early release) | Domain refusal `RESERVATION_CANCELLED`; Workflow does not retry, Booking → `CANCELLED` | §3.4.3 (line 380); §3.5.1 (line 449) |
| `hold` after `RELEASED` | Rejected: a new hold with the same `reservationId` is impossible. Domain code name [PROPOSED] | §5.5 (line 993); Open Questions 3 |
| `allocate` / `confirmSold` / `returnToSale` repeated | Stored result returned; no double movement of seats or counters | §5.3 (line 972); §3.4.2 (line 356) |

## Forbidden transitions

Drawn as explicit non-transitions — no arrow, no row:

- `CANCELLED` → `HELD`, `ALLOCATED`, `SOLD`, `RELEASED` or any other state. `CANCELLED` is terminal (row 12); a repeat `hold` from `CANCELLED` is forbidden.
- `RELEASED` → `HELD`, `ALLOCATED`, `SOLD` or `CANCELLED`. `RELEASED` is terminal (row 11); a new `hold` with the same `reservationId` is impossible (§5.5 line 993).
- `HELD` → `HELD` (TTL extension). TTL is 10 minutes by default, without extension in MVP (§3.4.4 line 384).
- `HELD` → `SOLD`, `ALLOCATED` → `HELD`, `SOLD` → `HELD`/`ALLOCATED`: the main path is `[*] → HELD → ALLOCATED → SOLD`; no shortcut or regression is fixed.
- `ALLOCATED` → `RELEASED` on an unknown authorize or capture outcome. Unknown capture keeps the resource `ALLOCATED` (§4.4.2 line 870; §3.4.4.1 line 400); `ALLOCATED` never expires by TTL (§3.4.3 line 364).
- `ALLOCATED` → `RELEASED` by an ordinary release without grounds. Only a reliably failed capture or a successful `VOID` authorize permits it (§3.4.3 line 373; §4.5 line 889).
- `AVAILABLE` or `BLOCKED` as reservation states. Both are resource/counter states (§3.4.3 lines 362, 366); a reservation only ever owns a resource in `HELD`, `ALLOCATED` or `SOLD`.
- `hold`/`allocate` after sales close (§3.4.4.1 line 400). Sales close is a guard on rows 1 and 3, not a reservation state.
- A late successful authorize restoring a released reservation. If the hold was released, Payment must execute `VOID` (§3.4.4 line 394); the reservation stays `RELEASED`.

## Notes

- **One header, two inventory shapes.** Reserved Seating and General Admission share this machine: the `hold` guard differs (seat set vs `available_quantity >= requested_quantity`) and the items differ (seat IDs vs quantity, §6.2 lines 1038-1039), but the header transitions, guards and `CANCELLED` tombstone are identical. Whole-quantity movement only is [PROPOSED] — see Open Questions 6 and R-27.
- **No initial state.** There is no `PENDING`/`CREATED` reservation: the record is created by the first winning command — `hold` (row 1) or early `release` (row 2). `reservationId` itself is pre-created in Booking (§3.5.1 line 445) but is not an Inventory record until then.
- **TTL alone changes nothing.** A reservation stays `HELD` until a release transaction commits under the §3.4.4 line 388 conditions; for GA the expired-but-unreleased quantity stays in the `HELD` counter (§3.4.4 line 392). Booking learns of expiry only after a confirmed release (§3.4.4 line 396).
- **Orphan reservations.** A hold without a confirmed Booking is detected by reconciliation and released safely by Inventory policy (§5.5 line 993); its landing state is drawn as `RELEASED` via rows 4-5 [PROPOSED] — see Open Questions 5.
- **Out of scope here, by design:** seat and counter state machines (tasks 1.4-04, 1.4-05), Booking transitions (tasks 1.4-01 to 1.4-03), Payment and Ticket machines (tasks 1.4-07 to 1.4-09), sequence flows (block 1.5) and the canonical DTO vocabulary (task 3.3-02).

## Open Questions

1. **Closed status set and the name `RELEASED`.** The spec enumerates no status list for `inventory_reservations` (§6.2 line 1038 names only the `status` field; §3.4.2 line 356 only "состояние"); `CANCELLED` is the only explicitly named reservation status (§3.4.3 line 380). The five-status set (`HELD`, `ALLOCATED`, `SOLD`, `RELEASED`, `CANCELLED`) and the name `RELEASED` for the brief's lowercase "released" are [PROPOSED]. Gate: ADR-002 (sprint task 1.6-02). Registered in `docs/architecture/risks.md` as R-29.
2. **`SOLD → RELEASED` on `returnToSale`.** Rows 9 and 10 project the resource transitions `SOLD → AVAILABLE`/`SOLD → BLOCKED` (§3.4.3 lines 374-375) onto the reservation header. Whether the reservation should stay in `SOLD` after `returnToSale` (resource-only exit) is not fixed. Gate: ADR-002 (sprint task 1.6-02) and ADR-015 (sprint task 7.1-01).
3. **Domain code for `hold` after `RELEASED`.** §5.5 line 993 forbids a new hold with the same `reservationId` after release but names no domain result; `RESERVATION_CANCELLED` is fixed only for the early-release case (§3.4.3 line 380). The Idempotency table above reuses the same rejection as [PROPOSED]. Gate: ADR-002 (sprint task 1.6-02) and task 3.3-02.
4. **Tombstone fields.** Which fields an early-release `CANCELLED` record carries (`booking_id`, `hold_expires_at`, quantity) is not fixed (§3.4.3 line 380 fixes only "no change to seats and counters"). Drawn as `reservationId` + status + timestamp only [PROPOSED]. Gate: ADR-002 (sprint task 1.6-02) and task 3.3-02.
5. **Orphan reservation landing.** §5.5 line 993 fixes detection and safe release but no target status; drawn as `RELEASED` via the normal release rows [PROPOSED]. Gate: ADR-002 (sprint task 1.6-02) and ADR-008 (release-before-hold, sprint task 2.x).
6. **Whole-quantity movement only.** Whether `allocate`, `release`, `confirmSold` and `returnToSale` must move the entire quantity fixed at `hold` is not fixed (§3.4.2 line 356, §4.5 line 893). Partial moves are drawn as forbidden [PROPOSED]. Gate: ADR-002 (sprint task 1.6-02) and Sprint 3 tasks 3.6-02..3.6-06. Registered in `docs/architecture/risks.md` as R-27.
7. **Command names `confirmSold` and `returnToSale`.** The spec names only `hold`, `allocate`, `sold`, `release` (§7.1 line 1170) and `confirm` (§5.3 line 972). The DTO names used in rows 6, 9 and 10 are [PROPOSED]. Gate: sprint task 3.3-02.
