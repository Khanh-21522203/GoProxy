# GoProxy Implementation Roadmap

This roadmap is the execution manual for building GoProxy from the current `docs/` and `plans/` into a production-ready implementation.

Audience: junior or intern engineers.

Goal: if you follow this file exactly, phase by phase, you should be able to implement the system with predictable quality and low rework.

## 1. Rules Before Coding

1. Use `docs/` for behavior and architecture truth.
2. Use `plans/` for implementation sequencing and acceptance expectations.
3. Never start a phase unless all prerequisites and exit criteria from prior phase are satisfied.
4. Never merge incomplete work from a later phase into an earlier one.
5. Every phase must end with:
- passing tests for that phase
- updated docs comments and run instructions
- a short phase report (what was implemented, what was deferred, known risks)

## 2. Sources of Truth

Primary docs index:
- `docs/README.md`

Foundational architecture docs and matching foundation plans (not product features):
- `docs/README.md` -> `plans/foundation-system-core.md`
- `docs/architecture/system-overview.md` -> `plans/foundation-architecture-system-overview.md`
- `docs/architecture/service-lifecycle.md` -> `plans/foundation-service-lifecycle.md`

Feature docs and matching feature plans:
- `docs/api/http-server.md` -> `plans/plan-api-http-server.md`
- `docs/api/middleware.md` -> `plans/plan-api-middleware.md`
- `docs/api/routing-and-handlers.md` -> `plans/plan-api-routing-handlers.md`
- `docs/api/management-api.md` -> `plans/plan-api-management.md`
- `docs/auth/credential-types.md` -> `plans/plan-auth-credential-types.md`
- `docs/auth/auth-manager.md` -> `plans/plan-auth-manager.md`
- `docs/auth/oauth-login-flows.md` -> `plans/plan-auth-oauth-flows.md`
- `docs/providers/executor-system.md` -> `plans/plan-providers-executor-system.md`
- `docs/providers/gemini.md` -> `plans/plan-providers-gemini.md`
- `docs/providers/claude.md` -> `plans/plan-providers-claude.md`
- `docs/providers/codex.md` -> `plans/plan-providers-codex.md`
- `docs/providers/openai-compat.md` -> `plans/plan-providers-openai-compat.md`
- `docs/config/configuration.md` -> `plans/plan-config-system.md`
- `docs/config/hot-reload.md` -> `plans/plan-config-hot-reload.md`
- `docs/storage/token-stores.md` -> `plans/plan-storage-token-stores.md`
- `docs/translator/protocol-translation.md` -> `plans/plan-translator-protocol.md`
- `docs/websocket/ws-relay.md` -> `plans/plan-websocket-relay.md`
- `docs/modules/amp-module.md` -> `plans/plan-modules-provider-bridge.md`
- `docs/tui/terminal-ui.md` -> `plans/plan-tui-terminal-ui.md`
- `docs/cross-cutting/model-registry.md` -> `plans/plan-cross-model-registry.md`
- `docs/cross-cutting/retry-and-quota.md` -> `plans/plan-cross-retry-quota.md`
- `docs/cross-cutting/logging.md` -> `plans/plan-cross-logging.md`

Specification docs and matching specification plans:
- `docs/contracts/api-error-matrix.md` -> `plans/spec-contracts-api-error-matrix.md`
- `docs/contracts/ws-relay-protocol.md` -> `plans/spec-contracts-ws-relay-protocol.md`
- `docs/contracts/auth-file-schema.md` -> `plans/spec-contracts-auth-file-schema.md`
- `docs/contracts/config-schema-and-migration.md` -> `plans/spec-contracts-config-schema-migration.md`
- `docs/ops/deployment-topologies.md` -> `plans/spec-ops-deployment-topologies.md`
- `docs/ops/backup-and-restore.md` -> `plans/spec-ops-backup-restore.md`
- `docs/ops/incident-runbook.md` -> `plans/spec-ops-incident-runbook.md`
- `docs/ops/slo-and-capacity.md` -> `plans/spec-ops-slo-capacity.md`
- `docs/security/threat-model.md` -> `plans/spec-security-threat-model.md`
- `docs/security/secret-rotation.md` -> `plans/spec-security-secret-rotation.md`

## 3. Definition of Done (Global)

A task is not done unless all checks below pass.

1. Code quality:
- `go test ./...` passes
- `go test -race ./...` passes for touched packages
- no TODO placeholders in production code paths
- no dead exported APIs

