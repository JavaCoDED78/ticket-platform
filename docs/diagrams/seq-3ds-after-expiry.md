<!-- Conventions: living document for Sprint 1 diagram task 1.5-10 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1182-1213). Every message cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: one AUTHORIZE in REQUIRES_ACTION whose challenge completes after hold expiry, the TTL release, EXPIRED, and the late resolution (success to VOID, reliable refusal to FAILED). The challenge itself and the browser return are task 1.5-09; the timeout-based unknown authorize is task 1.5-07. Decisions fixed for this diagram: D1 — seven participants (PSP, Payment, Workflow, Sweeper, Inventory, Booking, Second buyer), precondition is an active REQUIRES_ACTION with no reliable confirmation yet, and hold_expires_at is the binding deadline (the challenge deadline is not earlier), so the R-57 gap between the two deadlines stays open and undrawn; D2 — one mermaid block with one alt for the late resolution; D3 — the late confirmation is one representative webhook/inquiry arrow plus a Note with the full §3.13 inquiry schedule; D4 — VOID is a distinct operation with its own paymentOperationId, linked to the authorize operation; D5 — the second buyer holds the released resource under a new reservationId after the release, and the VOID path never touches Inventory; D6 — Payment results reach the Workflow directly, as in task 1.5-07, the relay detail is task 1.5-04. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Sequence Diagram: Challenge After Expiry → `VOID`

This document implements Sprint 1 task 1.5-10 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1182-1213; docs/plan/sprints_v2_14.md line 118): a `sequenceDiagram` of a 3-D Secure challenge that completes after `hold_expires_at`, the TTL release, `EXPIRED`, and a late successful authorize finishing as `VOID`, with a late reliable refusal branch. Done-when criteria, verbatim: «чужой резерв не затронут», «Место, уже взятое другим покупателем, не меняется». The diagram relies on docs/spec/v2_14.md sections §3.4.4 (hold TTL and expiry ownership), §3.5.3 (pay, challenge, deadline), §3.5.4 (cancel arbitration during unknown authorize), §3.6.1 (payment operations, `void` intent), §3.6.2 (3-D Secure / SCA), §3.6.3 (webhook inbox), §3.13 (deadlines and inquiry schedule), §4.4.1 (unknown authorize) and §11.2 scenarios 13 and 24. Vocabulary follows docs/architecture/glossary.md; the state machines drawn here are the projections of tasks 1.4-01 (Booking), 1.4-07 (Payment) and 1.4-08 (Payment Operation), and this diagram invents no transition those tasks do not already draw.

```mermaid
sequenceDiagram
    participant PSP
    participant Payment
    participant WF as Workflow (Booking)
    participant Sweeper as Sweeper (Inventory)
    participant Inv as Inventory
    participant Booking
    participant Second as Second buyer (other reservationId)

    Note over Payment,Booking: Precondition: REQUIRES_ACTION active, hold HELD, hold_expires_at set, challenge deadline not earlier than hold_expires_at, no reliable confirmation yet
    Note over Payment,PSP: Deadline reached: hold_expires_at — the binding minimum of challenge deadline and hold_expires_at
    Payment->>Payment: mark UNKNOWN — deadline reached, same paymentOperationId, VOID intent kept
    Note over Payment,PSP: Inquiry schedule: 10 s, 30 s, 1, 2, 5 min, then every 15 min, webhook any time
    Payment->>WF: UNKNOWN — deadline reached, VOID intent kept
    Sweeper->>Inv: select expired — hold_expires_at <= database_now()
    Inv-->>Sweeper: expired HELD reservation
    Sweeper->>Inv: release(reservationId) — guard: status=HELD, reservationId, hold_expires_at <= database_now()
    Inv-->>Sweeper: released — HELD to AVAILABLE, committed
    WF->>Inv: query state by reservationId — poll every 5 s
    Inv-->>WF: released confirmed
    WF->>Booking: EXPIRED — only after confirmed release
    Booking-->>WF: EXPIRED — units deactivated
    Note over Inv: release touches only this reservationId — another reservation is untouched
    Second->>Inv: hold — new reservationId, other buyer
    Inv-->>Second: HELD — new reservationId, independent hold
    Note over Second,Inv: Second hold is independent — the VOID path below never touches Inventory
    alt late authorize success after expiry
        PSP-->>Payment: webhook or inquiry confirms authorize success — late, after hold_expires_at
        Payment->>Payment: execute VOID intent — new paymentOperationId (void), linked to authorize operation
        Payment->>PSP: VOID — own idempotency key, no new authorize
        PSP-->>Payment: VOID succeeded — reliably confirmed
        Payment->>WF: VOIDED — no allocate, no capture
        Note over Second,Inv: Second buyer's hold is unchanged — VOID is Payment-only
    else late reliable refusal after expiry
        PSP-->>Payment: webhook or inquiry confirms reliable failure
        Payment->>Payment: mark FAILED — no VOID, no new operation ID
        Note over Booking: Booking stays EXPIRED — late refusal does not regress a terminal status
    end
```

