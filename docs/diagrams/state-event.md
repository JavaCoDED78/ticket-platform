<!-- Conventions: living document for Sprint 1 diagram task 1.4-10 (docs/plan/superpowers/sprint1_agent_tasks.md lines 846-877). Every state and transition cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: the Catalog `events` record only — one event's publication and sales lifecycle (§3.3 line 300, §6.1 line 1019). The Inventory mirror `event_sales_state` (§6.2 line 1035) is a versioned projection of Catalog (docs/architecture/ownership.md table row 12, §2.2 line 132), not a second machine, so it appears here only as a guard/effect. Seat/GA states, reservations, Booking, Payment and Ticket machines are deliberately not drawn. The open question of the task (cancel from SALES_CLOSED, unpublish target) was decided by the developer on acceptance of the plan and explicitly re-accepted on 2026-12-29 (section 1.4 re-audit): cancellation from ON_SALE only via SALES_CLOSED, unpublish returns to DRAFT after sales are closed, CANCELLED is set immediately and terminal — all three recorded below as [PROPOSED] pending the gates named in Open Questions. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Event State Diagram

This document implements Sprint 1 task 1.4-10 (docs/plan/superpowers/sprint1_agent_tasks.md lines 846-877; docs/plan/sprints_v2_14.md line 103): a `stateDiagram-v2` of one Event for publication and sales — `DRAFT → PUBLISHING → ON_SALE → SALES_CLOSED` / `CANCELLED` — with the initiator and condition of every transition. Done-when criteria, verbatim: «переходы и инициаторы указаны», «ON_SALE достижим только после подтверждения Inventory». The diagram relies on docs/spec/v2_14.md sections §3.3 (Catalog responsibility, sales states, publish/unpublish), §3.4.4.1 and §3.4.6 (sales close, idempotent publication init), §4.7 (publication), §4.8 (event cancellation), §6.1 (Catalog tables), §6.2 (Inventory `event_sales_state` projection), §7.1 (Catalog → Inventory) and §11.2 (scenarios 16, 17, 29). The publication sequence with a repeated command is drawn in task 1.5-13 and the cancellation-with-resume sequence in task 1.5-14.

```mermaid
stateDiagram-v2
    direction LR

    [*] --> DRAFT : create - organizer CRUD

    DRAFT --> PUBLISHING : publish - organizer, owns the event
    DRAFT --> CANCELLED : cancel draft - no inventory, no sales

    PUBLISHING --> ON_SALE : Inventory confirmation - idempotent init by (eventId, version)

    ON_SALE --> SALES_CLOSED : close sales - atomic event_sales_state change

    SALES_CLOSED --> CANCELLED : cancel event - Catalog fixes cancellation
    SALES_CLOSED --> DRAFT : unpublish - sales already closed

    CANCELLED --> [*]

    classDef terminal fill:#fce8e6,stroke:#c5221f,color:#5c0f0e
    class CANCELLED terminal
```

## States

All five rows are the §3.3 line 300 list. There is no §5.x status list for Event, and the spec enumerates no terminal set: `CANCELLED` is drawn terminal as [PROPOSED] (Open Questions 1) — the accepted working model sets it immediately when Catalog fixes the cancellation (§4.8 line 915), with the per-order compensation units running afterwards. `SALES_CLOSED` is deliberately not terminal: it has two exits (cancel, unpublish). `PUBLISHING` is not terminal either — a stuck publication is an alert case, not a state exit (§3.13 line 803).

| Status | Meaning | Terminal | Spec evidence |
| --- | --- | --- | --- |
| `DRAFT` | Event created, not published; editable by its organizer | No | §3.3 (lines 286, 293, 300) |
| `PUBLISHING` | Publication command sent; Inventory is initialising seats, quotas and offers; `ON_SALE` is not yet set | No | §4.7 (lines 908-911); §3.3 (line 300) |
| `ON_SALE` | Publication confirmed by Inventory; sales open | No | §3.3 (line 300); §4.7 (lines 910-911) |
| `SALES_CLOSED` | Sales closed: new hold/allocate rejected; the only way back is cancel or unpublish | No | §3.4.4.1 (line 400); §3.3 (line 300) |
| `CANCELLED` | Cancellation fixed by Catalog; compensation runs per order afterwards | Yes [PROPOSED] | §4.8 (lines 915, 917); terminality [PROPOSED] — Open Questions 1 |

## Transitions

Every arrow in the mermaid block above has exactly one row here, and vice versa — 7 transitions plus 1 terminal `[*]` end. Row 3 records the done-when criterion «ON_SALE достижим только после подтверждения Inventory»: there is no other incoming arrow to `ON_SALE`.

