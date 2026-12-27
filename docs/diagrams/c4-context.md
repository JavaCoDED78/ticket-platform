<!-- Conventions: living document for Sprint 1 diagram task 1.3-01 (docs/plan/superpowers/sprint1_agent_tasks.md). Every node and relationship cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation (each occurrence names its gate). The diagram is restricted to the seven context-level elements fixed by the task; the container-level view (task 1.3-02) and later-release infrastructure (§1.4 lines 94-95) are out of scope. Diagram-local ambiguities go to the Open Questions section at the bottom, not inline; project-level risks are registered in docs/architecture/risks.md. -->

# C4 Context Diagram

This document implements Sprint 1 task 1.3-01 (docs/plan/superpowers/sprint1_agent_tasks.md): it shows the C4 Context of the Highload Ticket & Event Platform — the seven context-level elements fixed by the task (Buyer, Organizer, Admin, Scanner, PSP, Keycloak, Platform) and every relationship between them, with each relationship labeled by what it does. It relies on docs/spec/v2_14.md sections §1.1, §1.4, §2.1, §3.1, §3.2, §3.3, §3.5.2, §3.5.3, §3.6, §3.7, §3.12, §3.13, §4.1, §4.2, §4.6, §4.7, §7.1, §13 (repository layout, line 1730) and §15 (Stage 0 deliverables, lines 1895-1899). Scope: context level only — the container-level view is a separate task (1.3-02), and later-release infrastructure is excluded from MVP per §1.4 (lines 94-95). Vocabulary follows docs/architecture/glossary.md; project-level open questions and risks are registered in docs/architecture/risks.md, and diagram-local ambiguities are listed in the Open Questions section at the bottom.

```mermaid
C4Context
title Ticket & Event Platform - C4 Context (MVP)

Person(buyer, "Buyer", "Customer buying tickets")
Person(organizer, "Organizer", "Event owner managing catalog and publication")
Person(admin, "Admin", "Operations staff (Admin API, four-eyes)")
Person(scanner, "Scanner", "Entry-gate ticket validation")
System_Ext(psp, "PSP", "External payment provider (MVP: emulator)")
System_Ext(keycloak, "Keycloak", "Identity provider (OIDC, JWT/JWKS)")
System(platform, "Ticket & Event Platform", "Highload Ticket & Event Platform (MVP: Modular Monolith)")

Rel(buyer, platform, "REST API: event search, booking, payment")
Rel(organizer, platform, "REST API: events, venues, seats, prices, quotas; publish")
Rel(admin, platform, "Admin API: reconciliation cases, operational actions (audit, four-eyes)")
Rel(scanner, platform, "Ticket validation: token, gate/device ID")
Rel(platform, psp, "Payment operations: authorize, capture, void, refund; status inquiry")
Rel(psp, platform, "Payment result webhook (signature checked in Payment adapter)")
Rel(buyer, psp, "3-D Secure challenge (browser redirect)")
Rel(buyer, keycloak, "OIDC sign-in (Authorization Code + PKCE)")
Rel(organizer, keycloak, "OIDC sign-in (Authorization Code + PKCE)")
Rel(admin, keycloak, "OIDC sign-in (Authorization Code + PKCE)")
Rel(scanner, keycloak, "OIDC sign-in (Authorization Code + PKCE)")
Rel(platform, keycloak, "JWT validation via cached JWKS")
```

*OIDC sign-in is drawn per actor; Mermaid C4 does not support group endpoints.*

## Nodes

All rows are [SPECIFIED] unless marked [PROPOSED].

