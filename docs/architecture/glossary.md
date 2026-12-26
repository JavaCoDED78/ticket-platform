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

## Hold

**Status:** [SPECIFIED] §3.4.1 (lines 324-345), §3.4.2 (lines 346-357), §3.4.4 (lines 382-397), §3.5.1 (lines 438-462) — the spec fixes the HELD state, the `hold` command, the TTL and the initiator directly; the hold status is named HELD (decision recorded in risks.md R-11, resolved).

Hold is the temporary reservation of inventory while a checkout/authorization is in progress. Status before: AVAILABLE; status after: HELD. Command: `hold` (§7.1 line 1170; canonical DTO name in the sprint plan line 314, task 3.3-02). For Reserved Seating, hold atomically moves the selected AVAILABLE seats to HELD (§3.4.1 line 337); for several seats the operation locks/updates rows in a stable order, executes all changes in one local transaction and rolls back the whole operation if any seat is unavailable and the business request requires all-or-nothing (§3.4.1 lines 339-343), guarded by an idempotency key and `reservationId` (line 344). For General Admission, the authoritative quota counter is kept per `(eventId, ticketTypeId)` and reserve is a conditional atomic SQL update checking `available_quantity >= requested_quantity` (§3.4.2 line 348); each accepted item with quantity N creates N `booking_item_units` in Booking (line 354), and the Inventory reservation stores quantity, `reservationId`, `bookingId`, deadline, offer version and state — a repeat with the same `reservationId` and payload returns the previously stored result (line 356). Initiator: the Booking Workflow after Fraud Check, calling the Inventory public application interface — the REST adapter never reserves directly (§7.1 lines 1167, 1170; §3.5.1 line 447; §4.2 lines 828-829). `reservationId` is saved before the first Inventory call and is unchanged across retries (§3.5.1 lines 445, 454; §5.5 line 993); the command is idempotent by `reservationId` — same ID and payload return the same result, a different payload is a conflict (§3.5.1 line 448). Hold sets `hold_expires_at`, stored in PostgreSQL as the authoritative business deadline; the default TTL is 10 minutes with no extension in MVP (§3.4.4 line 384). After a successful hold, Booking records `HELD` and an immutable price snapshot (§3.5.1 line 449; §4.2 line 829) and the API returns `202 Accepted` with `bookingId`/`statusUrl`; the client sees `HELD` via polling (§3.5.1 line 450; §4.2 line 830).

**Do not confuse with:**
- **Allocation** — HELD is a temporary, TTL-bound reservation without any payment confirmation; ALLOCATED follows a confirmed payment authorize and cannot expire automatically (§3.4.3 lines 363-364).
- **Block** — a hold is a customer-driven temporary reservation with a deadline; BLOCKED is an administrative exclusion from sale with no TTL (§3.4.3 lines 366, 376).

**Project example:** a client calls `POST /bookings`; Booking creates `HOLD_PENDING` and saves `reservationId`, the Workflow runs Fraud Check and calls Inventory `hold`, which atomically moves the selected seats `AVAILABLE → HELD` (or decrements the GA counter); the API returns `202` and the client polls `statusUrl` until it sees `HELD` (§3.5.1 lines 444-450).

**Spec evidence:** §3.4.1 (lines 324-345) — RS atomic `AVAILABLE → HELD`, stable order, all-or-nothing, idempotency key; §3.4.2 (lines 346-357) — GA counter per `(eventId, ticketTypeId)`, conditional update, reservation record and repeat semantics; §3.4.4 (lines 382-397) — `hold_expires_at`, 10-minute TTL, sweeper ownership; §3.5.1 (lines 438-462) — durable creation, `reservationId` before the call, idempotent hold, `HELD` + price snapshot; §4.2 (lines 823-839) — RS purchase flow; §7.1 (lines 1167, 1170) — initiator rules.

## Allocation

**Status:** [SPECIFIED] §3.4.3 (lines 358-381), §3.4.4 (line 390), §4.2 (lines 823-839), §5.3 (line 972), §5.5 (lines 983-1010) — the spec fixes the ALLOCATED state, the `allocate` command and the expiry/allocate race rule directly.

Allocation covers the ALLOCATED inventory state and the `allocate` command that produces it. ALLOCATED means the resource is allocated against a confirmed payment authorization and cannot expire automatically (§3.4.3 line 364); it sits on the main path `AVAILABLE → HELD → ALLOCATED → SOLD` (line 368). Status before: HELD; status after: ALLOCATED. The transition happens on a successful authorize: Inventory checks the hold and moves `HELD → ALLOCATED` (§4.2 line 832); the command is a conditional transactional command checking `reservationId` match, hold validity (TTL against database time) and sales state, and the expiry/allocate race is won by exactly one transition (§3.4.4 line 390; sprint plan line 350, task 3.5-06). The rule applies to both Reserved Seating (per seat) and General Admission (per quota counter unit for the concrete `(eventId, ticketTypeId)`). Unknown payment outcome is not failure: an unknown capture keeps the resource in ALLOCATED until reconciliation (§5.5 line 997; §4.5 line 887; §3.4.4.1 line 400). Initiator: the Booking Workflow (§7.1 line 1170); the command is idempotent (§5.3 line 972) and tied to stable business IDs (§4.2 line 838).

