# Sequence Diagram: Ticket validation by two scanners — exactly one `ACCEPTED`

<!-- Conventions: participant labels use plain words only (no brackets); participant
     short names are domain terms. Arrow labels are the operation/result
     on the wire. `Note` rows are shown in the Steps table as "Note: ..."; they do
     not count as arrows. This document is design-only: no code is written here.
     Sources: docs/spec/v2_14.md §3.7, §4.6, §5.4, §5.5, §6.5, §7.1, §11.2
     scenario 11; docs/diagrams/state-ticket.md row 2.
     Participants: ScannerA, ScannerB, API (REST adapter), Ticketing. -->

## Introduction

Sprint 1, task 1.5-15. Two scanners submit the same ticket token at the
same time. Validation is a conditional atomic `ISSUED -> USED` transition
in Ticketing, so exactly one request commits — the first committed
transition wins, regardless of arrival order. The winner gets `ACCEPTED`;
the other gets `ALREADY_USED`. Both attempts are audited. Arrival order
does not matter: the diagram draws ScannerA first only to show one
possible interleaving, the guard decides the outcome.

**Done when:** exactly one `ACCEPTED`; the second request gets
`ALREADY_USED`; both attempts are in the audit; every `[PROPOSED]`
decision carries a gate; new open questions are recorded (see Open
Questions).

## Arbitration

The precondition for both attempts is one ticket in `ISSUED` (one
`ticketId`, one `ticketIssuanceId`, one seat or one
`booking_item_unit`), scanned at two devices. Both attempts reach
Ticketing through the REST adapter; the race is decided inside Ticketing
by the commit order of the conditional atomic update.

| Guard / mechanism | Winner | Loser sees |
|---|---|---|
| Conditional atomic `ISSUED -> USED` commits only while the ticket is `ISSUED` (spec §4.6, §3.7) | First committed request: `ACCEPTED` | `ALREADY_USED` — ticket no longer `ISSUED`, no second transition |
| Sequential repeat after `USED` follows the same rule (spec §4.6 step 5) | — | `ALREADY_USED` or another domain refusal, no state change |

## 1. Two scanners, one token

```mermaid
sequenceDiagram
    participant ScannerA
    participant ScannerB
    participant API as REST adapter
    participant Ticketing
    Note over ScannerA,Ticketing: Precondition: ticket ISSUED, one ticketId and ticketIssuanceId, same token scanned at two devices (spec section 4.6, 3.7)
    ScannerA->>API: validate(ticket token, gateId, deviceId) — scope ticket:validate
    API->>Ticketing: validate(ticket token, gateId, deviceId) — check authenticity and state
    Ticketing-->>API: ACCEPTED — conditional atomic ISSUED to USED, first committed wins
    API-->>ScannerA: ACCEPTED
    Note over Ticketing: Audit winner: time, gate and device ID, outcome (spec section 4.6, 3.7)
    ScannerB->>API: validate(ticket token, gateId, deviceId) — same token, other device
    API->>Ticketing: validate(ticket token, gateId, deviceId) — check authenticity and state
    Ticketing-->>API: ALREADY_USED — ticket no longer ISSUED, no second transition
    API-->>ScannerB: ALREADY_USED
    Note over Ticketing: Audit loser: time, gate and device ID, outcome — both attempts audited
```

### Steps

1. Note: Precondition: ticket ISSUED, one ticketId and ticketIssuanceId, same token scanned at two devices (spec section 4.6, 3.7)
2. ScannerA->>API: validate(ticket token, gateId, deviceId) — scope ticket:validate
3. API->>Ticketing: validate(ticket token, gateId, deviceId) — check authenticity and state
4. Ticketing-->>API: ACCEPTED — conditional atomic ISSUED to USED, first committed wins
5. API-->>ScannerA: ACCEPTED
6. Note: Audit winner: time, gate and device ID, outcome (spec section 4.6, 3.7)
7. ScannerB->>API: validate(ticket token, gateId, deviceId) — same token, other device
8. API->>Ticketing: validate(ticket token, gateId, deviceId) — check authenticity and state
9. Ticketing-->>API: ALREADY_USED — ticket no longer ISSUED, no second transition
10. API-->>ScannerB: ALREADY_USED
11. Note: Audit loser: time, gate and device ID, outcome — both attempts audited

## Operation IDs

