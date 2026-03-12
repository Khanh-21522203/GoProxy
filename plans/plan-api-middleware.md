# Feature: Middleware Pipeline

## 1. Purpose

Implement deterministic middleware execution for recovery, logging, request capture, CORS, and auth validation.

Source doc: docs/api/middleware.md

## 2. Responsibilities

- Provide panic recovery and structured request logging
- Capture request/response payload metadata
- Apply CORS headers and preflight handling
- Enforce API key and management auth middleware

## 3. Non-Responsibilities

- Implementing unrelated business rules outside this feature boundary.
- Replacing behavior that is explicitly owned by another subsystem.
- Shipping UI/runtime surfaces not documented for this feature.

## 4. Architecture Design

Core components:
- Global middleware stack registration
- Request logging wrapper and response writer capture
- API auth middleware and management middleware
- Config-driven middleware toggles

Integration points:
- HTTP API and handlers for request entry and response encoding.
- Auth manager and model registry for routing and credential selection.
- Provider executors for upstream request execution.
- Configuration and watcher layers for runtime updates.

## 5. Data Contracts

- Define explicit request and response DTOs for this feature boundary.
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

- Structured logs at feature boundaries with request/auth/model identifiers.
- Metrics for request counts, latency, failures, and retry/cooldown behavior.
- Management visibility where applicable (status endpoints, debug snapshots).

## 9. Configuration

Primary keys:
- commercial-mode
- request-log.enabled
- request-log.max-body-size
- debug
- passthrough-headers

## 10. Implementation Plan

### Phase 1: Contracts and Scaffolding
- Create/clean package boundaries, interfaces, and typed config structs.
- Wire feature initialization into service build/run lifecycle.
- Define feature-specific error taxonomy and logging fields.

### Phase 2: Core Behavior
- Implement middleware order guarantees and composition options
- Implement request logging capture with size and stream safeguards
- Implement auth extraction from headers and query parameters

### Phase 3: Hardening
- Add resilience paths (retry, fallback, idempotency guards, race protections).
- Add operational controls and health/debug surfaces for this feature.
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

- Middleware order tests
- auth middleware parsing tests
- request log capture tests including streaming edge cases
- Unit tests for validation and transformation logic.
- Integration tests across subsystem boundaries.
- Regression tests for previously observed failure modes.

## 12. Rollout Plan

- Roll out in phases: local dev -> staging -> production.
- Enable verbose diagnostics in staging and compare baseline metrics.
- Keep rollback path as config toggle or feature disable when possible.

## 13. Open Questions

- Confirm final package paths against the current GoProxy source layout.
- Confirm if this feature is required for v1 or can be feature-flagged.
- Confirm operational SLOs (latency, error budget) tied to this feature.
