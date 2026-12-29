<!-- Conventions: living document for Sprint 1 diagram task 1.5-07 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1085-1116; docs/plan/sprints_v2_14.md line 115). Every message cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: one authorize whose PSP response is lost, hold expiry while the outcome is still UNKNOWN, and the late resolution (success to VOID, reliable refusal to FAILED). The successful inquiry while the hold is still valid is drawn as a second block. Decisions fixed for this diagram: D1 — six participants (PSP, Payment, Workflow, Sweeper, Inventory, Booking), one generic reservation (RS seat / GA quantity) by reservationId; D2 — main block goes timeout to UNKNOWN to TTL release to EXPIRED, then an alt for the late resolution; D3 — one representative inquiry arrow plus a Note with the full §3.13 schedule; D4 — VOID is a distinct operation with its own paymentOperationId, linked to the authorize operation; D5 — Booking stays PAYMENT_PENDING while authorize is UNKNOWN and moves to EXPIRED only after a confirmed release; D6 — Payment results reach the Workflow directly, as in task 1.5-01, the relay detail is task 1.5-04. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Sequence Diagram: Unknown Authorize and Late VOID

This document implements Sprint 1 task 1.5-07 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1085-1116; docs/plan/sprints_v2_14.md line 115): a `sequenceDiagram` of an `authorize` timeout, inquiry, hold expiry, `EXPIRED`, a preserved `VOID` intent and a late successful authorize finishing as `VOID`, with a late reliable refusal branch. Done-when criteria, verbatim: «ресурс освобождается только по TTL», «Booking не освобождает Inventory напрямую». The diagram relies on docs/spec/v2_14.md sections §3.4.4 (hold TTL, expiry ownership), §3.5.3 (authorize/allocate order, deadline), §3.6.1 (payment operations, `void` intent), §3.13 (unknown-outcome check schedule and escalation), §4.4.1 (unknown authorize) and §11.2 scenario 13. Vocabulary follows docs/architecture/glossary.md; the state machines are tasks 1.4-01 (Booking), 1.4-04/1.4-05 (Inventory), 1.4-07 (Payment) and 1.4-08 (Payment Operation), and this diagram invents no transition those tasks do not already draw.

```mermaid
sequenceDiagram
    participant PSP
    participant Payment
    participant WF as Workflow (Booking)
    participant Sweeper as Sweeper (Inventory)
    participant Inv as Inventory
    participant Booking

    Note over Payment,WF: Precondition: HELD, hold_expires_at set, Booking PAYMENT_PENDING
    WF->>Payment: AUTHORIZE — paymentOperationId (authorize), idempotency key
    Payment->>PSP: authorize — SENT recorded, call outside any DB transaction
    PSP-->>Payment: no response — transport timeout (30 s)
    Payment->>Payment: mark UNKNOWN — same paymentOperationId, no new operation ID, no FAILED assumption
    Note over Payment,PSP: Inquiry schedule: 10 s, 30 s, 1, 2, 5 min, then every 15 min, webhook any time
    Payment->>PSP: getOperationStatus — same paymentOperationId
    PSP-->>Payment: still unknown — no confirmed result
    Sweeper->>Inv: select expired — hold_expires_at <= database_now()
    Inv-->>Sweeper: expired HELD reservation
    Sweeper->>Inv: release(reservationId) — guard: status=HELD, reservationId, hold_expires_at <= database_now()
    Inv-->>Sweeper: released — HELD to AVAILABLE, committed
    WF->>Inv: query state by reservationId — poll every 5 s
    Inv-->>WF: released confirmed
    WF->>Booking: EXPIRED — only after confirmed release, VOID intent preserved in Payment
    Booking-->>WF: EXPIRED — units deactivated
    Note over Inv: release touches only this reservationId — another reservation is untouched
    alt late authorize success after expiry
        PSP-->>Payment: webhook or inquiry confirms authorize success — late
        Payment->>Payment: execute VOID intent — new paymentOperationId (void), linked to authorize operation
        Payment->>PSP: VOID — own idempotency key, no new authorize
        PSP-->>Payment: VOID succeeded — reliably confirmed
        Payment->>WF: VOIDED — no allocate, no capture
    else late reliable refusal after expiry
        PSP-->>Payment: webhook or inquiry confirms reliable failure
        Payment->>Payment: mark FAILED — no VOID, no new operation ID
        Note over Booking: Booking stays EXPIRED — late refusal does not regress a terminal status
    end
```