Every validation attempt carries the ticket identity; attempts are
distinct by `gateId`/`deviceId`, and every attempt is audited
separately (spec §3.7, §4.6). No idempotency key is fixed for
validation — see Open Questions 4.

| Operation | Business ID | Notes |
|---|---|---|
| Validation attempt | `ticketId` / `ticketIssuanceId` + `gateId`/`deviceId` | Token looked up by hash or `jti` — format `[PROPOSED]`, Open Questions 2 |
| Winner transition | `ticketId` | One `ISSUED -> USED` per ticket, first committed wins |
| Audit | `ticket_validation_log` row per attempt | Time, gate/device ID, outcome (spec §3.7, §6.5) |

## Commit boundaries

1. **Validation winner** — the conditional atomic `ISSUED -> USED`
   commits only while the ticket is `ISSUED`; only the winner gets
   `ACCEPTED` (spec §4.6 steps 3–4, §3.7).
2. **Validation loser** — no state change: the guard `status = ISSUED`
   fails and the request gets `ALREADY_USED` (spec §4.6 step 5).
   The exact guard mechanism form is `[PROPOSED]` — Open Questions 6.
3. **Audit** — every attempt (winner and loser) is written to
   `ticket_validation_log` with time, gate/device ID and outcome, and
   the status change to `ticket_status_history` (spec §3.7, §6.5).
   Publication for analytics is not drawn — Open Questions 5.
4. **No external calls inside a transaction** — validation is a local
   conditional update in Ticketing; the REST adapter only forwards
   the request (spec §7.1).

## Invariants

- Exactly one `ISSUED -> USED` per ticket, including under parallel
  scanning (spec §5.5 line 1003, §3.7 line 625, §11.2 scenario 11).
- `ACCEPTED` is returned only to the winner (spec §4.6 step 4).
- A repeat or parallel request gets `ALREADY_USED` or another domain
  refusal, with no state change (spec §4.6 step 5).
- `USED` has no automatic exit: a validated ticket never returns to
  `ISSUED` or moves to `CANCELLED`/`REFUNDED` automatically
  (`state-ticket.md` row 2).
- Both attempts are audited with time, gate/device ID and outcome
  (spec §3.7, §4.6 step 6).

## Mapping

| Item | Predecessor |
|---|---|
| Winner transition `ISSUED -> USED` | `state-ticket.md` row 2 |
| Race against annulment (`ISSUED -> CANCELLED`) | `seq-refund-vs-validation.md` — different competitor, same guard |
| Validation steps | spec §4.6 steps 1–6, §3.7 lines 616–625 |
| Mandatory scenario | §11.2 scenario 11 (line 1562): one QR on several devices — at most one `ACCEPTED` |

## Notes

- The REST adapter is drawn as a participant: §7.1 line 1168 names
  `REST adapter -> Ticketing: проверка билета`, and the contract is
  `POST /tickets/validate` (task 1.7-05). Scope `ticket:validate`
  (spec §3.1.2 line 274).
- The race is per ticket. A Reserved Seating order has one ticket per
  seat, a General Admission order of quantity `N` has `N` tickets, one
  per `booking_item_unit` (spec §3.7, §6.5).
- Token format (hash vs signed `jti`, `key_id`, rotation) is out of
  scope here and belongs to ADR-013 (spec §3.7 line 623).
- Offline turnstile mode is out of MVP scope (spec §3.7 line 627).
- No code is written here; this document is a design input for tasks
  1.7-05, 6.1-01, 6.1-02 and 6.2-01.

## Recovery after a crash at each commit

Crash point means: the commit has happened, the next step has not. Durable state is only the committed rows plus `outbox_events` / `workflow_command_outbox`; an uncommitted transaction is lost and retried by its stable ID. Infrastructure DR (§14.4) and RPO/RTO (§9.4) are out of scope here. Recovery uses only mechanisms already fixed in the spec or this diagram; gaps are registered in `docs/architecture/risks.md` (R-66–R-72, task 1.5-16).

