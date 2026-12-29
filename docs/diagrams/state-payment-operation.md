<!-- Conventions: living document for Sprint 1 diagram task 1.4-08 (docs/plan/superpowers/sprint1_agent_tasks.md lines 786-814). Every state and transition cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). Scope: one payment_operations record (one operationId, one of AUTHORIZE/CAPTURE/VOID/REFUND) only — the §3.6.1 status machine of a single external PSP action. The Payment flow aggregate (§5.2) is deliberately not drawn here; it belongs to task 1.4-07 (docs/diagrams/state-payment.md) and is related only by the Mapping table below. REQUIRES_ACTION is not an operation state (§3.6.1 line 546); it belongs to the authorize/payment flow and is shown only as an annotation on AUTHORIZE in SENT. The UNKNOWN → RECONCILIATION_REQUIRED entry threshold reuses the working model of task 1.4-07 (variant B) and stays [PROPOSED] — see Open Questions 1; the underlying naming conflict is risks.md R-30. Diagram-local ambiguities go to the Open Questions section at the bottom; project-level risks are registered in docs/architecture/risks.md. -->
# Payment Operation State Diagram

This document implements Sprint 1 task 1.4-08 (docs/plan/superpowers/sprint1_agent_tasks.md lines 786-814; docs/plan/sprints_v2_14.md line 101): a `stateDiagram-v2` of one Payment Operation for `AUTHORIZE`, `CAPTURE`, `VOID` and `REFUND`, with the unknown-result check schedule of §3.13 signed on it. Done-when criteria, verbatim: «`REQUIRES_ACTION` отнесён только к authorize flow», «Timeout ведёт в UNKNOWN, а не в FAILED». The diagram relies on docs/spec/v2_14.md sections §3.6.1 (Payment API, operation statuses, idempotency, void intent), §3.6.2 (3-D Secure / SCA), §3.6.3 (webhook inbox, anti-regression), §3.6.4 (ledger, written only on completed operations), §3.12 (reconciliation cases, manual retry on the original operation ID), §3.13 (timeouts, unknown-result check schedule and escalation thresholds), §3.5.3 (authorize/allocate/capture order), §4.4 (unknown authorize/capture handling), §4.5 (cancel and refund policy), §5.2 (operation states tracked separately, no regression) and §6.4 (the `payment_operations` record). Vocabulary follows docs/architecture/glossary.md (payment operation, `operation_id`); the canonical operation decision is deferred to ADR-014 (§3.6.1, §3.12, §3.13 — sprint task 5.1-03) and the transition matrix of task 5.4-03, so synthesized transitions are marked [PROPOSED] with a named gate.

```mermaid
stateDiagram-v2
    direction LR

    [*] --> CREATED : operation prepared: operationId, idempotency key, request hash recorded

    CREATED --> SENT : dispatched to PSP, SENT recorded before the call

    SENT --> SUCCEEDED : reliable PSP response, verified webhook or inquiry confirms success
    SENT --> FAILED : reliable decline or failure confirmed
    SENT --> UNKNOWN : timeout or no response after send

    UNKNOWN --> RECONCILIATION_REQUIRED : unresolved beyond §3.13 thresholds
    UNKNOWN --> SUCCEEDED : inquiry or webhook confirms success
    UNKNOWN --> FAILED : inquiry or webhook confirms reliable failure

    RECONCILIATION_REQUIRED --> SUCCEEDED : inquiry or webhook confirms success
    RECONCILIATION_REQUIRED --> FAILED : inquiry or webhook confirms reliable failure

    SUCCEEDED --> [*]
    FAILED --> [*]

    classDef terminal fill:#fce8e6,stroke:#c5221f,color:#5c0f0e
    class SUCCEEDED,FAILED terminal
```

## States

All six rows are the §3.6.1 list (line 546). No status outside that list is drawn; in particular `REQUIRES_ACTION` is not an operation state (see the note after the table). Terminality is [PROPOSED]: §3.6.1 and §5.2 enumerate no terminal set — `SUCCEEDED` and `FAILED` are drawn terminal because a reliably resolved external action has no further outcome, while `UNKNOWN` and `RECONCILIATION_REQUIRED` are non-terminal by §5.2 line 962 — see Open Questions 2.