2. Behavior quality:
- happy path works for the phase
- documented failure modes are implemented and tested
- logs and errors are actionable

3. Operational quality:
- config defaults exist
- invalid config is rejected with clear messages
- shutdown paths are graceful and idempotent

4. Documentation quality:
- updated package-level comments for new modules
- updated run instructions if commands or env vars changed

## 4. Target Repository Layout to Build

Create and fill this structure gradually during phases:

```text
GoProxy/
  cmd/goproxy/main.go
  internal/
    api/
    config/
    logging/
    runtime/
    storage/
    translator/
    watcher/
    websocket/
  pkg/goproxy/
    builder.go
    service.go
    auth/
    executor/
    registry/
```

Keep package boundaries strict:
- `internal/*` for app internals
- `pkg/goproxy/*` for core reusable runtime interfaces and orchestrators

## 5. Phase Order (Do Not Reorder)

1. Pre-Phase: Specification completion and contract freeze
2. Phase 0: Bootstrap and engineering baseline
3. Phase 1: Core service architecture and lifecycle
4. Phase 2: Configuration and logging foundations
5. Phase 3: API server, middleware, routing shell
6. Phase 4: Auth model, conductor, model registry, retry/quota
7. Phase 5: Executor framework and translator framework
8. Phase 6: Provider implementations (Gemini, Claude, Codex, OpenAI-compat)
9. Phase 7: Token stores and hot reload watcher
10. Phase 8: Management API and OAuth login flows
11. Phase 9: WebSocket relay, provider bridge, terminal UI
12. Phase 10: End-to-end hardening and release readiness

---

## Pre-Phase: Specification Completion and Contract Freeze

### Goal
Fill specification gaps before broad implementation so teams do not diverge on contracts, operational expectations, or security controls.

### Plans Covered
- `plans/spec-contracts-api-error-matrix.md`
- `plans/spec-contracts-ws-relay-protocol.md`
- `plans/spec-contracts-auth-file-schema.md`
- `plans/spec-contracts-config-schema-migration.md`
- `plans/spec-ops-deployment-topologies.md`
- `plans/spec-ops-backup-restore.md`
- `plans/spec-ops-incident-runbook.md`
- `plans/spec-ops-slo-capacity.md`
- `plans/spec-security-threat-model.md`
- `plans/spec-security-secret-rotation.md`

### Step-by-step Instructions
1. Freeze API error contract and status mapping rules.
2. Freeze websocket relay frame schema, heartbeat, timeout, and replacement behavior.
3. Freeze auth file schema versioning and migration rules.
4. Freeze config schema versioning, compatibility, and migration policy.
5. Freeze deployment topologies and operational constraints.
6. Freeze backup/restore runbook and validation checklist.
7. Freeze incident response playbooks and postmortem requirements.
8. Freeze initial SLO/error-budget targets and dashboard requirements.
9. Freeze threat model and required mitigations.
10. Freeze secret rotation procedures and emergency rotation playbook.

### Deliverables
- complete specification docs and plans in `docs/contracts`, `docs/ops`, `docs/security`, and matching `plans/spec-*`.
- explicit implementation gates that later phases must satisfy.
- conformance test requirements defined before coding broad surfaces.

### Tests
1. Link and cross-reference checks across spec docs and plans.
2. Static schema/protocol examples validated by parsers where available.
3. Review signoff checklist from API, runtime, ops, and security owners.

### Exit Criteria
- no unresolved TODOs in specification docs.
- all high-risk contracts have explicit validation and migration policy.
- roadmap phases explicitly reference and comply with spec gates.

---

## Phase 0: Bootstrap and Engineering Baseline

### Goal
Create a clean technical baseline so all later phases can be implemented without structural refactoring.

### Inputs
- `docs/README.md`
- `plans/foundation-system-core.md`

### Step-by-step Instructions
1. Create base directories and placeholder package files according to section 4.
2. Create `cmd/goproxy/main.go` with minimal startup skeleton:
- parse config path flag
- load config (stub for now)
- build service
- run service with context cancellation on signal
3. Create `pkg/goproxy/builder.go` with options-based builder API.
4. Create `pkg/goproxy/service.go` with `Run(ctx)` and `Stop(ctx)` stubs.
5. Add standard error types package (for example `internal/runtime/errors.go`) with categorized errors:
- config errors
- auth errors
- provider errors
- transport errors
6. Add baseline Makefile targets:
- `test`
- `test-race`
- `fmt`
- `lint` (if lint tool used)
7. Add `config.example.yaml` with minimal keys from docs defaults.
8. Add baseline health endpoint contract as a TODO interface in API package (do not fully implement yet).