| # | Commit | Crash point | Who recovers | How | Guard / idempotency | Invariant |
|---|---|---|---|---|---|---|
| 1 | Winner `USED` — conditional `ISSUED → USED` on `ticket_id` + version, `used_at` set | After `USED` commit, before audit write | Ticketing | Re-checks by `ticket_id`: the ticket is already `USED`, so a repeat validation gets `ALREADY_USED` or another domain refusal, no state change (§3.7 lines 616, 625; §4.6 line 903) | Conditional guard on `ticket_id` + version; `used_at` set once | At most one `USED` per ticket (§3.7 line 625; §11.2 scenario 11) |
| 2 | Audit — every attempt (winner and loser) written to `ticket_validation_log` with time, gate/device ID and outcome; status change to `ticket_status_history` (§3.7, §6.5) | After `USED` / rejection, before audit | Ticketing | Audit is written from the committed outcome; a repeat validation re-issues only the attempt row, never a second `USED` (§3.7 lines 616–617) | Same `ticket_id`; attempt row keyed to the outcome | Audit covers winner and loser alike |
| 3 | Loser rejection — no write (the ticket is no longer `ISSUED`: `USED` / `CANCELLED` / `REFUNDED`) | Any crash | Validator | Re-reads the ticket status; the rejection is a read-only result, nothing to recover (§3.7 line 613) | Terminal states never transition back | `REFUNDED` never returns to `ISSUED` |
| 4 | Validation result returned — `ACCEPTED` (winner) / `ALREADY_USED` (loser) | After commit, before response | Client | Re-scans / retries: the ticket is already `USED`, so the request gets `ALREADY_USED` or another domain refusal, no state change (§3.7 lines 616, 625; §4.6 line 903) | Status guard: ticket no longer `ISSUED`; idempotency-key form open (Open Question 4) | No second `USED` |
| — | Transaction rolls back (no commit) | Before any commit | Validator | No `USED` write exists; the loser retries and re-enters the guard race (§3.7 lines 616, 625) | `ticket_id` + version guard | No partial validation |

Audit durability vs the `USED` commit is not fixed (Open Question 5) — recovery assumes the audit is derivable from the committed `USED` fact; if audit is required before response, see risks.md R-71.

## Open Questions

1. **Loser code for a ticket that left `ISSUED` by annulment.** §4.6
   fixes `ALREADY_USED` or another domain refusal but names no code for
   a `CANCELLED`/`REFUNDED` ticket. Gate: task 1.7-05, task 6.2-01.
   Cross-reference R-61.
2. **Token format: hash or signed `jti`.** §3.7 line 623 fixes only
   that details are fixed in ADR-013. Drawn neutrally as an
   authenticity check. Gate: ADR-013 (tasks 6.1-01, 6.1-02).
   Cross-reference R-09.
3. **Code for an unknown or invalid token.** §4.6 names no code for a
   token that matches no ticket or fails authenticity; a domain refusal
   without a state change is drawn only implicitly. Gate: task 1.7-05,
   task 6.2-01. Doc-local: the refusal behaviour is fixed, only the
   vocabulary is open.
4. **Idempotency of validation itself.** §4.6 fixes the loser result
   (`ALREADY_USED`) but names no idempotency key for `validate`; every
   scan is drawn as a distinct attempt (different `gateId`/`deviceId`),
   each audited. Gate: task 1.7-05, task 6.2-01. Doc-local: the result
   is fixed, only the key form is open.
5. **Publication of the result for analytics.** §4.6 step 6 fixes
   that the result is audited and published for analytics, but no
   mechanism is fixed and MVP has no Kafka/ClickHouse. Audit is drawn,
   publication is not. Gate: ADR-021 (task 11.1-01).
6. **Guard mechanism form.** The conditional atomic update is fixed
   as behaviour (§4.6, §3.7), but its exact form (`WHERE status =
   'ISSUED'` vs row lock) is `[PROPOSED]`. Gate: task 6.2-01.
   Cross-reference `seq-refund-vs-validation.md` Open Question 6.

## Traceability

| Task | Item |
|---|---|
| 1.5-15 | Two scanners, one token, exactly one `ACCEPTED` |
| 1.4-09 | Ticket state machine, `ISSUED -> USED` (`state-ticket.md` row 2) |
| 1.5-12 | Validation vs annulment race (`seq-refund-vs-validation.md`) |
| 1.7-05 | Ticketing OpenAPI draft: `ACCEPTED`/`ALREADY_USED` codes |
| 6.1-01, 6.1-02 | ADR-013: token format, `key_id`, rotation |
| 6.2-01 | Ticket transition matrix unit test |
| 11.1-01 | ADR-021: ClickHouse/AI projections |
