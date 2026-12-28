<!-- Conventions: living document for Sprint 1 diagram task 1.5-09 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1129-1156). Every message cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: one AUTHORIZE that requires 3-D Secure / SCA, the browser challenge and return, and the first reliable confirmation or the challenge deadline — the return without confirmation is the main line. Capture, SOLD, issuance and CONFIRMED are task 1.5-01; release, EXPIRED and VOID after expiry are task 1.5-10. Decisions fixed for this diagram: D1 — seven participants, precondition is a HELD Booking with PAY_REQUESTED already dispatched (Dispatcher detail is task 1.5-03); D2 — the browser return is a status re-read only, never a confirmation; D3 — one alt: reliable confirmation while the hold is still valid versus deadline without confirmation; D4 — REQUIRES_ACTION is a Payment/Booking flow state, not a payment_operation state; D5 — one mermaid block, no second block. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Sequence Diagram: 3-D Secure, Browser Return Without Confirmation

This document implements Sprint 1 task 1.5-09 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1129-1156; docs/plan/sprints_v2_14.md line 117): a `sequenceDiagram` of a 3-D Secure challenge, the browser return before any reliable confirmation, and the two landings — reliable confirmation while the hold is still valid, or the challenge deadline without confirmation. Done-when criteria, verbatim: «Booking не `CONFIRMED`», «Return URL только перечитывает статус». The diagram relies on docs/spec/v2_14.md sections §3.4.4 (hold TTL and expiry ownership), §3.5.2 (status and payment reads), §3.5.3 (pay, challenge, deadline), §3.6.1 (payment operations, `REQUIRES_ACTION` scope), §3.6.2 (3-D Secure / SCA), §3.6.3 (webhook inbox), §3.13 (deadlines), §4.4.1 (unknown authorize), §5.1–§5.2 (status lists) and §11.2 scenario 23. Vocabulary follows docs/architecture/glossary.md; the state machines drawn here are the projections of tasks 1.4-01 (Booking), 1.4-07 (Payment) and 1.4-08 (Payment Operation), and this diagram invents no transition those tasks do not already draw.

```mermaid
sequenceDiagram
    participant Client
    participant API as REST adapter (API)
    participant Booking
    participant WF as Booking Workflow
    participant Payment
    participant PSP as Payment Service Provider (PSP)
    participant Inv as Inventory Module

    Note over WF,Payment: Precondition: Booking HELD, TTL remaining at least the minimum, PAY_REQUESTED dispatched, AUTHORIZE not yet sent
    WF->>Payment: AUTHORIZE — paymentOperationId (authorize), idempotency key
    Payment->>PSP: authorize — SENT recorded, call outside any DB transaction
    PSP-->>Payment: 3-D Secure required — REQUIRES_ACTION, challenge id, deadline = min(PSP challenge deadline, hold_expires_at)
    Payment->>WF: REQUIRES_ACTION — durable wait, no confirmation yet
    Client->>API: GET /payments/{id} — owner check
    API->>Payment: getPaymentStatus — paymentId
    Payment-->>API: REQUIRES_ACTION — actionUrl, redirect metadata, payment reference, deadline
    API-->>Client: REQUIRES_ACTION — safe actionUrl only, no PSP secrets
    Client->>PSP: challenge via actionUrl — browser redirect
    PSP-->>Client: success page — return redirect, UX only, not proof
    Client->>API: return URL — re-read status only
    API->>Payment: getPaymentStatus — paymentId, same operation
    Payment-->>API: still REQUIRES_ACTION — no reliable confirmation yet
    API-->>Client: still REQUIRES_ACTION — unconfirmed
    Note over Client,WF: Browser return proves nothing. Only a verified webhook or server-to-server inquiry confirms
    alt Reliable confirmation while the hold is still valid
        PSP-->>Payment: webhook or inquiry confirms authorize success — verified, durable inbox first
        Payment->>WF: AUTHORIZED — reliable confirmation, same paymentOperationId
        WF->>Inv: allocate(reservationId) — guard: hold still valid, sales open
        Inv-->>WF: ALLOCATED — HELD to ALLOCATED
        Note over WF,Inv: Capture, SOLD, issuance and confirmation are out of scope — task 1.5-01
    else Deadline reached without reliable confirmation
        Payment->>Payment: mark UNKNOWN — deadline reached, same paymentOperationId
        Payment->>WF: UNKNOWN — deadline reached, VOID intent kept
        Note over Inv,WF: Release by TTL, EXPIRED and VOID are task 1.5-10 — no allocate after the deadline
    end
```

