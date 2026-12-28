<!-- Conventions: living document for Sprint 1 diagram task 1.5-05 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1010-1038; docs/plan/sprints_v2_14.md line 113). Every message cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: release for an unknown reservationId arrives before the lagging hold with the same reservationId, in both the ordered case and the concurrent insert race. The reservation header is generic: Reserved Seating seats and General Admission counters share the tombstone protocol (§3.4.3 line 380). Decisions fixed for this diagram: D1 — one generic flow by reservationId, no seatIds/quantity in the arrows; D2 — four participants, the release initiator is a generic "Release caller" [PROPOSED]; D3 — two mermaid blocks, ordered main line plus a concurrent alt; D4 — both race outcomes are drawn, hold-wins by §3.4.3 line 372 and state-reservation.md rows 4-5; D5 — repeat release returns the stored result, hold retry is forbidden; D6 — two commit boundaries, the Booking one [PROPOSED]. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Sequence Diagram: Release Before Hold

This document implements Sprint 1 task 1.5-05 (docs/plan/superpowers/sprint1_agent_tasks.md lines 1010-1038; docs/plan/sprints_v2_14.md line 113): a `sequenceDiagram` of a `release` arriving before the `hold` with the same `reservationId`, including the concurrent variant serialized by the unique `reservation_id`. Done-when criteria, verbatim: «результат `RESERVATION_CANCELLED` без retry», «Счётчики и места не меняются». The diagram relies on docs/spec/v2_14.md sections §3.4.3 (resource states, release-before-hold protocol), §3.5.1 (durable `reservationId`, `RESERVATION_CANCELLED` handling), §5.3 (command checks and idempotency), §5.5 (no new hold after release), §6.2 (`inventory_reservations`, uniqueness of `reservation_id`) and §11.2 scenario 31. Vocabulary follows docs/architecture/glossary.md; the reservation machine is task 1.4-06 (`state-reservation.md`, rows 2 and 12) and the Booking landing is task 1.4-01 (`state-booking.md` row 3), and this diagram invents no transition those tasks do not already draw.

```mermaid
sequenceDiagram
    participant Caller as Release caller
    participant Workflow as Booking Workflow
    participant Inventory
    participant Booking

    Note over Inventory: Commit boundary 1 — one Inventory transaction, unique reservation_id
    Caller->>Inventory: release — reservationId, unknown
    Inventory->>Inventory: insert tombstone — CANCELLED, no seats or counters change
    Inventory->>Caller: release recorded — CANCELLED tombstone
    Workflow->>Inventory: hold — reservationId, bookingId, idempotency key
    Inventory->>Workflow: RESERVATION_CANCELLED — domain refusal, no reservation created
    Note over Workflow: no retry — RESERVATION_CANCELLED is terminal for this hold
    Workflow->>Booking: CANCELLED — bookingId, mark booking_item_units cancelled
    Booking->>Workflow: CANCELLED — units deactivated, no hold recorded
    Note over Booking: no pay, no authorize, no allocate — the hold never succeeded

    alt repeat release — same reservationId
        Caller->>Inventory: release again — same reservationId
        Inventory->>Caller: stored result — CANCELLED, no new tombstone
    end
```

## Steps — main line

Every arrow in the first mermaid block above has exactly one row here, and vice versa — 9 arrows, plus the closing Booking Note as row 10. The Commit-boundary Note is an annotation on row 1 and the no-retry Note an annotation on row 5, not arrows. The Booking starts in `HOLD_PENDING` with `reservationId` already saved (§3.5.1 line 445); the `hold` call itself is §3.5.1 step 4 (line 447).

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| 1 | Release caller → Inventory | `release` — `reservationId`, unknown | A `release` for a `reservationId` that has no reservation yet; not a no-op | §3.4.3 (line 380) |
| 2 | Inventory → Inventory | insert tombstone — `CANCELLED`, no seats or counters change | One local Inventory transaction inserts the `inventory_reservations` header in status `CANCELLED` only; no seat state and no GA counter moves | §3.4.3 (line 380); §6.2 (line 1038) |
| 3 | Inventory → Release caller | release recorded — `CANCELLED` tombstone | The caller learns the tombstone exists; the `reservationId` is burned | §3.4.3 (line 380); §5.5 (line 993) |
| 4 | Workflow → Inventory | `hold` — `reservationId`, `bookingId`, idempotency key | The lagging `hold` uses the `reservationId` saved before the first Inventory call, unchanged across retries | §3.5.1 (lines 445, 447, 454); §7.1 (line 1170) |
| 5 | Inventory → Workflow | `RESERVATION_CANCELLED` — domain refusal, no reservation created | The `hold` is rejected by the committed tombstone; no `HELD` state, no resource movement | §3.4.3 (line 380); §11.2 scenario 31 (line 1582) |
| 6 | Workflow → Booking | `CANCELLED` — `bookingId`, mark `booking_item_units` cancelled | The Workflow does not retry `hold` and moves Booking from `HOLD_PENDING` straight to `CANCELLED` | §3.5.1 (line 449); `state-booking.md` row 3 |
| 7 | Booking → Workflow | `CANCELLED` — units deactivated, no hold recorded | The order is closed without a hold, price snapshot or payment intent | §3.5.1 (line 449) |
| 8 | Release caller → Inventory | `release` again — same `reservationId` | Repeat of the same idempotent command | §5.3 (line 972); §6.2 (line 1040) |
| 9 | Inventory → Release caller | stored result — `CANCELLED`, no new tombstone | The stored result is returned; exactly one tombstone exists for this `reservationId` | §5.3 (line 972); §6.2 (line 1043) |
| 10 | Booking (Note) | no pay, no authorize, no allocate — the hold never succeeded | No payment, allocation or issuance follows a rejected hold | §3.5.1 (line 449) |