## Steps — main line: timeout, expiry, late resolution

Every arrow in the first mermaid block has exactly one row here, and vice versa — 21 arrows, plus 4 Note rows. The inquiry schedule is drawn once as a representative inquiry; the schedule itself is the Note on row 6.

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| 1 | (Note) | Precondition: `HELD`, `hold_expires_at` set, Booking `PAYMENT_PENDING` | The hold exists with an authoritative business deadline; the authorize has not been sent yet | §3.4.4 (line 384); §3.5.3 (line 479) |
| 2 | Workflow → Payment | `AUTHORIZE` — `paymentOperationId` (authorize), idempotency key | The Workflow creates the Payment operation and executes `AUTHORIZE` | §3.5.3 (line 480); §3.6.1 (line 544) |
| 3 | Payment → PSP | `authorize` — `SENT` recorded, call outside any DB transaction | The external call runs outside a database transaction; `SENT` is durable before the call | §3.6.1 (line 546); §3.5.3 (line 480) |
| 4 | PSP → Payment | no response — transport timeout (30 s) | The outcome is lost, not failed; the provider timeout is 30 s and the Payment deadline 35 s | §3.13 (lines 787-788) |
| 5 | Payment → Payment | mark `UNKNOWN` — same `paymentOperationId`, no new operation ID, no `FAILED` assumption | Payment marks the result `UNKNOWN` and clarifies with the provider; a transport timeout never creates a new operation ID | §4.4.1 (line 860); §3.6.1 (line 548) |
| 6 | (Note) | Inquiry schedule: 10 s, 30 s, 1, 2, 5 min, then every 15 min, webhook any time | Payment queries the status on the §3.13 schedule; a webhook at any moment ends the wait | §3.13 (line 792) |
| 7 | Payment → PSP | `getOperationStatus` — same `paymentOperationId` | Inquiry by the original operation ID; no resend of `authorize` | §3.6.1 (lines 548, 552); §3.13 (line 792) |
| 8 | PSP → Payment | still unknown — no confirmed result | A representative inquiry: the outcome is still unconfirmed, so nothing moves on assumption | §4.4.1 (line 860); §3.13 (line 792) |
| 9 | Sweeper → Inventory | select expired — `hold_expires_at <= database_now()` | Expiry is owned by the Inventory sweeper, not the Workflow; selection alone changes nothing | §3.4.4 (line 386, 388) |
| 10 | Inventory → Sweeper | expired `HELD` reservation | The expired reservation is returned by `reservationId` | §3.4.4 (line 388) |
| 11 | Sweeper → Inventory | `release(reservationId)` — guard: `status=HELD`, `reservationId`, `hold_expires_at <= database_now()` | Conditional release in one Inventory transaction, database time only | §3.4.4 (lines 388, 392) |
| 12 | Inventory → Sweeper | released — `HELD` to `AVAILABLE`, committed | The resource is freed only by the committed TTL release, never by elapsed time alone | §3.4.4 (line 392); §4.4.1 (line 862) |
| 13 | Workflow → Inventory | query state by `reservationId` — poll every 5 s | The Workflow polls Inventory by `reservationId` with the sweeper period (5 s) | §3.4.4 (line 396); §3.13 (line 785) |
| 14 | Inventory → Workflow | released confirmed | Only a confirmed `release` lets the Workflow move the Booking | §3.4.4 (line 396) |
| 15 | Workflow → Booking | `EXPIRED` — only after confirmed release, `VOID` intent preserved in Payment | Booking moves to `EXPIRED` after the confirmed release; Payment keeps the `VOID` intent for a late success | §4.4.1 (line 862); §3.5.3 (line 491) |
| 16 | Booking → Workflow | `EXPIRED` — units deactivated | The order closes; `booking_item_units` are deactivated | §3.5.3 (line 491) |
| 17 | (Note) | release touches only this `reservationId` — another reservation is untouched | The `reservationId` guard scopes the release; a different buyer's hold is not affected | §3.4.4 (line 388); §11.2 scenario 13 (line 1564) |
| 18 | PSP → Payment | webhook or inquiry confirms authorize success — late | The late success arrives after expiry; the hold is already gone | §4.4.1 (line 863); §3.6.1 (line 552) |
| 19 | Payment → Payment | execute `VOID` intent — new `paymentOperationId` (void), linked to authorize operation | The preserved intent executes after the confirmed success; `VOID` is a distinct operation with its own stable ID | §3.6.1 (lines 544, 552); §4.4.1 (line 863) |
| 20 | Payment → PSP | `VOID` — own idempotency key, no new authorize | The void targets the late authorization only; no new authorize is created | §3.6.1 (line 552) |
| 21 | PSP → Payment | `VOID` succeeded — reliably confirmed | The void result is confirmed by PSP response, verified webhook or inquiry | §3.6.1 (line 552) |
| 22 | Payment → Workflow | `VOIDED` — no allocate, no capture | The late success finishes as `VOID`; the released resource is never restored | §4.4.1 (line 863); §3.4.4 (line 394) |
| 23 | PSP → Payment | webhook or inquiry confirms reliable failure | The reliable refusal is confirmed, not inferred from the earlier timeout | §4.4.1 (line 863) |
| 24 | Payment → Payment | mark `FAILED` — no `VOID`, no new operation ID | A reliable refusal lands in `FAILED`; no void is needed for an authorization that never succeeded | §4.4.1 (line 863) |
| 25 | (Note) | Booking stays `EXPIRED` — late refusal does not regress a terminal status | The terminal Booking status is not regressed by a late payment result | §5.1 (line 943); §4.4.1 (line 863) |