## Steps

Every arrow in the mermaid block above has exactly one row here, and vice versa — 20 arrows, plus 4 Note rows.

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| 1 | (Note) | Precondition: Booking `HELD`, TTL remaining at least the minimum, `PAY_REQUESTED` dispatched, `AUTHORIZE` not yet sent | Pay may start only at `HELD` with enough TTL; the Workflow, not the REST handler, drives `AUTHORIZE` | §3.5.3 (lines 478–480); §3.13 (line 783) |
| 2 | Workflow → Payment | `AUTHORIZE` — `paymentOperationId` (authorize), idempotency key | The Workflow creates the Payment operation and executes `AUTHORIZE` | §3.5.3 (line 480); §3.6.1 (line 544) |
| 3 | Payment → PSP | `authorize` — `SENT` recorded, call outside any DB transaction | The external call runs outside a database transaction; `SENT` is durable before the call | §3.6.1 (lines 544, 546); §3.5.3 (line 480) |
| 4 | PSP → Payment | 3-D Secure required — `REQUIRES_ACTION`, challenge id, deadline = min(PSP challenge deadline, `hold_expires_at`) | Payment stores the `REQUIRES_ACTION` state, challenge identifier and deadline; the deadline is the smaller of the two | §3.6.2 (lines 556, 563); §3.5.3 (line 481) |
| 5 | Payment → Workflow | `REQUIRES_ACTION` — durable wait, no confirmation yet | The Workflow waits for Payment; no result is assumed from the challenge start | §3.5.3 (line 481); §3.5.5 (line 526) |
| 6 | Client → API | `GET /payments/{id}` — owner check | The client reads the payment status; the owner check is mandatory on every request | §3.5.2 (lines 472, 474) |
| 7 | API → Payment | `getPaymentStatus` — `paymentId` | Status read goes to Payment, the owner of `REQUIRES_ACTION` and the action metadata | §3.6.1 (line 540); §3.5.2 (line 472) |
| 8 | Payment → API | `REQUIRES_ACTION` — `actionUrl`, redirect metadata, payment reference, deadline | Only safe action metadata leaves Payment; `actionUrl` is exposed only at `REQUIRES_ACTION` | §3.5.2 (line 472); §3.6.2 (lines 556–557) |
| 9 | API → Client | `REQUIRES_ACTION` — safe `actionUrl` only, no PSP secrets | The client receives no provider secrets and no confirmation claim | §3.5.3 (line 481); §3.6.2 (line 557) |
| 10 | Client → PSP | challenge via `actionUrl` — browser redirect | The challenge happens in the browser at the PSP; the platform does not see the challenge result | §3.5.3 (line 481); §3.6.2 (line 557) |
| 11 | PSP → Client | success page — return redirect, UX only, not proof | A success page is not a payment proof; the source of truth is a verified webhook or inquiry | §3.5.3 (line 482); §3.6.2 (line 558) |
| 12 | Client → API | return URL — re-read status only | The return URL is used only for UX and a repeated status read | §3.6.2 (line 558) |
| 13 | API → Payment | `getPaymentStatus` — `paymentId`, same operation | The re-read targets the same payment and the same `paymentOperationId` | §3.6.1 (lines 540, 548) |
| 14 | Payment → API | still `REQUIRES_ACTION` — no reliable confirmation yet | Without a verified webhook or inquiry, Payment still has no result | §3.5.3 (line 482); §3.6.2 (line 559) |
| 15 | API → Client | still `REQUIRES_ACTION` — unconfirmed | The client sees an unconfirmed state; scenario 23: no confirmation of the Booking | §11.2 scenario 23 (line 1574); §5.1 (line 932) |
| 16 | (Note) | Browser return proves nothing. Only a verified webhook or server-to-server inquiry confirms | The return is UX only; confirmation is server-to-server | §3.5.3 (line 482); §3.6.2 (line 559) |
| 17 | PSP → Payment | webhook or inquiry confirms authorize success — verified, durable inbox first | A signed webhook is saved durably in the inbox before `2xx`; an inquiry by the same operation ID is equivalent | §3.6.3 (lines 567–571); §3.6.1 (line 552) |
| 18 | Payment → Workflow | `AUTHORIZED` — reliable confirmation, same `paymentOperationId` | Only a reliable confirmation continues; no new authorize is created | §3.5.3 (line 483); §3.6.2 (line 560) |
| 19 | Workflow → Inventory | `allocate(reservationId)` — guard: hold still valid, sales open | `allocate` only after a reliable `authorize`, guarded in the Inventory transaction | §3.5.3 (line 483); §3.4.4 (line 390) |
| 20 | Inventory → Workflow | `ALLOCATED` — `HELD` to `ALLOCATED` | The hold is converted; capture follows (out of scope) | §3.5.3 (line 483); §3.4.3 (line 364) |
| 21 | (Note) | Capture, `SOLD`, issuance and confirmation are out of scope — task 1.5-01 | Boundary of this diagram: the happy path after `ALLOCATED` | §3.5.3 (lines 484–486) |
| 22 | Payment → Payment | mark `UNKNOWN` — deadline reached, same `paymentOperationId` | The deadline is reached without a confirmed result; the outcome is `UNKNOWN`, not a failure assumption | §3.5.3 (line 491); §3.6.2 (line 563) |
| 23 | Payment → Workflow | `UNKNOWN` — deadline reached, `VOID` intent kept | Payment keeps the `VOID` intent for a late successful authorize | §3.5.3 (line 491); §4.4.1 (line 862) |
| 24 | (Note) | Release by TTL, `EXPIRED` and `VOID` are task 1.5-10 — no `allocate` after the deadline | Boundary of this diagram: expiry handling is drawn by the next task | §3.5.3 (lines 489–491); §3.6.2 (lines 561–563) |