### Deliverables
- compiles with `go build ./...`
- main process starts and exits cleanly with Ctrl+C
- base package structure exists and imports are clean

### Tests
1. Unit test for builder option validation.
2. Unit test for service lifecycle state transitions (`new -> running -> stopped`).
3. Smoke test launching `cmd/goproxy` and terminating by signal.

### Exit Criteria
- `go test ./...` passes
- no cyclic package imports
- no direct dependency from `pkg/goproxy` into `cmd/*`

---

## Phase 1: Core Service Architecture and Lifecycle

### Goal
Implement service orchestration and deterministic startup/shutdown order.

### Foundations Covered
- `plans/foundation-system-core.md`
- `plans/foundation-architecture-system-overview.md`
- `plans/foundation-service-lifecycle.md`

### Step-by-step Instructions
1. Implement service runtime component registration in builder:
- config loader
- API server
- auth manager
- watcher
- background workers
2. Define component lifecycle interface:
- `Start(ctx) error`
- `Stop(ctx) error`
- optional `Name() string`
3. Implement startup order:
- config
- core managers
- API server
- watcher/refresh workers
4. Implement shutdown order (reverse of startup).
5. Add timeout-controlled graceful shutdown context.
6. Ensure `Stop` is idempotent.
7. Add readiness signal channel or state to guard API start completion.
8. Add structured startup/shutdown logs with component names and durations.

### Deliverables
- service can start all registered components
- if one component fails startup, already-started components are stopped
- shutdown drains without goroutine leaks

### Tests
1. Start-order test using fake components.
2. Fail-fast startup test with rollback verification.
3. Double-stop idempotence test.
4. Goroutine leak check on lifecycle tests.

### Exit Criteria
- lifecycle tests all pass
- startup rollback behavior proven by tests
- documented startup and shutdown sequence in package comments

---

## Phase 2: Configuration and Logging Foundations

### Goal
Implement reliable config loading/validation and baseline observability.

### Plans Covered
- `plans/plan-config-system.md`
- `plans/plan-cross-logging.md`

### Step-by-step Instructions
1. Build `internal/config` typed config structs from docs.
2. Implement config loading precedence:
- config file
- env overrides
- CLI overrides
3. Implement defaults for required keys mentioned in docs (`port`, auth dir, management prefix, retry defaults).
4. Implement strict validation:
- unknown critical config combinations rejected
- required secrets validated for management and provider features
5. Create runtime-safe config holder (`atomic.Value` or lock-protected pointer).
6. Build `internal/logging` package:
- logrus setup
- level and format initialization
- optional file logging
7. Create request log sink abstraction now, full middleware wiring in Phase 3.
8. Add configuration dump endpoint contract (internal only for now) for debugging.

### Deliverables
- invalid config fails fast with clear error messages
- valid config loads with expected defaults
- application logging works from startup

### Tests
1. Table-driven config parsing tests.
2. Validation error tests with exact expected message fragments.
3. Env/CLI precedence tests.
4. Logger setup tests for level and output settings.

### Exit Criteria
- config tests are comprehensive and deterministic
- default values align with `docs/README.md`
- startup logs include config source and mode

---

## Phase 3: API Server, Middleware, and Routing Shell

### Goal
Expose stable HTTP boundaries and route mapping with auth hooks in place.

### Plans Covered
- `plans/plan-api-http-server.md`
- `plans/plan-api-middleware.md`
- `plans/plan-api-routing-handlers.md`

### Step-by-step Instructions
1. Implement `internal/api/server.go` with Gin engine and HTTP server wrapper.
2. Add middleware in exact order from docs:
- recovery
- structured request logging
- extra middleware hooks
- request logging middleware (config-controlled)
- CORS middleware
3. Implement route groups:
- `/v1`
- `/v1beta`
- `/v1internal`
- `/v1/ws` placeholder (real behavior in Phase 9)
- `/v1/management` placeholder (real behavior in Phase 8)
4. Implement route handlers as adapters only:
- parse request
- call base handler interface
- serialize response
5. Implement unified `/v1/models` branch logic by `User-Agent` (OpenAI vs Claude CLI contract).
6. Implement OAuth callback endpoint shells with state persistence contract.
7. Add graceful HTTP shutdown on service stop.

