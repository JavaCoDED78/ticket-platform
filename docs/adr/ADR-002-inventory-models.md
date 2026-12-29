# ADR-002: Reserved Seating and General Admission inventory models, quantity and unit model

| Field | Value |
| --- | --- |
| Number | ADR-002 |
| Status | Accepted |
| Date | 2026-12-29 |
| Stage | 1 |

## Context

The spec supports two sales models under one external Booking scenario (§1.3, lines 67–73): Reserved Seating, where a ticket is bound to a concrete seat, and General Admission, where a ticket is sold from a ticket-type quota without a fixed seat. §3.4.1–§3.4.6 fix the RS seat entity and atomic hold, the GA counter and `booking_item_units`, the five inventory states and the hold TTL, but leave the model details open: whether a multi-item Booking is one hold or several, whether GA commands move the whole reservation quantity, the closed status set of `inventory_reservations`, the RS seat field lifecycle on return to `AVAILABLE`, quota-change input semantics, where Catalog defines a ticket type (§6.1 lists no ticket-type table), and the Inventory-side commit boundaries and retry owners. §6.2 (lines 1031–1050) lists the Inventory tables and §6.3 (lines 1052–1064) the Booking tables; §5.5 (lines 983–1010) fixes the capacity and idempotency invariants. Sprint 1 tasks 1.4-04..1.4-06, 1.5-02, 1.5-13 and 1.5-16 recorded these gaps as risks R-13 (tail), R-25–R-29, R-44–R-46, R-63, R-66–R-68, R-73 and R-74 and as Open Questions in `docs/diagrams/state-inventory-rs.md`, `state-inventory-ga.md`, `state-reservation.md`, `seq-purchase-ga.md`, `seq-release-before-hold.md` and `seq-publish.md`. The GA quota granularity per `(eventId, ticketTypeId)` is already accepted (risks.md R-13, spec revised 2026-12-26) and is not reopened here. §16 registers this ADR and requires it to be accepted before the dependent behaviour is implemented. ADR-001 (Accepted) fixes module schema ownership: Inventory owns `inventory.*`, Catalog owns `catalog.*`, and cross-module references are IDs only.

This ADR implements Sprint 1 task 1.6-02. It decides the RS and GA models, the quantity/unit model, hold mapping for multi-item bookings, the reservation header lifecycle, quota-change semantics, the Catalog ticket-type definition, publish idempotency, and the Inventory-side recovery points. It writes no code and changes no spec text.

## Options

### 1. Two models, one hold semantics

- **A (chosen).** RS: hold atomically moves selected `AVAILABLE` seats to `HELD` in one local transaction, locking/updating rows in stable `(event_id, seat_id)` order; if any seat is unavailable the whole operation rolls back (all-or-nothing, §3.4.1 lines 337–344). GA: hold is a conditional atomic update per `(eventId, ticketTypeId)` checking `available_quantity >= requested_quantity` (§3.4.2 line 348). Both models share the state chain `AVAILABLE → HELD → ALLOCATED → SOLD` (§3.4.3 line 368).
- **B (rejected).** Partial RS hold: hold the available subset and report the rest. Contradicts the all-or-nothing requirement of §3.4.1 and would split one Booking across hold outcomes.
- **C (rejected).** One availability mechanism for both models (e.g. GA as seats). Contradicts §1.3 line 73: one external scenario, different internal availability mechanisms.

### 2. Quantity and units