## Operation IDs

| ID | Created by / when | Scope | Repeat behaviour | Status |
|---|---|---|---|---|
| `bookingId` | Booking, in the `HOLD_PENDING` transaction before any Inventory call | One order | Unchanged for the whole flow; the browser return changes nothing | [SPECIFIED] §3.5.1 (line 445) |
| `reservationId` | Booking, before the first Inventory call; unchanged across retries | One Inventory reservation | The `allocate` guard matches `reservationId`; a released hold is never restored | [SPECIFIED] §3.5.1 (lines 445, 454); §3.6.2 (line 561) |
| `paymentId` | Not fixed by the spec — carried in the payment payload | One payment | Not fixed; a repeat must not create a new payment identity | [PROPOSED] — basis §3.5.5 (line 519); gate ADR-004 (task 1.6-04), ADR-014 (task 5.1-03); risks.md R-31, R-34 |
| `paymentOperationId` (authorize) | Payment, before the PSP `authorize` call | One `AUTHORIZE` external action | Same idempotency key + hash returns the stored result; a repeat callback or challenge creates no new authorize | [SPECIFIED] §3.6.1 (lines 544, 548); §3.6.2 (line 560) |
| challenge id | PSP, when the challenge is created | One challenge for the authorize operation | Stored by Payment with the deadline; a repeat challenge does not create a new authorize | [SPECIFIED] §3.6.2 (line 556) |
| `actionUrl` | Payment, at `REQUIRES_ACTION` | Client redirect only | Returned only at `REQUIRES_ACTION`; never stored in Booking, logs or AI context | [SPECIFIED] §3.5.2 (line 472); §3.6.2 (line 557) |

