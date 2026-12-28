# Sequence Diagram: Publish event with repeated command — no duplicate inventory

<!-- Conventions: participant labels use plain words only (no brackets); participant
     short names are lowercase domain terms. Arrow labels are the operation/result
     on the wire. `Note` rows are shown in the Steps table as "Note: ..."; they do
     not count as arrows. This document is design-only: no code is written here.
     Sources: docs/spec/v2_14.md §3.3, §3.4.6, §4.7, §6.1, §6.2, §7.1, §3.13,
     §11.2 scenario 16; docs/diagrams/state-event.md rows 2-3.
     Participants: Organizer, API, Catalog, Inventory. No Temporal Workflow,
     Dispatcher, outbox, relay or Kafka is drawn: §4.7 fixes a direct
     Catalog to Inventory command and §7.1 fixes the caller as Catalog. -->

## Introduction

Sprint 1, task 1.5-13. Draws publication of one event from `DRAFT` to
`ON_SALE`: Catalog sets `PUBLISHING`, sends one idempotent init command
keyed by `(eventId, version)` to Inventory, and sets `ON_SALE` only after
Inventory confirms. The failure drawn is the one the brief fixes: the
failure happens **after** Inventory has committed the creation but
**before** the confirmation reaches Catalog. Catalog stays in
`PUBLISHING`, repeats the same command with the same key and the same
request hash, and Inventory returns the stored result instead of
creating a second copy of the seats or quotas.

**Done when:** the repeat does not duplicate inventory; `ON_SALE` is set
only after Inventory confirmation; the failure-after-creation repeat is
drawn; every `[PROPOSED]` decision carries a gate; new open questions
and risks are recorded (see Open Questions).

## Preconditions

The event is in `DRAFT` and the organizer owns it. Publication is a
Catalog function (§3.3 line 290) and editing an event checks the owner's
right (§3.3 line 293). Catalog is the source for publication data; the
dynamic availability is requested from Inventory (§3.3 line 302).
`event_sales_state` is a versioned projection of Catalog owned by
Inventory (§6.2 line 1035; `docs/architecture/ownership.md` row 12).

```mermaid
sequenceDiagram
    participant Organizer
    participant API
    participant Catalog
    participant Inv as Inventory
    Note over Organizer,Inv: Precondition: event in DRAFT, organizer owns the event (spec section 3.3, 4.7)
    Organizer->>API: publish event — organizer owns the event
    API->>Catalog: publish command — REST adapter to Catalog
    Note over Catalog: Catalog sets PUBLISHING before calling Inventory (spec section 4.7)
    Catalog->>Inv: publish init — seat scheme, per-type quotas, offer, key (eventId, version)
    Inv->>Inv: create inventory in one idempotent operation — seats, GA counters per (eventId, ticketTypeId), event_offers, event_sales_state version, record in inventory_commands
    alt failure after creation, before confirmation
        Note over Catalog,Inv: Failure after Inventory commit, before confirmation reaches Catalog — Catalog stays PUBLISHING, no rollback
        Catalog->>Inv: repeat publish init — same (eventId, version), same request hash
        Inv-->>Catalog: stored result — no duplicate seats or quotas
    else confirmation
        Inv-->>Catalog: confirmation — inventory created
    end
    Note over Catalog: Catalog sets ON_SALE only after confirmation (spec section 3.3, 4.7)
    Catalog-->>API: publish confirmed — ON_SALE
    API-->>Organizer: publish confirmed — ON_SALE
```

### Steps

1. Note: Precondition: event in DRAFT, organizer owns the event (spec section 3.3, 4.7)
2. Organizer->>API: publish event — organizer owns the event
3. API->>Catalog: publish command — REST adapter to Catalog
4. Note: Catalog sets PUBLISHING before calling Inventory (spec section 4.7)
5. Catalog->>Inv: publish init — seat scheme, per-type quotas, offer, key (eventId, version)
6. Inv->>Inv: create inventory in one idempotent operation — seats, GA counters per (eventId, ticketTypeId), event_offers, event_sales_state version, record in inventory_commands
7. Note: Failure after Inventory commit, before confirmation reaches Catalog — Catalog stays PUBLISHING, no rollback
8. Catalog->>Inv: repeat publish init — same (eventId, version), same request hash
9. Inv-->>Catalog: stored result — no duplicate seats or quotas
10. Inv-->>Catalog: confirmation — inventory created
11. Note: Catalog sets ON_SALE only after confirmation (spec section 3.3, 4.7)
12. Catalog-->>API: publish confirmed — ON_SALE
13. API-->>Organizer: publish confirmed — ON_SALE