## Steps

Every arrow in the mermaid block above has exactly one row here, and vice versa — 19 arrows, plus 7 Note rows.

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| 1 | (Note) | Precondition: `REQUIRES_ACTION` active, hold `HELD`, `hold_expires_at` set, challenge deadline not earlier than `hold_expires_at`, no reliable confirmation yet | The challenge is in flight; the hold deadline is the binding minimum, so the deadline event is `hold_expires_at` | §3.6.2 (line 563); §3.5.3 (line 491) |
| 2 | (Note) | Deadline reached: `hold_expires_at` — the binding minimum of challenge deadline and `hold_expires_at` | The deadline is the smaller of the two; `hold_expires_at` is reached first in this diagram | §3.6.2 (line 563); §3.13 (line 784) |
| 3 | Payment → Payment | mark `UNKNOWN` — deadline reached, same `paymentOperationId`, `VOID` intent kept | Payment goes to/stays `UNKNOWN` and keeps the `VOID` intent for a late successful authorize | §3.5.3 (line 491); §4.4.1 (line 862) |
| 4 | (Note) | Inquiry schedule: 10 s, 30 s, 1, 2, 5 min, then every 15 min, webhook any time | Payment queries the status on the §3.13 schedule; a webhook at any moment ends the wait | §3.13 (line 792) |
| 5 | Payment → Workflow | `UNKNOWN` — deadline reached, `VOID` intent kept | The Workflow learns the deadline outcome; no result is assumed from the challenge | §3.5.3 (line 491); §3.6.1 (line 552) |
| 6 | Sweeper → Inventory | select expired — `hold_expires_at <= database_now()` | Expiry is owned by the Inventory sweeper, not the Workflow; selection alone changes nothing | §3.4.4 (lines 386, 388) |
| 7 | Inventory → Sweeper | expired `HELD` reservation | The expired reservation is returned by `reservationId` | §3.4.4 (line 388) |
| 8 | Sweeper → Inventory | `release(reservationId)` — guard: `status=HELD`, `reservationId`, `hold_expires_at <= database_now()` | Conditional release in one Inventory transaction, database time only | §3.4.4 (lines 388, 392) |
| 9 | Inventory → Sweeper | released — `HELD` to `AVAILABLE`, committed | The resource is freed only by the committed TTL release, never by elapsed time alone | §3.4.4 (line 392); §4.4.1 (line 862) |
| 10 | Workflow → Inventory | query state by `reservationId` — poll every 5 s | The Workflow polls Inventory by `reservationId` with the sweeper period (5 s) | §3.4.4 (line 396); §3.13 (line 785) |
| 11 | Inventory → Workflow | released confirmed | Only a confirmed `release` lets the Workflow move the Booking | §3.4.4 (line 396) |
| 12 | Workflow → Booking | `EXPIRED` — only after confirmed release | Booking moves to `EXPIRED` after the confirmed release; Payment keeps the `VOID` intent | §4.4.1 (line 862); §3.5.3 (line 491) |
| 13 | Booking → Workflow | `EXPIRED` — units deactivated | The order closes; `booking_item_units` are deactivated | §3.5.3 (line 491) |
| 14 | (Note) | release touches only this `reservationId` — another reservation is untouched | The `reservationId` guard scopes the release; a different buyer's hold is not affected | §3.4.4 (line 388); §11.2 scenario 13 (line 1564) |
| 15 | Second buyer → Inventory | hold — new `reservationId`, other buyer | A second buyer takes the freed resource under a new `reservationId` | §3.4.3 (lines 362–376); §3.4.4 (line 392) |
| 16 | Inventory → Second buyer | `HELD` — new `reservationId`, independent hold | The second hold is a separate reservation; it shares nothing with the expired one | §3.4.4 (line 388) |
| 17 | (Note) | Second hold is independent — the `VOID` path below never touches Inventory | `VOID` is a Payment operation; Inventory is not involved after the release | §3.6.1 (line 552); §3.6.2 (line 561) |
| 18 | PSP → Payment | webhook or inquiry confirms authorize success — late, after `hold_expires_at` | The challenge result arrives after the hold has expired; the hold is already gone | §3.6.2 (line 561); §4.4.1 (line 863) |
| 19 | Payment → Payment | execute `VOID` intent — new `paymentOperationId` (void), linked to authorize operation | The preserved intent executes after the confirmed success; `VOID` is a distinct operation with its own stable ID | §3.6.1 (lines 544, 552); §4.4.1 (line 863) |
| 20 | Payment → PSP | `VOID` — own idempotency key, no new authorize | The void targets the late authorization only; no new authorize is created | §3.6.1 (line 552) |
| 21 | PSP → Payment | `VOID` succeeded — reliably confirmed | The void result is confirmed by PSP response, verified webhook or inquiry | §3.6.1 (line 552) |
| 22 | Payment → Workflow | `VOIDED` — no allocate, no capture | The late success finishes as `VOID`; the released resource is never restored | §4.4.1 (line 863); §3.4.4 (line 394) |
| 23 | (Note) | Second buyer's hold is unchanged — `VOID` is Payment-only | The second buyer's `HELD` reservation is not touched by the late `VOID` | §3.4.4 (line 394); §11.2 scenario 24 (line 1575) |
| 24 | PSP → Payment | webhook or inquiry confirms reliable failure | The reliable refusal is confirmed, not inferred from the deadline | §4.4.1 (line 863) |
| 25 | Payment → Payment | mark `FAILED` — no `VOID`, no new operation ID | A reliable refusal lands in `FAILED`; no void is needed for an authorization that never succeeded | §4.4.1 (line 863) |
| 26 | (Note) | Booking stays `EXPIRED` — late refusal does not regress a terminal status | The terminal Booking status is not regressed by a late payment result | §5.1 (line 943); §4.4.1 (line 863) |