- **A (chosen).** RS: the seat is the ticket identity — one active ticket per `(eventId, seatId)` (§3.7 line 619; §6.5 line 1090); no `booking_item_units` for RS, one `booking_item` per seat selection. GA: each accepted `booking_item` with `quantity = N` creates N independent `booking_item_units` (`PENDING`) in the same Booking transaction as the `HOLD_PENDING` Booking (§3.4.2 line 354; §6.3 lines 1056, 1064). On `EXPIRED`/`CANCELLED` all units of the booking are deactivated in the same Booking transaction as the status change, with the single terminal unit status `DEACTIVATED`; deactivated units are never passed to Ticketing. Units are identity only, never a capacity counter (§4.3 line 854).
- **B (rejected).** Units for RS mirroring GA. Duplicates the seat identity and creates a second source of truth for RS ownership.
- **C (rejected).** Deactivation by a boolean `active` flag while keeping status `PENDING`. The "not passed to Ticketing" guard (§3.4.2) is then a flag check instead of a terminal state, and the two spec words "cancelled/inactive" stay ambiguous.
- **D (rejected).** One shared unit model for both models with quantity on the RS item. Contradicts §3.4.2, which defines units for GA only, and §6.5, which keys RS tickets by seat.

### 3. Multi-item hold mapping (R-45)

- **A (chosen).** One `reservationId` per Booking (§3.5.1 line 445), one `inventory_reservations` header and one `inventory_reservation_items` row per `booking_item` (RS: the seat set; GA: `ticketTypeId` + quantity). All items are held in one local transaction: if any item cannot be held, the whole hold rolls back. A repeat with the same `reservationId` and payload returns the stored result; a different payload is a conflict (§3.4.2 line 356; §5.5 line 995).
- **B (rejected).** One hold per item under one `reservationId`, but sequential and independently committed. A partial commit would leave some items held and others not, with no single all-or-nothing boundary.
- **C (rejected).** Separate reservation records per item. Breaks the one-`reservationId`-per-Booking rule of §3.5.1 and the single atomic hold of §4.3.

### 4. Reservation header status set and lifecycle (R-29)

- **A (chosen).** Closed set: `HELD`, `ALLOCATED`, `SOLD`, `RELEASED`, `CANCELLED`. `HELD` on successful hold; `HELD → ALLOCATED` on `allocate` after a confirmed authorize; `ALLOCATED → SOLD` on `confirmSold` after a confirmed capture; `HELD → RELEASED` on release (expiry, cancel, orphan); `ALLOCATED → RELEASED` after a reliably established capture failure or a successful `VOID` of the authorize (resource returns to `AVAILABLE`); `SOLD → RELEASED` on `returnToSale` (resource `SOLD → AVAILABLE` if sales are open, `SOLD → BLOCKED` if closed, §3.4.3 lines 374–375). `RELEASED` and `CANCELLED` are terminal; the header never leaves them. An early `release` before any hold creates a `CANCELLED` tombstone with no change to seats or counters (§3.4.3 line 380). `reservationId` is single-use: a hold against a header in `RELEASED` or `CANCELLED` is rejected with the domain result `RESERVATION_CANCELLED`, with no state change. Command names used here — `confirmSold`, `returnToSale` — are the Sprint 3 DTO names (task 3.3-02); the spec's `sold`/`confirm` (§7.1 line 1170; §5.3 line 972) denote the same commands.
- **B (rejected).** Header stays `SOLD` after `returnToSale` (resource-only exit). The header then no longer mirrors the resource it was created for, and a second `returnToSale` has no header guard.
- **C (rejected).** A separate domain code for hold-after-`RELEASED`. One single-use rule with one code is enforceable and testable; a second code would need its own spec basis.
- **D (rejected).** Keeping the diagram's open set with `RELEASED`/`CANCELLED` as sinks drawn as `[PROPOSED]`. The diagram must be fixed by this ADR, not left open.

### 5. RS seat field lifecycle and terminal set (R-25, R-26)