| Status | Meaning | Terminal | Spec evidence |
| --- | --- | --- | --- |
| `CREATED` | Operation record exists with its stable `operationId`, idempotency key, request hash, amount/currency and provider reference (may still be empty); no PSP call has been dispatched yet | No | §3.6.1 (line 546); §6.4 (line 1078); entry guard [PROPOSED] — Open Questions 3 |
| `SENT` | Dispatched to the PSP; result not yet reliably known. For `AUTHORIZE` this state also covers the 3-D Secure challenge window, which is a Payment-flow concern (`REQUIRES_ACTION` at Payment level) | No | §3.6.1 (line 546); §5.2 (line 962); §3.6.2 (line 556) |
| `SUCCEEDED` | Success reliably confirmed by PSP response, verified webhook or inquiry | Yes | §3.6.1 (line 546); §5.2 (line 962); [PROPOSED] terminality — Open Questions 2 |
| `FAILED` | Reliable decline or failure confirmed; entered only on a reliable refusal, never on a transport error | Yes | §3.6.1 (line 546); §5.2 (line 962); [PROPOSED] terminality — Open Questions 2 |
| `UNKNOWN` | Transport timeout, connection reset, deadline exceeded or crash after send; the outcome is not assumed in either direction | No | §3.6.1 (line 546); §3.13 (line 792); §7.1.2 (line 1192) |
| `RECONCILIATION_REQUIRED` | `UNKNOWN` unresolved beyond the §3.13 check schedule and escalation thresholds; manual queue, automatic checks continue | No | §3.6.1 (line 546); [PROPOSED] entry threshold — Open Questions 1 |

`REQUIRES_ACTION` is deliberately absent as a state: §3.6.1 line 546 assigns it to the authorize/payment flow, and it carries only a limited set of client action metadata. An `AUTHORIZE` operation in `SENT` may sit behind a challenge at Payment level; the operation itself moves only on a reliably confirmed result (row 3, 4 or 5) or, at the challenge deadline, to `UNKNOWN` (row 5).

## Transitions

Every arrow in the mermaid block above has exactly one row here, and vice versa — 10 transitions plus 2 terminal `[*]` ends. Rows 6–10 are the `UNKNOWN` exits; they do not depend on the operation type, because resolution is always by inquiry or verified webhook. The type-specific preconditions and downstream effects live in the Per-type guards section below.

| # | From | To | Event / command | Guard | Initiator | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `[*]` | `CREATED` | Operation prepared; `operationId`, idempotency key, request hash, amount/currency recorded | Who creates the operation and when (per type: pay intent, confirmed `ALLOCATED`, confirmed authorize, reliable capture) is not fully fixed | Payment (via Booking/Refund Workflow) | [PROPOSED] — basis §3.6.1 (line 544); §6.4 (line 1078); gate: ADR-014, task 5.1-03, migration 5.2-02; Open Questions 3 |
| 2 | `CREATED` | `SENT` | Operation dispatched to the PSP | `SENT` recorded before the network call; the call itself runs outside any DB transaction; PSP adapter concurrency limit and rate limit apply | Payment (PSP adapter) | [PROPOSED] — basis §3.6.1 (lines 544, 550); §7.1.2 (line 1191); gate: ADR-014, task 5.1-03 |
| 3 | `SENT` | `SUCCEEDED` | Reliable success confirmed | Result confirmed by PSP response, verified webhook or inquiry; no assumption from an earlier transport error | PSP / Payment | [SPECIFIED] §3.6.1 (line 546); §5.2 (line 962); §4.4.1 (line 861); §4.4.2 (line 871) |
| 4 | `SENT` | `FAILED` | Reliable decline or failure confirmed | Reliable refusal only; a transport timeout never takes this row (row 5) | PSP / Payment | [SPECIFIED] §3.6.1 (line 546); §5.2 (line 962); §4.4.1 (line 863); §4.4.2 (line 874) |
| 5 | `SENT` | `UNKNOWN` | Timeout or no response after send | PSP call timeout 30 s, business deadline 35 s for `authorize`/`capture`/`void`/`refund`; outcome not assumed failed; no new operation ID is created | Payment | [SPECIFIED] §3.13 (lines 787-788); §7.1.2 (line 1192); §4.4.1 (line 860); §4.4.2 (lines 867-870) |
| 6 | `UNKNOWN` | `RECONCILIATION_REQUIRED` | Unresolved beyond §3.13 thresholds | Check schedule exhausted: 10 s, 30 s, 1, 2, 5 min, then every 15 min; alert 15 min / manual queue 1 h for authorize and capture, 1 h / 24 h for void and refund; exact entry threshold [PROPOSED] | Payment reconciliation | [PROPOSED] — basis §3.13 (lines 792, 796-799); gate: ADR-004, task 1.6-04, and ADR-014, task 5.1-03; Open Questions 1 |
| 7 | `UNKNOWN` | `SUCCEEDED` | Inquiry or webhook confirms success | Reliable confirmation; downstream continuation depends on the operation type (see Per-type guards) | Payment (inquiry) / PSP webhook | [SPECIFIED] §4.4.1 (line 861); §4.4.2 (line 871); §3.6.1 (line 552); §3.6.3 (line 574) |
| 8 | `UNKNOWN` | `FAILED` | Inquiry or webhook confirms reliable failure | Reliable refusal; no assumption from the earlier timeout | Payment (inquiry) / PSP webhook | [SPECIFIED] §4.4.1 (line 863); §4.4.2 (line 874); §3.6.3 (line 574) |
| 9 | `RECONCILIATION_REQUIRED` | `SUCCEEDED` | Inquiry or webhook confirms success | Reliable confirmation; escalation changed the queue, not the set of possible resolutions | Payment (inquiry) / PSP webhook | [PROPOSED] — basis §4.4.1 (line 861); §4.4.2 (line 871); gate: ADR-014, task 5.1-03 |
| 10 | `RECONCILIATION_REQUIRED` | `FAILED` | Inquiry or webhook confirms reliable failure | Reliable refusal; no assumption from the earlier timeout | Payment (inquiry) / PSP webhook | [PROPOSED] — basis §4.4.1 (line 863); §4.4.2 (line 874); gate: ADR-014, task 5.1-03 |