## Operation IDs

| ID | Created by / when | Scope | Repeat behaviour | Status |
|---|---|---|---|---|
| `bookingId` | Booking, in the `HOLD_PENDING` transaction before any Inventory call | One order | Unchanged for the whole flow; `EXPIRED` is terminal | [SPECIFIED] §3.5.1 (line 445) |
| `reservationId` | Booking, before the first Inventory call; unchanged across retries | One Inventory reservation | The `release` guard matches `reservationId`; a released hold is never restored | [SPECIFIED] §3.5.1 (lines 445, 454); §3.4.4 (line 394) |
| `paymentId` | Not fixed by the spec — carried in the payment payload | One payment | Not fixed; a repeat must not create a new payment identity | [PROPOSED] — basis §3.5.5 (line 519); gate ADR-004 (task 1.6-04), ADR-014 (task 5.1-03); risks.md R-31, R-34 |
| `paymentOperationId` (authorize) | Payment, before the PSP `authorize` call | One `AUTHORIZE` external action | Same idempotency key + hash returns the stored result; a repeat callback or challenge creates no new authorize | [SPECIFIED] §3.6.1 (lines 544, 548); §3.6.2 (line 560) |
| `paymentOperationId` (void) | Payment, when the preserved `VOID` intent executes after a confirmed late success | One `VOID` external action, linked to the authorize operation | Own idempotency key; a repeat returns the stored result, no second void effect | [SPECIFIED] §3.6.1 (lines 544, 552) |
| challenge id | PSP, when the challenge is created | One challenge for the authorize operation | Stored by Payment with the deadline; a repeat challenge does not create a new authorize | [SPECIFIED] §3.6.2 (line 556) |