### Deliverables
- server starts on configured host/port
- middleware order is deterministic and tested
- route table exists and basic responses are returned

### Tests
1. Router tests for all documented route paths and methods.
2. Middleware ordering test using marker middleware.
3. CORS preflight tests.
4. Graceful shutdown test with in-flight request.

### Exit Criteria
- all declared routes are registered
- unauthorized requests rejected where expected
- no panic on malformed JSON bodies

---

## Phase 4: Auth Model, Conductor, Model Registry, Retry/Quota

### Goal
Implement core request orchestration brain of GoProxy.

### Plans Covered
- `plans/plan-auth-credential-types.md`
- `plans/plan-auth-manager.md`
- `plans/plan-cross-model-registry.md`
- `plans/plan-cross-retry-quota.md`

### Step-by-step Instructions
1. Implement `Auth`, `QuotaState`, `ModelState`, and status enums exactly as documented.
2. Implement auth registry in conductor:
- register
- update
- disable/remove
- list
3. Implement deterministic auth ID generation for config/file/runtime sources.
4. Implement model registry singleton with thread-safe maps:
- models by ID
- models by provider
- registrations by auth ID
5. Implement provider/model resolution flow in conductor:
- alias resolution
- prefix handling
- provider fallback by model registry
6. Implement selector abstraction and both strategies:
- round-robin
- fill-first
7. Implement retry loop with limits:
- `request-retry`
- `max-retry-credentials`
- `max-retry-interval`
8. Implement quota cooldown behavior with bounded exponential backoff.
9. Integrate conductor with API base handler interface.

### Deliverables
- requests can flow through conductor to mock executor
- auth state transitions are persisted in memory correctly
- retry and cooldown behavior is deterministic

### Tests
1. Auth synthesis identity tests.
2. Selector behavior tests for both strategies.
3. Retry matrix tests by status/error class.
4. Quota cooldown timing tests with fake clock.
5. Model registry register/unregister reference-count tests.

### Exit Criteria
- conductor can execute request against fake executors end-to-end
- no data races in auth and registry maps
- retry behavior aligns with docs (including cooldown skip logic)

---

## Phase 5: Executor and Translator Framework

### Goal
Implement provider abstraction and cross-format translation infrastructure.

### Plans Covered
- `plans/plan-providers-executor-system.md`
- `plans/plan-translator-protocol.md`

### Step-by-step Instructions
1. Define `ProviderExecutor` interface with methods documented in auth manager docs.
2. Implement executor registry and replacement semantics.
3. Create generic request/response envelope used by all executors.
4. Implement stream abstraction:
- stream channel type
- error and completion signaling
5. Create translator registry:
- translator key = source format + target format
- lookup and fallback behavior
6. Implement translator interface:
- translate request
- translate response
- translate stream chunk
7. Integrate translator lookup into executor invocation path.
8. Implement no-op translator for same-format passthrough.

### Deliverables
- conductor can call any registered executor through common interface
- translator resolution works for same-format and cross-format calls

### Tests
1. Executor registration and replacement tests.
2. Translator registry lookup tests.
3. Translation dispatch tests for streaming and non-streaming paths.
4. Error normalization tests when translator missing.

### Exit Criteria
- framework is provider-agnostic and fully tested
- adding a new provider requires no conductor changes

---

## Phase 6: Provider Implementations

### Goal
Implement all first-class providers and compatibility provider.

### Plans Covered
- `plans/plan-providers-gemini.md`
- `plans/plan-providers-claude.md`
- `plans/plan-providers-codex.md`
- `plans/plan-providers-openai-compat.md`

### Work Order (Important)
1. Gemini family first (largest dependency surface).
2. Claude second.
3. Codex third.
4. OpenAI compatibility last (depends on shared OpenAI-format contracts).

### Step-by-step Instructions
1. For each provider, implement request builder, auth injection, and response parser.
2. Implement provider-specific model registration integration.
3. Implement provider-specific retryable/non-retryable error classifier.
4. Implement streaming parsers per provider protocol.
5. Implement refresh support where provider supports OAuth/session refresh.
6. Implement provider config restrictions:
- models allowlist
- models denylist
- prefix namespace
- per-provider headers/proxy URL
7. Implement OpenAI compatibility dynamic registration from config entries.
8. Implement alias-to-upstream model mapping for compatibility providers.