- **A (chosen).** No RS seat state is terminal: `AVAILABLE → HELD`/`BLOCKED`, `HELD → ALLOCATED`/`AVAILABLE`, `ALLOCATED → SOLD`/`AVAILABLE`, `SOLD → AVAILABLE`/`BLOCKED`, `BLOCKED → AVAILABLE` (§3.4.3 lines 368–376). The end of a seat's sale is the event sales state (`SALES_CLOSED`), not a seat state. On every transition into `AVAILABLE` (release, `returnToSale`, `ALLOCATED → AVAILABLE` after `VOID`/failed capture) and on `SOLD → BLOCKED`, `reservation_id` and `hold_expires_at` are cleared to null and `version` is incremented; `version` increments on every conditional update and never resets. `hold_expires_at` is set only in `HELD`. Conditional updates guard on current status, `version` and `reservationId` (§3.4.3 line 378).
- **B (rejected).** Treating `SOLD` or `BLOCKED` as sinks. Forbids the refund-driven `returnToSale` exits of §3.4.3.
- **C (rejected).** Keeping a stale `reservation_id` on `AVAILABLE` for audit. A stale owner breaks the "at most one active owner" invariant and the conditional-update guards; audit belongs in `inventory_commands` and the outbox, not in the seat row.
- **D (rejected).** Resetting `version` on return to `AVAILABLE`. A reset re-opens CAS races between a stale holder and a new hold.

### 6. GA whole-quantity movement and quota change (R-27, R-28)

- **A (chosen).** `allocate`, `release`, `confirmSold` and `returnToSale` move the entire quantity `n` fixed at `hold`; the command carries only `reservationId` and reads `n` from the header/items, so a partial move is not expressible. Quota change carries the new absolute `TOTAL_CAPACITY` for one `(eventId, ticketTypeId)` pair; a decrease touches only `AVAILABLE` and is rejected if the new value is below `HELD + ALLOCATED + SOLD + BLOCKED` (§3.4.4.1 line 402); an increase adds to `AVAILABLE`. A new publication version acts as a quota change through the same command — it never re-initializes the counter row; re-initialization happens only at the first publish.
- **B (rejected).** Delta input (`+d`/`-d`). A delta is not idempotency-comparable: a retry after a crash cannot tell whether the delta was already applied, unlike an absolute target.
- **C (rejected).** Partial GA moves (allocate/release part of `n`). The spec fixes one quantity per reservation (§3.4.2 line 356) and full-order refund in MVP (§4.5 line 893); partial moves would break the per-pair invariant accounting.
- **D (rejected).** Republication re-initializing counter rows. It would wipe `HELD`/`ALLOCATED`/`SOLD` accounting for an already-live event.

### 7. Ticket type in Catalog and publish hash (R-13 tail, R-63)

- **A (chosen).** Catalog defines ticket types in a new `catalog.event_ticket_types` table, primary key `(event_id, ticket_type_id)`, with name and description. Inventory stores only the `ticketTypeId` (no cross-schema FK, ADR-001) and creates one `event_inventory` counter row per type at publish. One type is a single row — a special case of the same model. Publish with the same `(eventId, version)` and the same request hash returns the stored result with no duplicate seats or quotas (§3.4.6 line 425); the same key with a different request hash is a conflict domain refusal — no overwrite, no state change.
- **B (rejected).** Ticket type as an attribute of `event_prices`/offer. Conflates quota identity with price versioning; a price change would needlessly redefine the quota key.
- **C (rejected).** Inventory owns the ticket-type definition and Catalog passes an opaque id. Contradicts §3.3: Catalog is the source of publication data.
- **D (rejected).** Different hash overwrites or is silently ignored. Overwrite mutates already-created seats and quotas; ignore hides a changed publication under a reused key. Both contradict §5.5 idempotency.

### 8. Recovery, commit boundaries and retry owners (R-66–R-68, R-73, R-74)

