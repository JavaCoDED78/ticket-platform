# Sequence: expiry vs allocate (scenario 4)

| Field | Value |
|---|---|
| Status | [SPECIFIED] — both commit orders and the first-commit-wins rule are fixed by §3.4.4; the loser handling drawn below is marked [PROPOSED] where the spec does not name it (Open Questions) |
| Sources | `docs/spec/v2_14.md` §3.4.4 (lines 384–396), §3.5.3 step 6 (line 483), §5.3 (line 972), §4.3 (line 848), §11.2 scenario 4 (line 1555), §3.13 (line 785), §3.4.3 (line 378), §3.4.6 (line 428) |
| Scope | One reservation, one resource unit (generic RS seat / GA quantity). The race is between the expiry sweeper's `release` and the Workflow's `allocate` after a reliably confirmed `authorize`. |
| Out of scope | `hold` creation (1.5-01/02), `capture` / `confirmSold` after a winning `allocate`, unknown `authorize` and late `VOID` (1.5-07), challenge after expiry (1.5-10), sales-close initiation, sweeper scheduling / batch implementation (3.7) |

## Participants

| Participant | Role in this diagram |
|---|---|
| Sweeper (Inventory) | Owner of hold expiry (§3.4.4, line 386). Selects expired `HELD` reservations and issues conditional `release`. Never frees inventory on elapsed time alone. |
| Workflow (Booking) | Holds the timer at `hold_expires_at`, calls `allocate` after a reliable `authorize`, polls Inventory by `reservationId`, moves Booking to `EXPIRED` only after a confirmed `release`. |
| Inventory | Sole owner of the resource state. Both `release` and `allocate` are local, conditional, single-transaction transitions guarded by `database_now()`. |
| Payment | Confirms `authorize` before the race and receives `VOID` if `allocate` loses after that confirmation. |

## Common precondition

- A reservation is `HELD` with `hold_expires_at` set (default TTL 10 minutes, no extension, §3.4.4 line 384).
- `authorize` has been **reliably** confirmed. `allocate` is attempted only after a reliable `authorize` (§3.5.3 step 6, line 483) — an unknown `authorize` is not part of this race.
- `release` and `allocate` are both conditional updates evaluated inside their own local Inventory transaction, using **database time only** (`database_now()`), never the application or client clock (§3.4.4 lines 388, 390). Whichever transaction commits first wins; the second conditional update then matches 0 rows because the status guard no longer holds. There is no second winner and no partial transition.
- Resource mapping: RS — one seat `HELD → AVAILABLE` (release) or `HELD → ALLOCATED` (allocate). GA — counter move `HELD −n / AVAILABLE +n` (release) or `HELD −n / ALLOCATED +n` (allocate), so `AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY` holds in both orders (§3.4.4 lines 392, 394).

## Order A — sweeper commits first

```mermaid
sequenceDiagram
    autonumber
    participant Sweeper as Sweeper (Inventory)
    participant WF as Workflow (Booking)
    participant Inv as Inventory
    participant Pay as Payment

    Note over WF,Pay: Precondition: HELD, hold_expires_at set — authorize reliably confirmed
    Pay->>WF: AUTHORIZED (reliable)
    Sweeper->>Inv: Select expired: hold_expires_at <= database_now() / FOR UPDATE SKIP LOCKED
    Inv-->>Sweeper: Expired HELD reservation
    Sweeper->>Inv: release(reservationId) / guard: status=HELD AND reservationId AND hold_expires_at <= database_now()
    Inv-->>Sweeper: Released: HELD -> AVAILABLE (committed first)
    Note over WF,Inv: Concurrent allocate, commits second
    WF->>Inv: allocate(reservationId) / guard: status=HELD AND reservationId AND hold_expires_at > database_now() AND sales open
    Inv-->>WF: Rejected — 0 rows, hold no longer valid [PROPOSED]
    WF->>Inv: Query state by reservationId
    Inv-->>WF: Released / AVAILABLE (confirmed)
    WF->>Pay: VOID (authorize succeeded, hold is gone)
    WF->>WF: Booking -> EXPIRED (only after confirmed release)
```

