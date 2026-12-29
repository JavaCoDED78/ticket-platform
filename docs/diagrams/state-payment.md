<!-- Conventions: living document for Sprint 1 diagram task 1.4-07 (docs/plan/superpowers/sprint1_agent_tasks.md lines 753-784). Every state and transition cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: the Payment flow aggregate only — the §5.2 status machine of one payment (paymentId). Payment Operation statuses (§3.6.1: CREATED, SENT, SUCCEEDED, FAILED, UNKNOWN, RECONCILIATION_REQUIRED) and their machine are deliberately not drawn here; they belong to task 1.4-08. Whether the §5.2 flow maps 1:1 to a payment_attempts row is open (see Open Questions 2). The accepted working model for UNKNOWN/RECONCILIATION_REQUIRED is variant B (two states, escalation by §3.13 thresholds) — see Open Questions 1; the brief's open question on naming (§4.4.2 vs §5.2) is registered in docs/architecture/risks.md as R-30. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Payment State Diagram

This document implements Sprint 1 task 1.4-07 (docs/plan/superpowers/sprint1_agent_tasks.md lines 753-784; docs/plan/sprints_v2_14.md line 100): a `stateDiagram-v2` of the Payment flow with all statuses of §5.2, showing the exits from `UNKNOWN` after inquiry and webhook. Done-when criteria, verbatim: «`UNKNOWN` не терминален», «Старый webhook не может вернуть статус назад». The diagram relies on docs/spec/v2_14.md sections §3.5.3 (authorize/allocate/capture order, 3-D Secure deadline), §3.5.4 (cancel arbitration), §3.6.1 (Payment API, idempotency, void intent), §3.6.2 (3-D Secure / SCA), §3.6.3 (webhook inbox, anti-regression), §3.6.4 (ledger, written only on completed operations), §3.13 (unknown-outcome check schedule and escalation thresholds), §4.4 (unknown authorize/capture handling), §4.5 (cancel and refund policy), §5.2 (the closed status list) and §5.5 (payment invariants). Vocabulary follows docs/architecture/glossary.md (payment attempt, payment operation, unknown outcome); the canonical payment decision is deferred to ADR-004 (§3.6, §4.4 — sprint task 1.6-04), so synthesized transitions are marked [PROPOSED] with a named gate.

```mermaid
stateDiagram-v2
    direction LR

    [*] --> CREATED : Workflow creates Payment, authorize operation prepared

    CREATED --> AUTHORIZATION_PENDING : authorize sent to PSP

    AUTHORIZATION_PENDING --> REQUIRES_ACTION : PSP requires 3-D Secure challenge
    AUTHORIZATION_PENDING --> AUTHORIZED : reliable authorize success
    AUTHORIZATION_PENDING --> FAILED : reliable decline or failure
    AUTHORIZATION_PENDING --> UNKNOWN : timeout or no response

    REQUIRES_ACTION --> AUTHORIZED : challenge confirmed by verified webhook or inquiry, hold still valid
    REQUIRES_ACTION --> UNKNOWN : deadline reached, no confirmed result

    AUTHORIZED --> CAPTURE_PENDING : allocate confirmed, capture sent
    AUTHORIZED --> VOID_PENDING : cancel before capture, void sent

    CAPTURE_PENDING --> CAPTURED : reliable capture success
    CAPTURE_PENDING --> FAILED : reliable capture failure
    CAPTURE_PENDING --> UNKNOWN : timeout or no response

    VOID_PENDING --> VOIDED : reliable void success
    VOID_PENDING --> UNKNOWN : timeout or no response

    CAPTURED --> REFUND_PENDING : refund requested after reliable capture

    REFUND_PENDING --> REFUNDED : reliable refund success
    REFUND_PENDING --> UNKNOWN : timeout or no response

    UNKNOWN --> RECONCILIATION_REQUIRED : unresolved beyond §3.13 thresholds
    UNKNOWN --> AUTHORIZED : inquiry or webhook confirms authorize success, hold still valid
    UNKNOWN --> CAPTURED : inquiry or webhook confirms capture success
    UNKNOWN --> VOID_PENDING : late authorize success after expiry or cancel, void intent executes
    UNKNOWN --> REFUNDED : inquiry or webhook confirms refund success
    UNKNOWN --> FAILED : inquiry or webhook confirms reliable failure

    RECONCILIATION_REQUIRED --> AUTHORIZED : inquiry or webhook confirms authorize success, hold still valid
    RECONCILIATION_REQUIRED --> CAPTURED : inquiry or webhook confirms capture success
    RECONCILIATION_REQUIRED --> VOID_PENDING : late authorize success after expiry or cancel, void intent executes
    RECONCILIATION_REQUIRED --> REFUNDED : inquiry or webhook confirms refund success
    RECONCILIATION_REQUIRED --> FAILED : inquiry or webhook confirms reliable failure

    VOIDED --> [*]
    REFUNDED --> [*]
    FAILED --> [*]

    classDef terminal fill:#fce8e6,stroke:#c5221f,color:#5c0f0e
    class VOIDED,REFUNDED,FAILED terminal
```

