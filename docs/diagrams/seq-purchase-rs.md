<!-- Conventions: living document for Sprint 1 diagram task 1.5-01 (docs/plan/superpowers/sprint1_agent_tasks.md lines 883-915; docs/plan/sprints_v2_14.md line 109). Every message cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: Reserved Seating happy path only — the §4.2 purchase from POST /bookings to CONFIRMED. General Admission (task 1.5-02), durable-start detail (1.5-03), the Payment-result relay (1.5-04), 3-D Secure (1.5-09), unknown outcomes (1.5-07, 1.5-08) and cancel races (1.5-11) are deliberately not drawn; they are referenced from Notes and Open Questions. Decisions fixed for this diagram: D1 — the §2.5 Payment-result relay is not a participant, it is described in Notes and drawn in full in task 1.5-04; D2 — paymentId creation is [PROPOSED] (risks.md R-31, gates ADR-004 / ADR-014); D3 — the main line has no 3-D Secure challenge; D4 — one hold call for the whole selected seat set, one ticket per seat; D5 — Fraud Check shows ALLOW only. Participants are exactly the nine of the brief. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Sequence Diagram: Reserved Seating Purchase, Happy Path

This document implements Sprint 1 task 1.5-01 (docs/plan/superpowers/sprint1_agent_tasks.md lines 883-915; docs/plan/sprints_v2_14.md line 109): a `sequenceDiagram` of the Reserved Seating purchase from `POST /bookings` to `CONFIRMED`, with all operation IDs signed. Done-when criteria, verbatim: «все operation ID подписаны» — `bookingId`, `reservationId`, `paymentId`, `paymentOperationId`, `ticketIssuanceId`. The diagram relies on docs/spec/v2_14.md sections §2.5 (critical path, Payment-result relay), §3.4.1 (atomic multi-seat hold), §3.4.3 (inventory states and transitions), §3.4.4 (hold TTL), §3.5.1 (durable creation, `workflow_command_outbox`, Dispatcher), §3.5.2 (purchase API), §3.5.3 (pay, authorize/allocate/capture, issuance), §3.6.1 (Payment operations and idempotency), §3.6.3 (webhook as source of truth), §3.7 (issuance), §3.8 (Fraud Check), §3.13 (TTL and deadlines), §4.2 (the 12-step purchase), §5.1–§5.5 (status lists and invariants), §6.3–§6.5 (booking, payment and ticketing schemas) and §7.1 (who calls whom). Vocabulary follows docs/architecture/glossary.md; the state machines drawn here are the projections of tasks 1.4-01 (Booking), 1.4-04 (Inventory RS), 1.4-07 (Payment), 1.4-08 (Payment Operation) and 1.4-09 (Ticket), and this diagram invents no transition those tasks do not already draw.