```mermaid
sequenceDiagram
    participant Caller as Release caller
    participant Workflow as Booking Workflow
    participant Inventory

    alt release wins the insert
        Caller->>Inventory: release — reservationId
        Inventory->>Inventory: insert tombstone — CANCELLED, unique reservation_id blocks hold
        Workflow->>Inventory: hold — same reservationId
        Inventory->>Workflow: RESERVATION_CANCELLED — no reservation created
    else hold wins the insert
        Workflow->>Inventory: hold — reservationId, bookingId
        Inventory->>Inventory: insert reservation — HELD, AVAILABLE to HELD
        Caller->>Inventory: release — same reservationId
        Inventory->>Caller: released — HELD to AVAILABLE, normal release
    end
```

## Steps — concurrent variant

Every arrow in the second mermaid block has exactly one row here, and vice versa — 8 arrows, no Note rows. Both commands first insert or block the reservation record under the unique `reservation_id`; the loser reads the committed state and applies the guard (§3.4.3 line 380).

| # | From → To | Message | Effect | Spec evidence |
|---|---|---|---|---|
| C1 | Release caller → Inventory | `release` — `reservationId` | The release reaches the insert first | §3.4.3 (line 380) |
| C2 | Inventory → Inventory | insert tombstone — `CANCELLED`, unique `reservation_id` blocks hold | The unique constraint serializes the race; the tombstone commits first | §3.4.3 (line 380); §6.2 (line 1043) |
| C3 | Workflow → Inventory | `hold` — same `reservationId` | The lagging `hold` loses the insert race | §3.4.3 (line 380) |
| C4 | Inventory → Workflow | `RESERVATION_CANCELLED` — no reservation created | Same domain refusal as row 5 of the main line; Booking → `CANCELLED`, no retry | §3.4.3 (line 380); §3.5.1 (line 449) |
| C5 | Workflow → Inventory | `hold` — `reservationId`, `bookingId` | The `hold` reaches the insert first | §3.4.3 (line 380) |
| C6 | Inventory → Inventory | insert reservation — `HELD`, `AVAILABLE` to `HELD` | A normal hold commits: one reservation, one resource movement | §3.4.3 (lines 368, 378); §7.1 (line 1170) |
| C7 | Release caller → Inventory | `release` — same `reservationId` | The release loses the insert race and reads the committed `HELD` state | §3.4.3 (line 380) |
| C8 | Inventory → Release caller | released — `HELD` to `AVAILABLE`, normal release | The release applies the ordinary `HELD → AVAILABLE` guard, not the tombstone path | §3.4.3 (line 372); `state-reservation.md` rows 4-5 |

## Operation IDs

| ID | Created by / when | Scope | Repeat behaviour | Status |
|---|---|---|---|---|
| `bookingId` | Booking, in the `HOLD_PENDING` transaction before any Inventory call | One order | Unchanged for the whole flow; a rejected hold does not create a second order | [SPECIFIED] §3.5.1 (line 445) |
| `reservationId` | Booking, before the first Inventory call; unchanged across retries | One Inventory reservation, keyed by unique `reservation_id` | First command to insert wins; a later `hold` after a tombstone is rejected `RESERVATION_CANCELLED`, never retried | [SPECIFIED] §3.5.1 (lines 445, 454); §6.2 (line 1043) |
| hold / release idempotency key | Caller of the Inventory command, with `reservationId` and `bookingId` | One Inventory command (`inventory_commands`) | Same key + payload returns the stored result; different payload is a conflict | [SPECIFIED] §5.3 (line 972); §6.2 (line 1040); §5.5 (line 995) |

## Commit boundaries

There are exactly two durable commit points in this diagram:

1. **Inventory tombstone (row 2, and C2/C6)** — one local Inventory transaction inserts the `inventory_reservations` header under the unique `reservation_id` constraint (§3.4.3 line 380, §6.2 line 1043). For the tombstone the transaction writes no seat state and no counter: if it rolls back, no tombstone exists and the `hold` may still succeed; if it commits, the `reservationId` is burned. The hold-wins insert (C6) is the same boundary with a `HELD` insert and one `AVAILABLE → HELD` movement, under the conditional-update guard of §3.4.3 line 378.
2. **Booking `CANCELLED` (row 6)** — Booking moves from `HOLD_PENDING` to `CANCELLED` and marks `booking_item_units` cancelled (§3.5.1 line 449). Whether the status change and the unit deactivation commit in one transaction is [PROPOSED] — the spec fixes the pairing, not the atomicity. Gate: ADR-002 (task 1.6-02), task 3.6-08.