## States

All 13 rows are the §5.2 list (lines 949-960) with the last combined entry split into two states, `UNKNOWN` and `RECONCILIATION_REQUIRED`, under the accepted working model (variant B). No status outside §5.2 is drawn; in particular the operation-level `SENT` and `SUCCEEDED` (§3.6.1 line 546) are not Payment-flow states. Terminality is [PROPOSED]: §5.2 fixes only that `UNKNOWN` is not a terminal refusal (line 962); the three `[*]` states follow from §4.4/§4.5 (a reliably completed void, refund or failure closes the payment) — see Open Questions 3.

| Status | Meaning | Terminal | Spec evidence |
| --- | --- | --- | --- |
| `CREATED` | Payment record exists; no authorize has been sent yet | No | §5.2 (line 949); entry guard [PROPOSED] — Open Questions 5 |
| `AUTHORIZATION_PENDING` | Authorize sent to PSP; result not yet reliably known | No | §5.2 (line 950); §3.5.3 (line 480) |
| `REQUIRES_ACTION` | PSP requires a 3-D Secure / SCA challenge; only a verified webhook or inquiry proves the result | No | §5.2 (line 951); §3.6.2 (line 556) |
| `AUTHORIZED` | Authorize reliably confirmed; allocate may proceed while the hold is still valid | No | §5.2 (line 952); §3.5.3 (line 483) |
| `CAPTURE_PENDING` | Capture sent after confirmed `ALLOCATED`; result not yet reliably known | No | §5.2 (line 953); §3.5.3 (line 484) |
| `CAPTURED` | Capture reliably confirmed; sale may proceed to `SOLD` and issuance | No | §5.2 (line 954); §3.5.3 (line 485) |
| `VOID_PENDING` | Void sent (cancel before capture, or late authorize success after expiry/cancel) | No | §5.2 (line 955); §3.5.4 (line 503) |
| `VOIDED` | Void reliably confirmed; authorization cancelled | Yes | §5.2 (line 956); [PROPOSED] terminality — Open Questions 3 |
| `REFUND_PENDING` | Refund sent after a reliable capture | No | §5.2 (line 957); §4.5 (line 890) |
| `REFUNDED` | Refund reliably confirmed | Yes | §5.2 (line 958); [PROPOSED] terminality — Open Questions 3 |
| `FAILED` | Reliable decline or failure confirmed by inquiry or webhook | Yes | §5.2 (line 959); [PROPOSED] terminality — Open Questions 3 |
| `UNKNOWN` | Transport timeout or no response; the outcome is not assumed in either direction | No | §5.2 (line 960); §4.4.1 (line 860); §4.4.2 (line 869) |
| `RECONCILIATION_REQUIRED` | `UNKNOWN` unresolved beyond the §3.13 check schedule and escalation thresholds; manual queue, automatic checks continue | No | §5.2 (line 960); [PROPOSED] split and entry threshold — Open Questions 1 |

## Transitions

Every arrow in the mermaid block above has exactly one row here, and vice versa — 29 transitions plus 3 terminal `[*]` ends. Rows 19–29 are the `UNKNOWN` exits; they are split by the operation whose outcome was unknown, because §4.4.1 (authorize) and §4.4.2 (capture) fix different continuations. Repeats and stale webhooks draw no arrows (see Idempotency and repeats and Forbidden transitions).