## Commit boundaries

There are exactly four durable commit points in this diagram:

1. **Payment `REQUIRES_ACTION` record (row 4)** — Payment stores the state, challenge identifier and deadline before the client is redirected; the `SENT` record is durable before the PSP call. If this write rolls back, the operation is retried by `paymentOperationId` with the same idempotency key, not with a new ID.
2. **Webhook inbox (row 17)** — a signed webhook is saved durably in `provider_webhook_inbox` before the PSP receives `2xx`, and Payment is changed with an Outbox Event in one local transaction. A duplicate or out-of-order webhook does not regress the status.
3. **`UNKNOWN` mark at the deadline (row 22)** — Payment records `UNKNOWN` for the authorize operation and keeps the `VOID` intent; the same `paymentOperationId` is used for any later inquiry.
4. **Inventory `allocate` (row 19)** — one local Inventory transaction applies the conditional `HELD → ALLOCATED` guard by `database_now()` and sales state. If it rolls back, the reservation stays `HELD` and the Workflow retries by `reservationId`.

The browser return (rows 12–15) is not a commit: it re-reads the status and changes nothing. The challenge itself (rows 10–11) happens outside any platform transaction.

## Invariants

- **Browser return is not proof.** A success page or return URL never confirms payment; only a verified webhook or server-to-server inquiry does (§3.5.3 line 482; §3.6.2 line 559). Scenario 23 fixes the landing: no confirmation of the Booking while the PSP has not confirmed (line 1574).
- **No confirmation in this diagram.** The main line ends in `REQUIRES_ACTION`; the success branch stops at `ALLOCATED`; the deadline branch stops at `UNKNOWN`. `CONFIRMED` requires a confirmed capture, `SOLD` and issuance of all units (§3.5.3 line 486), which is task 1.5-01.
- **`actionUrl` is `REQUIRES_ACTION`-only and safe.** It is returned only at `REQUIRES_ACTION` to the owner, with no PSP secrets in Booking, logs or AI context (§3.5.2 line 472; §3.6.2 line 557).
- **One authorize.** A repeat callback or challenge does not create a new authorize; the same `paymentOperationId` is used throughout (§3.6.2 line 560; §3.6.1 line 548).
- **Deadline is the minimum.** The action deadline is the smaller of the PSP challenge deadline and `hold_expires_at`; the hold TTL is not extended by the challenge (§3.6.2 lines 562–563; §3.13 line 784).
- **`allocate` only on reliable confirmation.** `allocate` follows only a verified success while the hold is still valid (§3.5.3 line 483; §3.4.4 line 390).
- **Deadline without confirmation is `UNKNOWN`, not failure.** Payment marks `UNKNOWN`, keeps the `VOID` intent, and the hold is released by Inventory on TTL (§3.5.3 line 491; §4.4.1 line 862).
- **`REQUIRES_ACTION` is not an operation state.** It belongs to the authorize/payment flow (§3.6.1 line 546); the `AUTHORIZE` operation stays `SENT` behind the challenge and moves only on a reliable result or at the deadline.

## Mapping