```mermaid
sequenceDiagram
    participant Payment
    participant PSP
    participant WF as Workflow (Booking)
    participant Inv as Inventory

    Note over Payment,WF: Precondition: authorize UNKNOWN, hold still valid
    Payment->>PSP: getOperationStatus — same paymentOperationId
    PSP-->>Payment: authorize success confirmed — reliable
    Payment->>WF: AUTHORIZED — reliable confirmation
    WF->>Inv: allocate(reservationId) — guard: status=HELD, reservationId, hold still valid, sales open
    Inv-->>WF: ALLOCATED — HELD to ALLOCATED
    Note over WF,Inv: Workflow continues to capture — out of scope (task 1.5-01)
```

## Steps — success while the hold is still valid

Every arrow in the second mermaid block has exactly one row here, and vice versa — 5 arrows, plus 2 Note rows. This is §4.4.1 point 2: while the hold acts, a confirmed success continues the process.

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| C1 | (Note) | Precondition: authorize `UNKNOWN`, hold still valid | The timeout happened, but `hold_expires_at` has not passed; the hold may still be used | §4.4.1 (line 861); §3.4.4 (line 384) |
| C2 | Payment → PSP | `getOperationStatus` — same `paymentOperationId` | Inquiry on the §3.13 schedule, by the original operation ID | §3.6.1 (line 552); §3.13 (line 792) |
| C3 | PSP → Payment | authorize success confirmed — reliable | The inquiry or webhook confirms success reliably | §4.4.1 (line 861); §3.6.3 (line 574) |
| C4 | Payment → Workflow | `AUTHORIZED` — reliable confirmation | The Workflow proceeds only on a reliable confirmation, never on the timeout | §4.4.1 (line 861); §3.5.3 (line 483) |
| C5 | Workflow → Inventory | `allocate(reservationId)` — guard: `status=HELD`, `reservationId`, hold still valid, sales open | `allocate` only after a reliable `authorize`, guarded in the Inventory transaction | §3.5.3 (line 483); §3.4.4 (line 390) |
| C6 | Inventory → Workflow | `ALLOCATED` — `HELD` to `ALLOCATED` | The hold is converted; capture follows (out of scope) | §3.5.3 (line 483) |
| C7 | (Note) | Workflow continues to capture — out of scope (task 1.5-01) | Boundary of this diagram: `capture`, `confirmSold` and issuance are drawn in task 1.5-01 | §3.5.3 (lines 484-486) |

