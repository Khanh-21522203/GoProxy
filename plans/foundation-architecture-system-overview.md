# Foundation: Architecture System Overview

## 1. Purpose

Describe top-level responsibilities and data flow between clients, HTTP API, conductor, executors, and upstream providers.

Source doc: docs/architecture/system-overview.md

## 2. Responsibilities

- Capture stable architectural boundaries
- Document request and data flow
- Define subsystem ownership
- Identify edge-case handling expectations

## 3. Non-Responsibilities

- Implementing unrelated business rules outside this foundation boundary.
- Replacing behavior that is explicitly owned by another subsystem.
- Shipping UI/runtime surfaces not documented for this foundation.

## 4. Architecture Design

Core components:
- Client to API ingress layer
- Conductor and selector path
- Executor and upstream boundary
- Cross-cutting runtime services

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

- No dedicated configuration keys; relies on shared service configuration.

## 10. Implementation Plan

### Phase 1: Contracts and Scaffolding
- Create/clean package boundaries, interfaces, and typed config structs.
- Wire foundation initialization into service build/run lifecycle.
- Define foundation-level error taxonomy and logging fields.

### Phase 2: Core Behavior
- Implement explicit interfaces between API, conductor, and executor layers
- Implement model/provider resolution boundary contracts
- Implement shared error and response mapping conventions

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

- Architecture conformance tests at subsystem boundaries
- Request path tests that confirm ownership transitions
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