**Do not confuse with:**
- **Hold** — ALLOCATED exists only after a confirmed authorize and never expires on its own; HELD is temporary and TTL-bound (§3.4.3 lines 363-364).
- **Sale** — allocated does not mean sold: SOLD is fixed only after a reliably confirmed capture (§3.4.3 line 368; §4.2 line 834).

**Project example:** authorize succeeds → Inventory checks the hold and moves the seats `HELD → ALLOCATED`; Payment sends capture; if the capture result is unknown, the seats stay ALLOCATED and no release happens before reconciliation (§4.2 lines 832-833; §4.5 line 887).

**Spec evidence:** §3.4.3 (lines 358-381) — ALLOCATED definition and main path; §3.4.4 (line 390) — conditional allocate command, race rule; §4.2 (lines 823-839) — RS flow authorize → allocate; §4.5 (lines 878-896) — unknown capture keeps ALLOCATED; §5.3 (line 972) — command checks and idempotency; §5.5 (line 997) — unknown capture holds the resource in ALLOCATED.

## Sale

**Status:** [SPECIFIED] for the SOLD state and the ALLOCATED → SOLD transition — §3.4.3 (lines 358-381), §4.2 (lines 823-839), §4.5 (lines 878-896), §5.5 (lines 983-1010); the command NAME `confirmSold` is [PROPOSED] — it is taken from the sprint plan (line 314, task 3.3-02) while the spec text lists "sold" for the same command (§7.1 line 1170) and calls the command class "confirm" (§5.3 line 972); see Open Questions item 3.

Sale is one entry covering the `confirmSold` command and the SOLD state together. SOLD means the payment is confirmed and the sale is fixed (§3.4.3 line 365); status before: ALLOCATED; status after: SOLD. The transition `ALLOCATED → SOLD` happens only on a reliably confirmed capture (§3.4.3 line 368; §4.2 line 834); even if a cancel command arrives before the Inventory confirmation completes, the Workflow first fixes `ALLOCATED → SOLD` and only then starts the full refund (§4.5 line 888). Initiator: the Booking Workflow (§7.1 line 1170 lists "sold" for this command; the sprint plan canonicalizes the DTO name as `confirmSold`, line 314). The command is idempotent — "confirm" belongs to the idempotent command list (§5.3 line 972) — and every command is tied to stable `bookingId`/`reservationId`/`paymentId`/`paymentOperationId`/`ticketIssuanceId`, so a repeat creates no new business effect (§4.2 line 838). After the sale, Ticketing issues the ticket(s) and Booking becomes `CONFIRMED` (§4.2 line 835). A sold resource never returns to sale on its own: `SOLD → AVAILABLE` only after a successful refund, cancellation of all valid tickets and open sales (§3.4.3 line 374; §4.5 line 888), and `SOLD → BLOCKED` after successful compensation and ticket cancellation when sales are closed (§3.4.3 line 375) — see Return to sale.

**Do not confuse with:**
- **Allocation** — ALLOCATED is a payment-authorized but not yet sold resource; SOLD is fixed only after a reliably confirmed capture (§3.4.3 lines 364-365).
- **Return to sale** — Sale fixes the sale; Return to sale only reopens an already-sold resource after a refund (§3.4.3 lines 374-375).

**Project example:** capture is confirmed → Inventory moves the seats `ALLOCATED → SOLD`, Ticketing issues the tickets and Booking becomes `CONFIRMED`; a later refund moves the resource only through the Return to sale path (§4.2 lines 834-835; §3.4.3 line 374).

**Spec evidence:** §3.4.3 (lines 358-381) — SOLD definition, main path, post-sale returns; §4.2 (lines 823-839) — capture → SOLD → tickets → CONFIRMED, stable business IDs; §4.5 (lines 878-896) — SOLD fixed before refund when cancel races capture; §5.3 (line 972) — confirm is idempotent; §7.1 (line 1170) — "sold" command listing; sprint plan (line 314) — canonical name `confirmSold`.

## Block

**Status:** [SPECIFIED] §3.4.3 (lines 358-381) — the spec fixes the BLOCKED state and the administrative-only `AVAILABLE ↔ BLOCKED` transitions; the initiator attribution (admin/organizer pathways) is [PROPOSED] wording synthesized from §7.1 lines 1167, 1173, gated on sprint tasks 3.4-10/3.4-11 (see Open Questions item 4).