- **A (chosen).** Inventory commit points (each one local transaction including `inventory_commands` and `outbox_events`): `hold`, `allocate`, `confirmSold`, `release` (including sweeper expiry release), `returnToSale`, publish init, quota change, sales close. The `event_sales_state` projection row is written inside the idempotent publish-init transaction, together with seats and quotas; Catalog's `ON_SALE` fix is a separate commit after Inventory confirmation (§4.7 steps 3–4). After a crash between an Inventory commit and the next step, the Booking Workflow resumes from the committed state by re-querying Inventory by `reservationId` and re-issuing only the idempotent next command — it never re-issues `hold` or `allocate` blindly. After a crash between the Inventory publish commit and the Catalog `ON_SALE` fix, the publish initiator (Catalog/organizer path) re-issues the same `(eventId, version)` command; Inventory returns the stored result and no duplicate inventory is created. The sweeper remains the sole owner of TTL expiry release (§3.4.4 lines 386, 388). Payment-side commit boundaries are deferred to ADR-004; Booking Workflow recovery semantics to ADR-010; the expiry/allocate race implementation to ADR-008 (task 3.1-01).
- **B (rejected).** A separate Inventory-side retry worker re-driving purchase steps. Duplicates the Workflow's role and risks a second `allocate`/`capture` attempt from two drivers.
- **C (rejected).** Fixing Payment commit boundaries here. The `SENT`-record and operation-commit questions belong to the payment model (ADR-004); inventing them here would pre-decide that ADR.
- **D (rejected).** Writing `event_sales_state` by a follow-up command after `ON_SALE`. The projection must be durable in the same transaction as the inventory it describes, or a crash leaves seats without a sales-state row.

## Decision

1. **Two models, one state chain.** RS holds seats atomically per `(event_id, seat_id)` with stable order and all-or-nothing rollback; GA holds by conditional counter update per `(eventId, ticketTypeId)`. Both use `AVAILABLE → HELD → ALLOCATED → SOLD` with the compensating transitions of §3.4.3.
2. **Capacity invariants (formulas).**
   - Reserved Seating: for every `(event_id, seat_id)` there is at most one active owner. `AVAILABLE` and `BLOCKED` seats have `reservation_id = null`; `HELD`, `ALLOCATED` and `SOLD` seats have exactly one non-null `reservation_id` matching a header in the same state. No seat is owned by two reservations.
   - General Admission: for every `(event_id, ticket_type_id)` pair, `AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY`, all counters non-negative. `HELD` includes expired-but-unreleased reservations; only a committed release transaction moves quantity between counters (§3.4.6 line 430; §5.5 lines 987–991).
3. **Quantity and units.** RS: seat identity, no `booking_item_units`, one `booking_item` per seat selection. GA: N `PENDING` units per accepted item in the Booking-creation transaction; `EXPIRED`/`CANCELLED` deactivates all units (`DEACTIVATED`) in the same Booking transaction as the status change; deactivated units are never passed to Ticketing. Units are identity, not capacity.
4. **Hold mapping.** One `reservationId` per Booking, one header, one `inventory_reservation_items` row per item, one all-or-nothing transaction. Same ID + same payload returns the stored result; same ID + different payload is a conflict.
5. **Reservation header.** Closed set `HELD`, `ALLOCATED`, `SOLD`, `RELEASED`, `CANCELLED` with the transitions of Option 4; `RELEASED` and `CANCELLED` are terminal. Early release creates a `CANCELLED` tombstone (`reservation_id`, `booking_id` if supplied else null, status, timestamp; `hold_expires_at` null, no items, no seat/counter change). `reservationId` is single-use; hold against `RELEASED`/`CANCELLED` is rejected with `RESERVATION_CANCELLED`. Orphan reservations are released by the Inventory policy to `RELEASED` with `HELD → AVAILABLE`.
6. **RS seat fields.** No terminal seat state. On transition into `AVAILABLE` or `SOLD → BLOCKED`: clear `reservation_id` and `hold_expires_at`, increment `version`; `version` increments on every conditional update and never resets; `hold_expires_at` only in `HELD`.
7. **GA movement and quota.** `allocate`/`release`/`confirmSold`/`returnToSale` move the whole `n` from the header only. Quota change takes an absolute `TOTAL_CAPACITY` for one pair; decrease only from `AVAILABLE`, rejected below `HELD + ALLOCATED + SOLD + BLOCKED`; new publication version is a quota change, never a re-initialization; seat layout is fixed at first publish and republication does not recreate or delete `event_seats` rows.
8. **Ticket type and publish.** `catalog.event_ticket_types` (PK `(event_id, ticket_type_id)`) is the Catalog definition; Inventory holds IDs only and creates one counter row per type. Publish: same key + same hash returns the stored result; same key + different hash is a conflict. `event_sales_state` is written in the publish-init transaction; `ON_SALE` is a separate Catalog commit.
9. **Recovery.** Inventory commit points are the eight commands of Option 8. Retry owner after an Inventory commit is the Booking Workflow (resume by `reservationId`); after a publish commit, the publish initiator re-issues `(eventId, version)`; TTL expiry release is owned solely by the sweeper. Expiry/allocate is won by exactly one conditional transition (§3.4.4 line 390).