### Order A — steps

1. Sweeper selects the expired `HELD` reservation with `hold_expires_at <= database_now()` (§3.4.4 line 388; `FOR UPDATE SKIP LOCKED` selection is task 3.7-01).
2. Sweeper issues a conditional `release`. The guard is evaluated in the Inventory transaction: still `HELD`, `reservationId` matches, `hold_expires_at <= database_now()`. It commits first: `HELD → AVAILABLE`.
3. The Workflow's concurrent `allocate` is evaluated second. Its guard (still `HELD`, `reservationId` matches, hold still valid, sales open, §3.4.4 line 390) now fails — 0 rows changed. [PROPOSED] The rejection result is drawn as "hold no longer valid"; the spec names no domain error code for this loser (Open Question 1). No retry of `allocate` is drawn.
4. The Workflow queries Inventory by `reservationId` and receives the confirmed `release` (§3.4.4 line 396).
5. Because `authorize` was reliably confirmed and the hold is gone, Payment performs `VOID` (§3.4.4 line 394; §3.4.6 line 428). The durability of this `VOID` intent if the Workflow crashes between steps 3 and 5 is Open Question 4.
6. Booking moves to `EXPIRED` only after the confirmed `release` (§3.4.4 line 396). If the `release` were not yet confirmed, the Workflow would re-query with the sweeper period (5 s, §3.13 line 785) instead of expiring on elapsed time.

## Order B — allocate commits first

```mermaid
sequenceDiagram
    autonumber
    participant Sweeper as Sweeper (Inventory)
    participant WF as Workflow (Booking)
    participant Inv as Inventory
    participant Pay as Payment

    Note over WF,Pay: Precondition: HELD, hold_expires_at set — authorize reliably confirmed
    Pay->>WF: AUTHORIZED (reliable)
    Note over WF,Inv: Concurrent allocate — guard passes while the hold is still valid, allocate commits first
    WF->>Inv: allocate(reservationId) / guard: status=HELD AND reservationId AND hold_expires_at > database_now() AND sales open
    Inv-->>WF: Allocated: HELD -> ALLOCATED (committed first)
    Sweeper->>Inv: Select expired: hold_expires_at <= database_now() / FOR UPDATE SKIP LOCKED
    Inv-->>Sweeper: Expired reservation selected (status already ALLOCATED — selection only)
    Sweeper->>Inv: release(reservationId) / guard: status=HELD AND reservationId AND hold_expires_at <= database_now()
    Inv-->>Sweeper: 0 rows — already ALLOCATED, status guard fails, no-op [PROPOSED]
    Note over WF,Pay: Workflow continues to capture (out of scope)
```

### Order B — steps

1. The Workflow's `allocate` is evaluated while the hold is still valid (`hold_expires_at > database_now()` at evaluation time, `reservationId` matches, sales open, §3.4.4 line 390) and commits first: `HELD → ALLOCATED`.
2. The sweeper's batch runs after the commit: its selection observes `hold_expires_at <= database_now()` (expiry reached after `allocate` committed); selection alone changes nothing (§3.4.4 line 388).
3. The sweeper's conditional `release` is evaluated second. The `status = HELD` guard now fails — 0 rows changed, the `ALLOCATED` resource is not touched. [PROPOSED] The sweeper treats this as a no-op skip and does not re-issue `release` against an `ALLOCATED` resource; the spec does not fix whether a stored/idempotent result is returned instead (Open Question 2).
4. The Workflow proceeds to `capture` (out of scope). No `VOID` is issued: the hold survived as `ALLOCATED`.

## Invariants (both orders)