```mermaid
sequenceDiagram
    participant Client
    participant API as REST adapter (API)
    participant Booking
    participant Dispatcher as Command Dispatcher
    participant Workflow as Booking Workflow
    participant Inventory
    participant Payment
    participant PSP
    participant Ticketing

    Client->>API: POST /bookings — eventId, seatIds, Idempotency-Key
    Note over API,Booking: Commit boundary 1 — one Booking transaction
    API->>Booking: durable create — HOLD_PENDING, bookingId, reservationId (pre-generated), request hash, START in workflow_command_outbox
    API->>Client: 202 Accepted — bookingId, statusUrl
    Dispatcher->>Booking: read durable START — command_id, workflowId = bookingId
    Dispatcher->>Workflow: start Workflow — WorkflowIdReusePolicy = REJECT_DUPLICATE
    activate Workflow
    Workflow->>Workflow: Fraud Check — ALLOW
    Workflow->>Inventory: hold(reservationId, bookingId, seatIds, offer version) — idempotency key
    Note over Inventory: one local transaction, stable order, all-or-nothing: AVAILABLE -> HELD
    Inventory->>Workflow: hold confirmed
    Workflow->>Booking: fix HELD + immutable price snapshot
    Client->>API: GET /bookings/{id}
    API->>Client: HELD — hold_expires_at / TTL remaining
    Client->>API: POST /bookings/{id}/pay — Idempotency-Key
    Note over API,Booking: Commit boundary 2 — one Booking transaction
    API->>Booking: record intent — PAYMENT_PENDING, PAY_REQUESTED in workflow_command_outbox
    API->>Client: 202 Accepted — current status
    Dispatcher->>Workflow: Signal PAY_REQUESTED — command_id
    Workflow->>Payment: AUTHORIZE — paymentId [PROPOSED], paymentOperationId (authorize), idempotency key, amount in minor units
    activate Payment
    Payment->>PSP: authorize — SENT recorded before the call, call outside any DB transaction
    PSP->>Payment: authorize confirmed — verified webhook / status inquiry only
    Payment->>Workflow: AUTHORIZED — authorize operation SUCCEEDED
    deactivate Payment
    Workflow->>Inventory: allocate(reservationId, bookingId, authorize paymentOperationId) — hold still valid, sales open
    Inventory->>Workflow: ALLOCATED — HELD -> ALLOCATED
    Workflow->>Payment: CAPTURE — paymentOperationId (capture, distinct), after confirmed ALLOCATED
    activate Payment
    Payment->>PSP: capture — SENT recorded before the call
    PSP->>Payment: capture confirmed — verified webhook / status inquiry
    Payment->>Workflow: CAPTURED — capture operation SUCCEEDED
    deactivate Payment
    Workflow->>Inventory: confirmSold(reservationId, bookingId, capture paymentOperationId)
    Inventory->>Workflow: SOLD — ALLOCATED -> SOLD
    loop one ticket per seat
        Workflow->>Ticketing: issue — ticketIssuanceId (per seat), eventId + seatId
        Ticketing->>Workflow: ISSUED — ticketId
    end
    Workflow->>Booking: all issuance confirmed — CONFIRMED only after SOLD + all issuance
    deactivate Workflow
    Client->>API: GET /bookings/{id}
    API->>Client: CONFIRMED
    Note over Booking: after CONFIRMED, Booking outbox_events initiates non-critical notifications / analytics asynchronously — their failure does not roll back the purchase
```

## Steps