Block covers the BLOCKED state and its administrative transitions. BLOCKED means the seat or quota is excluded from sale (§3.4.3 line 366); status before: AVAILABLE; status after: BLOCKED, and vice versa for unblock. The transitions `AVAILABLE → BLOCKED` and `BLOCKED → AVAILABLE` are performed only by an administrative command under business rules (§3.4.3 line 376); the sprint plan adds that seat block/unblock is rejected from HELD/SOLD (line 337, task 3.4-10) and that blocking part of a GA quota preserves the sum invariant (line 338, task 3.4-11). For Reserved Seating the unit is a concrete seat; for General Admission the unit is a portion of the quota counter for a concrete `(eventId, ticketTypeId)` pair, and the capacity invariant `AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY` keeps holding (§5.5 line 989). A related administrative operation is the GA quota change: it addresses a concrete `(eventId, ticketTypeId)` pair, a decrease affects only AVAILABLE and is rejected if the new quota falls below `HELD + ALLOCATED + SOLD + BLOCKED` (§3.4.4.1 line 402) — it adjusts the AVAILABLE counter, it does not put resources into BLOCKED. Initiator: admin/organizer — the REST adapter may perform only permitted read/organizer operations on Inventory (§7.1 line 1167) and Catalog → Inventory carries publication, quotas, prices and sales close (§7.1 line 1173); every block/unblock is audited with actor and reason (sprint plan line 339, task 3.4-12). Block is not payment-driven and has no TTL.

**Do not confuse with:**
- **Sales close (event_sales_state)** — the sales-close command atomically changes the event sales state and rejects new hold/allocate, but it does not BLOCK existing resources; active HELD are released by separate idempotent commands (§3.4.4.1 line 400).
- **Hold** — BLOCKED is an administrative exclusion with no deadline; HELD is a temporary customer hold bounded by `hold_expires_at` (§3.4.3 line 366; §3.4.4 line 384).

**Project example:** an organizer blocks a damaged seat row: an administrative command moves those seats `AVAILABLE → BLOCKED` with an actor/reason audit record; the seats stay excluded from sale until an explicit `BLOCKED → AVAILABLE` command (§3.4.3 lines 366, 376; sprint plan line 339).

**Spec evidence:** §3.4.3 (lines 358-381) — BLOCKED definition, administrative-only transitions; §3.4.4.1 (lines 398-405) — quota-change command and its AVAILABLE-only effect; §5.5 (line 989) — sum invariant per `(eventId, ticketTypeId)`; §7.1 (lines 1167, 1173) — organizer operations and Catalog → Inventory pathways; sprint plan (lines 337-339) — seat/GA block tasks and audit.

## Release

**Status:** [SPECIFIED] §3.4.3 (lines 358-381), §3.4.4 (lines 382-397), §3.4.4.1 (lines 398-405), §4.5 (lines 878-896), §5.3 (line 972), §5.5 (lines 983-1010) — the spec fixes the `release` command, its guards, the release-before-hold protocol and the compensatory ALLOCATED → AVAILABLE rule directly.

Release is the `release` command that frees inventory back toward sale before a sale is fixed. Main transition: HELD → AVAILABLE on expiry or cancel (§3.4.3 line 372); status before: HELD; status after: AVAILABLE. Initiators and triggers: (1) TTL expiry — the expiry owner is the Inventory sweeper; a Temporal Workflow may wait until the known deadline but does not release Inventory directly and is not the source of truth about the deadline (§3.4.4 lines 384-386); (2) cancel before CONFIRMED — the Booking Workflow cancels the hold via Inventory and a repeat is safe (§4.5 line 884); (3) sales close — active HELD are released by separate idempotent commands while ALLOCATED is not auto-released on an unknown payment outcome (§3.4.4.1 line 400; sprint plan line 336, task 3.4-09); (4) compensation after a reliable negative payment result — release of allocation/hold is allowed only after a reliably established result and per Inventory rules (§4.5 line 886), and a reliably unsuccessful capture allows void/release compensations (§4.5 line 889). Guards: release is conditional — only if the resource is still HELD, the `reservationId` matches and `hold_expires_at <= database_now()` (§3.4.4 line 388); a foreign `reservationId` does not release (sprint plan line 352, task 3.5-08). Compensatory release from ALLOCATED → AVAILABLE is allowed only with grounds — a reliably established capture failure or a successful VOID authorize (§3.4.3 line 373); an ordinary release of ALLOCATED is rejected (sprint plan line 353, task 3.5-09), and if capture succeeded, SOLD is fixed first and the return goes via SOLD → AVAILABLE (§3.4.3 line 373). Release-before-hold sub-case: `release` for an unknown `reservationId` is not a no-op that touches seats or counters — Inventory creates a reservation in CANCELLED without changing seats or counters, and a later `hold` with that ID is rejected with the domain result `RESERVATION_CANCELLED` (§3.4.3 line 380; §3.5.1 line 449 — the Workflow does not retry hold and moves Booking straight to CANCELLED). After a release with a given `reservationId`, a new hold with that ID is impossible (§5.5 line 993). A released hold is not restored by a later successful authorize — Payment must VOID (§3.4.4 line 394; §5.5 line 997). GA nuance: an expired-but-not-yet-processed reservation stays in the HELD counter until the release transaction completes; TTL never changes a counter without a release transaction (§3.4.4 line 392; §5.5 line 991). Booking learns of expiry via a timer plus polling Inventory by `reservationId`; after a confirmed release Booking goes `EXPIRED`, and an unknown authorize keeps a VOID intent (§3.4.4 line 396). Release is idempotent (§5.3 line 972). Initiators in summary: the Inventory sweeper (TTL), the Booking Workflow (cancel before CONFIRMED), the RefundWorkflow/compensation path (after CONFIRMED, §4.5 line 880), and the sales-close path (§3.4.4.1 line 400).