- **Exactly one winner.** In each order exactly one of `release` / `allocate` commits; the other matches 0 rows. Scenario 4's requirement "exactly one outcome" (§11.2 line 1555) is met by the conditional guards plus first-commit-wins, not by application-level locking or clock agreement.
- **No time-only transitions.** An expired but unprocessed reservation stays counted in `HELD` until the `release` transaction commits (§3.4.4 line 392; §4.3 line 848). Neither order frees inventory merely because `hold_expires_at` passed.
- **Capacity preserved (GA).** Both transitions move the same quantity between counters; the §4.3 (line 846) sum equation holds before and after either commit.
- **Single owner (RS).** A seat has at most one active owner: the winner's transition is the only one that leaves `HELD`.
- **No `EXPIRED` on a guess.** Booking becomes `EXPIRED` only after a confirmed `release` (§3.4.4 line 396); a `HELD` answer to the Workflow's poll repeats with the sweeper period (5 s, §3.13 line 785).
- **Money follows the winner.** Winning `allocate` → `capture` path. Losing `allocate` after a reliable `authorize` → `VOID` (§3.4.4 line 394). `ALLOCATED` is never released by the expiry `release` (status guard).
- **Database time only.** Both guards read `database_now()` inside the Inventory transaction; application-clock skew cannot create a second winner.

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| A1 | Order A — sweeper `release` commits first: `HELD → AVAILABLE` (§3.4.4 line 388) | After release commit, before `allocate` is evaluated | Booking Workflow | Queries Inventory by `reservationId` and receives the confirmed release (§3.4.4 line 396); `allocate` is then rejected 0 rows, no retry (§3.4.4 line 390) | Guard: `status = HELD`, `reservationId`, `hold_expires_at <= database_now()` | Exactly one winner (§11.2 scenario 4) |
| A2 | Order A — `VOID` after reliable authorize success with the hold gone (§3.4.4 line 394) | After the rejection, before/during `VOID` | Payment | Re-checks `VOID` by its own `paymentOperationId`; repeat returns the stored result (§3.6.1 lines 544, 552) | Distinct void ID linked to the authorize | Losing `allocate` after reliable `authorize` → `VOID` |
| A3 | Order A — Booking `EXPIRED` only after confirmed `release` (§3.4.4 line 396) | After confirmed release, before `EXPIRED` commit | Booking Workflow | Re-queries by `reservationId` every 5 s (sweeper period, §3.13 line 785) and lands `EXPIRED` again | Same `reservationId` | `EXPIRED` only after confirmed release |
| B1 | Order B — `allocate` commits first: `HELD → ALLOCATED` (§3.4.4 line 390) | After `ALLOCATED`, before `capture` | Booking Workflow | Continues to `capture` on the confirmed `ALLOCATED`; the sweeper's conditional `release` then matches 0 rows and is a no-op skip (§3.4.4 line 390) | Guard: `status = HELD`, `reservationId`, `hold_expires_at > database_now()`, sales open | `ALLOCATED` is never released by expiry |
| B2 | Order B — sweeper `release` matches 0 rows (no-op) | After the no-op | Sweeper | Does not re-issue `release` against an `ALLOCATED` resource [PROPOSED] (Open Question 2) | Status guard `HELD` | No second winner |
| — | Transaction rolls back (no commit) | Before any commit | Sweeper / Workflow | No transition exists; the other side's conditional update is re-evaluated by its guard (§3.4.4 lines 388, 390) | Same `reservationId`; database time only | No partial `HELD → ALLOCATED` / `HELD → AVAILABLE` |

Who re-executes `VOID` if the Workflow crashes between the rejected `allocate` and the `VOID` is not fixed — Open Question 4, risks.md R-54 / R-69. Durability of the `VOID` intent in this order is [PROPOSED] in this diagram.

## Open Questions