| # | From | To | Event / command | Guard | Initiator | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `[*]` | `DRAFT` | Create event (CRUD) | Organizer creates and owns the event; later edits check the owner's right (§3.3 line 293) | Organizer → REST adapter → Catalog (§7.1 line 1165) | [SPECIFIED] §3.3 (lines 286, 293, 300) |
| 2 | `DRAFT` | `PUBLISHING` | Publish command | Organizer owns the event (§3.3 line 293); Catalog sets `PUBLISHING` before calling Inventory (§4.7 line 908) | Organizer → Catalog | [SPECIFIED] §4.7 (line 908); §3.3 (line 293) |
| 3 | `PUBLISHING` | `ON_SALE` | Inventory confirmation | Catalog passes seat scheme, per-type quotas and offer with key `(eventId, version)`; Inventory creates inventory in one idempotent operation and confirms (§4.7 lines 909-911; §3.4.6 line 425); `ON_SALE` is set only after that confirmation (§3.3 line 300) | Catalog → Inventory (§7.1 line 1173), then Catalog on confirmation | [SPECIFIED] §3.3 (line 300); §4.7 (lines 909-911); §3.4.6 (line 425) |
| 4 | `ON_SALE` | `SALES_CLOSED` | Close-sales command | The command first atomically changes `event_sales_state`; only after that do new hold/allocate get rejected (§3.4.4.1 line 400; §3.4.6 line 428). Active `HELD` are released by separate idempotent commands; `ALLOCATED` is not released automatically on an unknown payment result | Catalog → Inventory (§7.1 line 1173); issuer (organizer vs admin/operations) [PROPOSED] — Open Questions 3 | [SPECIFIED] basis §3.4.4.1 (line 400); §3.4.6 (line 428); initiator [PROPOSED] — Open Questions 3 |
| 5 | `SALES_CLOSED` | `CANCELLED` | Cancel event | Sales already closed (row 4); Catalog fixes the cancellation (§4.8 line 915); `CANCELLED` is set immediately, terminally [PROPOSED], and the per-order compensation units run afterwards (§4.8 lines 917, 919) | Catalog (§4.8 line 915); issuer (organizer vs admin/operations) [PROPOSED] — Open Questions 3 | [PROPOSED] — basis §4.8 (lines 915, 917); timing/terminality and initiator — Open Questions 1, 3 |
| 6 | `SALES_CLOSED` | `DRAFT` | Unpublish («снятие с публикации») | Sales already closed — preliminary closure is the guard; a direct `ON_SALE → DRAFT` is forbidden (see Forbidden transitions). Republish restarts the full `DRAFT → PUBLISHING → ON_SALE` path; the publication version on republish is [PROPOSED] | Organizer → Catalog [PROPOSED] — Open Questions 2 | [PROPOSED] — basis §3.3 (line 290, unpublish function; line 300, state list); guard and version — Open Questions 2 |
| 7 | `DRAFT` | `CANCELLED` | Cancel draft | No inventory has been published and no sales exist, so no sales close is needed (contrast row 5) | Organizer → Catalog [PROPOSED] | [PROPOSED] — basis §3.3 (line 300); no spec text names a draft cancellation — Open Questions 1 |

Row 3 is the only entry into `ON_SALE`; a repeat of the publish command with the same `(eventId, version)` returns the stored result and duplicates no seats or quotas (§3.4.6 line 425; §11.2 scenario 16, line 1567). Row 4's guard is the same one the seat and GA diagrams use: sales close is a guard on `event_sales_state`, not a seat/counter state (state-inventory-rs.md, state-inventory-ga.md).

## Publication (rows 2–3)

Catalog sets `PUBLISHING` first, then sends one idempotent command keyed by `(eventId, version)`; `ON_SALE` follows only the Inventory confirmation (§4.7 lines 908-911). A failure after inventory creation leaves the event in `PUBLISHING` and the command is safely repeated — no arrow leaves `PUBLISHING` on failure (see Forbidden transitions). A publication stuck in `PUBLISHING` is an alert case: 5 min to alert, 30 min to the manual queue, sales do not open (§3.13 line 803). Catalog is not the source of truth for free availability — dynamic availability is requested from Inventory (§3.3 line 302); the Catalog `events` record holds the publication data, `inventory.event_sales_state` is its versioned projection (§6.2 line 1035; docs/architecture/ownership.md table row 12).

## Cancellation (rows 4–5, 7)