**Do not confuse with:**
- **Return to sale** — Release frees a not-yet-sold resource (HELD, or compensatorily ALLOCATED with grounds); Return to sale reopens an already-SOLD resource after a refund (§3.4.3 lines 372-375).
- **Booking cancel** — cancel is a Booking-level state change (CONFIRMED → CANCEL_REQUESTED → CANCELLED); Release is the Inventory command that the Booking Workflow or RefundWorkflow invokes (§4.5 lines 880, 884).

**Project example:** a hold expires after 10 minutes; the Inventory sweeper's conditional release moves the seats `HELD → AVAILABLE` only if they are still HELD, the `reservationId` matches and the deadline has passed; a late successful authorize on the released hold ends in VOID and does not restore the reservation (§3.4.4 lines 384-394).

**Spec evidence:** §3.4.3 (lines 358-381) — HELD → AVAILABLE and compensatory ALLOCATED → AVAILABLE rules, release-before-hold protocol; §3.4.4 (lines 382-397) — conditional release guards, sweeper ownership, GA counter nuance, VOID obligation; §3.4.4.1 (line 400) — release on sales close; §4.5 (lines 878-896) — cancel/compensation initiators; §5.3 (line 972) — idempotency; §5.5 (lines 991, 993, 997) — counters, reservationId reuse ban, VOID.

## Return to sale

**Status:** [SPECIFIED] for the transitions — §3.4.3 (lines 358-381), §4.5 (lines 878-896); the command NAME `returnToSale` is [PROPOSED] — it appears only in the sprint plan (line 314, task 3.3-02; implementing tasks 3.5-10 line 354 and 7.4-07 line 963), the spec fixes the SOLD → AVAILABLE / SOLD → BLOCKED transitions but never names the command; fixation point: task 3.3-02 DTO naming and the next spec revision (see Open Questions item 3).

Return to sale reopens a sold resource after cancellation/refund. Status before: SOLD; status after: AVAILABLE (if sales are open) or BLOCKED (if sales are closed). `SOLD → AVAILABLE` is allowed only after a successful refund, cancellation of all valid tickets and open sales (§3.4.3 line 374; §4.5 line 888); `SOLD → BLOCKED` happens after successful compensation and ticket cancellation when sales are closed (§3.4.3 line 375); the sprint plan fixes the target state by sales state — AVAILABLE or BLOCKED (lines 354, 963). Preconditions (both Reserved Seating and General Admission): Ticketing atomically checks that no ticket of the order is USED and moves all `ISSUED → CANCELLED` before the refund is sent; after a successful refund the tickets get `REFUNDED` and Inventory may return the resource to sale; a used ticket is not auto-refunded (§4.5 lines 890-891); a failed or unknown refund leaves the ticket cancelled and the resource unavailable until the case is resolved (§4.5 line 890). Initiator: the RefundWorkflow for cancellations after CONFIRMED (the CONFIRMED → CANCEL_REQUESTED → CANCELLED chain, recorded in risks.md R-12) (§4.5 line 880); for an event cancellation, the mass workflow with checkpoints treats one order as one independent compensation unit (§4.5 line 895). The command is tied to stable business IDs and repeats create no new business effect (§4.2 line 838).

**Do not confuse with:**
- **Block** — Block is an administrative decision independent of any refund (§3.4.3 line 376); the SOLD → BLOCKED of Return to sale is refund-driven and happens only when sales are closed (§3.4.3 line 375).
- **Compensatory release from ALLOCATED** — that is a pre-sale freeing with payment grounds (void / failed capture); Return to sale is a post-sale, post-refund reopening of a SOLD resource (§3.4.3 lines 373-374).

**Project example:** a capture is reliably successful while a cancel is in flight → the Workflow first fixes `ALLOCATED → SOLD`, then the full refund runs; tickets go `ISSUED → CANCELLED → REFUNDED`; after the successful refund the seats return to `AVAILABLE` if sales are open, otherwise to `BLOCKED` (§4.5 lines 888-890; §3.4.3 lines 374-375).

