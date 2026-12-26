# Runbook: <Symptom-based title>

<!-- Naming convention: copy this template to docs/runbooks/<slug>.md, e.g. docs/runbooks/payment-capture-unknown.md. -->

| Field | Value |
| --- | --- |
| Runbook ID | RB-NNN |
| Owner | developer (default owner) |
| Related spec sections | e.g. §3.13, §10, §14.4 |
| Last verification date | YYYY-MM-DD (refresh after every drill or incident review) |

## Symptom

> Hint: Describe what the on-call engineer or an end user actually observes when this problem happens (error text, stuck state, user reports), and list the metrics, logs or traces that reveal it; business metrics from spec §10 are good anchors — e.g. `payment_unknown_status_total`, `reconciliation_cases_open`, `outbox_oldest_event_age`, `booking_hold_pending_age`, `ledger_balance_mismatch_total` — and note that entity IDs (bookingId, userId, ticketId) are looked up in logs/traces, never in metric labels.

## Alert & Threshold

> Hint: Fill in the alert name, the metric it evaluates, the threshold and the evaluation window; per spec §3.13 the configuration defaults are an alert after 1, 5, 15 or 60 minutes and a manual-queue deadline between 10 minutes and 24 hours depending on the state (see spec §3.13 for the full table), and a lost payment response is re-checked at 10 s, 30 s, 1, 2 and 5 minutes, then every 15 minutes; all values are configuration defaults, not hard-coded constants.

## Business Risk

> Hint: State concretely what the business loses if nobody reacts — e.g. revenue blocked on held seats, money captured without a ticket issued, oversell or reconciliation debt — because per spec §10 every alert must carry a runbook link plus a short business-risk explanation; keep the wording short enough to embed in the alert annotation.

## Diagnosis

> Hint: List the ordered checks: which Grafana dashboards/metrics, which log queries and which traces to inspect, and where to look; search entity IDs (bookingId, paymentId, ticketId, etc.) in logs and traces only, since spec §10 forbids high-cardinality labels in metrics.

## Actions

> Hint: Enumerate the recovery steps a human executes in order; every mutating command must stay idempotent by reusing its stable business ID (e.g. bookingId, reservationId, paymentId, paymentOperationId, ticketIssuanceId) so repeats are safe, and note that manual-queue handling does not stop the automatic checks of spec §3.13 (e.g. the unknown-outcome poll keeps running until the state is confirmed).

## Prohibited Actions

> Hint: State what operators must never do; the key rule from spec §3.13: never release `ALLOCATED` inventory while the payment outcome is `UNKNOWN` — the resource stays `ALLOCATED` until the payment state is confirmed (capture UNKNOWN → stays `ALLOCATED`; authorize UNKNOWN → `HELD` is freed only by TTL and the `VOID` intent is preserved), and an `UNKNOWN` outcome must never be treated as a failure.

## Escalation

> Hint: Say when, to whom and through which channel to escalate, using the manual-queue budgets of spec §3.13 as the deadline range: 10 minutes (outbox not published), 30 minutes (webhook saved but not processed, ticket not issued after capture, event stuck in PUBLISHING), 1 hour (authorize/capture UNKNOWN, COMPENSATION_PENDING) up to 24 hours (VOID, refund or event cancellation not completed) — pick the row matching this runbook's state.

## Verification / Drill

> Hint: Describe how and how often the runbook is re-verified (game day, restore drill, tabletop); per spec §14.4 a backup counts as existing only after a successful restore drill, so record the drill date and outcome here and keep per-component RPO/RTO targets updated and proven in practice.

## References

> Hint: Link the related spec sections, ADRs, sequence/architecture diagrams and the Grafana dashboards or alert rules belonging to this runbook, so the on-call engineer can jump from alert to procedure without searching.