| # | From | To | Event / command | Guard | Initiator | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `[*]` | `CREATED` | Workflow creates Payment and prepares the authorize operation | Booking `HELD`; creator and exact entry guard [PROPOSED] | Booking Workflow → Payment | [PROPOSED] — basis §3.5.3 (line 480); §5.2 (line 949); gate: ADR-004, task 1.6-04; Open Questions 5 |
| 2 | `CREATED` | `AUTHORIZATION_PENDING` | `authorize` sent to PSP | Pay intent recorded; remaining hold TTL at least the §3.13 minimum (5 min) | Booking Workflow → Payment | [SPECIFIED] §3.5.3 (lines 478-480) |
| 3 | `AUTHORIZATION_PENDING` | `REQUIRES_ACTION` | PSP requires 3-D Secure / SCA | Challenge deadline = min(PSP challenge deadline, `hold_expires_at`) | PSP → Payment | [SPECIFIED] §3.5.3 (line 481); §3.6.2 (line 556) |
| 4 | `AUTHORIZATION_PENDING` | `AUTHORIZED` | Reliable authorize success | Result confirmed by PSP response, verified webhook or inquiry; hold still valid | PSP / Payment | [SPECIFIED] §3.5.3 (line 483); §4.4.1 (line 861) |
| 5 | `AUTHORIZATION_PENDING` | `FAILED` | Reliable decline or failure | Reliable refusal confirmed; no assumption from a transport error | PSP / Payment | [SPECIFIED] §4.4.1 (line 863) |
| 6 | `AUTHORIZATION_PENDING` | `UNKNOWN` | Timeout or no response | Transport timeout; outcome not assumed failed | Payment | [SPECIFIED] §4.4.1 (line 860); §3.13 (line 792) |
| 7 | `REQUIRES_ACTION` | `AUTHORIZED` | Challenge confirmed | Verified webhook or server-to-server inquiry only; browser return alone is not proof; hold still valid | PSP → Payment | [PROPOSED] — basis §3.5.3 (lines 482-484); §3.6.2 (line 559); gate: ADR-004, task 1.6-04 |
| 8 | `REQUIRES_ACTION` | `UNKNOWN` | Deadline reached without confirmed result | Deadline = min(challenge deadline, `hold_expires_at`); hold released by Inventory on TTL; `VOID` intent kept | Payment | [SPECIFIED] §3.5.3 (line 491); §3.6.2 (line 563) |
| 9 | `AUTHORIZED` | `CAPTURE_PENDING` | Inventory `HELD → ALLOCATED` confirmed, then `capture` sent | Allocate confirmed while hold still valid; capture only after `ALLOCATED` | Booking Workflow → Payment | [SPECIFIED] §3.5.3 (lines 483-484) |
| 10 | `AUTHORIZED` | `VOID_PENDING` | Cancel after authorize, before capture | Cancel intent recorded; release of allocation only after a reliable void result | Booking Workflow → Payment | [SPECIFIED] §3.5.4 (line 503); §4.5 (line 886) |
| 11 | `CAPTURE_PENDING` | `CAPTURED` | Reliable capture success | Result confirmed by PSP response, verified webhook or inquiry | PSP / Payment | [SPECIFIED] §3.5.3 (line 485); §4.4.2 (line 873) |
| 12 | `CAPTURE_PENDING` | `FAILED` | Reliable capture failure | Reliable refusal confirmed; compensation (void/release) downstream | PSP / Payment | [SPECIFIED] §4.4.2 (line 874); §3.5.4 (line 506) |
| 13 | `CAPTURE_PENDING` | `UNKNOWN` | Timeout or no response | Transport timeout; Inventory stays `ALLOCATED` | Payment | [SPECIFIED] §4.4.2 (lines 867-870); §3.13 (line 792) |
| 14 | `VOID_PENDING` | `VOIDED` | Reliable void success | Result confirmed by PSP response, verified webhook or inquiry | PSP / Payment | [SPECIFIED] §3.5.4 (line 503); §4.5 (line 886) |
| 15 | `VOID_PENDING` | `UNKNOWN` | Timeout or no response | Transport timeout; void kept under control, no new operation ID | Payment | [PROPOSED] — basis §3.13 (line 798); §3.6.1 (line 552); gate: ADR-004, task 1.6-04 |
| 16 | `CAPTURED` | `REFUND_PENDING` | Refund requested | Only after a reliable capture; issued tickets annulled before refund is sent | RefundWorkflow → Payment | [SPECIFIED] §4.5 (lines 888, 890); §3.5.4 (line 509) |
| 17 | `REFUND_PENDING` | `REFUNDED` | Reliable refund success | Result confirmed by PSP response, verified webhook or inquiry | PSP / Payment | [SPECIFIED] §4.5 (line 890); §3.5.4 (line 509) |
| 18 | `REFUND_PENDING` | `UNKNOWN` | Timeout or no response | Transport timeout; ticket stays annulled, resource stays unavailable until resolved | Payment | [PROPOSED] — basis §3.13 (line 799); §4.5 (line 890); gate: ADR-004, task 1.6-04 |
| 19 | `UNKNOWN` | `RECONCILIATION_REQUIRED` | Unresolved beyond §3.13 thresholds | Check schedule exhausted: 10 s, 30 s, 1, 2, 5 min, then every 15 min; alert 15 min / manual queue 1 h for authorize and capture, 1 h / 24 h for void and refund; exact entry threshold [PROPOSED] | Payment reconciliation | [PROPOSED] — basis §3.13 (lines 792, 796-799); gate: ADR-004, task 1.6-04; Open Questions 1 |
| 20 | `UNKNOWN` | `AUTHORIZED` | Inquiry or webhook confirms authorize success | Hold still valid; if the hold has expired, use row 22 instead | Payment (inquiry) / PSP webhook | [SPECIFIED] §4.4.1 (lines 861-862); §3.6.3 (line 574) |
| 21 | `UNKNOWN` | `CAPTURED` | Inquiry or webhook confirms capture success | Reliable confirmation; process continues to `SOLD` and issuance | Payment (inquiry) / PSP webhook | [SPECIFIED] §4.4.2 (lines 871-873) |
| 22 | `UNKNOWN` | `VOID_PENDING` | Late authorize success after expiry or cancel | `VOID` intent recorded; void executes against the late authorization | Payment | [SPECIFIED] §3.5.3 (line 491); §4.4.1 (lines 862-863) |
| 23 | `UNKNOWN` | `REFUNDED` | Inquiry or webhook confirms refund success | Reliable confirmation | Payment (inquiry) / PSP webhook | [PROPOSED] — basis §3.13 (line 799); gate: ADR-004, task 1.6-04 |
| 24 | `UNKNOWN` | `FAILED` | Inquiry or webhook confirms reliable failure | Reliable refusal; no assumption from the earlier timeout | Payment (inquiry) / PSP webhook | [SPECIFIED] §4.4.1 (line 863); §4.4.2 (line 874) |
| 25 | `RECONCILIATION_REQUIRED` | `AUTHORIZED` | Inquiry or webhook confirms authorize success | Hold still valid; if the hold has expired, use row 27 instead | Payment (inquiry) / PSP webhook | [PROPOSED] — basis §4.4.1 (lines 861-862); gate: ADR-004, task 1.6-04 |
| 26 | `RECONCILIATION_REQUIRED` | `CAPTURED` | Inquiry or webhook confirms capture success | Reliable confirmation; process continues to `SOLD` and issuance | Payment (inquiry) / PSP webhook | [PROPOSED] — basis §4.4.2 (lines 871-873); gate: ADR-004, task 1.6-04 |
| 27 | `RECONCILIATION_REQUIRED` | `VOID_PENDING` | Late authorize success after expiry or cancel | `VOID` intent recorded; void executes against the late authorization | Payment | [PROPOSED] — basis §3.5.3 (line 491); §4.4.1 (lines 862-863); gate: ADR-004, task 1.6-04 |
| 28 | `RECONCILIATION_REQUIRED` | `REFUNDED` | Inquiry or webhook confirms refund success | Reliable confirmation | Payment (inquiry) / PSP webhook | [PROPOSED] — basis §3.13 (line 799); gate: ADR-004, task 1.6-04 |
| 29 | `RECONCILIATION_REQUIRED` | `FAILED` | Inquiry or webhook confirms reliable failure | Reliable refusal; no assumption from the earlier timeout | Payment (inquiry) / PSP webhook | [PROPOSED] — basis §4.4.1 (line 863); §4.4.2 (line 874); gate: ADR-004, task 1.6-04 |

