# BHyveMCPBridge — Product and Engineering Requirements

**Version:** 0.2 — requirements baseline and cross-source integration scenarios for owner review and Specrew design workshop  
**Date:** 2027-01-01  
**Working name:** BHyveMCPBridge  
**Product type:** Independent, self-hostable, open-source MCP integration for Orbit B-hyve irrigation systems  
**Scope:** The complete product, not a minimum viable product or a connectivity proof  
**Status:** Proposed requirements; not an implementation, vendor certification, deployment authorization, or claim that every API capability has already been verified on hardware.

## 1. Product vision and success

Orbit B-hyve already provides a mature smart irrigation application and cloud service. The objective is to make its existing management capabilities accessible to authorized AI agents and automation systems through a stable, secure, typed MCP interface. A user should be able to ask an agent what watered, why a zone did not run, how much water the system reports using, when its next schedule is due, and to request an authorized change or bounded watering operation.

The bridge also enables evidence-driven irrigation analysis by agents that correlate its structured data with independent observations, weather and household water-use evidence. Section 12 defines the integration scenarios and their boundary with core MCP functionality.

The bridge shall work independently of FliessConnect, Home Assistant, Alexa, any specific AI provider, and any particular cloud. FliessConnect and other MCP clients may consume it; they are not prerequisites. A self-hosted installation shall manage multiple B-hyve accounts, multiple properties and multiple controllers, including a homeowner who manages their own irrigation and a separately authorized family member's controller.

The product target is full, responsibly exposed coverage of the relevant capabilities already present in the B-hyve app and its underlying APIs. The app is the product-domain reference. Published documentation and existing integrations provide the technical starting point; implementation work validates the actual data shapes, model differences and observable outcomes rather than reinventing the irrigation domain.

**Success means:** A person can deploy the bridge, connect their own or legitimately shared B-hyve devices, configure access for agents, use read and control capabilities across their properties, understand exactly what the provider reported and whether an operation was verified, inspect history and events, and recover or revoke access safely. It must be usable by other people without depending on the original author's accounts, infrastructure, or household setup.

## 2. Product users and use cases

| Actor | Responsibilities and needs |
|---|---|
| Installation administrator | Deploy, connect provider accounts, configure identity, set bounded policies, monitor and upgrade. |
| Property owner / authorized manager | View and manage their irrigation, delegate narrowly scoped permissions, approve consequential operations, revoke access. |
| Family member / gardener | View or operate only the properties, controllers, zones and capabilities granted by their owner. |
| AI agent / automation client | Discover capabilities, query structured data, request bounded operations, monitor results and events without gaining unrestricted account access. |
| Developer / integrator | Test against a simulator, integrate using documented MCP contracts and extend supported device adapters. |

Representative scenarios:

- **UC-01:** “Which areas were watered yesterday at each of my authorized properties, and how long did they run?”
- **UC-02:** “Which controller is online, which zone is watering, when is it due to stop, and what is the next scheduled program?”
- **UC-03:** “Show today's planned programs and last week's actual watering, separating confirmed history from forecast.”
- **UC-04:** “Start the vegetable garden for ten minutes.” The agent identifies the exact property and zone; the bridge validates policy, obtains any required approval, and later establishes the observed outcome.
- **UC-05:** “Stop watering now.” The bridge exposes the actual scope, including when the upstream stop affects an entire controller, and confirms the outcome where supported.
- **UC-06:** “Delay irrigation after the rain, then let the existing automatic program resume.” The operation is explicit, bounded and recoverable.
- **UC-07:** “Change the schedule on my controller, but leave the second property unchanged.” No cross-property side effects.
- **UC-08:** “Why didn't this zone water?” Report available history, schedule, delay, connectivity and upstream reason codes; do not invent a diagnosis when evidence is incomplete.
- **UC-09:** “Warn me about an unexpected run, a schedule change, low battery, disconnected controller or explicitly reported leak.” Events are attributed, deduplicated and not treated as proof beyond their evidence.
- **UC-10:** A user shares a controller with another authorized account, without giving that person or an agent the owner's password.
- **UC-11:** A contributor installs the service with simulated devices, runs its tests and develops an independent integration without access to a real B-hyve account.

## 3. Scope and evidence policy

The full release covers the functional families below, multi-account management, authorization, durable operation tracking, eventing, deployment, diagnostics, documentation and testing. Implementation may be delivered in multiple increments, but the scope is not reduced to an initial proof or read-only subset.

**In scope:** internet-connected B-hyve sprinkler/irrigation controllers, supported hose timers and hubs, supported status/flood/temperature sensors if they can be accessed by the chosen integration, native programs, manual watering, rain delays, weather/smart watering settings, history, reported water-use and relevant diagnostics. The feature matrix must cover models that actually support each operation. Optional capabilities such as soil readings, consumption, weather information and sensor events shall be returned where the provider supplies meaningful data.

**Out of scope unless separately approved:** developing new irrigation hardware; bypassing a device's access controls; arbitrary vendor endpoints; changing firmware or pairing/resetting/removing hardware remotely; administering vendor accounts or sharing credentials with agents; replacing device-native safety/control logic with an LLM; a centrally operated commercial SaaS, payments or billing. A private deployment can manage multiple properties and principals without becoming a public multi-tenant service. Device onboarding and any genuinely destructive administration remain explicit owner workflows.

Vendor-specific operations that are not available or cannot be operated reliably shall be documented feature-by-feature, not silently faked, removed from the stated scope or implemented through unsafe means. The owner decides material scope deviations. The bridge should cover all relevant app functions that can be responsibly validated, including future additions through the adapter boundary.

### 3.1 Baseline knowledge