Cancellation from `ON_SALE` goes only through `SALES_CLOSED` (row 4 then row 5): Catalog fixes the cancellation, Inventory atomically closes sales and forbids new hold/allocate, current `HELD` go to a safe release, and unfinished authorize/capture are brought to a reliable state — an unknown capture keeps the resource `ALLOCATED`/unavailable until reconciliation (§4.8 lines 915-916). Then each order is one independent compensation unit: unused tickets are annulled before the refund, mass refunds run with a PSP parallelism limit, and used tickets follow the approved policy (§4.8 line 917). The process resumes after a failure without repeated refunds (§4.8 line 919; §11.2 scenarios 17, line 1568, and 29, line 1580). `CANCELLED` is drawn terminal and set at fixation (row 5) as the accepted [PROPOSED] model — whether it should wait for all compensation units is Open Questions 1. A draft cancel (row 7) needs none of this: nothing was published.

## Forbidden transitions

Drawn as explicit non-transitions — no arrow, no row:

- `DRAFT → ON_SALE` and `SALES_CLOSED → ON_SALE`. Publication always goes through `PUBLISHING` with an Inventory confirmation (§4.7; §3.3 line 300).
- `ON_SALE → CANCELLED` directly. Cancellation from `ON_SALE` requires the sales close first (rows 4-5; §4.8 line 915).
- `ON_SALE → DRAFT` directly. Unpublish is allowed only from `SALES_CLOSED`, after sales are closed (row 6).
- `PUBLISHING → DRAFT` on failure and `PUBLISHING → CANCELLED`. A failed publish is retried safely from `PUBLISHING` (§4.7 line 911); a stuck publication escalates by alert, not by a state regression (§3.13 line 803). Whether a `PUBLISHING` event can be cancelled at all is Open Questions 4.
- `CANCELLED → *`. Terminal as [PROPOSED] (Open Questions 1); a cancelled event is not re-published — a new event is created.
- Setting `ON_SALE` without an Inventory confirmation, or duplicating inventory on a repeated publish command with the same `(eventId, version)` (§3.3 line 300; §3.4.6 line 425).
- A Catalog-side status change that Inventory does not know: `event_sales_state` is the projection of the Catalog status, updated by the Catalog → Inventory command (§7.1 line 1173), never by direct cross-schema writes.

## Notes

- **One record, one event.** The diagram is the `events` row in the Catalog schema (§6.1 line 1019); `venues`, seating catalog and `event_prices` describe the event but carry no sales state.
- **Catalog is the source; `event_sales_state` is the guard.** The sales-close command changes `event_sales_state` atomically and only then rejects new hold/allocate (§3.4.4.1 line 400); the Event status drawn here and the projection move together through the Catalog → Inventory command.
- **Repeats draw no self-loops.** A repeated publish returns the stored result by `(eventId, version)` (§3.4.6 line 425); a repeated cancel-event run creates no repeated refunds (§11.2 scenario 29, line 1580).
- **Out of scope here, by design:** seat/GA/reservation states (tasks 1.4-04…1.4-06), Booking/Payment/Ticket machines (tasks 1.4-01…1.4-03, 1.4-07…1.4-09), the publish and cancel sequences (tasks 1.5-13, 1.5-14) and the Catalog OpenAPI draft (task 1.7-01).

## Open Questions

1. **Terminal set and the moment `CANCELLED` is set (risks.md R-41).** `CANCELLED` is drawn terminal and set immediately at fixation (rows 5, 7) as the accepted [PROPOSED] model; §4.8 line 915 says Catalog "fixes" the cancellation first, but no text fixes whether `CANCELLED` waits for all compensation units (§4.8 lines 917-919) or whether a draft cancellation exists at all. Gate: tasks 1.5-14, 1.7-01.
2. **Unpublish guard and republication version (risks.md R-42).** Row 6 requires sales to be closed, but §3.3 line 290 names unpublish without a guard: whether outstanding `HELD`/`ALLOCATED` must be settled first and whether republication reuses or increments the `(eventId, version)` key are not fixed. Gate: tasks 1.5-13, 1.7-01.
3. **Initiators of `SALES_CLOSED` and `CANCELLED` (risks.md R-43).** §4.7 names the organizer for publication and §4.8 names Catalog for cancellation, but neither fixes whether the sales-close and cancel commands come from the organizer or from admin/operations; §3.3 line 293 fixes only the ownership check for editing. Rows 4-6 are [PROPOSED] on the initiator. Gate: task 1.7-01.
4. **`PUBLISHING` failure landing (risks.md R-44).** §4.7 line 911 fixes only that the command is safely repeated; no text names a `PUBLISHING → DRAFT` or `PUBLISHING → CANCELLED` exit, a retry budget, or a deadline, beyond the §3.13 line 803 alert (5 min / 30 min). No such arrow is drawn. Gate: task 1.5-13.