Rows 25–29 mirror rows 20–24: escalation to `RECONCILIATION_REQUIRED` changes who looks at the case (manual queue), not the set of possible resolutions. Rows 19–29 together record the done-when criterion «`UNKNOWN` не терминален»: both states have six and five outgoing arrows respectively, and neither has a `[*]` sink.

## UNKNOWN: inquiry and webhook exits

`UNKNOWN` is entered only from a pending state by a transport timeout or missing response — never by a reliable refusal (rows 5, 12 go directly to `FAILED`). It is not a failure: the outcome is not assumed in either direction (§4.4.2 line 867; §5.2 line 962). Two independent resolution paths exist, and neither blocks the other:

- **Status inquiry.** `getPaymentStatus` / `getOperationStatus` (§3.6.1 line 552) on the check schedule of §3.13 (line 792): 10 s, 30 s, 1, 2 and 5 minutes after the lost response, then every 15 minutes; the automatic checks continue across the reconciliation window, which covers at least 3 days of webhook redeliveries (§3.13 line 807). Absence of a webhook does not block inquiry (§3.6.3 line 576).
- **Webhook.** Accepted at any time and ends the wait (§3.13 line 792). The endpoint stores the raw body bytes and signature headers in `provider_webhook_inbox` under a unique `provider_event_id` and returns 2xx only after durable storage (§3.6.3 lines 569-571); processing is asynchronous and must match the provider operation, check the admissible transition and the temporal sequence, and change Payment plus write the Outbox event in one local transaction (§3.6.3 lines 572-573).

