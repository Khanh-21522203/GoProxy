# System Overview

## Assumptions

- GoProxy runs as a single process.
- Request execution is in-process through provider executors.
- Config + credential state can be reloaded at runtime.

## Scope

This document defines the top-level structure and request/data flow of GoProxy.

## Core Responsibilities

- Expose AI API endpoints (OpenAI-compatible + provider-native)
- Authenticate incoming requests
- Resolve model -> provider -> credential
- Execute upstream calls via provider executors
- Apply retry/cooldown/rotation policies
- Provide runtime management API

## Top-Level Components

- `cmd/goproxy/main.go`: bootstrap, flags, env, config loading
- `pkg/goproxy/builder.go`: service assembly
- `pkg/goproxy/service.go`: lifecycle orchestration
- `pkg/goproxy/auth/`: auth manager (conductor)
- `internal/api/`: HTTP server, handlers, middleware
- `internal/runtime/executor/`: provider execution implementations
- `internal/translator/`: protocol translation matrix
- `internal/watcher/`: config/auth hot-reload
- `internal/wsrelay/`: optional WebSocket relay

## Component Diagram

```
+-------------------------------------------------------------------+
|                           GoProxy Process                         |
+-------------------------------------------------------------------+
|                                                                   |
|  +------------------+     +------------------+                    |
|  | API Server       | --> | Auth Manager     |                    |
|  | (Gin/HTTP)       |     | (Conductor)      |                    |
|  +------------------+     +------------------+                    |
|           |                         |                              |
|           v                         v                              |
|   +------------------+     +------------------+                   |
|   | Route Handlers   | --> | Executors        | --> Upstream APIs |
|   +------------------+     +------------------+                   |
|                                                                   |
|  +------------------+     +------------------+                    |
|  | Config/Watcher   | --> | Model Registry   |                    |
|  +------------------+     +------------------+                    |
|                                                                   |
|  +------------------+     +------------------+                    |
|  | Management API   |     | WebSocket Relay  | (optional)         |
|  +------------------+     +------------------+                    |
+-------------------------------------------------------------------+
```

## Request Flow

1. Client calls API endpoint.
2. Middleware applies recovery/logging/cors/auth.
3. Handler parses protocol payload and extracts model.
4. Auth manager resolves provider + credential.
5. Executor sends request to upstream provider.
6. Translator converts payloads when source/target formats differ.
7. Response is returned to client (JSON/SSE).

## Data Flow

- `config.yaml` -> `config.Config` -> service + server + executors
- Auth files/token store -> `Auth` entries -> auth manager
- Auth manager updates model registry when credentials change

## Dependencies

- HTTP framework: Gin
- File events: fsnotify
- WebSocket: gorilla/websocket
- Structured logging
- Optional storage backends (file, database, object storage, git)

## Edge Cases

- No credentials configured: server starts, inference requests fail fast.
- Provider errors: retry path applies according to retry/quota policy.
- Config parse failure on reload: old config remains active.