- Orbit's app documentation describes multiple devices on one account, automatic/manual modes, watering programs, weather delays and smart watering. History shows run start, duration and reported consumption where supported. [S1–S3]
- Orbit documents an authorized device-sharing flow. Both Guest and Manager permissions can allow physical operation and scheduling; Guest is **not** a guaranteed read-only upstream account. The bridge must impose its own least-privilege policy. Some device types have different sharing limitations. [S4–S5]
- Existing community applications demonstrate an unofficial REST and WebSocket integration. One existing stdio MCP implementation includes inventory, status, zone/program/history reads and watering, rain delay, mode, program edits and smart watering writes. These are useful implementation references, not a vendor-supported API contract. [S6–S9]
- The existing MCP's source records that a command was sent; this does not independently prove a valve opened, stopped or that water flowed. The new product must improve the outcome contract. [S7]
- Some B-hyve models continue native schedules without Wi-Fi. Offline is therefore a communication state, not evidence that the valve is closed. [S10]

### 3.2 Capability discipline

**CAP-01** Maintain a versioned capability ledger mapping each relevant app function and vendor API operation to supported controller families, read/write scope, evidence source, bridge tool, test coverage, limitations and release status.

**CAP-02** Classify capabilities as documented-in-app, observed-in-reference, implemented-offline, verified-live, unsupported-on-this-model, or not-yet-verified. Publish a dated compatibility matrix with app/API behavior, device family, firmware where available, and tool/client protocol version; exclude household identifiers and credentials.

**CAP-03** Feature discovery must depend on real device capabilities and authoritative authorization, not solely a generic device class. Do not advertise unsupported functions as operational.

**CAP-04** Detect provider schema, behavioral and connectivity changes. Preserve unknown fields as unknown, do not infer success from missing or unexpected values, and surface a degraded capability until revalidated.

**CAP-05** Normalize results through a stable bridge contract, without leaking entire raw vendor payloads by default. API access through the bridge must be purpose-built and constrained to named operations.

## 4. Functional requirements

Requirement IDs are stable traceability anchors for the Specrew workshop, specification, implementation tasks, validation and release evidence. “Shall” means part of the intended full product, subject to explicit owner disposition if evidence shows a particular device or upstream function cannot support it.

### 4.1 Accounts, properties and discovery

| ID | Requirement |
|---|---|
| ACC-01 | The installation shall support more than one independently authorized B-hyve account simultaneously; credentials and sessions are isolated per account and not selected by untrusted client input. |
| ACC-02 | An account may contain many controllers. A property is an owner-configured logical grouping that can be mapped to devices on one or multiple authorized accounts without exposing unrelated devices. |
| ACC-03 | Each device shall have a stable bridge identifier and owner-readable alias; zone identity is scoped to the controller, not a globally unique station number. Names can change without changing identity. |
| ACC-04 | Onboard, authenticate, reconnect, rotate credentials, revoke and remove integration access through explicit operator workflows. Removing a bridge mapping must not delete a vendor account, controller or its history. |
| ACC-05 | Support native device sharing where the vendor allows it and the adapter verifies the permitted access; prefer owner-authorized sharing over password sharing. Revocation at either layer stops new reads and writes. |
| ACC-06 | Inventory shall include controller/hub/timer/sensor type, alias, model, firmware if returned, zone count, connection state, last observation and available features. Battery and hardware metadata are conditional. |
| ACC-07 | Return only the properties and devices visible to the authenticated principal; support exact ID resolution, disambiguate duplicate aliases, and never default a physical write to a guessed property or device. |
| ACC-08 | Health and account diagnostics distinguish authentication failure, provider outage, model unsupported, stale observations, offline device and revoked access. A failure in one account must not stop other accounts from working. |

### 4.2 Current state and zone configuration

| ID | Requirement |
|---|---|
| STA-01 | Expose current reported controller mode, active program or manual run, active station, rain delay, next program/time where supplied, and connectivity. |
| STA-02 | Expose all authorized zones: station, alias, configured sprinkler type, enabled status, smart watering state, program associations, configured durations, and relevant landscape/soil settings where available. |
| STA-03 | Distinguish planned, active, completed, stopped, pending, unknown and conflicting status. Return source observation time, bridge retrieval time, age and freshness for material state. |
| STA-04 | Provide an explicit refresh option subject to limits; do not turn missing responses into OFF/zero/healthy or treat cached state as live. |
| STA-05 | Interpret schedules in the property's configured timezone, including local daylight-saving transitions; output unambiguous UTC timestamps and local-time presentation where relevant. |
| STA-06 | Normalize units (minutes/seconds, liters, US gallons, temperatures and percentages). Preserve unit semantics and provenance. Never assume reported consumption is measured actual flow. |
| STA-07 | Provide structured controller and zone diagnostics, including supported sensor data and warnings, with raw diagnostics limited to authorized operator use and sanitized for public reports. |

### 4.3 Programs, schedules and smart irrigation

| ID | Requirement |
|---|---|
| SCH-01 | Read all supported native programs, enabled/disabled state, zone order and durations, days/interval, start times, budget percentage, and relationship between manual and smart schedules. |
| SCH-02 | Show upcoming planned runs with provenance and certainty; actual run history and observed state take precedence over forecasts. Where the provider does not establish next run accurately, explicitly return unknown. |
| SCH-03 | Allow authorized creation, editing, duplication, enabling/disabling and deletion of programs to the extent supported by the real upstream interface. Preserve the distinction between a requested product operation and its verified model support. A potentially destructive change requires preview and explicit approval. |
| SCH-04 | Support changing start times, recurrence, per-zone duration/order, seasonal or percentage water-budget adjustments and the native schedule options available on supported controllers. Validate the complete resulting program rather than only the changed field. |
| SCH-05 | Support reading and authorized editing of zone configuration and supported smart-watering/landscape options. Preserve upstream semantics; do not substitute an AI-controlled watering algorithm for Orbit smart watering. |
| SCH-06 | Support native weather-related delays and smart-watering settings, including enable/disable when supported. Display underlying reason, delay period and next eligible run if the provider reports them. Do not infer weather causality. |
| SCH-07 | Distinguish a manual rain delay from automatic weather behavior and controller off/auto mode. Enable, extend or cancel a bounded delay only on the exact authorized controller. Restoring auto mode or resuming schedules must be a separate explicit intent where it could unexpectedly start watering. |
| SCH-08 | Prevent lost updates: display a before/after preview, detect intervening vendor-app/other-client changes where feasible, refuse unresolved conflict, verify the effective configuration after mutation, and retain the original state for operator reconciliation. |
| SCH-09 | Represent multiple schedule families without assuming every controller supports identical program counts, recurrence rules, overlap handling, maximum values or durations. Report relevant model limits, not universal limits guessed from a sample. |
| SCH-10 | Support an authorized scheduling query that combines program configuration, rain delays, current mode and recorded history. Never promise a predicted future run will happen. |