## Commit boundaries

There are exactly four durable commit points in this diagram:

1. **Payment `UNKNOWN` mark (row 3)** — Payment records `UNKNOWN` for the authorize operation and keeps the `VOID` intent; the `SENT` record is durable before the PSP call. If this write rolls back, the operation is retried by `paymentOperationId` with the same idempotency key, not with a new ID.
2. **Inventory `release` (row 8)** — one local Inventory transaction applies the conditional `HELD → AVAILABLE` guard by `database_now()`. If it rolls back, the reservation stays `HELD` and the sweeper selects it again; if it commits, the resource is freed exactly once.
3. **Booking `EXPIRED` (row 12)** — Booking moves to `EXPIRED` and deactivates `booking_item_units` only after the confirmed `release`. A crash before this commit leaves the Booking in `REQUIRES_ACTION` with a released hold; the Workflow re-queries by `reservationId` (row 10) and lands `EXPIRED` again.
4. **Second buyer `hold` (row 15)** — one local Inventory transaction under a new `reservationId`; it commits only after the `release` has freed the resource. It shares no state with the expired reservation.

The `VOID` execution (rows 19–21) is an external call outside any transaction: the void intent is durable in Payment before the call, and the result is recorded after a reliable confirmation.

## Invariants

- **Deadline is the minimum.** The action deadline is the smaller of the PSP challenge deadline and `hold_expires_at`; the hold TTL is not extended by the challenge (§3.6.2 lines 562–563; §3.13 line 784). This diagram draws the case where `hold_expires_at` is the binding minimum.
- **Freed only by TTL.** The resource leaves `HELD` only through the sweeper's conditional `release` at `hold_expires_at <= database_now()` (rows 6–9). Elapsed time alone, the deadline, and the `UNKNOWN` mark never free inventory (§3.4.4 line 392; §4.4.1 line 862).
- **Booking never frees Inventory.** The Workflow only polls Inventory by `reservationId` (row 10) and moves the Booking after a confirmed `release`; the `release` itself is issued by the Inventory sweeper (§3.4.4 line 386).
- **Unknown is not failure.** The deadline marks `UNKNOWN`, not `FAILED`; the outcome is resolved only by inquiry or verified webhook on the original `paymentOperationId` (§4.4.1 line 860; §3.6.1 line 548).
- **Late success is a `VOID`.** A successful authorize confirmed after expiry never restores the reservation and never allocates; Payment executes the preserved `VOID` intent (§4.4.1 line 863; §3.4.4 line 394; §11.2 scenario 24, line 1575).
- **Other reservations are untouched.** Every release and hold is guarded by `reservationId`, and `VOID` is Payment-only, so scenario 13's «чужой резерв не затронут» and the done-when «место, уже взятое другим покупателем, не меняется» hold (§11.2 line 1564; §3.4.4 line 388).
- **Terminal Booking does not regress.** A late reliable refusal after `EXPIRED` marks the Payment `FAILED` but leaves the Booking in `EXPIRED` (§5.1 line 943).
- **`REQUIRES_ACTION` is not an operation state.** It belongs to the authorize/payment flow (§3.6.1 line 546); the `AUTHORIZE` operation stays `SENT` behind the challenge and moves only on a reliable result or at the deadline.

## Mapping

| Diagram element | State machine | Spec |
|---|---|---|
| `REQUIRES_ACTION` → `UNKNOWN` at the deadline | state-payment row 8 | §3.5.3 (line 491); §3.6.2 (line 563) |
| `UNKNOWN` → `VOID_PENDING` on late success after expiry | state-payment row 22 | §4.4.1 (line 863); §3.6.2 (line 561) |
| `UNKNOWN` → `FAILED` on reliable refusal | state-payment row 24 | §4.4.1 (line 863) |
| `REQUIRES_ACTION` → `EXPIRED` on deadline + confirmed release | state-booking row 15 | §3.4.4 (line 396); §3.5.3 (line 491) |
| `release` → `AVAILABLE` | state-inventory-rs release | §3.4.4 (line 388); §3.4.3 (line 372) |
| Second buyer `hold` → `HELD` | state-inventory-rs hold | §3.4.3 (lines 362–376) |