**Spec evidence:** §3.4.3 (lines 358-381) — SOLD → AVAILABLE and SOLD → BLOCKED conditions; §4.5 (lines 878-896) — refund chain, ticket cancellation preconditions, event-cancellation mass workflow; §4.2 (line 838) — stable business IDs; sprint plan (lines 314, 354, 963) — canonical name `returnToSale` and target states.

## Booking

**Status:** [SPECIFIED] §3.5 (lines 434-436), §3.5.1 (lines 444-450, 462), §3.5.2 (lines 468, 474), §5.1 (lines 929-943), §6.3 (lines 1054-1064) — ownership of order state, durable creation, the closed list of public statuses and the schema are fixed directly by the spec; the one-sentence dictionary definition below is a [PROPOSED] synthesis (fixation point: ADR-010, task 4.8-02 — the canonical state transition table per §5.1 line 943).

Booking is the order aggregate owned by the booking module: Booking owns the order state and its public statuses (§3.5 line 436). It is created durably via `POST /bookings` with an `Idempotency-Key` (§3.5.1 line 444; §3.5.2 lines 468, 474): in one transaction Booking creates the order in `HOLD_PENDING` (and for GA — N `booking_item_units` in `PENDING`), stores a stable `reservationId` created before the first Inventory call, the `bookingId`, the request hash and the `START` command in `workflow_command_outbox` (§3.5.1 line 445); the API answers `202 Accepted` with `bookingId` and `statusUrl` (§3.5.1 line 450; §3.5.2 line 468). Its lifecycle is orchestrated by a Temporal Workflow with `workflowId = bookingId` (§3.5.1 lines 446, 462); Temporal History is used for execution recovery but never replaces the Booking tables (§3.5 line 436). Public statuses form the closed list of 11 (§5.1 lines 929-939): HOLD_PENDING, HELD, PAYMENT_PENDING, REQUIRES_ACTION, CONFIRMED, CANCEL_REQUESTED, CANCELLED, EXPIRED, FAILED, COMPENSATION_PENDING, RECONCILIATION_REQUIRED; the canonical transition table lives in ADR-010 (§5.1 line 943) and is deliberately not duplicated here (sprint task 1.4-02). The `booking_items` rows of a Booking carry an immutable snapshot — ticket name/type, quantity, unit price, currency, fees, offer version and total amount — and the price of an already-created hold never changes (§6.3 line 1062).

**Do not confuse with:**
- **Booking item / booking_item_unit** — Booking is the aggregate; the booking item is one order position inside it; the booking_item_unit is the per-quantity identity record used for unique ticket issuance (see the entries below; §6.3 lines 1054-1056).
- **Workflow execution (Temporal History)** — Temporal History is execution-recovery material, not the order's source of truth: the Booking tables own the order state (§3.5 line 436).
- **Reservation** — the reservation is the Inventory-side hold record keyed by `reservationId`, storing quantity, deadline, offer version and state (§3.4.2 line 356).

**Project example:** RS purchase (§4.2 lines 823-838): `POST /bookings` → order `HOLD_PENDING` → Workflow holds seats → `HELD` + price snapshot → payment authorize/capture → seats `SOLD` → Ticketing issues ticket(s) → Booking `CONFIRMED`; every command is tied to stable IDs and a repeat creates no new business effect (§4.2 lines 825, 835, 838).

**Spec evidence:** §3.5 (lines 434-436) — responsibility and ownership; §3.5.1 (lines 444-450, 462) — durable creation, workflow start; §3.5.2 (lines 468, 474) — API contract, Idempotency-Key; §5.1 (lines 929-943) — closed status list, ADR-010 transition table; §6.3 (lines 1054-1064) — schema and snapshot; §3.4.2 (line 356) — reservation record; §4.2 (lines 823-838) — RS purchase flow.

## Booking item

**Status:** [SPECIFIED] §6.3 (lines 1055, 1062), §3.4.2 (line 354), §3.7 (line 612) — the spec itself uses the term "Booking item" and fixes the snapshot contents and the quantity semantics.

A booking item (row of `booking_items`) is one order position (line item) inside a Booking. It carries the immutable snapshot: ticket name/type, quantity, unit price, currency, fees, offer version and the total amount; the price in an already-created hold never changes (§6.3 line 1062). For GA, each accepted Booking item with `quantity = N` produces N independent `booking_item_units` in `PENDING` in the same transaction as Booking creation (§3.4.2 line 354; §3.5.1 line 445). A ticket is linked to Booking, Event, Seat or an individual Booking item unit (§3.7 line 612).

