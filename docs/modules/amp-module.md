# Provider Bridge Module

Note: this file name is kept as `amp-module.md` for compatibility with existing links.

## Purpose

The Provider Bridge module defines optional routes that map external CLI/client path conventions into GoProxy's standard handler pipeline.

## Responsibilities

- Register alias routes such as `/api/provider/:provider/...`
- Optionally reverse-proxy selected management paths to an upstream control plane
- Apply fallback behavior: local execution first, upstream bridge second
- Support hot-reload for bridge config and model mappings

## Expected Code Areas

- `internal/api/modules/bridge/bridge.go`
- `internal/api/modules/bridge/routes.go`
- `internal/api/modules/bridge/fallback.go`
- `internal/api/modules/bridge/model_mapper.go`

## Route Groups

- Provider alias routes:
  - `/api/provider/:provider/v1/chat/completions`
  - `/api/provider/:provider/v1/messages`
  - `/api/provider/:provider/v1beta/models/*`
- Optional upstream management proxy routes:
  - `/api/internal/*`
  - `/api/user/*`
  - `/api/auth/*`

## Runtime Behavior

1. Request hits bridge alias route.
2. Auth middleware validates GoProxy API key.
3. Module attempts local handler execution.
4. If local provider/model not available, module applies model mapping.
5. Module forwards mapped request to configured upstream bridge endpoint.

## Configuration Keys

- `bridge.upstream-url`
- `bridge.upstream-api-key`
- `bridge.upstream-api-keys`
- `bridge.model-mappings`
- `bridge.force-model-mappings`
- `bridge.restrict-management-to-localhost`

## Failure Modes

- Missing `bridge.upstream-url`: local-only behavior remains available.
- Upstream unreachable: returns 5xx from bridge path.
- Mapping missing: request forwarded with original model.
- Localhost restriction enabled + remote caller: returns 403.
