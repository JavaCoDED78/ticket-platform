# Changelog

Notable changes to the Technical Specification ([`docs/spec/v2_14.md`](docs/spec/v2_14.md)).

## v2.14 — current project edition for implementation (revised MVP architecture)

Version 2.14 develops the base Modular Monolith MVP principles formulated since v2.0 in the following areas:

1. PostgreSQL is the authoritative store for inventory and financial state; Redis is never the single source of truth for sold or reserved tickets.
2. The temporary ticket hold (`HELD`) is separated from the final allocation for authorized payment (`ALLOCATED`) and the confirmed sale (`SOLD`).
3. Temporal drives the Saga, but the business state of Booking, Inventory, and Payment is stored in the schemas of the respective modules (and of services after extraction).
4. Cross-module and cross-service event delivery uses at-least-once delivery with idempotent processing; end-to-end exactly-once is not claimed.
5. An unknown payment outcome is not a failure: on an unknown capture outcome the resource stays `ALLOCATED` until reconciliation; on an unknown authorize outcome the `HELD` hold may expire by TTL, and a late successful authorize is cancelled via `VOID`.
6. Waiting Room / Admission Control (extension), Ticket Issuance / Validation, and Reconciliation are provided for.
7. Load requirements are refined through separate testing profiles, measured invariants, and acceptance criteria.

## v2.14 revisions

- 2026-12-26 (risk register R-11): unified the client-facing hold status vocabulary — `HOLD_ACTIVE` in §3.5.1 and §4.2 replaced with `HELD`, matching the Booking/Inventory state model in §5.1/§5.3.
- 2026-12-26 (risk register R-12): made the post-`CONFIRMED` cancellation chain explicit in §3.5.4 and §4.5 — `CONFIRMED → CANCEL_REQUESTED → CANCELLED`, with `CANCELLED` set only after a successful refund; Booking has no separate refund status (the refund fact is stored in Payment and Ticketing). Edge cases (USED ticket, role of `COMPENSATION_PENDING`) are deferred to ADR-010/ADR-015.
- 2026-12-26 (risk register R-13): fixed the GA quota granularity — the counter is keyed by the `(eventId, ticketTypeId)` pair (§1.3, §3.4.2, §3.4.4.1, §3.4.6, §4.3, §4.7, §5.5, §6.2): the capacity invariant holds per ticket type, quota-change commands address the pair, and publish passes per-type quotas. Where the ticket type is defined in Catalog is deferred to ADR-002 (task 1.6-02).