## Notes

- **Generic resource.** One reservation stands for an RS seat or a GA quantity; the `HELD → AVAILABLE` movement and the `reservationId` guard are the same in both models (§3.4.4 lines 388, 392).
- **Challenge and browser return are task 1.5-09.** The precondition starts at an active `REQUIRES_ACTION`; the challenge, `actionUrl` and return re-read are drawn there, not repeated here.
- **Payment-result return is simplified.** The `Payment → Workflow` arrows are typed application-interface calls; the durable §2.5 relay (`outbox_events` → relay → Booking inbox → `PAYMENT_RESULT` → Dispatcher Signal) is drawn in full in task 1.5-04, not here.
- **Out of scope here, by design:** the challenge and browser return (task 1.5-09), the timeout-based unknown authorize (task 1.5-07), `capture` / `SOLD` / issuance / `CONFIRMED` (task 1.5-01), cancel during challenge (task 1.5-11).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Inventory `release` — `HELD → AVAILABLE` by the sweeper after `hold_expires_at <= database_now()` | After release commit, before Booking `EXPIRED` | Booking Workflow | Re-queries by `reservationId` every 5 s (sweeper period) and lands `EXPIRED` only after a confirmed release (§3.4.4 lines 388, 396; §3.13 line 785) | Guard: `HELD`, `reservationId`, TTL expired; repeat release returns stored result (§5.3 line 972) | Freed only by TTL commit; `EXPIRED` only after confirmed release |
| 2 | Booking `EXPIRED` | After `EXPIRED`, before `VOID` handling | Booking Workflow | Re-reads the confirmed `EXPIRED` state; the `VOID` path is driven by Payment, not by a Booking re-write (§5.1 line 943) | Same `bookingId`; `EXPIRED` terminal | No `allocate` after `EXPIRED` |
| 3 | Payment `UNKNOWN` mark — `VOID` intent kept (authorize not settled by the deadline) | After `UNKNOWN`, before inquiry / `VOID` | Payment (inquiry) | Inquiry by the same `paymentOperationId` on the §3.13 schedule; a late success executes `VOID` (§3.6.1 line 552; §3.13 line 792) | Same `paymentOperationId`; `UNKNOWN` is not failure | Late success finishes as `VOID` |
| 4 | `VOID` execution — own `paymentOperationId` (void) | After late success confirmed, before/during `VOID` | Payment | Re-checks `VOID` by its own `paymentOperationId`; a repeat returns the stored result (§3.6.1 lines 544, 552) | Distinct void ID linked to the authorize | `VOID` only on a confirmed late success |
| — | Payment `SENT` before the PSP call | After `SENT`, before/during PSP call | Payment | Inquiry by the same `paymentOperationId`; timeout → `UNKNOWN`, never `FAILED` (§3.6.1 line 548) | No new operation ID on timeout | No second authorize |

Whether `allocate` attempted while `HELD` has already expired must be refused at the Inventory level is the [PROPOSED] guard (Open Question 2) — recovery does not draw an `allocate` path after the release commit.

## Open Questions