Downstream invariants while `UNKNOWN` (or `RECONCILIATION_REQUIRED`) persists:

- Unknown **authorize**: the hold expires by TTL and Inventory releases it; Payment keeps a `VOID` intent for a late success (§4.4.1 lines 861-863; §3.13 line 796). No release is made on assumption (§3.5.4 line 502).
- Unknown **capture**: Inventory stays `ALLOCATED`; automatic release on an unknown financial result is forbidden (§4.4.2 lines 870, 876; §3.13 line 797; §5.5 line 997).
- Unknown **void** / **refund**: the void stays under control (§3.13 line 798); the ticket stays annulled and the resource unavailable (§3.13 line 799; §4.5 line 890).

## Idempotency and repeats

Repeats are not drawn as self-loops; they return the stored result without moving state. Each external action (authorize, capture, void, refund) has its own stable `paymentOperationId`, idempotency key and request hash (§3.6.1 line 544; §3.5.5 line 520). A repeat with the same key and identical request hash returns the stored result; the same key with a different payload is a conflict; a transport timeout never creates a new operation ID (§3.6.1 line 548). `void` for an unknown authorize keeps its intent and executes after a confirmed successful authorization (§3.6.1 line 552). A repeated callback/challenge does not create a new authorize (§3.6.2 line 560).

## Forbidden transitions

Drawn as explicit non-transitions — no arrow, no row:

- `UNKNOWN` → `[*]` or `RECONCILIATION_REQUIRED` → `[*]`. Both are non-terminal; resolution is only via inquiry or webhook (rows 20–29).
- Any regression from a terminal state: `VOIDED`, `REFUNDED` or `FAILED` never move back, including on a repeated command or a late webhook (§5.2 line 962; §3.6.3 line 574).
- Backward transitions: `AUTHORIZED` → `AUTHORIZATION_PENDING`, `CAPTURED` → `CAPTURE_PENDING`, `AUTHORIZED` → `CREATED`, and any return from a later phase to an earlier one. Payment never regresses from an old webhook (§5.2 line 962; §3.6.3 line 574).
- `AUTHORIZED` → `REFUND_PENDING` and `AUTHORIZATION_PENDING` → `REFUND_PENDING`: refund exists only after a reliable capture (§4.5 line 890; §3.5.4 line 509).
- `CAPTURED` → `VOIDED`: void applies to an authorization, not to a captured payment; after capture only refund compensates (§4.5 line 888).
- `AUTHORIZATION_PENDING` → `CAPTURE_PENDING` or `CAPTURE_PENDING` → `AUTHORIZED`: capture requires confirmed `ALLOCATED` first (§3.5.3 lines 483-484).
- Timeout → `FAILED`. A transport timeout leads to `UNKNOWN`, never to `FAILED` (rows 6, 13, 15, 18).
- `REQUIRES_ACTION` → `AUTHORIZED` on a browser return URL alone. Only a verified webhook or server-to-server inquiry proves the result (§3.5.3 line 482; §3.6.2 line 558).
- A second ledger posting for one business operation, or a ledger entry on an `UNKNOWN` outcome. Ledger entries are written only on completed capture/refund and are append-only (§3.6.4 lines 580, 602).
- `SENT` or `SUCCEEDED` as Payment-flow states. They belong to the Payment Operation machine (§3.6.1 line 546; task 1.4-08).
- `PENDING_RECONCILIATION` as a separate state. §4.4.2 line 869 uses it as a synonym for the capture-phase `UNKNOWN`; the working model draws it as `UNKNOWN` (rows 13, 21, 26) — see Open Questions 1.