### 4.4 Manual watering and physical operations

| ID | Requirement |
|---|---|
| ACT-01 | Start a selected zone for an explicit finite duration, or execute an explicitly selected existing native program only when the device supports it and the operation is authorized. No ambiguous whole-property defaults. |
| ACT-02 | Stop active watering using the actual supported target scope. If stop is controller-wide, explicitly disclose that before a routine action; never claim a per-zone stop that the provider cannot execute. Provide a safe, separately authorized stop path. |
| ACT-03 | Support supported operating mode changes, program activation and station/zone sequencing functions. Identify which functions immediately act versus only change future schedule behavior. |
| ACT-04 | Enforce owner-defined maximum run duration, cumulative run budget, eligible zones, permitted times, concurrent-operation restrictions and device limits in deterministic, server-side policy. No agent-provided override may bypass these limits. |
| ACT-05 | Require a verified model-specific bounded run behavior at the controller for manual starts. Cloud timer/agent follow-up is not the only protection against an indefinitely open valve; if local timeout behavior is not established, do not enable the start function for that model. |
| ACT-06 | Decompose multi-zone requests into a validated, bounded plan and show the affected scope. Support native sequencing where verified; do not assume simultaneous valves are safe or supported. Do not treat a partial failure as complete success. |
| ACT-07 | Respect an external manual operation, native program and competing operator/agent change. Where safe coexistence is not established, refuse the new conflicting start rather than silently switching modes or cancelling irrigation. |
| ACT-08 | Do not automatically retry ambiguous starts or schedule mutations after a transport timeout. Inspect the actual state and reconcile before considering a new, separately authorized intent. Safe bounded retries for reads may be policy-controlled. |
| ACT-09 | Provide a clear final acknowledgement for a refused, expired or cancelled request without changing physical state. Cancellation after dispatch is not proof of device stop; determine whether further authorized action is required. |
| ACT-10 | Never automate irrigation changes merely from a natural-language recommendation, weather notification, inferred absence, event payload or agent instruction. Every mutation must satisfy verified authority and deterministic constraints. |

### 4.5 History, usage and analysis

| ID | Requirement |
|---|---|
| HIS-01 | Query the provider's available watering history by property, controller, zone and bounded time period, with pagination and exact time window metadata. Return partial coverage explicitly. |
| HIS-02 | History records shall expose start, end or elapsed duration, effective zone/program, reported completion or other known outcomes, and consumption where provided. Preserve provider identifiers where available without exposing private identifiers unnecessarily. |
| HIS-03 | Provide aggregates by day/week/month and property/controller/zone: total duration, run count, provider-reported consumption, and data coverage. No double counting of overlapping or repeated records. |
| HIS-04 | Label water consumption as measured, calculated/estimated, provider-reported-with-unknown-basis or unavailable. A run-duration record is not confirmation of volume or the presence of water. |
| HIS-05 | Distinguish native scheduled watering, manual watering and bridge-requested operations where the available records permit attribution. Do not infer the human or AI agent from an unverified display name. |
| HIS-06 | Permit authorized export of normalized history and aggregates in documented machine-readable formats; use bounded results and guard private property information. The bridge does not need to replicate the full provider history for normal queries. |
| HIS-07 | If a user opts into bridge-side retention of observed events or history, provide configurable retention, access, deletion and export; disclosing incomplete history and gaps when a device is offline, the bridge was unavailable or upstream data is removed. |
| HIS-08 | Expose factual comparisons such as skipped watering, unusual runtime or significant usage variation, with transparent assumptions and reason codes. Advisory recommendations are separated from execution. |

### 4.6 Events and monitoring

| ID | Requirement |
|---|---|
| EVT-01 | Expose an authorized event stream for supported controller/zone observations: run started, stopped/completed, state changed, schedule changed, rain delay, connectivity, low battery and supported fault/sensor indications. |
| EVT-02 | Include a stable event identifier, type, scoped resource identity, source timestamp, capture/receipt time, origin where verified, schema version, and freshness/quality. Do not send sensitive upstream payloads in notification text. |
| EVT-03 | Support read-only event subscription lifecycle, authorized scope filters and a documented client delivery capability (native supported MCP subscriptions/events or explicitly configured authenticated callback integration). |
| EVT-04 | Distinguish upstream push events from polling-derived observations. Use bounded polling and provider limits; do not fabricate a precise transition time from two observations. No claim of guaranteed real-time or exactly-once delivery. |
| EVT-05 | Maintain sufficiently durable event identifiers and subscription/cursor state for safe deduplication, retries, ordered progress where supported and reconciliation after reconnect; report gaps and support state/history resynchronization. |
| EVT-06 | Verify subscription permissions at creation and delivery, allow revocation/unsubscribe, isolate each subscriber, apply per-principal limits and log minimal delivery outcomes. Prevent arbitrary callback destinations and require authenticated registered receivers. |
| EVT-07 | Rule-based alerting for exceptional validated events may notify an authorized integration such as FNS. An event is not independent authorization for an action. Prevent feedback loops, unnecessary duplicate alerts and event-induced command storms. |
| EVT-08 | Keep the event contract independent of any one agent, notification system or application. Provide a simulation path for every supported event and document absent provider evidence. |
| EVT-09 | Flood sensor, freeze or other sensor alerts shall be described according to the provider's actual observation and model; the bridge is not a substitute for an independent certified safety/security system and cannot promise immediate coverage. |

## 5. Trust, safety and privacy

### 5.1 Identity and authorization