1. **Confirmation after the challenge deadline but before `hold_expires_at` (risks.md R-57).** §3.5.3 (line 491) marks `UNKNOWN` at the deadline (the minimum), while §3.6.2 (line 561) voids a late authorize only when the hold has already expired; no text fixes the landing when a reliable confirmation arrives after the challenge deadline but the hold is still `HELD`. [PROPOSED] in this diagram: only the `hold_expires_at`-binding case is drawn; no `allocate` after the deadline is drawn in either case. Gate: ADR-004 (task 1.6-04), tasks 7.5-08 (line 981), 7.5-09 (line 982).
2. **Durability and recovery owner of the `VOID` intent (risks.md R-55).** §3.6.1 (line 552) and §4.4.1 (line 862) fix that the intent is preserved and executes after a confirmed late success, but no text fixes where it is stored durably, or who recovers it if Payment or the Workflow crashes between the confirmed `release` / `EXPIRED` and the late success, or between the intent save and the `VOID` send. [PROPOSED] in this diagram: the intent lives in Payment and is recorded with the `UNKNOWN` mark (row 3). Gate: ADR-004 (task 1.6-04), tasks 5.8-01 and 5.8-02, 5.13-06.
3. **Inquiry trigger during the challenge wait.** §3.6.2 (line 559) names server-to-server inquiry as an equivalent source, but no section fixes who triggers `getOperationStatus` while the client is in the challenge, or at what interval; the §3.13 schedule (line 792) covers a lost response, not a challenge wait. [PROPOSED] in this diagram: webhook and inquiry are drawn as one equivalent source, with the §3.13 schedule as a Note. Gate: ADR-004 (task 1.6-04), tasks 5.13-02 (line 779), 5.8-05 (line 702), 7.5-01 (line 974).
4. **Booking status while `UNKNOWN` before the confirmed release.** This diagram keeps the Booking in `REQUIRES_ACTION` until the confirmed release and then lands `EXPIRED`. The entry threshold for `RECONCILIATION_REQUIRED` is not fixed (risks.md R-20, R-30). Gate: ADR-010 (task 4.8-02), ADR-004 (task 1.6-04).
5. **Late reliable refusal after `EXPIRED`.** §4.4.1 (line 863) fixes the Payment landing `FAILED`, but not whether the terminal Booking is notified or whether anything else happens. [PROPOSED] in this diagram: Payment `FAILED`, Booking stays `EXPIRED`. Gate: ADR-010 (task 4.8-02), task 5.13-06.

## Traceability

| Source | What it fixes here |
|---|---|
| §3.6.2 (lines 556, 559–563) | `REQUIRES_ACTION`, challenge id and deadline stored; reliable result via signed webhook or inquiry; repeat callback creates no new authorize; hold TTL unchanged; late authorize after expiry → `VOID`; deadline is the minimum |
| §3.5.3 (lines 489–491) | Hold not extended; deadline → `UNKNOWN`, release by TTL, `EXPIRED` after confirmed release, `VOID` intent kept |
| §3.4.4 (lines 386, 388, 392, 394, 396) | Sweeper owns expiry; `release` guard by `database_now()`; released hold never restored; `EXPIRED` only after confirmed release |
| §4.4.1 (lines 860–863) | `UNKNOWN` mark and inquiry; TTL release, `EXPIRED`, `VOID` intent; late success to `VOID`, reliable refusal to `FAILED` |
| §3.13 (lines 784, 785, 792, 796) | `REQUIRES_ACTION` deadline not later than `hold_expires_at`; sweeper period 5 s; inquiry schedule; `authorize` `UNKNOWN` alert 15 min, manual queue 1 h |
| §3.6.1 (lines 544, 548, 552) | Stable `paymentOperationId`, idempotency key, request hash; no new ID on transport timeout; `void` for unknown authorize keeps intent and executes after confirmed success |
| §3.6.3 (lines 567–574) | Webhook raw body, signature check, durable inbox before `2xx`, no regression on repeats |
| §3.5.4 (line 502) | Cancel during unknown authorize (including `REQUIRES_ACTION` after deadline) does not free the resource by assumption |
| §3.4.3 (lines 362–376) | Second buyer `hold` from `AVAILABLE` under a new `reservationId` |
| §11.2 scenario 13 (line 1564), scenario 24 (line 1575) | Authorize confirmed after hold expiry: `VOID`, another buyer's reservation untouched; 3-D Secure after hold expiry: authorize void, resource not captured |
| §5.1 (line 943) | Terminal statuses do not regress on repeated commands or webhooks |
| Sprint tasks | ADR-004 (1.6-04) owns 3-D Secure and unknown outcomes; `VOID` intent tasks 5.8-01/5.8-02; late authorize after expiry 5.13-06; challenge after expiry 7.5-08/7.5-09 |