**Do not confuse with:**
- **booking_item_unit** — the booking item is one position with a quantity; the booking_item_unit is one record per quantity unit and is the identity for unique ticket issuance (§6.3 lines 1056, 1064).
- **Offer / price version** — the item stores a frozen snapshot at creation time, not live catalog prices; a new price creates a new offer version and an already-created hold keeps its version (§6.3 line 1062; §3.4.6 line 426).

**Project example:** a GA booking for 3 tickets of one type = 1 booking item with quantity 3 → 3 booking_item_units (§3.4.2 line 354).

**Spec evidence:** §6.3 (lines 1055, 1062) — `booking_items` table and snapshot contents; §3.4.2 (line 354) — quantity → N units; §3.5.1 (line 445) — units created in the same transaction; §3.7 (line 612) — ticket linked to a Booking item unit; §3.4.6 (line 426) — offer versioning.

## booking_item_unit

**Status:** [SPECIFIED] §6.3 (lines 1056, 1064), §3.4.2 (line 354), §3.7 (line 621), §4.3 (lines 842, 854), §5.5 (line 1001), §11.2 (line 1578) — unit creation and lifecycle are fixed for GA; applicability to Reserved Seating is not fixed by the spec → [PROPOSED] there, see Open Questions item 5 (gate: ADR-002 / sprint task 1.6-02).

A booking_item_unit is one record per unit of quantity inside a Booking, used for unique Ticket issuance (§6.3 line 1056). Required fields: unique `(booking_item_id, unit_number)` and a stable `unit_id`; Ticketing uses `unit_id` as its idempotency/business reference (§6.3 line 1064). For GA: exactly N units in `PENDING` are created for an item with quantity N, in the same transaction as Booking creation (§3.4.2 line 354; §3.5.1 line 445; §4.3 line 842); on `EXPIRED` or `CANCELLED` the units are marked cancelled/inactive and are not passed to Ticketing (§3.4.2 line 354; §3.5.1 line 449); after a confirmed sale Ticketing issues one ticket per active unit (§3.4.2 line 354; §3.7 line 621; §4.3 line 842). Uniqueness of `ticketing.tickets.booking_item_unit_id` is mandatory and issuance idempotency applies separately to each unit (§3.7 line 621). Invariants: one booking_item_unit and one reserved seat cannot produce more than one active ticket (§5.5 line 1001); GA quantity N → exactly N units and N unique tickets (§11.2 line 1578).

**Units are NOT an additional capacity counter.** They are the identity of order/ticket units, not a separate source of Inventory availability (§4.3 line 854); they guarantee unique issuance and validation but do not turn GA into Reserved Seating — availability is still counted by the quota of the corresponding ticket type (§3.4.2 line 354).

**Do not confuse with:**
- **Seat** — for RS the ticket identity is the seat (`eventId + seatId`, §3.7 line 619); for GA it is the unit (§3.7 line 621).
- **Inventory quota counter** — availability lives in the quota, not in the units (§4.3 line 854; §3.4.2 line 354).
- **Ticket** — the unit is the order-side identity in the booking schema (§6.3 line 1056); the ticket is the issued artifact in the ticketing schema (§6.5 lines 1084-1090).

**Project example:** GA booking with quantity 3 → 3 units in `PENDING` → after the confirmed sale 3 tickets, one per active unit (§11.2 line 1578); an `EXPIRED` booking deactivates the units without Ticketing handoff (§3.4.2 line 354).

**Spec evidence:** §6.3 (lines 1056, 1064) — one record per quantity unit, unique keys; §3.4.2 (lines 348, 354) — GA unit lifecycle, not-a-seating rule; §3.5.1 (lines 445, 449) — creation transaction and cancel marking; §3.7 (line 621) — GA issuance per unit; §4.3 (lines 842, 854) — GA flow and the capacity-counter rule; §5.5 (line 1001) — no duplicate active ticket; §11.2 (line 1578) — scenario 27.

## Ticket

**Status:** [SPECIFIED] §3.7 (lines 604-627), §5.4 (lines 974-981), §6.5 (lines 1082-1090) — issuance rules, status list and schema constraints are fixed directly by the spec.

A ticket is the issued artifact owned by the ticketing module, whose responsibility is issuance, storage, cancellation and validation of tickets (§3.7 lines 606, 610). It carries a unique `ticketId` and a stable `ticketIssuanceId` (§3.7 line 611) and is issued only after confirmed Booking/Payment/Inventory conditions (§3.7 line 610). It is linked to Booking, Event, Seat (RS) or an individual Booking item unit (GA) (§3.7 line 612). Ticket statuses: ISSUED, USED, CANCELLED, REFUNDED (§3.7 line 613; §5.4 lines 976-979); `ISSUED → USED` is one-shot and `ISSUED → CANCELLED → REFUNDED` is allowed only in that order (§5.4 line 981). A repeat issuance by the same ID creates no duplicate (§3.7 line 614). A partial unique index guarantees one active ticket per booking item unit / seat (§3.7 line 615; §6.5 line 1090: an active ticket on `event_id + seat_id` for RS and one active ticket per `booking_item_unit_id` for GA). The `ISSUED → USED` operation is atomic, and simultaneous validation of one ticket on several devices yields at most one successful transition (§3.7 lines 616, 625). The QR carries a random high-entropy token with a format version and no personal/payment data; only its hash (e.g. SHA-256) is stored in the database (§3.7 line 623).