| Diagram element | State machine | Spec |
|---|---|---|
| `AUTHORIZE` → `REQUIRES_ACTION` | state-booking row 7; state-payment row 3 | §3.5.3 (line 481); §3.6.2 (line 556) |
| Browser return, status still `REQUIRES_ACTION` | state-booking `REQUIRES_ACTION` (row 14 guard) | §3.6.2 (line 558); §11.2 scenario 23 (line 1574) |
| `REQUIRES_ACTION` → `AUTHORIZED` on reliable confirmation | state-payment row 7 [PROPOSED] | §3.5.3 (lines 482–483); §3.6.2 (line 559) — gate ADR-004 (task 1.6-04) |
| `REQUIRES_ACTION` → `UNKNOWN` at the deadline | state-payment row 8 | §3.5.3 (line 491); §3.6.2 (line 563) |
| `AUTHORIZE` operation behind the challenge | state-payment-operation: `SENT` annotation | §3.6.1 (line 546); §3.6.2 (line 556) |
| `allocate` → `ALLOCATED` | state-inventory-rs row 4 | §3.4.4 (line 390); §3.5.3 (line 483) |

## Notes

- **Generic resource.** One reservation stands for an RS seat or a GA quantity; the `HELD → ALLOCATED` guard is the same in both models (§3.4.4 line 390).
- **Payment-result return is simplified.** The `Payment → Workflow` arrows are typed application-interface calls; the durable §2.5 relay (`outbox_events` → relay → Booking inbox → `PAYMENT_RESULT` → Dispatcher Signal) is drawn in full in task 1.5-04, not here.
- **No reliable-failure branch is drawn.** A reliable challenge failure has no fixed landing state (Open Question 1, risks.md R-33); inventing a `FAILED` or `UNKNOWN` exit would contradict §3.13 (lines 798–799).
- **Out of scope here, by design:** capture / `SOLD` / issuance / `CONFIRMED` (task 1.5-01), the relay (task 1.5-04), release / `EXPIRED` / `VOID` after expiry (task 1.5-10), cancel during challenge (task 1.5-11).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Payment `REQUIRES_ACTION` record — state, challenge identifier and deadline stored before client redirect; `SENT` durable before the PSP call | After record, before challenge completes | Payment | A repeat callback or challenge re-uses the same `paymentOperationId`; inquiry is the equivalent source to the webhook (§3.6.2 lines 556, 559–560) | Same `paymentOperationId`; one authorize only | Browser return is not proof (§11.2 scenario 23) |
| 2 | Webhook inbox — signed webhook saved in `provider_webhook_inbox` before `2xx`, Payment changed with Outbox Event in one transaction | After inbox commit, before `allocate` | Payment relay → Booking inbox → Dispatcher | At-least-once relay; Booking records `PAYMENT_RESULT` by `eventId` (§2.5 lines 184–187) | Duplicate / out-of-order webhook does not regress status (§3.6.3) | Only a verified webhook or inquiry confirms |
| 3 | `UNKNOWN` mark at the deadline — `VOID` intent kept, same `paymentOperationId` | After `UNKNOWN`, before TTL release | Payment (inquiry) + Inventory sweeper | Payment continues inquiry on the §3.13 schedule; sweeper releases `HELD` by `database_now()` (§3.13 line 792; §3.4.4 line 388) | Same `paymentOperationId`; `UNKNOWN` is not failure | Hold released only by TTL commit |
| 4 | Inventory `allocate` — conditional `HELD → ALLOCATED` by `database_now()` and sales state | After `ALLOCATED`, before `capture` (out of scope) | Booking Workflow | Continues on the confirmed `ALLOCATED`; a rolled-back allocate leaves `HELD` and is retried by `reservationId` (§3.4.4 line 390) | Guard: `HELD`, `reservationId`, hold valid, sales open | `allocate` only on reliable confirmation (§3.5.3 line 483) |
| — | Browser return (rows 12–15) | Any crash | Client / API | Return only re-reads the status; nothing is written, so nothing to recover (§3.6.2 line 558) | Read only | No `CONFIRMED` without capture + `SOLD` + issuance |

Who triggers inquiry during the challenge wait is not fixed (Open Question 2, risks.md R-72); recovery above relies on the webhook as the drawn source.

## Open Questions