## Consequences

Positive: the RS/GA model, unit lifecycle, multi-item hold, header lifecycle and quota semantics are fixed before any Sprint 3 code; the capacity invariants are stated as formulas testable in Testcontainers; publish and quota-change idempotency are unambiguous. Negative: one `reservationId` with an all-or-nothing multi-item hold makes a large multi-type order fail as a whole instead of partially holding — the client retries the whole order; the `event_ticket_types` table is a new Catalog migration that Sprint 3 must add (ADR-001's §6.1 inventory of 9 tables becomes 10). Follow-ups explicitly left open by this ADR: the `PUBLISHING` failure landing and retry budget (R-44, task 1.7-01 — Catalog state, not Inventory); the initiator of an early `release` (R-51, ADR-008); whether `block` is rejected from `ALLOCATED` (R-24, task 3.4-10); Payment commit boundaries (ADR-004, R-67/R-74 payment part); Booking Workflow recovery semantics (ADR-010, R-66); expiry/allocate race implementation (ADR-008, R-73); exact DTO field sets for tombstone and header (task 3.3-02). Status sync of the closed Open Questions in the diagram files is out of this task's file boundary and remains a follow-up after acceptance, as in ADR-001.

## Constraints

- PostgreSQL is the source of truth for inventory; Redis is never authoritative and never a guard against overselling (§3.4; §3.4.5).
- No overselling: at most one active owner per `(event_id, seat_id)`; GA per-pair invariant of Decision 2.
- Unknown payment outcome is not failure: capture `UNKNOWN` keeps the resource `ALLOCATED`; authorize `UNKNOWN` may expire by TTL and a late successful authorize is `VOID`ed (§3.4.4; §5.5).
- Idempotency: every mutating Inventory command uses its stable business ID and request hash; duplicate key + same hash returns the stored result, different hash is a conflict (§5.5; §6.2).
- Module isolation per ADR-001: Inventory owns `inventory.*`, Catalog owns `catalog.*`; references across modules are IDs only, no cross-schema FKs or JOINs; no external HTTP/gRPC/PSP call inside a database transaction.
- Hold TTL is 10 minutes by default with no extension in MVP, owned by the Inventory sweeper (§3.4.4).
- `spring.jpa.hibernate.ddl-auto=validate`, `spring.jpa.open-in-view=false`; schema changes only via versioned expand/contract migrations.

## Migration / Rollback

Greenfield: no production data exists. The first Inventory migrations create `event_seats`, `event_inventory`, `inventory_reservations`, `inventory_reservation_items`, `inventory_commands`, `event_sales_state`, `event_offers` and `outbox_events` per §6.2 (Sprint 3); the Catalog migration adds `event_ticket_types`. All changes use expand/contract: add the new shape, migrate reads/writes, remove the old shape in a separate migration. Rollback of this ADR before acceptance is abandoning the Proposed document; after acceptance, a wrong decision requires a superseding ADR and an expand/contract migration, never a silent rename of a status or counter. `event_inventory_buckets` (§6.2 line 1034) is created only on proven contention, per §3.4.2.

## Verification Tests

To be implemented in Sprint 3 (none exist yet — this task is documentation only), PostgreSQL Testcontainers only, no H2:

- Sprint 3, task 3.4-02 / 3.6-02: GA hold conditional update per pair; per-pair invariant formula asserted after every command; multi-item hold rolls back entirely when one item is short.
- Sprint 3, tasks 3.4-06, 3.4-07: absolute quota change, decrease-only-from-`AVAILABLE`, rejection below `HELD + ALLOCATED + SOLD + BLOCKED`; new publication version does not re-initialize counters.
- Sprint 3, tasks 3.6-03..3.6-06: `allocate`/`release`/`confirmSold`/`returnToSale` move the whole `n` only; partial moves rejected.
- Sprint 3, task 3.1-01 / 3.5-06: expiry vs allocate — exactly one conditional transition wins; sweeper release requires `hold_expires_at <= database_now()`.
- Sprint 3, task 3.3-02: DTO field sets for header, tombstone and seat rows; `DEACTIVATED` unit status; unit deactivation atomic with Booking `EXPIRED`/`CANCELLED`.
- Sprint 3, task 3.4-02: publish — same `(eventId, version)` + same hash returns the stored result; different hash is a conflict; first publish creates seats, quotas and `event_sales_state` in one transaction.
- RS multi-seat hold: stable order, one unavailable seat rolls back the whole hold; return to `AVAILABLE` clears `reservation_id`/`hold_expires_at` and increments `version` monotonically.

## Owner

developer (default owner per template).

## Confirmed Requirements and Temporary Assumptions

Confirmed requirements (spec-fixed, §-cited):

- Two models, one external Booking scenario, different internal availability mechanisms (§1.3 lines 67–73).
- RS atomic hold, stable order, one transaction, all-or-nothing, idempotency key and `reservationId` (§3.4.1 lines 337–344); seat fields and PK `(event_id, seat_id)` (§3.4.1 lines 326–335).
- GA counter per `(eventId, ticketTypeId)`, conditional update, counter update last in the transaction, flush of reservation/command/outbox first (§3.4.2 lines 348, 352); N units per accepted item, units not a capacity counter (§3.4.2 line 354; §4.3 line 854).
- Five states, main chain and compensating transitions (§3.4.3 lines 360–378); release-before-hold tombstone and `RESERVATION_CANCELLED` (§3.4.3 line 380).
- Hold TTL 10 minutes, no extension, sweeper ownership, conditional release and allocate (§3.4.4 lines 384–390).
- Quota change addresses one pair, decrease touches only `AVAILABLE` (§3.4.4.1 line 402); publish idempotent by `(eventId, version)` (§3.4.6 line 425).
- Capacity and idempotency invariants (§5.5 lines 987–995); `event_sales_state` and `inventory_commands` in §6.2; `booking_item_units` uniqueness (§6.3 lines 1056, 1064).
- Publish flow: Catalog sets `PUBLISHING`, Inventory creates inventory in one idempotent operation, Catalog sets `ON_SALE` (§4.7 lines 908–911).
- ADR accepted before dependent behaviour (§16).

Temporary assumptions (decisions of this ADR, pending Accepted; not spec text):

- RS has no `booking_item_units`; one `booking_item` per seat selection; unit deactivation status is `DEACTIVATED` (Option 2).
- One header with per-item rows and a single all-or-nothing transaction for multi-item holds (Option 3).
- Reservation header set, `returnToSale` header exit, single-use `reservationId` with one domain code, tombstone field set, orphan landing in `RELEASED` (Option 4).
- No terminal RS seat state; clearing of `reservation_id`/`hold_expires_at` and monotonic `version` (Option 5).
- Whole-`n` movement only; absolute `TOTAL_CAPACITY` quota change; republication as quota change; seat layout fixed at first publish (Option 6).
- `catalog.event_ticket_types` table; publish different-hash conflict (Option 7).
- Inventory commit points, Booking Workflow and publish-initiator retry owners, `event_sales_state` inside the init transaction (Option 8).