Every arrow in the mermaid block above has exactly one row here, and vice versa — 32 arrows, plus the closing outbox Note as row 33. Booking transitions are rows 1, 2, 4 and 8 of `docs/diagrams/state-booking.md`; Inventory transitions are rows 2, 4 and 7 of `docs/diagrams/state-inventory-rs.md`; Payment Operation transitions are rows 1–3 of `docs/diagrams/state-payment-operation.md` (per operation type); the Ticket entry is row 1 of `docs/diagrams/state-ticket.md`.

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| 1 | Client → API | `POST /bookings` — eventId, seatIds, `Idempotency-Key` | Purchase request | §4.2 (line 825); §3.5.1 (line 444); §3.5.2 (line 468) |
| 2 | API → Booking | durable create — `HOLD_PENDING`, `bookingId`, `reservationId` (pre-generated), request hash, `START` in `workflow_command_outbox` | Commit boundary 1: `reservationId` is stored before any Inventory call; the command is durable, not a Signal from the REST handler | §3.5.1 (line 445); §4.2 (line 826); §6.3 (line 1062) |
| 3 | API → Client | `202 Accepted` — `bookingId`, `statusUrl` | The client does not wait for the hold | §3.5.1 (line 450); §3.5.2 (line 468) |
| 4 | Dispatcher → Booking | read durable `START` — `command_id`, `workflowId = bookingId` | Dispatcher uses lease/conditional update and marks the command processed only after Temporal confirms | §3.5.1 (lines 446, 460, 462) |
| 5 | Dispatcher → Workflow | start Workflow — `REJECT_DUPLICATE` | A repeat start with the same Workflow ID creates no second business process | §3.5.1 (lines 446, 462); §4.2 (line 827) |
| 6 | Workflow → Workflow | Fraud Check — `ALLOW` | Internal to the Booking module (§3.8); only `ALLOW` proceeds to `hold`. `REVIEW`/`DENY` are not drawn (Open Questions 3) | §3.5.1 (line 447); §4.2 (line 828); §3.8 (line 633) |
| 7 | Workflow → Inventory | `hold(reservationId, bookingId, seatIds, offer version)` — idempotency key | All-or-nothing over the whole selected set: stable order, one local transaction, rollback if any seat is unavailable | §3.4.1 (lines 337, 341–344); §3.5.1 (line 447); §7.1 (line 1170) |
| 8 | Inventory → Workflow | hold confirmed | Seats `AVAILABLE → HELD`; repeat with the same ID and payload returns the stored result | §3.4.3 (line 368); §3.5.1 (line 448); §4.2 (line 829) |
| 9 | Workflow → Booking | fix `HELD` + immutable price snapshot | Price, currency, fees and offer version are frozen for this hold | §3.5.1 (line 449); §6.3 (line 1062); §4.2 (line 829) |
| 10 | Client → API | `GET /bookings/{id}` | Status polling | §3.5.2 (line 469) |
| 11 | API → Client | `HELD` — `hold_expires_at` / TTL remaining | Client learns the hold is active before paying | §3.5.1 (line 450); §4.2 (line 830) |
| 12 | Client → API | `POST /bookings/{id}/pay` — `Idempotency-Key` | Pay intent; allowed only at `HELD` with TTL remaining at least the §3.13 minimum | §3.5.3 (lines 478–479); §4.2 (line 830) |
| 13 | API → Booking | record intent — `PAYMENT_PENDING`, `PAY_REQUESTED` in `workflow_command_outbox` | Commit boundary 2; a repeat Signal creates no second payment | §3.5.3 (line 479); §3.5.1 (line 456) |
| 14 | API → Client | `202 Accepted` — current status | The intent is durable before the Workflow acts | §3.5.2 (line 470) |
| 15 | Dispatcher → Workflow | Signal `PAY_REQUESTED` — `command_id` | The Signal comes only from the Dispatcher, never from the REST handler | §3.5.3 (line 479); §3.5.1 (line 456) |
| 16 | Workflow → Payment | `AUTHORIZE` — `paymentId` `[PROPOSED]`, `paymentOperationId` (authorize), idempotency key, amount in minor units | One operation record, created before the PSP call; `paymentId` creation is not fixed by the spec (Open Questions 1) | §3.5.3 (line 480); §3.6.1 (lines 544, 546); §3.5.5 (line 520) |
| 17 | Payment → PSP | authorize — `SENT` recorded before the call, call outside any DB transaction | No external call inside a transaction; a transport timeout would be `UNKNOWN`, never `FAILED` | §3.6.1 (line 544); §7.1.2 (line 1191); `state-payment-operation.md` row 2 |
| 18 | PSP → Payment | authorize confirmed — verified webhook / status inquiry only | A browser return is not proof of payment; the source of truth is a signed webhook or server-to-server inquiry | §3.5.3 (line 482); §3.6.2 (line 557); §4.2 (line 831) |
| 19 | Payment → Workflow | `AUTHORIZED` — authorize operation `SUCCEEDED` | Only a reliably confirmed authorize continues | §5.2 (line 962); `state-payment-operation.md` row 3 |
| 20 | Workflow → Inventory | `allocate(reservationId, bookingId, authorize paymentOperationId)` — hold still valid, sales open | Conditional transition: `reservationId` match, hold not expired, sales open; exactly one of expiry/allocate wins | §3.4.4 (line 390); §3.5.3 (line 483); §4.2 (line 832) |
| 21 | Inventory → Workflow | `ALLOCATED` — `HELD → ALLOCATED` | The resource no longer expires by TTL | §3.4.3 (line 364); `state-inventory-rs.md` row 4 |
| 22 | Workflow → Payment | `CAPTURE` — `paymentOperationId` (capture, distinct), after confirmed `ALLOCATED` | Capture is a separate operation record from authorize | §3.5.3 (line 484); §3.6.1 (line 544); §4.2 (line 833) |
| 23 | Payment → PSP | capture — `SENT` recorded before the call | Same no-call-in-transaction rule as authorize | §3.6.1 (line 544); `state-payment-operation.md` row 2 |
| 24 | PSP → Payment | capture confirmed — verified webhook / status inquiry | Only a confirmed capture moves Inventory | §3.5.3 (line 485); §4.2 (line 834) |
| 25 | Payment → Workflow | `CAPTURED` — capture operation `SUCCEEDED` | Capture reliably confirmed | §5.2 (line 962); `state-payment-operation.md` row 3 |
| 26 | Workflow → Inventory | `confirmSold(reservationId, bookingId, capture paymentOperationId)` | Idempotent `confirm` command | §3.5.3 (line 485); §5.3 (line 972); §7.1 (line 1170) |
| 27 | Inventory → Workflow | `SOLD` — `ALLOCATED → SOLD` | Sale is fixed only on a confirmed capture | §3.4.3 (line 368); §4.2 (line 834); `state-inventory-rs.md` row 7 |
| 28 | Workflow → Ticketing | `issue` per seat — `ticketIssuanceId` (per seat), `eventId + seatId` | One active ticket per seat; repeat issuance by the same ID creates no duplicate | §3.7 (lines 610–614, 619); §7.1 (line 1172) |
| 29 | Ticketing → Workflow | `ISSUED` — `ticketId` per seat | One issuance per seat, looped over the selected set | §3.7 (lines 610–612); `state-ticket.md` row 1 |
| 30 | Workflow → Booking | all issuance confirmed — `CONFIRMED` only after `SOLD` + all issuance | `CONFIRMED` requires a confirmed capture, `SOLD` and issuance of every unit | §3.5.3 (line 486); §5.5 (line 1005); §4.2 (line 835) |
| 31 | Client → API | `GET /bookings/{id}` | Final status polling | §3.5.2 (line 469) |
| 32 | API → Client | `CONFIRMED` | Terminal happy-path outcome | §5.1 (line 934); §4.2 (line 835) |
| 33 | Booking (Note) | outbox initiates non-critical notifications / analytics asynchronously | Non-critical contour; its failure does not roll back the purchase | §4.2 (line 836); §2.5 (line 191) |

