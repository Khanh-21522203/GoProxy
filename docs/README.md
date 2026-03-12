# GoProxy - System Documentation

## Purpose

This `docs/` directory is the canonical architecture and operations reference for **GoProxy**.
The docs describe the intended design of the GoProxy server, including API surface, auth/routing pipeline, protocol translation, runtime lifecycle, and operations.

## What GoProxy Is

GoProxy is a Go-based AI gateway that:

- Exposes OpenAI-compatible and provider-specific API endpoints
- Routes requests to upstream model providers using configured credentials
- Applies model aliasing, retry, quota cooldown, and credential rotation
- Supports runtime management via an authenticated management API
- Supports hot-reload for config and credential state

## High-Level Architecture

```
+-----------------------------------------------------------------------+
|                               GoProxy                                 |
+-----------------------------------------------------------------------+
|                                                                       |
|  Clients (CLI tools, SDKs, apps)                                     |
|      |                                                                |
|      v                                                                |
|  +-----------------------------+                                      |
|  | HTTP API Server             |  /v1/*, /v1beta/*, /v1/management/* |
|  +-----------------------------+                                      |
|      |                                                                |
|      v                                                                |
|  +-----------------------------+                                      |
|  | Auth Manager (Conductor)    |  model/provider resolution          |
|  +-----------------------------+                                      |
|      |                                                                |
|      v                                                                |
|  +-----------------------------+                                      |
|  | Provider Executors          |  OpenAI/Gemini/Claude/Codex/compat  |
|  +-----------------------------+                                      |
|      |                                                                |
|      v                                                                |
|  +-----------------------------+                                      |
|  | Upstream Providers          |                                      |
|  +-----------------------------+                                      |
|                                                                       |
|  Cross-cutting: config, watcher, logging, model registry, token store |
+-----------------------------------------------------------------------+
```

## Reference Project Layout (Target)

```
GoProxy/
+-- cmd/goproxy/main.go
+-- pkg/goproxy/
|   +-- builder.go
|   +-- service.go
|   +-- auth/
|   +-- executor/
+-- internal/
|   +-- api/
|   +-- config/
|   +-- runtime/
|   +-- translator/
|   +-- watcher/
|   +-- storage/
|   +-- websocket/
```

## Runtime Summary

1. Load env + config.
2. Build `goproxy.Service`.
3. Start HTTP server, watcher, refresh loops, optional WebSocket relay.
4. Handle API traffic through middleware -> handlers -> auth manager -> executors.
5. Gracefully shutdown on signal/context cancel.

## Defaults

- Default HTTP port: `8080`
- Auth dir: `~/.goproxy`
- Management route prefix: `/v1/management`

## Documentation Index

### Architecture
- [System Overview](architecture/system-overview.md)
- [Service Lifecycle](architecture/service-lifecycle.md)

### API Layer
- [HTTP Server](api/http-server.md)
- [Routing and Handlers](api/routing-and-handlers.md)
- [Management API](api/management-api.md)
- [Middleware](api/middleware.md)

### Authentication
- [Auth Manager](auth/auth-manager.md)
- [Credential Types](auth/credential-types.md)
- [OAuth Login Flows](auth/oauth-login-flows.md)

### Providers
- [Executor System](providers/executor-system.md)
- [Gemini Providers](providers/gemini.md)
- [Claude Provider](providers/claude.md)
- [Codex Provider](providers/codex.md)
- [OpenAI Compatibility](providers/openai-compat.md)

### Configuration and Runtime
- [Configuration System](config/configuration.md)
- [Hot Reload](config/hot-reload.md)
- [Model Registry](cross-cutting/model-registry.md)
- [Retry and Quota](cross-cutting/retry-and-quota.md)
- [Logging](cross-cutting/logging.md)

### Extensions and Ops
- [Provider Bridge Module](modules/amp-module.md)
- [WebSocket Relay](websocket/ws-relay.md)
- [Token Stores](storage/token-stores.md)
- [Protocol Translation](translator/protocol-translation.md)
- [Terminal UI](tui/terminal-ui.md)

### Contracts
- [API Error Matrix](contracts/api-error-matrix.md)
- [WebSocket Relay Protocol](contracts/ws-relay-protocol.md)
- [Auth File Schema](contracts/auth-file-schema.md)
- [Config Schema and Migration](contracts/config-schema-and-migration.md)

### Operations
- [Deployment Topologies](ops/deployment-topologies.md)
- [Backup and Restore](ops/backup-and-restore.md)
- [Incident Runbook](ops/incident-runbook.md)
- [SLO and Capacity](ops/slo-and-capacity.md)

### Security
- [Threat Model](security/threat-model.md)
- [Secret Rotation](security/secret-rotation.md)