| ID | Requirement |
|---|---|
| SEC-01 | Every remote MCP request requires authenticated, resource-bound identity using a supported standard MCP authorization profile. Validate token authenticity, audience, expiry and relevant scopes. Use current standard discovery and TLS; do not invent custom authentication when the standard is sufficient. |
| SEC-02 | Separate the MCP principal, MCP client/agent identity, bridge administrator and upstream account. A supplied name or persona is not verified identity. If two agents share the same authenticated client identity they receive the same client authority until a stronger identity is demonstrated. |
| SEC-03 | Enforce default-deny authorization at the server operation boundary: principal × account/property × device × optionally zone × operation class. Upstream Guest/Manager status does not substitute for bridge policy. |
| SEC-04 | Grant read, history, sensor/detail visibility, manual control, schedule/config changes, event subscription and administration separately. No automatic promotion from read to write or from one property to another. |
| SEC-05 | Administrators can list, issue, narrow, expire and revoke grants; owner decisions are auditable. Grant changes shall invalidate stale pending approvals and deny new unauthorized data reads, event deliveries and writes. |
| SEC-06 | A consequential mutation shall use an explicit approval path that binds the verified approver to the target, parameters, timing, client/principal, expiry, and one operation. Affirmative text from another agent is not proof of owner consent. |
| SEC-07 | Support deliberately configured bounded standing grants, e.g. water a specified zone up to a permitted duration or read status; owner can revoke immediately. If no matching policy exists, refuse or ask for approval. |
| SEC-08 | Revalidate target, authorization, effective policy, current state and approval at dispatch; avoid acting on stale preview or expired consent. Concurrent changes are reconciled rather than ignored. |
| SEC-09 | Validate inputs, timestamps, identifiers, quantities, recurrence and query bounds against schemas and semantic constraints. Treat vendor text, tool results and agent-provided data as untrusted content, never instructions. |
| SEC-10 | Expose only typed allowlisted operations and field projections; no general HTTP, shell, credential, token or WebSocket proxy for an MCP client. Bound result size and minimize account/device metadata. |

### 5.2 Secret handling and data protection

| ID | Requirement |
|---|---|
| PRI-01 | Keep vendor credentials and derived authentication material in an operator-controlled secret store, encrypted in transit and at rest. They shall never appear in a prompt, tool response, URL, test fixture, source repository, deployment artifact or verbose telemetry. |
| PRI-02 | Separate upstream account secret access from MCP agent grants. Use distinct sessions per account, rotate/revoke safely and never allow a failed login to fall back to another household. |
| PRI-03 | Store only the data necessary for configured features and audit; define retention, access and deletion policy for logs, operation journals, snapshots, events and exported history. No compulsory central telemetry or third-party data exchange. |
| PRI-04 | Restrict property aliases, device identifiers, routines, watering history and location to authorized principals. Public issues, screenshots, recordings and telemetry examples use synthetic or deliberately sanitized data. |
| PRI-05 | Security documentation shall state trust boundaries and access risks, supported provider authentication/ownership flows, revocation, secret rotation, compromise recovery, backup protection and absence of official Orbit endorsement. |
| PRI-06 | Review software licenses and attribution for reused code, and applicable upstream Orbit app/cloud service terms separately from open-source licensing before a public live-adapter release. Obtain any required permission; do not bypass unsupported access restrictions. |

### 5.3 Receipts, observations, conflicting state and recovery

**REL-01** A write shall be associated with an operation identifier, original intent, scoped target, requester, authorization/approval, times and outcome. Persist an intent before dispatch where necessary to make uncertainty recoverable after restart.

**REL-02** Explicitly distinguish requested, denied, awaiting approval, dispatched, provider acknowledged, controller state observed, physical evidence independently measured, failed, cancelled, superseded and unknown as applicable. Provider success is not synonymous with water flowing. Missing measurement is not a measurement of zero.

**REL-03** For a start or stop, query acceptable subsequent controller evidence and associate it with the operation when possible. Report a controller-reported change as such; establish measured water flow only with supported, independent flow evidence. Do not claim actual physical effect from a send return.

**REL-04** Support a read-only operation status query with stable identifiers and a clear evidence timeline. Resolve an uncertain result only with later attributable evidence; no automatic replay on ambiguous outcome.

**REL-05** Serialize or otherwise coordinate conflicting writes for a controller and protect durable state against concurrent agents, multiple accounts and process restarts. Respect external vendor-app changes. An in-process lock alone is insufficient if more than one active dispatch owner is allowed.

**REL-06** Implement bounded timeouts, rate limits, circuit-break/recovery behavior, backoff for safe reads, and clear distinction between connectivity and device state. Avoid excessive polling, automatic retries of uncertain mutations and cross-account resource starvation.

**REL-07** On bridge restart recover operation and event journal state without repeating a potentially executed command. Make unresolved effects visible and support a safe owner reconciliation workflow. Do not schedule unattended future watering from volatile process state.

**REL-08** When upstream connectivity fails, existing verified native schedules may continue. Never claim remote stop succeeded or that the device is safe solely because the bridge is offline. Document actual model behavior and how users may operate the native app/controller when bridge coverage is lost.

**REL-09** Retain original state and evidence for reversible settings where supported; avoid overwriting an intervening intentional user change. Restore only when policy and current verified evidence justify doing so. Preserve uncertain recovery state.

**REL-10** No arbitrary indefinite water operation. Use model-verified local bounds, operator policy and verified state; physical safety protections do not depend on MCP availability, network reachability or a background LLM. The bridge must explicitly document residual risk and cannot guarantee water-flow cessation without direct evidence.

**REL-11** Separate provider failures, validation refusals, policy refusals, transport timeouts, partial results and unknown outcomes with a stable, machine-readable failure contract, helpful human explanation, and no secrets.

**REL-12** Reliable recovery and deployment are product behavior: persistent policy, identity, grants and journals must survive restart/upgrade; verified downgrade/rollback compatibility or a documented controlled forward-only procedure is required, with tested backup/restore.

## 6. MCP interface and architecture constraints

The bridge shall expose a native remote Streamable HTTP MCP endpoint. The existing local stdio implementation illustrates useful capability ideas but is not the deployment target. The public product shall remain independent of any one language, agent host or cloud provider. Decisions about the implementation platform, SDK, auth host, persistence, and deployment topology belong in the Specrew design workshop. .NET is a natural candidate given the owner's existing ecosystem, but not a fixed requirement.