## Operation IDs

Every command is tied to the stable business IDs of §4.2 (line 838) and §3.5.5 (lines 515–524). A repeat of any command returns the stored result and creates no new business effect (§5.5 line 995).

| ID | Created by / when | Scope | Repeat behaviour | Status |
|---|---|---|---|---|
| `bookingId` | Booking, in the `HOLD_PENDING` transaction (row 2) | One order | Repeat `POST /bookings` with the same key and hash returns the stored result; different hash is a conflict | [SPECIFIED] §3.5.1 (line 445); §6.7.1 (line 1125) |
| `reservationId` | Booking, before the first Inventory call (row 2); unchanged across retries | One Inventory hold, keyed by `(event_id, seat_id)` per seat | Repeat `hold` with the same ID and payload returns the stored result; after a `release` no new `hold` with this ID is possible | [SPECIFIED] §3.5.1 (lines 445, 454); §5.5 (line 993) |
| `workflowId` | Dispatcher, at Workflow start (row 5); `workflowId = bookingId` | One Booking Workflow | `REJECT_DUPLICATE`; `AlreadyStarted` is treated as processed after checking the existing Workflow | [SPECIFIED] §3.5.1 (line 462) |
| `command_id` | Booking, in `workflow_command_outbox` with the status change (rows 2, 13) | One durable command (`START`, `PAY_REQUESTED`, …) | Workflow drops a repeated Signal by `command_id` | [SPECIFIED] §3.5.1 (lines 456–460) |
| `paymentId` | **Not fixed by the spec** — drawn at the `AUTHORIZE` call (row 16) | One payment | Not fixed; a repeat must not create a new payment identity | [PROPOSED] — basis §3.5.5 (line 519); gate ADR-004 (task 1.6-04), ADR-014 (task 5.1-03); risks.md R-31, R-34 |
| `paymentOperationId` (authorize) | Payment, before the PSP call (row 16) | One `AUTHORIZE` external action | Same key + hash returns the stored result; a transport timeout never creates a new ID | [SPECIFIED] §3.6.1 (lines 544, 548); §6.4 (line 1078) |
| `paymentOperationId` (capture) | Payment, before the PSP call (row 22) | One `CAPTURE` external action, distinct from authorize | Unique constraints exclude a repeat capture by one operation ID | [SPECIFIED] §3.6.1 (line 544); §6.4 (line 1078) |
| `ticketIssuanceId` | Booking Workflow → Ticketing, per seat (row 28) | One seat's issuance | Repeat issuance by the same ID returns the stored result; at most one active ticket per `event_id + seat_id` | [SPECIFIED] §3.7 (lines 611, 614, 619); §6.5 (line 1090) |
| `Idempotency-Key` | Client, on every mutating request (rows 1, 12) | HTTP API level | Same key + identical request hash → stored result; same key + different hash → conflict | [SPECIFIED] §3.5.2 (line 474); §6.7.1 (line 1125) |

## Notes