## Operation IDs

Every arrow that changes inventory or publication state carries its own
stable key. A repeat with the same key and the same request hash returns
the stored result; the key is the deduplication identity for this
command (§3.4.6 line 425; §6.2 line 1040).

| Operation | Business ID | Notes |
|---|---|---|
| Publish command | `(eventId, version)` + request hash | Set by Catalog, sent to Inventory; no `bookingId`, `reservationId` or `paymentId` is involved |
| Inventory init | `(eventId, version)` | One idempotent operation; `inventory_commands` stores idempotency, request hash and result (§6.2 line 1040) |
| Confirmation | `(eventId, version)` | Same key as the init; `ON_SALE` follows only this confirmation |
| Repeat | `(eventId, version)` + same request hash | Returns the stored result; creates no second `event_seats` row and no second `event_inventory` counter |

## Commit boundaries

1. **Catalog `PUBLISHING`** — Catalog sets `PUBLISHING` before calling
   Inventory (§4.7 line 908). No Inventory state changes in this step.
2. **Inventory one idempotent operation** — Inventory creates the
   seats, one GA counter row per `(eventId, ticketTypeId)`, the
   `event_offers` version and the `event_sales_state` version, and
   records the command in `inventory_commands`, in one operation
   (§4.7 line 910; §3.4.6 line 425; §6.2 lines 1033–1040). Whether
   `event_sales_state` is updated inside this operation or by a
   follow-up command after `ON_SALE` is `[PROPOSED]` — Open Questions 3.
3. **Catalog `ON_SALE`** — Catalog sets `ON_SALE` only after the
   confirmation (§3.3 line 300; §4.7 line 911). There is no other
   incoming path to `ON_SALE`.
4. **Failure boundary** — a failure between boundary 2 and boundary 3
   leaves Catalog in `PUBLISHING` and the created inventory intact.
   The repeat is the same command with the same key and the same
   request hash, so Inventory returns the stored result (§4.7 line 911;
   §3.4.6 line 425). No `PUBLISHING → DRAFT` or `PUBLISHING → CANCELLED`
   exit is drawn.

## Invariants

- Exactly one inventory is created per `(eventId, version)`: a repeat
  with the same key and the same request hash returns the stored result
  and duplicates no seats or quotas (§3.4.6 line 425; §11.2 scenario 16).
- `ON_SALE` is reachable only after an Inventory confirmation (§3.3
  line 300; §4.7 lines 910–911).
- A failure after creation leaves the event in `PUBLISHING` and the
  created inventory intact; the repeat is safe and creates nothing
  second time (§4.7 line 911).
- GA counters are per `(eventId, ticketTypeId)`: creation sets
  `AVAILABLE = TOTAL_CAPACITY` and the other counters to zero, so the
  capacity invariant holds per pair from the first row (§3.4.6 line 430;
  §6.2 line 1033).
- Catalog writes only its own `events` record; Inventory owns
  `event_seats`, `event_inventory`, `event_offers`,
  `event_sales_state` and `inventory_commands` (§6.1 line 1019;
  §6.2 lines 1033–1040).
- A publication stuck in `PUBLISHING` does not open sales: alert at
  5 min, manual queue at 30 min (§3.13 line 803).

## Mapping

| Part | `state-event.md` | Spec |
|---|---|---|
| `DRAFT → PUBLISHING` | Row 2 | §4.7 line 908; §3.3 line 293 |
| `PUBLISHING → ON_SALE` | Row 3 | §4.7 lines 909–911; §3.4.6 line 425; §3.3 line 300 |
| Repeat without duplicate | Row 3 note | §3.4.6 line 425; §11.2 scenario 16, line 1567 |
| Caller `Catalog → Inventory` | Row 3 | §7.1 line 1173 |

Predecessor: 1.4-10 (`state-event.md`). Successor: 1.5-14
(`seq-event-cancel.md`).

## Notes

- **One generic flow for Reserved Seating and General Admission.** The
  seat scheme and the per-type quotas travel in one payload, so the
  same `(eventId, version)` key deduplicates both. A single ticket
  type is the special case of the per-pair model (§3.4.6 lines 425,
  427).
- **Prices.** A new price creates a new version of the offer; an
  already created hold keeps its version (§3.4.6 line 426). This
  diagram publishes one offer version; repricing is a separate command
  and is not drawn.
- **No Workflow, Dispatcher, outbox or Kafka.** Publication is a
  synchronous typed `Catalog → Inventory` command (§7.1 line 1173);
  the only durable record of the repeat is `inventory_commands`
  (§6.2 line 1040).