## Operation IDs

| ID | Created by / when | Scope | Repeat behaviour | Status |
|---|---|---|---|---|
| `bookingId` | Booking, in the `HOLD_PENDING` transaction before any Inventory call | One order | Unchanged for the whole flow; `EXPIRED` is terminal | [SPECIFIED] §3.5.1 (line 445) |
| `reservationId` | Booking, before the first Inventory call; unchanged across retries | One Inventory reservation | The `release` guard matches `reservationId`; another reservation is never touched | [SPECIFIED] §3.5.1 (lines 445, 454); §3.4.4 (line 388) |
| `paymentId` | Not fixed by the spec — carried in the payment payload | One payment | Not fixed; a repeat must not create a new payment identity | [PROPOSED] — basis §3.5.5 (line 519); gate ADR-004 (task 1.6-04), ADR-014 (task 5.1-03); risks.md R-31, R-34 |
| `paymentOperationId` (authorize) | Payment, before the PSP `authorize` call | One `AUTHORIZE` external action | Same idempotency key + hash returns the stored result; a transport timeout never creates a new ID | [SPECIFIED] §3.6.1 (lines 544, 548) |
| `paymentOperationId` (void) | Payment, when the preserved `VOID` intent executes after a confirmed late success | One `VOID` external action, linked to the authorize operation | Own idempotency key; a repeat returns the stored result, no second void effect | [SPECIFIED] §3.6.1 (lines 544, 552) |

## Commit boundaries

There are exactly three durable commit points in this diagram:

1. **Payment `UNKNOWN` mark (row 5)** — Payment records `UNKNOWN` for the authorize operation and keeps the `VOID` intent; the `SENT` record is durable before the PSP call. If this write rolls back, the operation is retried by `paymentOperationId` with the same idempotency key, not with a new ID.
2. **Inventory `release` (row 11)** — one local Inventory transaction applies the conditional `HELD → AVAILABLE` guard by `database_now()`. If it rolls back, the reservation stays `HELD` and the sweeper selects it again; if it commits, the resource is freed exactly once.
3. **Booking `EXPIRED` (row 15)** — Booking moves to `EXPIRED` and deactivates `booking_item_units` only after the confirmed `release`. A crash before this commit leaves the Booking in `PAYMENT_PENDING` with a released hold; the Workflow re-queries by `reservationId` (row 13) and lands `EXPIRED` again.

The `VOID` execution (rows 19-21) is an external call outside any transaction: the void intent is durable in Payment before the call, and the result is recorded after a reliable confirmation.

## Invariants

- **Freed only by TTL.** The resource leaves `HELD` only through the sweeper's conditional `release` at `hold_expires_at <= database_now()` (rows 9-12). Elapsed time alone, the timeout, and the `UNKNOWN` mark never free inventory (§3.4.4 line 392; §4.4.1 line 862).
- **Booking never frees Inventory.** The Workflow only polls Inventory by `reservationId` (row 13) and moves the Booking after a confirmed `release`; the `release` itself is issued by the Inventory sweeper (§3.4.4 line 386).
- **Unknown is not failure.** A transport timeout marks `UNKNOWN`, not `FAILED`; the outcome is resolved only by inquiry or verified webhook on the original `paymentOperationId` (§4.4.1 line 860; §3.6.1 line 548).
- **Late success is a `VOID`.** A successful authorize confirmed after expiry never restores the reservation; Payment executes the preserved `VOID` intent (§4.4.1 line 863; §3.4.4 line 394).
- **Other reservations are untouched.** Every release and allocate is guarded by `reservationId`, so scenario 13's «чужой резерв не затронут» holds (§11.2 line 1564).
- **Terminal Booking does not regress.** A late reliable refusal after `EXPIRED` marks the Payment `FAILED` but leaves the Booking in `EXPIRED` (§5.1 line 943).