- **Commit boundaries are the only durable points.** Booking creation (row 2) and the pay intent (row 13) each commit in one local transaction together with their `workflow_command_outbox` command; the hold (row 7) is one local Inventory transaction; PSP calls (rows 17, 23) run outside any DB transaction with `SENT` recorded first. No external HTTP/gRPC/PSP call happens inside a database transaction.
- **Payment results return without `Payment → Booking`.** The `Workflow → Payment` arrows are typed application-interface calls (§7.1 line 1171). The durable return of a payment result to Booking follows §2.5 (lines 182–189): Payment writes `outbox_events` in one transaction, a polling relay passes it to the Booking input adapter, Booking idempotently (inbox by `eventId`) records `PAYMENT_RESULT` in `workflow_command_outbox`, and the Dispatcher Signals the Workflow. That path is drawn in full in task 1.5-04, not here (decision D1).
- **No `HOLD_ACTIVE`.** The hold status is `HELD` (risks.md R-11, resolved). The hold TTL is 10 minutes by default, without extension in MVP (§3.4.4 line 384); pay requires at least 5 minutes of TTL remaining (§3.13 line 783). Expiry and the sweeper are not drawn — they are the non-happy paths of tasks 1.5-05–1.5-08.
- **No 3-D Secure on the main line** (decision D3). §4.2 (line 831) allows a challenge, but its confirmation is still only a verified webhook or status inquiry (rows 18, 24); the challenge flow, `REQUIRES_ACTION` and the post-expiry `VOID` are task 1.5-09 / 1.5-10.
- **Fraud is internal.** Fraud Check runs inside the Booking module before any Inventory effect (§3.8 line 633); only `ALLOW` is drawn (decision D5). `REVIEW`/`DENY` behaviour is not fixed (Open Questions 3).
- **PostgreSQL is the source of truth.** Inventory and money state live in PostgreSQL (§3.4, §2.2); Kafka is not required to complete a purchase and Redis plays no role in the final availability decision (§2.5 lines 180, 191). Neither appears in the diagram.
- **Out of scope here, by design:** GA purchase and `booking_item_units` (task 1.5-02), durable-start detail (1.5-03), the relay (1.5-04), release-before-hold, expiry/allocate race, unknown authorize/capture, 3-D Secure, cancel arbitration (1.5-05–1.5-11).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

† Commit points derived from the Steps table (rows 2, 7, 9, 13, 16–17, 20, 22–23, 26, 28, 30) and §3.5.1/§3.5.3 — this file had no `## Commit boundaries` section; derivation is provisional pending ADR-002/ADR-010. See risks.md R-67.

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1† | Booking creation — `HOLD_PENDING`, `bookingId`, `reservationId`, request hash, `START` in `workflow_command_outbox` | After commit, before Dispatcher dispatch | Command Dispatcher | Picks up the durable `START` by lease/conditional update; marks processed only after Temporal confirms (§3.5.1 lines 446, 460) | `workflowId = bookingId`, `REJECT_DUPLICATE`; repeat start → `AlreadyStarted` (§3.5.1 line 462) | Exactly one Workflow per `bookingId` (§11.2 scenario 19) |
| 2† | Inventory `hold` — one local transaction, all-or-nothing over the seat set | After hold commit, before Booking `HELD` fix | Booking Workflow | Retries the `HELD` fix by the same `reservationId` (§3.5.1 line 449); hold itself is not re-issued | Same `reservationId` + idempotency key; repeat `hold` returns stored result (§3.4.3 line 368) | At most one active owner per `(event_id, seat_id)` |
| 3† | Booking `HELD` fix + immutable price snapshot | After fix, before `pay` | Client / API (status poll) | `GET /bookings/{id}` re-reads the committed status; no write needed (§3.5.2 line 469) | Status read only | No second Booking for the same `bookingId` |
| 4† | Pay intent — `PAYMENT_PENDING`, `PAY_REQUESTED` in `workflow_command_outbox` | After commit, before Signal | Command Dispatcher | Dispatches `PAY_REQUESTED` by lease; Workflow drops a repeat Signal by `command_id` (§3.5.1 line 460; §3.5.3 line 479) | Same `command_id` | No second payment from a repeat Signal |
| 5† | Authorize `SENT` — operation record before the PSP call | After `SENT`, before/during PSP call | Payment | Inquiry by the same `paymentOperationId` on the §3.13 schedule; a timeout is `UNKNOWN`, never `FAILED` (§3.6.1 line 548; §3.13 line 792) | Same `paymentOperationId` + idempotency key | `allocate` only on reliable `AUTHORIZED` (§3.5.3 line 483) |
| 6† | Inventory `allocate` — `HELD → ALLOCATED` | After `ALLOCATED`, before `capture` | Booking Workflow | Continues to `capture` on the confirmed `ALLOCATED`; retry of `allocate` returns the stored result (§3.4.4 line 390) | Guard: status `HELD`, `reservationId`, hold still valid, sales open | Exactly one of expiry/`allocate` wins (§11.2 scenario 4) |
| 7† | Capture `SENT` — distinct `paymentOperationId`, before the PSP call | After `SENT`, before/during PSP call | Payment | Inquiry by the same capture `paymentOperationId`; timeout → `UNKNOWN`, resource stays `ALLOCATED` (§3.6.1 line 548; §4.4.2) | Distinct capture ID from authorize; no new ID on timeout | `SOLD` only on confirmed capture (§3.5.3 line 485) |
| 8† | `confirmSold` — `ALLOCATED → SOLD` | After `SOLD`, before issuance | Booking Workflow | Proceeds to issuance on the confirmed `SOLD`; retry of `confirmSold` is idempotent (§5.3 line 972) | `reservationId` + capture `paymentOperationId` | Sale fixed only on confirmed capture |
| 9† | Ticket issuance per seat — one `ticketIssuanceId` per seat | After some seats issued, before all | Booking Workflow | Retries issuance only for unissued seats by the same `ticketIssuanceId` (§3.7 lines 610–614) | At most one active ticket per `event_id + seat_id` | One ticket per seat (§11.2 scenario 27 analogue) |
| 10† | Booking `CONFIRMED` — only after `SOLD` + all issuance | After commit | — (terminal) | `CONFIRMED` is terminal; no recovery step, status poll re-reads it (§5.1 line 934) | `CONFIRMED` requires `SOLD` + all issuance (§3.5.3 line 486) | No `CONFIRMED` without capture + `SOLD` + issuance |