Rows 9–10 mirror rows 7–8: escalation to `RECONCILIATION_REQUIRED` changes who looks at the case (manual queue), not the set of possible resolutions. Rows 6–10 together record the done-when criterion «Timeout ведёт в UNKNOWN, а не в FAILED»: the only exit from `SENT` on a transport error is row 5, and neither `UNKNOWN` nor `RECONCILIATION_REQUIRED` has a `[*]` sink.

## Per-type guards

The machine above is generic; the four operation types differ only in preconditions (entry into `CREATED` / dispatch) and in what stays frozen while the operation is `UNKNOWN` or `RECONCILIATION_REQUIRED`. No type gets its own states.

| Type | Entry guard (before `CREATED` / dispatch) | While `UNKNOWN` / `RECONCILIATION_REQUIRED` | Spec evidence |
| --- | --- | --- | --- |
| `AUTHORIZE` | Pay intent recorded; Booking `HELD`; remaining hold TTL at least the §3.13 minimum (5 min). During a 3-D Secure challenge the operation stays in `SENT`; the challenge deadline is min(PSP challenge deadline, `hold_expires_at`) | Hold expires by TTL and Inventory releases it; Payment keeps a `VOID` intent for a late success | §3.5.3 (lines 478-480); §3.13 (lines 783, 796); §3.6.2 (lines 556, 563); §4.4.1 (lines 860-863) |
| `CAPTURE` | Only after confirmed `ALLOCATED` | Inventory stays `ALLOCATED`; automatic release on an unknown financial result is forbidden | §3.5.3 (lines 483-484); §4.4.2 (lines 867-870, 876); §3.13 (line 797); §5.5 (line 997) |
| `VOID` | Only after a confirmed successful authorize, or deferred as an intent for an unknown/late authorize; executes after the authorization is confirmed successful | Authorization stays under control; no new operation ID | §3.6.1 (line 552); §4.4.1 (line 862); §3.13 (line 798) |
| `REFUND` | Only after a reliable capture; issued tickets are annulled before the refund is sent; own idempotency key and link to the original capture; refund sum never exceeds the successful capture minus earlier refunds | Ticket stays annulled and the resource unavailable until resolved | §4.5 (lines 890, 893); §5.5 (line 997); §3.13 (line 799) |

## UNKNOWN: check schedule

`UNKNOWN` is entered only from `SENT` by a transport timeout or missing response — never by a reliable refusal (row 4) and never from `CREATED` (nothing was dispatched). Two independent resolution paths exist, and neither blocks the other:

- **Status inquiry.** `getOperationStatus` (§3.6.1 line 552) on the §3.13 schedule (line 792): 10 s, 30 s, 1, 2 and 5 minutes after the lost response, then every 15 minutes; the automatic checks continue across the reconciliation window, which covers at least 3 days of webhook redeliveries (§3.13 line 807). The PSP call timeout is 30 s and the business deadline for `authorize`, `capture`, `void` and `refund` is 35 s (§3.13 lines 787-788).
- **Webhook.** Accepted at any time and ends the wait (§3.13 line 792). The endpoint stores the raw body bytes and signature headers in `provider_webhook_inbox` under a unique `provider_event_id` and returns 2xx only after durable storage (§3.6.3 lines 569-571); processing is asynchronous, matches the provider operation, checks the admissible transition and the temporal sequence, and changes the operation plus writes the Outbox event in one local transaction (§3.6.3 lines 572-573). Absence of a webhook does not block inquiry (§3.6.3, last paragraph).