### Deliverables
- all four provider groups registered at service startup
- each provider works in non-streaming and streaming modes
- compatibility provider supports multiple named backends simultaneously

### Tests
1. Provider unit tests with HTTP test servers for success/error paths.
2. Streaming parser tests with realistic chunk fixtures.
3. Config restriction tests (`models`, `excluded-models`, `prefix`).
4. Compatibility alias mapping tests.
5. Token refresh tests for OAuth providers.

### Exit Criteria
- each provider has passing contract tests against common executor test suite
- no provider bypasses conductor retry/cooldown mechanisms

---

## Phase 7: Token Stores and Hot Reload Watcher

### Goal
Support durable auth persistence and live runtime updates without restarts.

### Plans Covered
- `plans/plan-storage-token-stores.md`
- `plans/plan-config-hot-reload.md`

### Step-by-step Instructions
1. Define `TokenStore` interface and baseline file-store implementation.
2. Implement store selection priority at startup:
- PostgreSQL
- object store
- Git
- file store fallback
3. Implement backend adapters and health checks for each store.
4. Build watcher subsystem with fsnotify.
5. Implement config file debounce behavior.
6. Implement auth file change detection and update synthesis.
7. Implement dispatcher with dedupe and batching to update queue.
8. Integrate update queue consumer in service:
- add
- modify
- delete
9. Ensure runtime updates rebind model registry and auth manager safely.

### Deliverables
- auth file changes appear in runtime without restart
- config changes update runtime behavior safely
- selected store is logged and used consistently

### Tests
1. Token store contract tests across backends.
2. Startup store priority tests.
3. Watcher event handling tests (create/modify/delete/rename).
4. Debounce tests with burst writes.
5. End-to-end test: modify auth file -> request route changes.

### Exit Criteria
- no duplicate updates on rapid file events
- watcher shutdown does not leak goroutines
- auth/runtime state remains consistent under concurrent updates

---

## Phase 8: Management API and OAuth Login Flows

### Goal
Implement secure control plane and credential onboarding flows.

### Plans Covered
- `plans/plan-api-management.md`
- `plans/plan-auth-oauth-flows.md`

### Step-by-step Instructions
1. Implement management middleware:
- secret validation from env/config/local password
- locality restrictions
- route enablement gating
2. Implement management route group registration once-only guard.
3. Implement core management endpoints:
- config read/write
- auth files list/upload/download/delete
- enable/disable auth entries
- logs and usage retrieval endpoints
4. Implement OAuth helper endpoints for auth URL and state polling.
5. Implement CLI login commands for providers listed in docs.
6. Implement callback handlers and pending state files.
7. Implement token exchange and persistence to selected token store.
8. Wire watcher so new credentials become active immediately.

### Deliverables
- management API secure by default
- OAuth flow works from CLI and management API path
- auth artifacts persisted and loaded into runtime without restart

### Tests
1. Management auth success/failure tests.
2. Remote/local access policy tests.
3. OAuth callback and polling flow tests with mocked providers.
4. Auth file CRUD integration tests.
5. Security tests for bad/missing secrets and invalid state tokens.

### Exit Criteria
- unauthorized management access blocked in all tested scenarios
- OAuth flow robustness proven for timeout and failure paths

---

## Phase 9: WebSocket Relay, Provider Bridge, Terminal UI

### Goal
Deliver runtime extensions for websocket execution channels, bridge routes, and operator TUI.

### Plans Covered
- `plans/plan-websocket-relay.md`
- `plans/plan-modules-provider-bridge.md`
- `plans/plan-tui-terminal-ui.md`

### Step-by-step Instructions
1. Implement websocket relay endpoint `/v1/ws` with session manager.
2. Implement session registration, health checks, timeout, and cleanup.
3. Implement relay executor with request correlation IDs.
4. On websocket connect/disconnect, register/unregister runtime auth entries.
5. Implement provider bridge module route registration.
6. Implement local-first then upstream-fallback behavior for bridge paths.
7. Implement bridge runtime reload for mappings/config.
8. Implement terminal UI with two modes:
- connected mode
- standalone embedded-server mode with keepalive heartbeat
9. Implement core TUI operations through management API only.

### Deliverables
- websocket-connected runtime can serve requests
- provider bridge route aliases and fallback behavior work
- TUI can operate server in standalone and connected modes