No external call happens inside a transaction: the `hold` and `release` are typed application-interface calls (§7.1 line 1170), and no PSP, Payment or Workflow Signal appears in this flow.

## Invariant

In the release-wins order (main line rows 1-5 and concurrent rows C1-C4) seats and counters do not change at all: the only durable effect is one `CANCELLED` tombstone, so the GA capacity sum and the Reserved Seating ownership rule are untouched (§3.4.3 line 380). In the hold-wins order the resource moves `AVAILABLE → HELD` and then back `HELD → AVAILABLE` (C6, C8), exactly one movement each way (§3.4.3 lines 368, 372). After either order, no new `hold` with this `reservationId` is possible (§5.5 line 993), and the only Booking landing from `HOLD_PENDING` on this refusal is `CANCELLED` without retry (§3.5.1 line 449).

## Notes

- **Generic caller, not a named sweeper.** The spec names no initiator for a `release` against an unknown `reservationId`; the diagram uses a generic `Release caller` (decision D2, Open Question 1). The expiry sweeper is drawn in task 1.5-06, not here.
- **No `HOLD_ACTIVE`.** The hold status is `HELD` (risks.md R-11, resolved). The tombstone status is the reservation-level `CANCELLED` of `state-reservation.md` row 2, not a resource state.
- **Other refusals are different.** Only `RESERVATION_CANCELLED` forbids retry; other domain refusals and unknown hold results are retried or clarified by `reservationId` (§3.5.1 line 449, `state-booking.md` row 23).
- **Out of scope here, by design:** Fraud Check before `hold` (1.5-01), pay/authorize/allocate (1.5-01), expiry vs allocate race (1.5-06), unknown authorize/capture (1.5-07, 1.5-08), cancel arbitration (1.5-11).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Inventory tombstone — `inventory_reservations` header `CANCELLED`, no seat/counter change (release wins) | After tombstone commit, before `hold` | Booking Workflow | `hold` with the same `reservationId` is rejected `RESERVATION_CANCELLED`; no retry — Booking → `CANCELLED` (§3.4.3 line 380; §3.5.1 line 449) | Unique `reservation_id`; first insert wins | Seats/counters unchanged (§11.2 scenario 31) |
| 2 | Inventory `hold` insert — `HELD`, `AVAILABLE → HELD` (hold wins, C6) | After hold commit, before `release` | Release caller | `release` reads the committed `HELD` state and applies the ordinary `HELD → AVAILABLE` guard (§3.4.3 line 372) | Conditional guard on status + `reservationId` | Exactly one movement each way |
| 3 | Normal `release` — `HELD → AVAILABLE` (hold-wins order, C8) | After release commit | Release caller | Repeat `release` returns the stored result; no second tombstone (§5.3 line 972; §6.2 line 1043) | Same idempotency key + payload | No new `hold` with this `reservationId` (§5.5 line 993) |
| 4 | Booking `CANCELLED` + unit deactivation (row 6) | After `RESERVATION_CANCELLED` refusal, before commit | Booking Workflow | Re-applies `CANCELLED` on the same `bookingId`; no hold retry (§3.5.1 line 449) | Same `bookingId` | `HOLD_PENDING → CANCELLED` only, no pay/authorize/allocate |
| — | Transaction rolls back (no commit) | Before any commit | Caller / Workflow | No tombstone and no reservation exist; the first command to insert wins the race again (§3.4.3 line 380) | Unique `reservation_id` serializes the race | No partial insert |

Atomicity of Booking `CANCELLED` + unit deactivation is [PROPOSED] (Open Question 3); recovery assumes the pair is re-applied together on the same `bookingId`.

## Open Questions

1. **Initiator of an early `release` (risks.md R-51, new).** §3.4.3 (line 380) fixes the tombstone protocol but names no caller for a `release` against a `reservationId` that has no reservation yet — sweeper, Workflow compensation path, cancel path or another caller. Drawn as a generic `Release caller` [PROPOSED]. Gate: ADR-008 (task 3.1-01).
2. **Tombstone fields.** Which fields an early-release `CANCELLED` record carries (`booking_id`, `hold_expires_at`, quantity) is not fixed; this diagram draws the tombstone as `reservationId` + status + timestamp only. Cross-reference: `state-reservation.md` Open Question 4, risks.md R-29. Gate: ADR-002 (task 1.6-02), task 3.3-02.
3. **Atomicity of Booking `CANCELLED` + unit deactivation.** Row 6 pairs the status change with marking `booking_item_units` cancelled (§3.5.1 line 449) but the spec does not fix one-transaction atomicity; drawn as one commit boundary [PROPOSED]. Doc-local: the unit deactivation vocabulary itself is risks.md R-46. Gate: ADR-002 (task 1.6-02), task 3.6-08.
4. **Replenishment rule (restated from sibling convention).** New ambiguities found by later tasks are appended to this section, each with a named gate; project-level risks and deviations are registered in `docs/architecture/risks.md`.