Escalation thresholds per operation type (§3.13 lines 796-799):

| Operation | Alert | Manual queue | Resource effect while unknown |
| --- | --- | --- | --- |
| `authorize` `UNKNOWN` | 15 min | 1 h | `HELD` released by TTL, `VOID` intent kept |
| `capture` `UNKNOWN` | 15 min | 1 h | stays `ALLOCATED` |
| `VOID` not executed | 1 h | 24 h | authorize stays under control |
| `refund` not finished | 1 h | 24 h | ticket stays annulled |

The manual queue does not stop automatic checks (§3.12, last paragraph). Whether row 6 fires at the alert or the manual-queue threshold is [PROPOSED] — Open Questions 1.

## Idempotency and repeats

Repeats are not drawn as self-loops; they return the stored result without moving state. Each operation has its own stable `operationId`, idempotency key and request hash (§3.6.1 line 544; §6.4 line 1078). A repeat with the same key and identical request hash returns the previously stored result; the same key with different content is a conflict; a transport timeout never creates an operation with a new ID (§3.6.1 line 548; §5.5 line 995). A Workflow Activity retry always uses a stable operation ID (§7.1.2 line 1188), and any manual retry in reconciliation uses the original operation ID (§3.12 line 770). Unique constraints exclude a repeat capture/refund by one operation ID (§6.4 line 1078).

## Forbidden transitions

Drawn as explicit non-transitions — no arrow, no row:

- `UNKNOWN` → `[*]` or `RECONCILIATION_REQUIRED` → `[*]`. Both are non-terminal; resolution is only via inquiry or webhook (rows 7–10).
- Timeout → `FAILED`. A transport timeout leads to `UNKNOWN`, never to `FAILED` (row 5).
- `REQUIRES_ACTION` as an operation state. It belongs to the authorize/payment flow (§3.6.1 line 546); an `AUTHORIZE` in `SENT` behind a challenge does not move.
- `CREATED` → `UNKNOWN`, `CREATED` → `SUCCEEDED`, `CREATED` → `FAILED`. Nothing was dispatched, so there is no PSP outcome to be unknown, successful or failed.
- `UNKNOWN` → `SENT` or `RECONCILIATION_REQUIRED` → `SENT`. No blind resend: resolution is by inquiry or webhook first; whether a resend with the same `operationId` is ever allowed is Open Questions 4.
- Backward transitions and any regression from a terminal state: `SUCCEEDED` and `FAILED` never move back, including on a repeated command or a late webhook (§5.2 line 962; §3.6.3 line 574).
- A second operation with a new ID for the same idempotency key, or a duplicate capture/refund by one operation ID (§3.6.1 line 548; §6.4 line 1078).
- A second ledger posting for one business operation, or a ledger entry on an `UNKNOWN` outcome. Ledger entries are written only on completed capture/refund and are append-only (§3.6.4 lines 580, 602).
- `PENDING_RECONCILIATION` as a separate state. §4.4.2 line 869 uses it as a synonym for capture-phase `UNKNOWN`; the working model draws it as `UNKNOWN` (rows 5, 7, 8) — see Open Questions 1.
- Payment-flow states (`AUTHORIZED`, `CAPTURE_PENDING`, `CAPTURED`, …) as operation states. They belong to the §5.2 aggregate flow (task 1.4-07).

## Mapping to the Payment flow

The operation machine is the per-action detail behind the §5.2 flow drawn in `state-payment.md`; each flow arrow that sends an external action corresponds to exactly one operation record. The mapping below is a cross-reference, not a second set of arrows.