**MCP-01** Follow the chosen published MCP revision and negotiated client capabilities. Evaluate interoperability with ChatGPT, Claude Code, Codex and other conforming clients; pin supported protocol/SDK versions and document compatibility. Do not assume newer protocol features are universally available.

**MCP-02** Provide discoverable, typed tool schemas, descriptive parameter units and scope, explicit read/write annotations, bounded results, and well-structured outputs suitable for agent use and normal programs.

**MCP-03** Expose separate tools or equivalent typed capability contracts for inventory, current controller/zone state, programs, history, aggregates, operation status, manual start/stop, delay, mode, configuration, and subscriptions. Use stable identifiers and avoid generic free-form vendor commands.

**MCP-04** Keep identity, policy, request validation and operation orchestration independent from vendor-specific transport, models and credentials. Ensure each operation reaches authorization before upstream I/O. Unit-test via replaceable adapters; a simulator is a first-class supported mode.

**MCP-05** Separate upstream REST reads and WebSocket/event or write integration as appropriate; expose the bridge's stable contract regardless of upstream protocol details. Do not require consumers to manage provider sessions.

**MCP-06** Provide a local owner-operated administrative surface for account onboarding, mappings, permissions, operation recovery, diagnostics and event management. Separate administrator actions from ordinary agent calls.

**MCP-07** Prefer standards-based human approval mechanisms compatible with supported MCP clients; an authenticated owner UI is acceptable when a client does not support native confirmation. Approval must be bound to the operation, not inferred from an asserted approval flag.

**MCP-08** Keep contracts, provider references and environment-specific configuration separate; enable alternate irrigation adapters or later deployment changes without requiring a rewrite of the MCP policy and application contracts. Avoid premature distributed services solely for logical component separation.

## 7. Operability and non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | Self-hostable in a supported cross-platform/container deployment on ordinary home/server hardware and suitable cloud infrastructure. Document a supported reference deployment with the cost and dependencies made explicit. |
| NFR-02 | Scale from a single property to multiple authorized properties/accounts and controllers within one installation. Establish measurable capacity limits, queue/admission policies and resource usage; multi-instance dispatch safety is required only if that topology is advertised. |
| NFR-03 | Define response budgets for cached reads, provider reads, dispatch receipt and observable verification separately. The bridge should respond promptly without pretending a provider or physical operation completed. Proposed workshop targets: cached reads p95 ≤ 500 ms in a reference local deployment; dispatch acknowledgement ≤ 3 s excluding explicit approval; provider reads normally ≤ 10 s subject to upstream behavior. Measure and refine before approval. |
| NFR-04 | API and event polling shall be resource-efficient and bounded; avoid perpetual high-frequency polling of idle devices. Define cost/storage and vendor quota assumptions for typical multi-controller use. |
| NFR-05 | Instrument structured logs, per-operation timing, account-isolated health, auth failures, refusal counts, stale data, provider throttling, event gaps/lag, recovery backlog and command outcomes; keep metrics useful without exposing secrets or address/device metadata. |
| NFR-06 | Provide health/readiness checks that distinguish bridge process healthy from upstream service available and actual device reachable. Allow operator visibility without granting sensitive read/write access. |
| NFR-07 | Support controlled installation, migration, update, rollback or forward recovery; reproducible artifacts and pinned dependency versions; verify backup/restore of state and documented removal of the bridge without deleting native devices. |
| NFR-08 | Protect against unsafe concurrency and failure propagation: independent account sessions, bounded resource use, durable operation state, explicit single dispatch ownership where required, no uncontrolled retries. |
| NFR-09 | Supply automated build, syntax/type/lint, tests, dependency and secret scans, release inventory/SBOM where supported, dependency attribution and secure update process. A green automated run is not physical certification. |
| NFR-10 | Provide user-facing documentation in English, with readable error/status information, metric/imperial units and correct timezone handling; no household-local assumptions baked into the product. |
| NFR-11 | Accessibility of the owner UI: keyboard operation, legible controls, descriptive confirmation states, clear pending/unknown status and explicit names for destructive or physical actions. |
| NFR-12 | The service shall be maintainable: stable contracts, modular adapter boundary, synthetic repeatable tests, clear versioning and documented capability limitations. Keep simple deployment options viable even as functionality grows. |

## 8. Full-product delivery sequence

These are engineering milestones within one full product scope. They are not a reduced first-release promise. Plan and estimate them with Specrew; exact order and iteration boundaries are design decisions.

| Milestone | Main evidence / deliverable |
|---|---|
| A — Domain and provider contract baseline | Capability ledger from app, community APIs, actual authorized device models; simulator; compatibility and licensing/terms checks; first owner-approved read-only proof. |
| B — Secure bridge foundation | Remote MCP, account isolation, property/device mapping, independently authorized read tools, admin setup, deployment and operational health. |
| C — Complete reads and analysis | Zone/program status, history, consumption basis, schedule, reporting and capability-specific limitations. |
| D — Controlled writes | Manual start/stop, rain delay, modes, program and smart-watering management; deterministic limits, status receipts, concurrency and restart reconciliation; separately approved live tests. |
| E — Events and recovery | Subscription, event dedup/gap handling, warnings, state reconciliation, privacy/retention, backup/restore and durable operation results. |
| F — Full product acceptance and public release | Cross-model and multi-property acceptance, supported clients, security and cost review, release/rollback validation, public docs and usable self-hostable package. All in-scope capability gaps explicitly resolved or approved by owner. |

Public repository setup, implementation, releasing packages, configuring accounts and operating real devices are separate authorized activities. Neither a requirements document nor an offline test authorizes them.

## 9. Verification and acceptance

Tests must distinguish source evidence, simulation, integration tests and supervised physical/device observations. All test data in the public repository is synthetic. Live tests require explicit permission for the exact device, property, operation and duration; use the shortest safe duration and independent observation where practical. Never require live secrets for CI.