- **No code is written here;** this document is a design input for
  ADR-002 (task 1.6-02) and the Catalog OpenAPI draft (task 1.7-01).

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Catalog `PUBLISHING` — set before calling Inventory (§4.7 line 908) | After `PUBLISHING`, before the Inventory operation | Catalog caller | Re-issues the publish command with the same key; `PUBLISHING` is the retryable state, no Inventory state exists yet (§4.7 line 908) | Same idempotency key + request hash | No Inventory state before `PUBLISHING` |
| 2 | Inventory one idempotent operation — seats, GA counter rows, `event_offers` version, `event_sales_state` version, `inventory_commands` record (§4.7 line 910; §3.4.6 line 425) | After the operation commits, before Catalog `ON_SALE` | Catalog caller | Repeats the same command with the same key and same request hash; Inventory returns the stored result (§4.7 line 911) | Same key + same hash → stored result; different hash → conflict (R-63) | One inventory per `(eventId, version)` (§11.2 scenario 16) |
| 3 | Catalog `ON_SALE` — only after confirmation (§3.3 line 300; §4.7 line 911) | After commit | — (terminal) | Status read re-reads `ON_SALE`; there is no other incoming path to `ON_SALE` (§4.7 line 911) | Guard: Inventory confirmation present | `ON_SALE` only after Inventory is durable |
| 4 | Failure boundary — failure between 2 and 3 leaves Catalog `PUBLISHING` and inventory intact (§4.7 line 911) | Between Inventory commit and `ON_SALE` | Catalog caller | Same repeat as row 2: stored result, then `ON_SALE` (§4.7 line 911) | Same key + same hash | No `PUBLISHING → DRAFT` / `PUBLISHING → CANCELLED` exit |
| — | Transaction rolls back (no commit) | Before any commit | Catalog caller | No `PUBLISHING` / inventory row exists; the publish command is retried from the start | Same key | No half-created inventory |

Who re-issues the publish command after a crash between the Inventory commit and `ON_SALE` is not fixed — Open Question 2, risks.md R-68. Whether `event_sales_state` updates inside the Inventory operation or by a follow-up command after `ON_SALE` is [PROPOSED] (Open Question 3).

## Open Questions

1. **HTTP contract for publish.** §4.7 names the organizer and the
   Catalog steps but no endpoint, HTTP status, `Idempotency-Key`
   header or ownership check on the wire. Drawn as `Organizer → API →
   Catalog` with no status fixed. Gate: task 1.7-01.
2. **Same `(eventId, version)`, different payload.** §3.4.6 fixes
   deduplication by the key but not whether a repeat with a different
   request hash is a conflict or an overwrite. Drawn: only the
   same-hash repeat returns the stored result. Gate: task 1.7-01,
   ADR-002 (task 1.6-02). Recorded as R-63.
3. **`event_sales_state` timing.** Whether the projection version is
   written inside the idempotent init operation or by a follow-up
   command after `ON_SALE` is not fixed. Drawn inside the init
   operation as `[PROPOSED]`. Gate: ADR-002 (task 1.6-02).
4. **Republication version.** Whether republication reuses or
   increments the `(eventId, version)` key is not fixed; this diagram
   draws only the same-version repeat. Gate: task 1.7-01. Re-confirmed
   from `state-event.md` Open Question 2 — recorded as R-42.
5. **Retry budget and deadline for a stuck `PUBLISHING`.** The
   landing is drawn (stay in `PUBLISHING`, repeat safely, no exit),
   but §4.7 line 911 and §3.13 line 803 fix only the alert thresholds
   (5 min / 30 min), not a retry budget or a deadline. Gate: task
   1.7-01, ADR-002 (task 1.6-02). Re-confirmed from `state-event.md`
   Open Question 4 — recorded as R-44.
6. **New version: re-initialise or quota change.** Whether a new
   publication version re-initialises the counter row or acts as a
   quota change is not fixed; this diagram draws only the same-version
   repeat. Gate: ADR-002 (task 1.6-02). Re-confirmed from
   `state-inventory-ga.md` Open Question 2 — recorded as R-28.

## Traceability

| Task | Item |
|---|---|
| 1.5-13 | Publish with repeated command, no duplicate inventory |
| 1.4-10 | Event state machine, rows 2–3 (`state-event.md`) |
| 1.7-01 | Catalog OpenAPI draft: publish contract |
| 1.6-02 | ADR-002: Reserved Seating and GA, quantity/unit model |
| 1.5-16 | Recovery table for this diagram after each commit |