Who retries after a crash between an Inventory commit (rows 2, 6, 8) and the next Booking/Payment step is drawn here as the Booking Workflow; the spec fixes the idempotency but not the retry owner explicitly — risks.md R-66.

## Open Questions

This task found no project-level gap beyond the entries below: `docs/architecture/risks.md` (R-11, R-12 already resolved) was reviewed and no new entry was needed — every item below reuses an existing risk or an existing diagram's Open Question; only back-references from R-15, R-16, R-31, R-34, R-36 and R-39 to this task were added there.

1. **`paymentId` creation point (risks.md R-31, R-34).** The spec lists `paymentId` among the stable business IDs (§3.5.5 line 519) but never states who creates it, when, or how it maps to `payment_attempts` / `payment_operations`. The diagram draws it at the `AUTHORIZE` call as [PROPOSED]. Gate: ADR-004 (task 1.6-04), ADR-014 (task 5.1-03), migrations 5.2-01/5.2-02.
2. **Payment-result return path (decision D1).** The diagram shows typed `Workflow ↔ Payment` calls; the durable §2.5 relay (`outbox_events` → relay → Booking inbox → `PAYMENT_RESULT` → Dispatcher Signal) is not drawn. Whether the happy path should show the relay inline or keep it in task 1.5-04 is a diagram-series decision, not a spec gap. Gate: task 1.5-04; canonical ADR-010 (task 4.8-02).
3. **Fraud `REVIEW` / `DENY` (risks.md R-15, R-16).** §3.8 lists the decisions but fixes no Booking behaviour; `modules.md` holds [PROPOSED] drafts (`REVIEW`: no hold, wait without a status change; `DENY`: `CANCELLED` without retry). Only `ALLOW` is drawn. Gate: task 5.10-09 (🔍), timeout value task 5.10-07, unavailability policy task 5.10-08.
4. **Issuance entry guard (risks.md R-39).** §3.7 line 610 fixes only "after confirmed conditions" and §7.1 line 1172 names Booking Workflow as the caller; the exact moment and per-seat order are [PROPOSED] (rows 28–29). Gate: tasks 6.2-05, 6.2-06 and ADR-010 (task 4.8-02).
5. **Payment Operation entry guard (risks.md R-36).** Who creates an operation and when, per type, is not fully fixed; rows 16 and 22 use the `state-payment-operation.md` row-1 working model. Gate: ADR-014 (task 5.1-03), migration 5.2-02.
6. **Replenishment rule (restated from sibling convention).** New ambiguities found by later tasks are appended to this section, each with a named gate; project-level risks and deviations are registered in `docs/architecture/risks.md`.