1. **Reliable challenge failure landing (risks.md R-33).** §3.13 (lines 798–799) fixes only that an unexecuted void and an unfinished refund stay under control; no section names a Payment landing for a reliably failed challenge from `REQUIRES_ACTION`. [PROPOSED] in this diagram: no failure branch is drawn. Gate: ADR-004 (task 1.6-04).
2. **Inquiry trigger during the challenge wait.** §3.6.2 (line 559) names server-to-server inquiry as an equivalent source, but no section fixes who triggers `getOperationStatus` while the client is in the challenge, or at what interval; the §3.13 schedule (line 792) covers a lost response, not a challenge wait. [PROPOSED] in this diagram: the webhook is the drawn source and inquiry is its equivalent. Gate: ADR-004 (task 1.6-04), tasks 5.13-02 (line 779), 5.8-05 (line 702), 7.5-01 (line 974).
3. **Return URL and status re-read contract.** §3.6.2 (line 558) fixes only that the return URL is UX and a status re-read; it names no return path, no token or reference the return carries, and no response shape while the status is still `REQUIRES_ACTION`. [PROPOSED] in this diagram: the return re-reads `GET /payments/{id}` by `paymentId`. Gate: ADR-004 (task 1.6-04), task 1.7-04 (line 144), tasks 7.5-03 (line 976), 7.5-05 (line 978), 5.8-06 (line 703).
4. **Confirmation after the challenge deadline but before `hold_expires_at` (risks.md R-57, new).** §3.5.3 (line 491) marks `UNKNOWN` at the deadline (the minimum), while §3.6.2 (line 561) voids a late authorize only when the hold has already expired; no text fixes the landing when a reliable confirmation arrives after the challenge deadline but the hold is still `HELD`. [PROPOSED] in this diagram: the deadline branch draws no `allocate`. Gate: ADR-004 (task 1.6-04), task 1.5-10 (line 118), tasks 7.5-08 (line 981), 7.5-09 (line 982).

## Traceability

| Source | What it fixes here |
|---|---|
| §3.5.3 (lines 478–486, 489–491) | Pay only at `HELD` with TTL; `AUTHORIZE`; `REQUIRES_ACTION` and `actionUrl`; return is not proof; `allocate` only on reliable success; deadline is the minimum, `UNKNOWN` and `VOID` intent |
| §3.6.2 (lines 556–563) | `REQUIRES_ACTION`, challenge id and deadline stored; safe URL only; return URL is UX and re-read only; reliable result via signed webhook or inquiry; repeat callback creates no new authorize; hold TTL unchanged |
| §3.6.1 (lines 540, 544, 546, 548, 552) | `getPaymentStatus` / `getOperationStatus`; stable `paymentOperationId`; `REQUIRES_ACTION` is not an operation state; no new ID on repeat |
| §3.6.3 (lines 567–574) | Webhook raw body, signature check, durable inbox before `2xx`, no regression on repeats |
| §3.5.2 (lines 469, 472, 474) | `GET /bookings/{id}` and `GET /payments/{id}`; `actionUrl` only at `REQUIRES_ACTION`; owner check on every request |
| §3.4.4 (lines 390, 394) | Conditional `allocate` guard; a released hold is never restored by a late authorize |
| §3.13 (lines 784, 792) | `REQUIRES_ACTION` deadline not later than `hold_expires_at`; inquiry schedule for a lost response |
| §11.2 scenario 23 (line 1574) | Return from the 3-D Secure success page without PSP confirmation — no confirmation of the Booking |
| §5.1 (line 932), §5.2 (line 951) | `REQUIRES_ACTION` is a public Booking and Payment-flow status |
| Sprint tasks | ADR-004 (task 1.6-04) owns 3-D Secure and unknown outcomes; task 1.5-10 owns challenge after expiry; tasks 7.5-01..7.5-09 own the 3-D Secure behaviour |