**Do not confuse with:**
- **booking_item_unit** — the unit is the order-side identity in the booking schema (§6.3 line 1056); the ticket is the issued artifact in the ticketing schema (§6.5 line 1084).
- **QR token** — the QR carries the secret token value; only its hash is stored in the database (§3.7 line 623).

**Project example:** a GA booking with quantity 3 → after the `CONFIRMED` sale, 3 tickets, one per active unit (§3.7 line 621; §11.2 line 1578).

**Spec evidence:** §3.7 (lines 604-627) — responsibility, issuance rules, statuses, uniqueness, QR; §5.4 (lines 974-981) — ticket status list and order rules; §6.5 (lines 1082-1090) — `tickets` schema and unique constraints; §11.2 (line 1578) — scenario 27.

## Ticket type

**Status:** [SPECIFIED] for the quota-key model — §1.3 (line 71), §3.4.2 (line 348), §4.3 (lines 844-846), §6.3 (line 1062); the Catalog-side definition (where the ticket type is defined) is open — §6.1 lists no ticket-type table (the known R-13 tail) → that part is [PROPOSED], gate: ADR-002 / sprint task 1.6-02.

Ticket type is the classification of a ticket that keys the GA quota. The authoritative Inventory quota counter is kept per `(eventId, ticketTypeId)` pair: each ticket type has its own quota; a single type is a special case of the same model (§1.3 line 71; §3.4.2 line 348 — the accepted decision is recorded in risks.md R-13 and was applied to the spec 2026-12-26). Relation to booking item: every `booking_items` row snapshots the ticket name/type (§6.3 line 1062), so each item refers to exactly one type. Relation to GA quota: hold/reserve addresses the quota of the item's type — a conditional atomic update checking `available_quantity >= requested_quantity` per pair (§3.4.2 lines 348, 354); the capacity invariant `AVAILABLE + HELD + ALLOCATED + SOLD + BLOCKED = TOTAL_CAPACITY` holds separately for each `(eventId, ticketTypeId)` pair (§4.3 lines 844-846; §5.5 line 989). For RS the ticket is bound to a concrete place (section, row, seat), and the quota-by-type model is the GA availability mechanism (§1.3 lines 69, 71). Where the ticket type itself is defined in Catalog stays open: §6.1 lists no ticket-type table.

**Do not confuse with:**
- **Offer / price version** — the offer version freezes the price; the ticket type keys the quota (§6.3 line 1062 vs §3.4.2 line 348).
- **Seat / section / row** — RS physical structure, not a quota key (§1.3 line 69).

**Project example:** an event with two ticket types → two independent quotas, `(eventId, type1)` and `(eventId, type2)`; the sum invariant holds per pair (§3.4.2 line 348; §4.3 lines 844-846).

**Spec evidence:** §1.3 (lines 69, 71) — RS/GA models and quota per type; §3.4.2 (lines 348, 354) — quota counter per pair, reserve operation; §4.3 (lines 844-846) — per-pair capacity invariant; §5.5 (line 989) — invariant restated; §6.3 (line 1062) — type inside the item snapshot; §6.1 — Catalog schema without a ticket-type table; risks.md R-13.

## Booking relations: 1→N chains (RS and GA)

Both inventory models support a single external Booking scenario but use different internal availability mechanisms (§1.3 line 73). The diagrams below show the 1→N chains of a Booking for each model. **Load-bearing rule:** `booking_item_units` are NOT an additional capacity counter — they are the identity of order/ticket units, not a separate source of Inventory availability (§4.3 line 854); availability is counted by the quota of the corresponding ticket type for GA (§3.4.2 line 354) and by seat status for RS. For RS the ticket identity is the seat: one active ticket per `eventId + seatId` (§3.7 line 619; §6.5 line 1090). RS booking-item granularity (one item per seat vs one item with quantity) and the presence of `booking_item_units` in RS are not fixed by the spec — the corresponding edge is marked [PROPOSED] and dashed, see Open Questions item 5 (gate: ADR-002 / sprint task 1.6-02).

Reserved Seating (RS) chain — the seat-selection granularity is [PROPOSED] (Open Questions item 5):

```mermaid
flowchart LR
    Booking["Booking"] -.->|"1..N [PROPOSED] granularity, see Open Questions 5"| Item["Booking item / seat selection"]
    Item -->|"1:1"| Seat["Seat (eventId + seatId)"]
    Seat -->|"1:1 active ticket"| Ticket["Ticket"]
```