## Notes

- **One flow, four operations.** The diagram is the §5.2 aggregate flow; each arrow that sends an external action (`authorize`, `capture`, `void`, `refund`) corresponds to one `payment_operations` record with its own lifecycle (§3.6.1 line 544). Operation-level detail (including `SENT`/`SUCCEEDED` and the unknown-check schedule per operation) is task 1.4-08.
- **`CAPTURED` is not terminal.** It has exactly one outgoing arrow (row 16). A payment that stays captured without a cancel intent simply remains in `CAPTURED` while Booking proceeds to `CONFIRMED` (§3.5.3 line 486; §5.5 line 1005).
- **`FAILED` is a Payment-flow outcome, not a Booking outcome.** Rows 5, 12, 24 and 29 close this payment; whether Booking lands in `FAILED`, `COMPENSATION_PENDING` or `CANCELLED` is fixed by docs/architecture/booking-transitions.md and ADR-010.
- **No external calls inside a transaction.** PSP calls happen outside the Payment local transaction; the webhook handler commits the inbox record first and processes asynchronously (§3.6.3 lines 571-573).
- **Out of scope here, by design:** the Payment Operation machine (task 1.4-08), Booking transitions (tasks 1.4-01 to 1.4-03), Ticket and Event machines (tasks 1.4-09, 1.4-10), sequence flows (block 1.5) and the canonical payment decision (ADR-004, task 1.6-04).

## Open Questions

1. **`UNKNOWN` vs `RECONCILIATION_REQUIRED` naming and entry threshold (risks.md R-30).** §4.4.2 line 869 names `UNKNOWN`/`PENDING_RECONCILIATION` for capture; §5.2 line 960 names `UNKNOWN` / `RECONCILIATION_REQUIRED`; §3.6.1 line 546 lists `RECONCILIATION_REQUIRED` as an operation status. The working model (variant B) draws two Payment-flow states and treats `PENDING_RECONCILIATION` as an alias for capture-phase `UNKNOWN`; the exact moment of `UNKNOWN → RECONCILIATION_REQUIRED` (check-schedule exhaustion vs alert vs manual-queue threshold of §3.13 lines 796-799) is [PROPOSED]. Gate: ADR-004 (task 1.6-04) and ADR-010 (task 4.8-02).
2. **Aggregate identity (risks.md R-31).** Whether the §5.2 flow maps 1:1 to a `payment_attempts` row, who creates `paymentId` and when, and how one Booking pay intent maps to `paymentId` across retries are not fixed (§3.6.1 line 544; §3.5.5 line 519; glossary Open Questions 6 and 7). The diagram assumes one flow per payment. Gate: migrations 5.2-01/5.2-02 and ADR-014 (task 5.1-03).
3. **Terminal set (risks.md R-32).** `VOIDED`, `REFUNDED` and `FAILED` are drawn terminal and `CAPTURED` non-terminal as [PROPOSED]; §5.2 enumerates no terminal set. Gate: ADR-004 (task 1.6-04).
4. **Reliable-failure exits from `VOID_PENDING` and `REFUND_PENDING`, and a reliable challenge failure from `REQUIRES_ACTION` (risks.md R-33).** §3.13 fixes only that an unexecuted void and an unfinished refund stay under control (lines 798-799); no landing state is named. No arrows are drawn; do not invent them. Gate: ADR-004 (task 1.6-04).
5. **Entry guard for `[*] → CREATED` (risks.md R-34).** §3.5.3 line 480 fixes that the Workflow creates the Payment operation and executes `AUTHORIZE`, but not when the Payment record itself is created or by whom. Row 1 is [PROPOSED]. Gate: ADR-004 (task 1.6-04).
6. **Thresholds per operation type.** Row 19 applies §3.13 thresholds by operation (authorize/capture: alert 15 min, manual queue 1 h; void/refund: 1 h / 24 h) as a single arrow; whether `RECONCILIATION_REQUIRED` entry should differ per operation is [PROPOSED]. Gate: ADR-004 (task 1.6-04).
