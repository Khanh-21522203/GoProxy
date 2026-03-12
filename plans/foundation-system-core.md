# Foundation: System Core Foundation

## 1. Purpose

Define GoProxy as a single-process AI gateway that composes API routing, auth orchestration, provider execution, translation, and operational controls.

Source doc: docs/README.md

## 2. Responsibilities

- Establish service composition boundaries
- Define startup and shutdown ownership
- Connect cross-cutting systems (config, watcher, logging, registry, storage)
- Provide stable extension points for new providers and modules

## 3. Non-Responsibilities

- Implementing unrelated business rules outside this foundation boundary.
- Replacing behavior that is explicitly owned by another subsystem.
- Shipping UI/runtime surfaces not documented for this foundation.

## 4. Architecture Design

Core components:
- Builder and Service runtime in pkg/goproxy
- API server boundary with route groups and middleware
- Auth manager and executor registry
- Watcher, model registry, and token store integration

Integration points:
- HTTP API and handlers for request entry and response encoding.
- Auth manager and model registry for routing and credential selection.
- Provider executors for upstream request execution.
- Configuration and watcher layers for runtime updates.

## 5. Data Contracts

- Define explicit request and response DTOs for this foundation boundary.
- Version any external or management API payloads before broad rollout.
- Normalize internal errors into stable error codes and messages.

## 6. Concurrency and State

- Use context cancellation for every asynchronous path.
- Guard shared mutable maps/slices with mutexes or atomic pointers.
- Keep long-lived background loops stoppable and idempotent on shutdown.

## 7. Failure Handling

- Validate inputs early and return protocol-appropriate 4xx errors.
- Apply timeout, retry, and cooldown behavior through conductor policy.
- Preserve last-known-good runtime state when reload/apply operations fail.

## 8. Observability

- Structured logs at foundation boundaries with request/auth/model identifiers.
- Metrics for request counts, latency, failures, and retry/cooldown behavior.
- Management visibility where applicable (status endpoints, debug snapshots).

## 9. Configuration

Primary keys:
- port
- host
- auth-dir
- remote-management
- request-retry
- max-retry-credentials
- max-retry-interval

## 10. Implementation Plan

### Phase 1: Contracts and Scaffolding
- Create/clean package boundaries, interfaces, and typed config structs.
- Wire foundation initialization into service build/run lifecycle.
- Define foundation-level error taxonomy and logging fields.

### Phase 2: Core Behavior
- Implement builder wiring for config, auth, executors, watcher, and server
- Implement run lifecycle with health signals and graceful shutdown
- Implement update paths for hot-reload and runtime auth/model updates

### Phase 3: Hardening
- Add resilience paths (retry, fallback, idempotency guards, race protections).
- Add operational controls and health/debug surfaces for this foundation.
- Validate hot-reload and shutdown interactions under load.

### Phase 4: Release Readiness
- Finalize documentation and runbooks for operators and contributors.
- Gate rollout behind config flags when blast radius is high.
- Capture baseline metrics and regression thresholds before release.

Exit criteria:
- [ ] Happy path validated end-to-end with realistic inputs.
- [ ] Failure modes are deterministic and observable.
- [ ] Runtime reload and shutdown behavior is safe.
- [ ] Test coverage includes critical edge cases.

## 11. Testing Strategy

- Lifecycle integration tests for build/run/shutdown
- Fault-injection tests for startup and runtime failures
- Unit tests for validation and transformation logic.
- Integration tests across subsystem boundaries.
- Regression tests for previously observed failure modes.

## 12. Rollout Plan

- Roll out in phases: local dev -> staging -> production.
- Enable verbose diagnostics in staging and compare baseline metrics.
- Keep rollback path as config toggle or feature disable when possible.

## 13. Open Questions

- Confirm final package paths against the current GoProxy source layout.
- Confirm if this foundation is mandatory for v1 or can be phased in after MVP.
- Confirm operational SLOs (latency, error budget) tied to this foundation.