### Tests
1. Websocket lifecycle and timeout tests.
2. Relay correlation and response matching tests.
3. Bridge fallback behavior tests.
4. TUI integration tests for management operations.
5. Keepalive-driven standalone shutdown tests.

### Exit Criteria
- runtime auth cleanup is reliable on disconnect
- bridge does not bypass management/auth security constraints
- TUI does not mutate state outside management API contracts

---

## Phase 10: End-to-End Hardening and Release Readiness

### Goal
Prove production readiness across reliability, observability, and security.

### Plans Covered
- all plans in `plans/`

### Step-by-step Instructions
1. Build full integration test matrix per API surface:
- `/v1`
- `/v1beta`
- `/v1internal`
- `/v1/management`
- `/v1/ws`
2. Run load and soak tests:
- high concurrency request burst
- sustained streaming traffic
- config/auth hot-reload during traffic
3. Run failure-injection scenarios:
- provider 429 storm
- provider 5xx storm
- token store unavailable
- watcher event floods
4. Verify graceful shutdown under active streams.
5. Validate log quality and management diagnostics.
6. Verify security posture:
- management secret enforcement
- remote management policy
- OAuth state validation
- websocket auth behavior
7. Create operational runbook:
- startup
- shutdown
- secret rotation
- provider outage handling
- token store recovery
8. Freeze configuration schema and defaults.
9. Tag release candidate after all gates pass.

### Deliverables
- stable release candidate
- runbook and operational checklist
- complete test report and known limitation list

### Tests
1. Full `go test ./...` and `go test -race ./...`.
2. End-to-end black-box tests using real HTTP server process.
3. Regression suite for all previously found bugs.
4. Manual acceptance scripts for operator workflows.

### Exit Criteria
- all phase exit criteria satisfied
- no P0/P1 open defects
- release checklist signed off

---

## 6. Intern Task Template (Use for Every Ticket)

Use this exact structure for each ticket you implement.

1. Read associated docs and plan files.
2. Write a mini-spec (5-20 lines):
- what behavior changes
- touched packages
- failure modes
- tests to add
3. Implement smallest vertical slice first.
4. Add tests before broad refactor.
5. Run local verification commands.
6. Self-review with checklist in section 3.
7. Write a short phase log entry:
- completed
- blocked
- next steps

## 7. Mandatory Verification Commands Per PR

Run these before asking for review:

```bash
go fmt ./...
go test ./...
go test -race ./...
```

If a specific package is large, run targeted tests during development and full suite before merge.

## 8. Common Failure Patterns and How to Avoid Them

1. Building providers before conductor contracts are stable.
- Fix: complete Phases 4 and 5 first.

2. Implementing management API without strict auth gating.
- Fix: enforce middleware and locality policy first.

3. Hot reload causing race conditions.
- Fix: single writer pattern for mutable shared state and queue-based update application.

4. Inconsistent model aliasing across providers.
- Fix: centralize alias resolution in conductor and registry contracts.

5. Streaming behavior inconsistent across executors.
- Fix: enforce common stream interface and shared test fixtures.

## 9. Final Acceptance Checklist

All must be true before declaring project complete.

- [ ] Specification contracts (API errors, WS protocol, auth/config schemas, ops/security docs) are frozen and enforced.
- [ ] Service lifecycle is deterministic and idempotent.
- [ ] Configuration, logging, and observability are production-grade.
- [ ] API surfaces and middleware behave exactly as documented.
- [ ] Auth manager, selector, retry, cooldown, and registry are stable under concurrency.
- [ ] Provider executors and translators pass contract and integration suites.
- [ ] Token store backends and hot-reload workflows are reliable.
- [ ] Management API and OAuth flows are secure and operational.
- [ ] Websocket relay, bridge module, and TUI are fully integrated.
- [ ] End-to-end and race tests are clean.
- [ ] Runbooks and operator instructions are complete.

## 10. Suggested Weekly Milestones (Optional Planning Aid)

- Week 0: Pre-Phase (specification completion)
- Week 1: Phases 0-1
- Week 2: Phase 2
- Week 3: Phase 3
- Week 4: Phase 4
- Week 5: Phase 5
- Week 6-7: Phase 6
- Week 8: Phase 7
- Week 9: Phase 8
- Week 10: Phase 9
- Week 11: Phase 10 and release prep

Use this only as a planning baseline. Quality gates are more important than calendar speed.
