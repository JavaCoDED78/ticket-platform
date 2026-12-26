# Architecture Glossary

<!-- Conventions: living document for Sprint 1 glossary tasks 1.2-01..1.2-05 (docs/plan/superpowers/sprint1_agent_tasks.md). Every term cites docs/spec/v2_14.md as §x.y (lines N-M); line numbers refer to the current file state and must be re-verified whenever the spec is revised. Status labels: [SPECIFIED] = fixed directly by spec text; [PROPOSED] = derived/interpretive wording pending confirmation or formal fixation (named per entry, e.g. ADR-003). Keep every entry in the same template: Status, definition, Do not confuse with, Project example, Spec evidence. Open ambiguities go to the Open Questions section at the bottom, not inline. -->

This glossary is the single agreed vocabulary for the Highload Ticket & Event Platform architecture documents, diagrams and sprint deliverables. Each term is defined strictly from the technical specification (docs/spec/v2_14.md), cited in the form §x.y (lines N-M), so that reviewers can trace every definition back to the spec text. Two status labels are used:

- **[SPECIFIED]** — the wording or the substance of the term is fixed directly by the spec text.
- **[PROPOSED]** — the wording is derived or interpretive: it synthesizes spec usage but is not fixed verbatim there. Each [PROPOSED] note names where the wording gets confirmed or formally fixed (e.g. ADR-003 for Modular Monolith and runtime roles).

**MVP boundary (load-bearing for every term below):** on MVP the platform is a Modular Monolith — every module is a logical part of one codebase deployed as exactly two runtime applications, API and Worker (§2.1 line 107). No module is a separate deployable service at MVP: the spec states that module boundaries must not block later extraction of Inventory, Payment or Ticketing, but that such an option does not mean these processes must be created in MVP (§1.4 line 99). Bounded contexts inside the monolith scale together with their runtime role until they are extracted (§14.1 lines 1846-1848). Extraction is a future, ADR-gated step performed only after a measured bottleneck, isolation requirements, or the need for an independent release (§14.1 line 1848; §2.1 line 122).

## Module

**Status:** [SPECIFIED] §2.1 (lines 105-124), §13 (lines 1684-1772) — the spec fixes module ownership rules and the repository layout but gives no one-sentence dictionary definition; the synthesis below is [PROPOSED] wherever it adds wording beyond §2.1/§13 (to be confirmed in ADR-003, task 1.6-03).

A module is a logical unit of the monorepo under `modules/<name>` that implements one bounded context with its own PostgreSQL schema and versioned migrations (§2.1 line 109, §13 line 1771). Internally it is organized into the packages `api` / `application` / `domain` / `persistence` / `adapter` / `messaging` (§13 lines 1744-1760), and other code may reach it only through its public application interfaces in `api`. A module must not read or modify another module's tables; cross-module SQL JOINs, cross-schema FK constraints, shared JPA entities and shared business services are forbidden; dependencies point to public module APIs, cycles are prohibited and checked by ArchUnit; `domain` must not depend on Spring, JPA, REST, Temporal or messaging (§2.1 lines 113-120, §13 lines 1762-1772). Shared libraries under `libs/` contain technical code only (§2.1 line 124). At MVP there are exactly six modules: catalog, inventory, booking (including Workflow orchestration and Fraud rules), payment (PSP adapter + Ledger), ticketing, and operations (Admin API / reconciliation case views) (§13 lines 1693-1699).

**Do not confuse with:**
- **Service** — a service is an independently deployable runtime process with its own database ownership; a module is a logical unit inside the single monolith codebase, and turning into a service is only possible through ADR-gated extraction (§2.1 line 122, §14.1 line 1848).
- **Bounded Context** — a bounded context is the logical design boundary (DDD concept); the module is its code embodiment in the repository. In this project each bounded context is implemented as a module (§15 line 1924), but the spec does not formalize a strict one-to-one rule — see Open Questions.

**Project example:** `modules/inventory` owns the Inventory schema and is the authoritative owner of seat status and GA quotas (§2.2 line 131, §3.4 lines 316-320). Fraud is not a separate module: the Fraud Rule Engine is implemented inside `modules/booking` behind a separate interface and a separate data schema (§2.5 line 193, §3.8 line 633; formalization is task 1.3-06).

**Spec evidence:** §2.1 (lines 105-124) — module ownership rules, single schema per module, extraction by ADR, technical-only shared libs; §13 (lines 1684-1772) — repository layout, internal module structure, dependency rules; §15 (line 1924) — "modules по bounded contexts".

## Service

**Status:** [SPECIFIED] §2.1 (line 122), §7.1.3 (lines 1195-1199), §14.1 (line 1848) — the spec attributes these properties to a "deployable service" but gives no verbatim dictionary definition; the definitional wording is [PROPOSED] pending ADR-003 (task 1.6-03).