| Payment flow (§5.2) | Operation | Operation status | Status |
| --- | --- | --- | --- |
| `CREATED` | `AUTHORIZE` | `CREATED` | [PROPOSED] — basis §3.6.1 (line 544); gate: ADR-014, task 5.1-03; Open Questions 3 |
| `AUTHORIZATION_PENDING` | `AUTHORIZE` | `SENT` | [SPECIFIED] §5.2 (line 962); §3.6.1 (line 546) |
| `REQUIRES_ACTION` | `AUTHORIZE` | `SENT` (challenge at Payment level) | [SPECIFIED] §3.6.1 (line 546); §3.6.2 (line 556) |
| `AUTHORIZED` | `AUTHORIZE` | `SUCCEEDED` | [SPECIFIED] §5.2 (line 962); §3.6.1 (line 546) |
| `CAPTURE_PENDING` | `CAPTURE` | `SENT` | [SPECIFIED] §5.2 (line 962); §3.6.1 (line 546) |
| `CAPTURED` | `CAPTURE` | `SUCCEEDED` | [SPECIFIED] §5.2 (line 962); §3.6.1 (line 546) |
| `VOID_PENDING` | `VOID` | `SENT` | [SPECIFIED] §5.2 (line 962); §3.6.1 (line 546) |
| `VOIDED` | `VOID` | `SUCCEEDED` | [SPECIFIED] §5.2 (line 962); §3.6.1 (line 546) |
| `REFUND_PENDING` | `REFUND` | `SENT` | [SPECIFIED] §5.2 (line 962); §3.6.1 (line 546) |
| `REFUNDED` | `REFUND` | `SUCCEEDED` | [SPECIFIED] §5.2 (line 962); §3.6.1 (line 546) |
| `FAILED` | any in-flight operation | `FAILED` | [PROPOSED] — which operation failed is by context; gate: ADR-004, task 1.6-04 |
| `UNKNOWN` / `RECONCILIATION_REQUIRED` | the in-flight operation (`AUTHORIZE`, `CAPTURE`, `VOID` or `REFUND`) | `UNKNOWN` / `RECONCILIATION_REQUIRED` | [SPECIFIED] §5.2 (line 960); §3.6.1 (line 546); entry threshold [PROPOSED] — Open Questions 1 |

## Notes

- **One record, one action.** The diagram is the `payment_operations` record (§6.4 line 1069); a payment may accumulate several operations (`AUTHORIZE`, then `CAPTURE`, then `VOID` or `REFUND`), each with its own lifecycle drawn here.
- **`FAILED` is an operation outcome, not a Payment-flow outcome.** A `VOID` or `REFUND` operation landing in `FAILED` has no named Payment-flow landing state (risks.md R-33); the operation diagram deliberately does not invent one.
- **No external calls inside a transaction.** The PSP call runs outside the Payment local transaction; the webhook handler commits the inbox record first and processes asynchronously (§3.6.3 lines 571-573).
- **Out of scope here, by design:** the Payment flow aggregate (task 1.4-07), Booking, Ticket and Event machines (tasks 1.4-01…1.4-03, 1.4-09, 1.4-10), sequence flows (block 1.5) and the canonical operation decision (ADR-014, task 5.1-03; transition matrix task 5.4-03).

## Open Questions

1. **`UNKNOWN` → `RECONCILIATION_REQUIRED` entry threshold (risks.md R-30).** §3.6.1 line 546 lists `RECONCILIATION_REQUIRED` as an operation status and §3.13 lines 792, 796-799 fix the check schedule and escalation thresholds, but no section fixes the status-flip moment. Row 6 reuses the working model of task 1.4-07 (variant B) and stays [PROPOSED]; `PENDING_RECONCILIATION` (§4.4.2 line 869) is treated as an alias for capture-phase `UNKNOWN`. Gate: ADR-004 (task 1.6-04) and ADR-014 (task 5.1-03).
2. **Terminal set (risks.md R-35).** `SUCCEEDED` and `FAILED` are drawn terminal as [PROPOSED]; §3.6.1 and §5.2 enumerate no terminal set for operations. Gate: ADR-014 (task 5.1-03) and the transition matrix of task 5.4-03.
3. **Entry guard for `[*]` → `CREATED` (risks.md R-36).** §3.6.1 line 544 fixes the record fields but not who creates an operation and when, per type. Row 1 is [PROPOSED]. Gate: ADR-014 (task 5.1-03) and migration 5.2-02.
4. **Resend from `UNKNOWN` / `RECONCILIATION_REQUIRED` (risks.md R-37).** No arrow back to `SENT` is drawn: §3.6.1 line 552 and §3.12 line 770 fix inquiry and manual retry on the original operation ID, but whether a resend with the same `operationId` is ever allowed, and under what guard, is not stated. Gate: ADR-014 (task 5.1-03).
5. **Payment-flow landing for a reliably failed `VOID` / `REFUND` operation (risks.md R-33).** The operation lands in `FAILED` (row 4), but no §5.2 Payment status is named for it; cross-referenced, not decided here. Gate: ADR-004 (task 1.6-04).