1. **Allocate-loser result.** §3.4.4 line 390 fixes that `allocate` is rejected when the hold is no longer valid, but no domain error code / result shape is named for "released or expired while `allocate` was in flight" (cf. §5.3 checks, line 972). [PROPOSED] in this diagram: rejected, "hold no longer valid", no retry. Blocks task 3.5-06 and the 3.8-05 test's expected loser outcome. → ADR-008 (3.1-01).
2. **Sweeper-loser behaviour.** §5.3 (line 972) fixes `release` idempotency, but not what the sweeper does when `allocate` commits first: silent 0-row skip, a stored idempotent result, or a "already `ALLOCATED`" response — and whether the reservation is re-selected in a later batch. [PROPOSED] in this diagram: no-op skip. Blocks tasks 3.7-01 / 3.7-02.
3. **Allocate TTL inequality at equality.** `release` uses `hold_expires_at <= database_now()` (§3.4.4 line 388); `allocate` requires only that the hold is "still valid" (§3.4.4 line 390), with no formula. [PROPOSED] in this diagram: `hold_expires_at > database_now()`, so at exact equality the `release` guard passes and `allocate` loses. The opposite reading (`>=`) would let both guards pass at the same instant. Blocks tasks 3.5-06 / 3.7-01.
4. **Durability of `VOID` after a losing `allocate`.** §3.4.4 line 394 and §3.4.6 line 428 fix the `VOID` obligation when `allocate` is denied after a successful `authorize`, but not whether the `VOID` intent is persisted durably before the Workflow acts, or who recovers it if the Workflow crashes between the rejected `allocate` and the `VOID`. [PROPOSED] in this diagram: `VOID` is issued as part of the expiry handling after the confirmed `release`. Blocks task 5.13-05 (allocate denied → `VOID`).
5. **Sales-open guard timing.** §3.4.4 line 390 requires sales to be open for `allocate`, and §3.4.6 line 428 rejects `allocate` when sales close — but the spec does not fix whether the guard is evaluated at `allocate` commit, at `authorize`, or at request start, nor whether a sales-close loser follows the same `VOID` handling as an expiry loser. [PROPOSED] in this diagram: evaluated in the `allocate` transaction. Blocks task 3.5-06 and 5.13-05.
6. **Multi-unit atomicity of `allocate`.** The diagram draws one unit. §3.5-03 fixes all-or-nothing for multi-seat `hold`, but §3.4.4 does not state whether a multi-seat / multi-quantity `allocate` is likewise all-or-nothing when one unit loses the race. [PROPOSED] in this diagram: generic unit; multi-unit behaviour left open. Blocks task 3.5-06.

## Traceability

| Source | What it fixes here |
|---|---|
| §3.4.4 line 386 | Sweeper owns expiry; Workflow does not free Inventory directly |
| §3.4.4 line 388 | `release` guard: `HELD` + `reservationId` + `hold_expires_at <= database_now()` |
| §3.4.4 line 390 | `allocate` guard: `HELD` + `reservationId` + hold still valid + sales open, after reliable `authorize` |
| §3.4.4 line 392 | Expired-but-unprocessed reservation stays in `HELD` until `release` commits |
| §3.4.4 line 394 | Losing `allocate` after a successful `authorize` → `VOID` |
| §3.4.4 line 396 | Booking `EXPIRED` only after confirmed `release`; re-poll with sweeper period |
| §3.5.3 step 6 (line 483) | `allocate` only after a reliable `authorize` |
| §5.3 (line 972) | All commands check status, `reservationId`, `bookingId`, offer version; `release` / `allocate` are idempotent commands |
| §4.3 (line 848) | `HELD` includes expired-but-unprocessed reservations; elapsed time alone does not change the counter |
| §11.2 scenario 4 (line 1555) | Expiry vs `allocate` → exactly one outcome |
| §3.13 (line 785) | Sweeper period 5 s = Workflow re-poll interval |
| §3.4.3 (line 378) | Conditional transitions guarded by `version` / CAS — first commit wins |
| §3.4.6 (line 428) | `allocate` denied by sales close or expiry → `VOID` |
| Sprint tasks | ADR-008 (3.1-01) owns expiry / race protection; `allocate` checks (3.5-06); sweeper query / batch release (3.7-01, 3.7-02); scenario-4 test (3.8-05); allocate-denied → `VOID` (5.13-05) |