A service is an independently deployable runtime process with its own database ownership, deployment, health/SLO targets and contract tests (§14.1 line 1848; §13 line 1772). At MVP no domain service exists: the platform is a Modular Monolith deployed as exactly two runtime applications — API and Worker — built from one monorepo and one module set (§2.1 line 107, §1.4 line 99, §19 line 2202). Extracting a module (Inventory, Payment or Ticketing) into a service is a future step allowed only upon a measured bottleneck, isolation requirements, or the need for an independent release (§14.1 line 1848), formalized by an ADR (§2.1 line 122; §20 item 10, line 2231), with the extraction criteria fixed in ADR-003 (§16 line 2123). After extraction the module's public application contract is preserved and the transport is adapted via gRPC or HTTP; calls must never bypass the data owner's public API (§7.1.3 line 1197).

**Do not confuse with:**
- **Module** — a module lives inside the monolith codebase and shares the runtime; a service is a separately deployable process with a separate database.
- **API / Worker application** — these are the two runtime roles of the monolith, not extracted services; they scale independently of each other, but bounded contexts inside them scale together with their role (§9.5 line 1461, §14.1 line 1846).

**Project example:** there is no domain service at MVP. A hypothetical future `payment` service would own the Payment schema in its own database and get its own deployment, health/SLO and contract tests (§14.1 line 1848), reachable through a gRPC/HTTP adapter that preserves the payment application contract (§7.1.3 line 1197). Note: `tools/psp-emulator` (§13 line 1710) is test tooling for the MVP PSP integration (§1.4 line 89), not a domain service.

**Spec evidence:** §2.1 (line 122) — extraction by ADR, contract preserved, data ownership moves to a separate DB; §7.1.3 (lines 1195-1199) — transport adaptation, no bypassing the public API; §14.1 (lines 1846-1848) — extraction triggers and post-extraction ownership; §16 (line 2123) — ADR-003 formalizes the criteria.

## Bounded Context

**Status:** [SPECIFIED] §2.1 (line 107), §3 (lines 199-223) — the spec fixes what bounded contexts must have (explicit public interfaces, own data models) and where their code lives, but the dictionary-style definition below is a [PROPOSED] synthesis of that usage (to be confirmed in ADR-003, task 1.6-03).

A bounded context is a logical DDD boundary: a self-contained business area with its own data model and an explicit public interface (§2.1 line 107: bounded contexts remain separate logical modules with explicit public interfaces and their own data models). In this project each bounded context is implemented as a monorepo module (§15 line 1924), owns its REST controllers and DTOs inside the API Application (§3.1 line 205), and publishes its own OpenAPI fragment that is assembled into the public specification at build time (§3.1.2 line 243). A bounded context is not a deployment unit at MVP: it scales together with its runtime role inside the Modular Monolith (§14.1 line 1846), and inter-module calls are typed in-process application interfaces, not gRPC (§3.1 line 221).

**Do not confuse with:**
- **Service / microservice** — a bounded context is logical; it does not have to be, and at MVP is not, independently deployable.
- **Module** — the module is the code embodiment of a bounded context in the repository; the one-to-one correspondence is implied by §15 line 1924 but not formalized (see Open Questions).

**Project example:** the Inventory bounded context is embodied by `modules/inventory`, owns the Inventory schema (seat status and quotas, §2.2 line 131), and exposes its REST controllers and OpenAPI fragment through the API Application (§3.1 line 205, §3.1.2 line 243).

**Spec evidence:** §2.1 (line 107) — bounded contexts as separate logical modules; §3 (lines 199-223) — per-context REST ownership inside the API Application; §3.1.2 (line 243) — per-context OpenAPI fragments; §15 (line 1924) — modules organized by bounded contexts.

## API role (API Application)

**Status:** [SPECIFIED] §14.1 (lines 1841-1843), §3.1 (lines 201-223), §13 (lines 1690-1691, 1764) — responsibilities are fixed verbatim by the spec; the single-sentence definition is a [PROPOSED] condensation of them.

The API role is one of exactly two MVP runtime roles: the deployable application that serves external REST requests (§14.1 lines 1841-1843), located at `applications/ticket-platform-api` with external REST API, security and runtime wiring (§13 line 1691). It hosts the edge layer: external REST/OpenAPI in which each bounded context owns its controllers and DTOs (§3.1 lines 203-205); JWT validation against cached Keycloak JWKS with `iss`, `aud`, `exp`, `nbf`, `kid` and signature-algorithm checks; basic scopes/roles validation and propagation of the verified security context (§3.1 lines 210-212); `traceparent`, correlation ID and request ID propagation (§3.1 line 213); payload size limits, timeouts, parallelism limits and endpoint-specific rate limits (§3.1 lines 214-215); and PSP webhook routing into the Payment API, where the signature is verified inside the Payment adapter (§3.1 line 217). It makes no business ownership decisions about Booking, Event or Payment — access checks to a concrete resource are performed in the domain module (§3.1 line 219). It depends on the public module APIs, never on other modules' repositories/entities (§13 line 1764). At MVP no separate Gateway/BFF deployable is required (§3.1 lines 203, 223), and gRPC is not used to call modules of one application (§3.1 line 221).