General Admission (GA) chain — units are identity, not capacity (§4.3 line 854):

```mermaid
flowchart LR
    Booking["Booking"] -->|"1..N"| Item["Booking item (snapshot: ticket type, quantity, price)"]
    Item -->|"1..N by quantity (PENDING)"| Unit["booking_item_units"]
    Unit -->|"1:1 after confirmed sale"| Ticket["Ticket"]
    Type["Ticket type"] -.->|"keys the quota"| Quota["Inventory quota counter (eventId, ticketTypeId)"]
    CapNote["booking_item_units are NOT a capacity counter; availability is counted by the quota"]
    CapNote -.- Unit
```

## Open Questions

1. **Is the bounded-context ↔ module correspondence strictly one-to-one, and how does the Fraud schema fit the "one module, one schema" rule?** The spec fixes that modules are organized by bounded contexts (§15 line 1924) and that each module owns its own schema (§2.1 line 109, §13 line 1771), but Fraud is described as an internal module of Booking with a separate interface and a separate data schema (§2.5 line 193, §3.8 line 633) that does not appear in the §2.2 source-of-truth table. What stays open: whether Fraud's schema is a second schema inside the booking module's ownership (and which migrations rule applies), and whether "module = bounded context" may be relied upon as a strict invariant in diagrams and ArchUnit rules. This glossary therefore marks the 1:1 correspondence as [PROPOSED]. Gates task 1.3-06 (fix fraud placement) and the formal fixation in ADR-003 (task 1.6-03).
2. **Are the synthesized definitions of Module, Service and Bounded Context acceptable as the project vocabulary?** The spec uses these terms consistently but never defines them dictionary-style; the definitions above synthesize §2.1, §3 and §13 usage and are labeled [PROPOSED] accordingly. What stays open: confirmation of the wording (not of new requirements) so that downstream glossary tasks 1.2-02..1.2-05 and Sprint 1 diagrams/tables (tasks 1.3-01..1.3-07) can reuse these terms without re-deriving them. Fixed in ADR-003 (task 1.6-03).
3. **Which command names are canonical for the Sale and Return-to-sale operations — `confirmSold`/`returnToSale` (sprint plan) or `sold`/unnamed (spec)?** The spec fixes the transitions themselves (ALLOCATED → SOLD on confirmed capture, §3.4.3 line 368, §4.2 line 834; SOLD → AVAILABLE / SOLD → BLOCKED after refund/compensation, §3.4.3 lines 374-375), but its command vocabulary is inconsistent: the §7.1 interaction table (line 1170) lists "sold" for the Booking Workflow → Inventory command, and §5.3 (line 972) calls the command class "confirm". The sprint plan (line 314, task 3.3-02) canonicalizes the command/result DTO names as `confirmSold` and `returnToSale`, and `returnToSale` appears nowhere in the spec text. What stays open: whether the spec wording should be revised to the plan's canonical names (or the plan aligned to the spec), so that DTOs, diagrams, OpenAPI fragments and tests share one vocabulary. The Sale and Return-to-sale entries above mark the names `confirmSold`/`returnToSale` as [PROPOSED] until then. Gates sprint task 3.3-02 (DTO naming) and the next spec revision.
4. **Who issues the administrative Block/Unblock command, and through which channel?** The spec fixes that AVAILABLE ↔ BLOCKED happens "only by an administrative command under business rules" (§3.4.3 line 376), but it does not name the issuing component or the exact path. §7.1 allows the REST adapter only permitted read/organizer operations on Inventory (line 1167) and assigns publication, quotas, prices and sales close to Catalog → Inventory (line 1173); the Admin API reaches Reconciliation through data owners (line 1174). The Block entry above attributes the command to admin/organizer via these pathways — this attribution is [PROPOSED] synthesized wording. What stays open: confirmation of the concrete invocation path (Admin API → organizer operations vs. Catalog-issued command) and the business rules that govern when blocking is allowed. Gates sprint tasks 3.4-10/3.4-11 (implementation) and, if a formal decision is required, the corresponding ADR.
5. **RS booking structure: item granularity and the presence of booking_item_units in Reserved Seating.** The spec fixes that an RS ticket is unique per `(eventId, seatId)` (§3.7 line 619; §6.5 line 1090), that a ticket is linked to Booking, Event, Seat or an individual Booking item unit (§3.7 line 612), that `booking_item_units` are described as "one record per quantity unit" used for unique Ticket issuance (§6.3 line 1056), and that unit creation is detailed for GA (§3.4.2 line 354; §3.7 line 621; §4.3 line 842). What stays open: whether an RS booking creates one booking item per seat or one item with quantity equal to the number of seats, and whether RS creates `booking_item_units` at all. The relations diagram in the "Booking relations" section marks the RS granularity as [PROPOSED] pending this decision. Gates ADR-002 (sprint task 1.6-02 — RS/GA model, quantity and booking_item_units).