## Notes

- **Generic resource.** One reservation stands for an RS seat or a GA quantity; the `HELD → AVAILABLE` and `HELD → ALLOCATED` movements are the same guard in both models (§3.4.4 lines 392, 394).
- **`REQUIRES_ACTION` is not drawn separately.** A challenge reaching its deadline follows the same path: Payment stays `UNKNOWN`, the hold is released by TTL and the `VOID` intent is kept (§3.5.3 line 491). The dedicated challenge-after-expiry diagram is task 1.5-10.
- **No `RECONCILIATION_REQUIRED` flip is drawn.** Whether an authorize-`UNKNOWN` case moves the Booking to `RECONCILIATION_REQUIRED` and at which §3.13 threshold is open (Open Question 2, risks.md R-20); the Booking stays `PAYMENT_PENDING` until the confirmed release.
- **Out of scope here, by design:** `hold` creation and `pay` (1.5-01), the Payment-result relay (1.5-04), `capture` / unknown capture (1.5-08), cancel arbitration during unknown authorize (1.5-11).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Payment `UNKNOWN` mark — same `paymentOperationId`, `VOID` intent kept; `SENT` was durable before the PSP call | After `UNKNOWN`, before first inquiry | Payment (inquiry schedule) | Inquiry by the same `paymentOperationId` on the §3.13 schedule (10 s, 30 s, 1, 2, 5 min, then every 15 min); webhook may resolve at any time (§3.13 line 792) | No new operation ID on timeout (§3.6.1 line 548) | `UNKNOWN` is not `FAILED` (§4.4.1 line 860) |
| 2 | Inventory `release` — conditional `HELD → AVAILABLE` by `database_now()` | After release commit, before Booking `EXPIRED` | Booking Workflow | Re-queries by `reservationId` every 5 s (sweeper period); moves to `EXPIRED` only after a confirmed release (§3.4.4 line 396; §3.13 line 785) | Guard: `HELD`, `reservationId`, `hold_expires_at <= database_now()` | Freed only by TTL commit (§3.4.4 line 392) |
| 3 | Booking `EXPIRED` + unit deactivation | After confirmed release, before commit | Booking Workflow | Re-queries by `reservationId` and lands `EXPIRED` again; Booking stays `PAYMENT_PENDING` until then | Same `reservationId` | `EXPIRED` only after confirmed release |
| 4 | `VOID` execution — own `paymentOperationId` (void), intent durable in Payment before the call | After late authorize success confirmed, before/during `VOID` | Payment | Re-checks `VOID` by its own `paymentOperationId`; a repeat returns the stored result (§3.6.1 lines 544, 552) | Distinct void ID linked to the authorize | Late success finishes as `VOID`, never `allocate` (§4.4.1 line 863) |
| 5 | Late reliable refusal — mark `FAILED`, no `VOID` | After `FAILED` commit | — (terminal for Payment) | Booking stays `EXPIRED`; a late result never regresses a terminal status (§5.1 line 943) | Same `paymentOperationId` | No `VOID` for an authorize that never succeeded |
| 6 | `allocate` — `HELD → ALLOCATED` (success while hold still valid, C5–C6) | After `ALLOCATED`, before `capture` | Booking Workflow | Continues to `capture` on the confirmed `ALLOCATED` (§3.5.3 line 483) | Guard: `HELD`, `reservationId`, hold valid, sales open | `allocate` only on reliable authorize |

If the `UNKNOWN` write rolls back, the operation is retried by `paymentOperationId` with the same idempotency key, not with a new ID. Who owns the inquiry after a Payment restart / manual-queue handover is not fixed — risks.md R-72.