| Element | Type | What it is | Spec evidence |
| --- | --- | --- | --- |
| Buyer | Person | End customer: searches events, creates and pays bookings; unique tickets are issued to the confirmed booking | §1.1 (line 41); §3.1 (line 209); §3.5.2 (lines 464-475); §3.7 (line 610); §4.1 (lines 815-822); §4.2 (lines 823-839, especially lines 831-835) |
| Organizer | Person | Event owner: manages events, venues, seats, prices and quotas; publishes and cancels events; edits only own events | §1.1 (line 42); §3.3 (lines 286-293, especially line 293); §4.7 (lines 906-911, especially line 908) |
| Admin | Person | Operations staff working through the protected Admin API: reconciliation cases and operational actions requiring a reason, an audit trail and four-eyes control for manual financial corrections | §3.12 (lines 738-773, especially lines 740, 770); §7.1 (line 1174) |
| Scanner | Person | Validates tickets at the entry gate: passes the ticket token and gate/device ID | §1.1 (line 47); §3.1 (line 209); §4.6 (lines 897-905, especially line 899) |
| PSP | System_Ext | External payment provider; at MVP the platform integrates against a PSP emulator | §1.4 (line 85); §3.1 (line 217); §3.6.1 (lines 532-553) |
| Keycloak | System_Ext | Identity provider: OIDC/OAuth2 sign-in for external actors, short-lived access JWT, roles and scopes; Keycloak roles do not replace module-level business-right checks | §3.1 (line 210); §3.2 (lines 262-279, especially lines 268-274, 278) |
| Platform | System | Highload Ticket & Event Platform — the system under design; at MVP a Modular Monolith: one deployable API application and a separate Worker runtime; C4 Context is a Stage 0 deliverable | §1.1 (lines 35-51); §2.1 (lines 105-124, especially line 107); §15 (lines 1895-1899) |

## Relationships

All rows are [SPECIFIED] unless marked [PROPOSED]. The four OIDC edges are listed as one grouped row; the diagram draws one edge per actor (see the footnote under the diagram).

| From | To | What the connection does | Spec evidence |
| --- | --- | --- | --- |
| Buyer | Platform | REST API: event search, booking creation and payment | §3.1 (line 209); §4.1 (lines 815-822); §3.5.2 (lines 464-475); §4.2 (lines 823-839) |
| Organizer | Platform | REST API: manages events, venues, seats, prices, quotas; launches publication | §3.3 (lines 286-293); §4.7 (lines 906-911, especially line 908); corroborating scope catalog:write §3.2 (line 274) |
| Admin | Platform | Admin API: reviews reconciliation cases and performs operational actions (reason, audit trail, four-eyes); no direct SQL | §3.12 (lines 740, 770); §7.1 (line 1174); corroborating scope admin:operations §3.2 (line 274) |
| Scanner | Platform | Ticket validation: passes ticket token and gate/device ID | §3.1 (line 209); §4.6 (lines 897-905, especially line 899); corroborating scope ticket:validate §3.2 (line 274) |
| Platform | PSP | Payment operations: authorize, capture, void, refund; status inquiry is the mandatory result path | §3.6.1 (lines 532-553, especially lines 536-542, 552); §3.13 (lines 774-812, especially line 792); MVP emulator §1.4 (line 85) |
| PSP | Platform | Payment result webhook; signature checked inside the Payment adapter | §3.1 (line 217); §3.6.3 (lines 565-577, especially lines 567, 569) |
| Buyer | PSP | 3-D Secure challenge (browser redirect); the client receives only safe URL/redirect metadata | §3.6.2 (lines 554-564, especially lines 556-557); §3.5.3 (lines 476-492, especially line 481); §4.2 (line 831) |
| Buyer, Organizer, Admin, Scanner (one edge per actor) | Keycloak | OIDC sign-in (Authorization Code + PKCE) | §3.2 (lines 262-279, especially lines 269-270); extension to Scanner is [PROPOSED] — see Open Questions item 1 |
| Platform | Keycloak | JWT validation via cached Keycloak JWKS | §3.1 (line 210) |

## Open Questions

1. **Scanner sign-in flow.** §3.2 (lines 269-270) fixes Authorization Code + PKCE for Web/Mobile clients and Client Credentials for service-to-service calls, but does not explicitly assign a sign-in flow to gate/scanner clients. Per the task decision (uniform OIDC label for all four external actors), the diagram draws "OIDC sign-in (Authorization Code + PKCE)" for the Scanner as well; this extension is [PROPOSED]. Related: §3.2 (line 273) lists roles ROLE_USER, ROLE_ORGANIZER, ROLE_ADMIN with no scanner-specific role, and §3.2 (line 278) states that Keycloak roles do not replace module-level business-right checks, so no bijective actor-to-role mapping is asserted in this document. Gate: next spec revision of §3.2 or a dedicated identity decision (the §16 ADR table, lines 2119-2142, contains no Keycloak/OIDC ADR).
2. **Replenishment rule.** New ambiguities found by later tasks are appended to this section, each with a named gate; project-level risks and deviations are registered in docs/architecture/risks.md.