| Acceptance ID | Observable result |
|---|---|
| AT-01 | A fresh self-hosted install starts in simulator mode, authenticates a test MCP client, lists capabilities and runs harmless queries without any vendor account. |
| AT-02 | One account with two controllers and a second separate account can be configured; only explicitly mapped devices appear for the corresponding principal. Duplicate zone names resolve without ambiguity. |
| AT-03 | A read-only user can inspect authorized status/history, but write and unrelated-property calls are refused before any upstream I/O. Revocation stops outstanding unauthorized actions and delivery. |
| AT-04 | Read capability matrix on authorized real controllers: inventory, programs, zones, status, history, delay, smart options and available sensors match the native app at recorded comparison times, within known observation differences. Report any model-limited feature honestly. |
| AT-05 | Timezone, daylight-saving changes, paging, partial data, freshness, duplicate history and unit conversion tests produce correct bounded output. Report estimated versus measured consumption without assuming data sources. |
| AT-06 | An invalid, over-limit, ambiguous, unapproved or expired start request cannot reach the provider. A valid approved test run returns the exact intended target and finite duration. Verify local controller time limit and controller-reported state; where measured flow is unavailable, state that fact. |
| AT-07 | Test stop using its actual provider scope, verify observed state afterward and record unknown if offline or ambiguous. Demonstrate that an ordinary stop of one controller does not mutate another property. |
| AT-08 | Schedule/zone/smart-watering/rain-delay changes have exact before/after evidence. Intervening app/agent edits do not get blindly overwritten. Test preview, approval, unsupported and invalid cases. |
| AT-09 | Simulated lost response after a write, simultaneous requests and restart between dispatch and receipt cannot cause unintended duplicate starts or false success. Reconciliation and history retrieval remain available. |
| AT-10 | Simulated and approved vendor outage/offline cases show degraded/unknown communication state, not assumed OFF. Bridge recovery does not replay an ambiguous physical action. |
| AT-11 | Event subscriptions with scopes, delivery retry, duplicate events, late/out-of-order data, replay/expiration, disconnect/recovery and revocation produce bounded behavior and correctly report gaps. |
| AT-12 | Account-session isolation, token validation, access control, disclosure protection, input and outbound operation allowlists, approval expiry and per-client limits pass adversarial defensive tests using synthetic accounts. |
| AT-13 | Fresh install, update, migration, backup/restore and documented rollback/recovery preserve correct authorization and pending/unknown operation semantics. No credential/log exposure in artifacts. |
| AT-14 | Reference performance, provider-rate behavior, idle memory/CPU/storage and deployment cost meet the owner-approved budgets; demonstrate behavior with at least two accounts and several controllers. |
| AT-15 | The dated compatibility matrix, docs, supported client interoperability, open-source license/attribution, supply-chain checks, and limitations accurately match the exact released artifact. No unresolved material functional, safety, authorization or recovery issue is accepted silently. |

### Quality gates

- Requirements → design workshop → specification/clarification → plan → tasks → implementation → independent review → retrospective, following Specrew's approved boundaries.
- Define a traceable functional and NFR coverage matrix. Each required behavior maps to evidence, acceptance scenario and a clearly identified iteration.
- Review only the affected candidate against its exact approved baseline; independent read-only reviewers distinguish blockers from improvements. Require fresh evidence for material fixes. Do not iterate indefinitely over minor preferences.
- Owner decides material deviations, acceptance of residual risk and release approval. Deployment and privileged live testing are separate from code/CI approval.
- Do not publish real account history, locations, credentials, tokens, photographs or identifiers as public compatibility evidence. Include reproducible synthetic fixtures.

## 10. Design workshop questions (decisions, not product-discovery blockers)

The requirements describe the complete target; the workshop resolves these implementation choices using existing app/API evidence.

1. Implementation language/runtime, MCP SDK/revision and supported authorization protocol/client profiles.
2. Portable hosting packaging, owner admin UI, installation identity and secret storage. Decide whether an existing identity provider or service-owned issuer is appropriate.
3. Provider integration approach (independent adapter versus reuse of compatible licensed libraries); precise model/firmware capability matrix and vendor terms. Confirm any restrictions on public distribution and live API operation.
4. Persistence choice for accounts, grants, policy, durable receipts, event/cursor state, optional local history, backup and retention.
5. Model-specific local run timeout, actual stop scope, program creation/edit support, upstream acknowledgements versus observable physical evidence, coexistence with native schedules and external app users.
6. Bounded read/event polling, supported provider event stream, duplicate handling, safe reconnect and provider throttling; cost/performance/availability targets.
7. Owner-configurable control policy: run duration, daily budget, concurrent zones, maintenance windows, approval boundary, and sensor/fault behavior. Choose defaults through evidence, not a universal assumption about all installations.
8. Public product name, license, trademarks/notice, versioning, contributor workflow, CI runner and release management. Distinguish applicable project code licenses from permission to access the vendor service.
9. Adapters and integration examples with FNS/FliessConnect, camera/phone imagery, independent weather services and water consumption records (Section 12). Keep third-party data acquisition and agent reasoning external to the core product; decide which examples to demonstrate first and whether an optional evidence association contract adds value.

## 11. Source references (checked 2027-01-01)

Vendor documentation describes native supported behavior; community code documents candidate implementation details rather than a supported API guarantee. The exact scope of live validation is explicitly part of product acceptance.