## Open Questions

1. **Durability and recovery owner of the `VOID` intent (risks.md R-55, new).** §3.6.1 (line 552) and §4.4.1 (line 862) fix that the intent is preserved and executes after a confirmed late success, but no text fixes where it is stored durably, or who recovers it if Payment or the Workflow crashes between the confirmed `release` / `EXPIRED` and the late success, or between the intent save and the `VOID` send. [PROPOSED] in this diagram: the intent lives in Payment and is recorded with the `UNKNOWN` mark (row 5). Gate: ADR-004 (task 1.6-04), tasks 5.8-01 and 5.8-02, 5.13-06.
2. **Booking status while authorize is `UNKNOWN`.** This diagram keeps the Booking in `PAYMENT_PENDING` until the confirmed release. The entry threshold for `RECONCILIATION_REQUIRED` and the `RECONCILIATION_REQUIRED` + hold-expiry landing are not fixed (risks.md R-20, R-30). Gate: ADR-010 (task 4.8-02), ADR-004 (task 1.6-04).
3. **Escalation to the manual queue.** §3.13 (line 796) fixes an alert at 15 min and a manual queue at 1 h for `authorize` `UNKNOWN`, but does not fix whether manual handling changes the inquiry ownership or the `VOID` intent. [PROPOSED] in this diagram: automatic checks and the intent continue unchanged. Gate: ADR-004 (task 1.6-04), task 8.3-12.
4. **Late reliable refusal after `EXPIRED`.** §4.4.1 (line 863) fixes the Payment landing `FAILED`, but not whether the terminal Booking is notified or whether anything else happens. [PROPOSED] in this diagram: Payment `FAILED`, Booking stays `EXPIRED`. Gate: ADR-010 (task 4.8-02), task 5.13-06.
5. **Allocate after a confirmed inquiry success.** The second block draws `allocate` directly after the reliable confirmation, as in task 1.5-01. Whether the confirmation reaches the Workflow via the Payment-result relay (task 1.5-04) and whether the `allocate` guard is evaluated at commit only are not fixed here. [PROPOSED] in this diagram: direct confirmation, guard at commit. Gate: task 3.5-06, task 1.5-04.

## Traceability

| Source | What it fixes here |
|---|---|
| §4.4.1 (lines 860-863) | `UNKNOWN` mark and inquiry; success while the hold acts; TTL release, `EXPIRED`, `VOID` intent; late success to `VOID`, reliable refusal to `FAILED` |
| §3.4.4 (lines 386, 388, 392, 394, 396) | Sweeper owns expiry; `release` guard by `database_now()`; expired-but-unprocessed stays `HELD`; released hold never restored; `EXPIRED` only after confirmed release |
| §3.13 (lines 787-788, 792, 796) | Provider timeout 30 s, Payment deadline 35 s; inquiry schedule 10 s, 30 s, 1, 2, 5 min, then every 15 min; `authorize` `UNKNOWN` alert 15 min, manual queue 1 h, `HELD` freed by TTL |
| §3.6.1 (lines 544, 548, 552) | Stable `paymentOperationId`, idempotency key, request hash; no new ID on transport timeout; `void` for unknown authorize keeps intent and executes after confirmed success |
| §3.5.3 (lines 480, 483, 491) | Workflow creates the Payment operation and executes `AUTHORIZE`; `allocate` only after reliable `authorize`; deadline keeps `VOID` intent, `EXPIRED` after confirmed release |
| §11.2 scenario 13 (line 1564) | Authorize confirmed after hold expiry: `VOID`, another buyer's reservation untouched |
| §5.1 (line 943) | Terminal statuses do not regress on repeated commands or webhooks |
| Sprint tasks | ADR-004 (1.6-04) owns unknown-outcome handling; `VOID` intent tasks 5.8-01/5.8-02; late authorize after expiry 5.13-06; `allocate` checks 3.5-06; ADR-010 (4.8-02) owns the Booking transition table |
