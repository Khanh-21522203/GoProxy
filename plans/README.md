# Plans Index

This directory contains two categories:

1. `Foundation` plans: architecture and system design domains that are prerequisites for feature work.
2. `Feature` plans: user-visible or operator-visible runtime capabilities.
3. `Specification` plans: contract, operations, and security requirements that gate implementation quality.

## Definition Used

A `feature` is a coherent runtime capability with:
- a clear outcome for client/operator behavior
- bounded responsibilities and interfaces
- concrete implementation and test scope

An architecture/system-overview document is not a feature by itself; it is a foundation.

## Foundation Plans (3)

- `foundation-system-core.md`
- `foundation-architecture-system-overview.md`
- `foundation-service-lifecycle.md`

## Feature Plans (22)

- `plan-api-http-server.md`
- `plan-api-management.md`
- `plan-api-middleware.md`
- `plan-api-routing-handlers.md`
- `plan-auth-credential-types.md`
- `plan-auth-manager.md`
- `plan-auth-oauth-flows.md`
- `plan-config-hot-reload.md`
- `plan-config-system.md`
- `plan-cross-logging.md`
- `plan-cross-model-registry.md`
- `plan-cross-retry-quota.md`
- `plan-modules-provider-bridge.md`
- `plan-providers-claude.md`
- `plan-providers-codex.md`
- `plan-providers-executor-system.md`
- `plan-providers-gemini.md`
- `plan-providers-openai-compat.md`
- `plan-storage-token-stores.md`
- `plan-translator-protocol.md`
- `plan-tui-terminal-ui.md`
- `plan-websocket-relay.md`

## Specification Plans (10)

- `spec-contracts-api-error-matrix.md`
- `spec-contracts-ws-relay-protocol.md`
- `spec-contracts-auth-file-schema.md`
- `spec-contracts-config-schema-migration.md`
- `spec-ops-deployment-topologies.md`
- `spec-ops-backup-restore.md`
- `spec-ops-incident-runbook.md`
- `spec-ops-slo-capacity.md`
- `spec-security-threat-model.md`
- `spec-security-secret-rotation.md`