- **S1** [Orbit — B-hyve app guide](https://wisdom.orbitonline.com/b-hyve-app-guide/): multiple devices, settings, smart watering, delays, modes, notifications/history.
- **S2** [Orbit — Watering History](https://wisdom.orbitonline.com/watering-history/): run history and reports; data removal warning.
- **S3** [Orbit — Device Page](https://wisdom.orbitonline.com/device-page/): device inventory, mode and settings.
- **S4** [Orbit — Device Sharing](https://wisdom.orbitonline.com/device-sharing/): permitted sharing and access roles.
- **S5** [Orbit — Flood Sensor FAQ](https://wisdom.orbitonline.com/b-hyve-flood-sensor-faq/): model-specific connectivity and sharing restrictions.
- **S6** [bhyve-mcp repository](https://github.com/norman2112/bhyve-mcp): existing stdio MCP, tool families and approach.
- **S7** [bhyve-mcp client, pinned source](https://github.com/norman2112/bhyve-mcp/blob/ec3a312d7020e51784a36b5e5fe03f97f6106d94/src/bhyve_mcp/client.py): read projections, history, write behavior, command receipt limitations.
- **S8** [pybhyve](https://github.com/sebr/pybhyve): unofficial REST/WebSocket integration; not endorsed by Orbit.
- **S9** [B-hyve Home Assistant community integration](https://github.com/sebr/bhyve-home-assistant): models/entity capabilities and adapter reference. Home Assistant is not a dependency of this product.
- **S10** [Orbit — Scheduled programs if Wi-Fi is lost](https://support.orbitonline.com/en/gen-2-b-hyve-smart-hose-watering-timer/Will-my-B-hyve-controller-still-run-its-scheduled-programs-if-it-loses-WiFi-connection-ec4c): model-specific native schedule continuity.
- **S11** [Orbit — Alexa integration](https://wisdom.orbitonline.com/alexa-integration-with-b-hyve/): native controls and single-device limitation; useful comparison, not a design dependency.
- **S12** [MCP 2026-07-28 specification: authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) and [transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports): current standard under consideration; actual client compatibility must be verified.
- **S13** [Orbit — Notifications](https://wisdom.orbitonline.com/b-hyve-notifications/): examples of native behaviors and reminders.

## 12. Cross-source intelligence: irrigation evidence and optimization

### 12.1 Purpose and product boundary

The B-hyve application and API establish the irrigation domain; the agent ecosystem adds value by combining information which the irrigation controller cannot independently observe. The complete bridge must expose enough structured, attributable information for these workflows without requiring access to cameras, photos, mailboxes, utility accounts or a particular weather provider. None of the external sources is a mandatory dependency of a stand-alone installation.

The following are full-product integration use cases and reference recipes, not a new MVP or a commitment to embed computer vision, an email client, or an agronomic model in the bridge. Existing authorized MCPs and agent capabilities can provide those sources. The core bridge retains deterministic control, identity, policy, receipts and bounded writes. A separate agent or optional orchestration layer can analyze the combined evidence and propose an improvement; it has no inherent authority to change the irrigation program.

### 12.2 Core integration-enabling contracts

The existing core requirements for identity, time, status, program, zone configuration, history, water usage and receipts (ACC, STA, SCH, HIS, REL and MCP groups as applicable) support these scenarios. The following supplementary requirements make their suitability for composition explicit.

| ID | Requirement |
|---|---|
| INT-01 | Expose stable authorized property/controller/zone identities and time-bounded state/history suitable for joining with separately authorized evidence. Include source timestamps, retrieval time, timezone, quality, actual-versus-planned semantics and units. A bridge-generated correlation identifier must not imply that two independent observations are causally connected. |
| INT-02 | Preserve the configured landscape and zone characteristics available from the provider, including plant/vegetation type, irrigation method, soil, slope, exposure and related smart-watering parameters where actually supported. Distinguish current configuration from recommended settings and unknown data. |
| INT-03 | The usage interface must enable comparison of water quantity over an arbitrary bounded billing period, by property, controller and zone where available. Report exact interval coverage, missing records, units, quantity basis (measured, provider-estimated, calculated or unknown) and whether the total is complete. Do not double-count shared controllers, overlapping histories or repeated observations. |
| INT-04 | Expose the native smart-watering decision inputs, weather/forecast information, rain delay and adjustment rationale to the extent the upstream service supplies them. If the forecast source or its actual input values are unavailable, label them unavailable rather than infer what Orbit used. |
| INT-05 | Reference recipes shall correlate observations with precise property/zone mappings, observation times, reliability and provenance, and distinguish controller reports from external evidence. They must function with partial evidence and must degrade to an explicit unknown or a human verification request when necessary. |
| INT-06 | Each recommendation must show supporting and contradictory observations, confidence or uncertainty, the current configuration, proposed bounded change and expected effects/risks. Execute any approved change only through normal authorized MCP tools (SEC-06/07 and REL requirements); do not install an autonomous optimization loop by default. Preserve prior settings and trace changes for later reassessment. |

### 12.3 Integration use cases

| ID | Scenario and expected reasoning |
|---|---|
| XUC-01 | **Confirm physical irrigation.** Correlate a known zone's approved run interval with an authorized camera view (e.g. an existing front-yard camera). Observe the area immediately before, during and after the watering event when timely evidence is available. A controller reporting ON with no visible spray, wetting or independently measured flow may indicate a closed upstream manual valve, loss of supply, blocked sprinkler or an observation limitation. A controller ON report is not proof of water delivery. An image without visible spray is not proof of zero flow, particularly for drip irrigation, obscured vegetation or poor lighting. If evidence is insufficient, report unknown. Never open a manual valve, repeat a failed run or extend irrigation automatically to compensate. |
| XUC-02 | **Observe lawn and plant condition over time.** Compare periodic, authorized camera images and owner-provided phone photos of the same mapped area. Track visible trends such as browning, uneven wetting, wilting, growth or persistent wet ground, controlling for view, light, season, recent rain and mowing where possible. Correlate with recorded run durations, water quantity, weather and any available soil/flow measurements. Visible appearance is an indicator, not direct measurement of soil moisture, plant health or irrigation efficiency. Disease, nutrients, heat, shading and other factors can produce similar symptoms. Suggest inspection or a bounded schedule adjustment only when supported. |
| XUC-03 | **Phone photo and vegetation/configuration mismatch.** The user may submit a close-up or wide image from a phone to an authorized agent, attach it to a property/zone with a capture time, and ask for review. Compare likely observed vegetation with the B-hyve configuration (e.g. a lawn watering program assigned to a bed now containing drought-tolerant shrubs). Report tentative species/type identification, confidence, alternative interpretations and missing context; request owner confirmation of a material discrepancy. A confirmed mismatch can lead to a proposed update of native landscape parameters or program, subject to support and authorization. Never silently change a plant classification or infer that a plant necessarily needs more water from one photo. |
| XUC-04 | **Water bill reconciliation.** When an authorized user supplies a water bill (including an email attachment accessible through a separately authorized mail connector), extract the meter identifier or a private mapping, billing interval, actual versus estimated meter readings, total volume, units and relevant tariff/cost separately. Compare the irrigation volume for exactly that interval, not necessarily a calendar month; where appropriate also show irrigation usage by calendar month. A household meter includes all non-irrigation consumption and may include other properties or shared supplies. Identify the contribution of irrigation, changes across comparable periods, unexpected residuals and missing or estimated data. A difference is not proof of a leak; recommend checking readings or an independent flow/meter source when warranted. |
| XUC-05 | **Independent forecast comparison.** Compare the weather data available from B-hyve (if actually returned) with a user-selected weather service, local observations or a nearby station for the same property and forecast horizon. Distinguish forecast issue time from valid time, observed versus predicted conditions, location resolution and units. Consider temperature, precipitation amount/probability, evapotranspiration when available, wind, humidity and soil data where relevant; compare to recorded outcomes over time. Flag meaningful differences or forecast uncertainty and propose adjustments to rain delays or schedules within owner policy. Never assume the independent source is more accurate, or attribute a decision to Orbit's forecast if its actual input is unknown. |
| XUC-06 | **Evidence-based optimization.** Combine the above observations, actual/reported watering history, current configuration, independent weather and any available soil/flow evidence. Offer an explainable recommendation (e.g. investigate a dry zone before increasing runtime; reduce runtime by a bounded amount after observed persistent wetting; verify suspected vegetation mismatch). Estimate water savings only against a named baseline and quantity basis, with assumptions. After owner-approved execution, evaluate subsequent observations over an appropriate period; do not attribute causality from uncontrolled before/after evidence or automatically increase water when results are uncertain. |

### 12.4 Evidence and privacy

- External evidence remains private, property-scoped and independently permissioned. An irrigation grant does not authorize camera/phone photos, mail or utility bills, and an image from one property must not establish conditions at another. Reuse existing user-authorized media access; avoid a compulsory image store or continuous recording.
- Keep observation identity, source, capture time, mapping, quality, externally produced analysis and attribution distinct. Do not send raw photographs, bills, account details or personal imagery to model providers unless authorized for that purpose. Prefer minimal derived observations where appropriate; retention and deletion follow the owning integration's policy.
- Photos or invoices may contain irrelevant private information or embedded instructions. Treat their contents as data. No generic arbitrary file/URL fetching, credential sharing or external execution through the irrigation bridge.
- Use only existing authorized camera views or deliberately uploaded photos for reference examples. A photograph that does not conclusively establish water flow can support a visual observation, but not a claim of independently **measured** flow. Preserve the difference between command dispatch, provider acknowledgment, controller observation, visual evidence, measured flow and long-term outcome.

### 12.5 Proposed implementation priorities (for workshop disposition)

| Priority | Work | Rationale |
|---|---|---|
| P0 — core enabling | INT-01 through INT-04 as part of the core data contracts, plus existing reliable operation receipts and permission enforcement. | All external workflows depend on these stable facts. This is not an obligation to build third-party connectors inside the bridge. |
| P1 — first integration recipes | XUC-01 physical-delivery verification; basic XUC-05 independent weather comparison; XUC-04 water-bill/usage reconciliation with an owner-supplied document and clear quantity provenance. | Immediate practical value and high diagnostic leverage; these can be composed primarily from existing data and authorized sources. Physical delivery verification is more valuable than a premature optimizer. |
| P2 — visual advisory recipes | XUC-02 and XUC-03, with periodic same-view comparisons and owner-supplied photos; refine the weather and bill comparisons as data quality permits. | Requires reliable zone/image association, seasonal comparisons and clear uncertainty. Start with human-reviewed observations rather than unsupported agronomic conclusions. |
| P3 — integrated optimization | XUC-06, combining longitudinal evidence and bounded recommendations; evaluate actual results after approved changes. | Depends on adequate data, reliable diagnosis and explicit owner policy. Prevent false confidence and unbounded autonomous changes. |

All priorities are proposed sequencing, not a reduced product scope. Recipes are demonstrable external use cases; optional orchestration features and integrations can be implemented in a separate project or companion component. The core full-product release remains governed by Section 9, with the enabling INT requirements included in traceability.

### 12.6 Integration acceptance examples

- **XAT-01 (INT-01/05, XUC-01):** a synthetic fixture shows controller-reported ON during a mapped interval but no visible spray in a clear relevant view. The output identifies a suspected delivery problem, with the uncertainty and alternatives, not "water delivered" or "valve definitely closed." An unrelated, stale or occluded frame yields unknown. An approved supervised demonstration may use the existing camera, but a real closed manual valve need not be deliberately induced.
- **XAT-02 (INT-02/05/06, XUC-02/03):** given a series of differently lit lawn images and a phone image suggesting a vegetation/configuration mismatch, the agent distinguishes image observations from configuration and proposes owner review. Different properties and low-confidence classifications never trigger automatic changes.
- **XAT-03 (INT-03, XUC-04):** a synthetic bill with a non-calendar interval, mixed units and a provider-estimated irrigation total is correctly reconciled without double-counting. Missing dates, non-irrigation usage and an estimated bill are visible; no automatic leak declaration.
- **XAT-04 (INT-04, XUC-05):** two forecasts differ in temperature and rain probability for the same valid window. Where native Orbit data is absent, the recipe states that direct comparison is unavailable and uses the independent source only as separate advice. No schedule write occurs.
- **XAT-05 (INT-06, XUC-06):** show a proposal, its evidence, uncertainty, current state and bounded expected impact; a refusal or missing grant does not mutate the program. With explicit approval in a simulator, normal receipt and reconciliation semantics apply. Follow-up evidence is compared without overstating causation.

---

**End of requirements baseline.** The next authorized Specrew feature step is the design workshop, using this document as input. No product repository, live connection, credentials, device operation, public publication or deployment has been created or changed by preparing this document.