**Do not confuse with:**
- **Worker role** — the API role serves synchronous external REST requests; the Worker role runs Temporal Workers, the Command Dispatcher, the Payment-event relay, the webhook inbox handler and reconciliation jobs (§14.1 lines 1843-1844).
- **Gateway/BFF** — at MVP this is not a separate deployable: the edge functions live inside the API Application itself (§3.1 lines 203, 223). An Ingress/reverse proxy may stand in front for TLS termination and routing, but it is not the API Application (§3.1 line 205).

**Project example:** `applications/ticket-platform-api` serves the client checkout REST endpoints and routes PSP webhooks to the payment adapter (§13 lines 1690-1691, §3.1 line 217).

**Spec evidence:** §14.1 (lines 1841-1843) — API Application as a runtime role serving REST requests; §3.1 (lines 201-223) — full edge-layer responsibility list, no business decisions, no mandatory Gateway, no gRPC inside one application; §13 (lines 1690-1691, 1764) — repository location and dependency rule.

## Worker role (Worker Application)

**Status:** [SPECIFIED] §14.1 (lines 1841-1844), §2.5 (lines 180-189), §13 (lines 1692, 1760, 1765) — duties are fixed verbatim by the spec; the single-sentence definition is a [PROPOSED] condensation of them.

The Worker role is the second MVP runtime role: a separate Temporal Worker runtime process from the same monorepo and module set (§2.1 line 107), located at `applications/ticket-platform-worker` (§13 line 1692). It runs Temporal Workers, the Command Dispatcher, the relay of Payment events, the webhook inbox handler and reconciliation jobs (§14.1 line 1844). It calls the same typed module application interfaces as the API Application (§2.5 line 180) and depends on public module APIs plus Workflow/Activity adapters (§13 line 1765). The Payment-result relay wires Payment into Booking at the Worker application wiring level without any `payment → booking` code dependency: Payment changes state and writes an event into `outbox_events` of its own schema in one transaction; a polling relay in the Worker reads the event and passes it to Booking's input adapter; Booking idempotently (inbox by `eventId`) records the `PAYMENT_RESULT` command into `workflow_command_outbox`; the Command Dispatcher sends the Signal to the Workflow (§2.5 lines 182-189). This path is mandatory at MVP and is not migrated to Kafka after CDC is connected (§2.5 line 189). Temporal Workflow definitions are separated from Activities, and Workflow code never accesses JPA directly (§13 line 1760).

**Do not confuse with:**
- **API role** — the Worker role runs durable asynchronous processes and relays; it does not serve external REST requests (§14.1 lines 1843-1844).
- **Temporal (the service)** — Temporal is external infrastructure that executes long-lived processes (§2.2 line 137); the Worker Application is the platform's own process that hosts the Workers.

**Project example:** `applications/ticket-platform-worker` runs the Booking Workflow orchestration (Workflow code lives in the booking module, §13 line 1696) and the Payment-result relay described in §2.5 lines 182-189.

**Spec evidence:** §14.1 (lines 1841-1844) — Worker Application duty list; §2.5 (lines 180-189) — same interfaces, relay protocol, no payment→booking dependency; §13 (lines 1692, 1760, 1765) — repository location, Workflow/JPA separation, dependency rule; §2.2 (line 137) — Temporal as infrastructure, not business state owner.

## Open Questions

1. **Is the bounded-context ↔ module correspondence strictly one-to-one, and how does the Fraud schema fit the "one module, one schema" rule?** The spec fixes that modules are organized by bounded contexts (§15 line 1924) and that each module owns its own schema (§2.1 line 109, §13 line 1771), but Fraud is described as an internal module of Booking with a separate interface and a separate data schema (§2.5 line 193, §3.8 line 633) that does not appear in the §2.2 source-of-truth table. What stays open: whether Fraud's schema is a second schema inside the booking module's ownership (and which migrations rule applies), and whether "module = bounded context" may be relied upon as a strict invariant in diagrams and ArchUnit rules. This glossary therefore marks the 1:1 correspondence as [PROPOSED]. Gates task 1.3-06 (fix fraud placement) and the formal fixation in ADR-003 (task 1.6-03).
2. **Are the synthesized definitions of Module, Service and Bounded Context acceptable as the project vocabulary?** The spec uses these terms consistently but never defines them dictionary-style; the definitions above synthesize §2.1, §3 and §13 usage and are labeled [PROPOSED] accordingly. What stays open: confirmation of the wording (not of new requirements) so that downstream glossary tasks 1.2-02..1.2-05 and Sprint 1 diagrams/tables (tasks 1.3-01..1.3-07) can reuse these terms without re-deriving them. Fixed in ADR-003 (task 1.6-03).
