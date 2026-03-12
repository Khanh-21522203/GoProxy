# HTTP Server

## Assumptions

- The server always binds to the configured host:port (default `"":8080`)
- TLS is optional and requires explicit cert/key configuration
- The Gin framework is used in release mode unless `debug: true`

## Code Files / Modules Referenced

- `internal/api/server.go` - Server struct, NewServer(), setupRoutes(), Start(), Stop()
- `internal/api/middleware/` - Request logging, response writer middleware
- `sdk/api/handlers/` - BaseAPIHandler and protocol-specific handlers
- `sdk/api/handlers/openai/` - OpenAI API handlers
- `sdk/api/handlers/gemini/` - Gemini API handlers
- `sdk/api/handlers/claude/` - Claude API handlers

## Overview

The HTTP server is built on the **Gin web framework** and serves as the primary network interface for GoProxy. It exposes multiple API-compatible endpoints (OpenAI, Gemini, Claude) behind a unified authentication layer. The server also hosts management endpoints, OAuth callback receivers, a WebSocket relay path, and an optional management control panel.

## Responsibilities

- Listen for HTTP/HTTPS connections on the configured address
- Apply middleware chain (recovery, logging, CORS, request logging, auth)
- Route requests to appropriate protocol handlers
- Serve management API under `/v1/management/*`
- Handle OAuth callback redirects for provider login flows
- Serve the management control panel HTML asset
- Support WebSocket upgrade for runtime relay
- Hot-reload configuration and client state

## Architecture Role

`api.Server` is the **network boundary** of the system. It sits between external clients and the internal auth/executor pipeline. It is owned by `goproxy.Service` and created during the Run phase.

## Component Structure Diagram

```
+====================================================================+
|                         api.Server                                  |
+====================================================================+
|                                                                     |
|  +---------------------+                                            |
|  | *gin.Engine         |  Gin HTTP framework engine                 |
|  +---------------------+                                            |
|  | *http.Server        |  Standard library HTTP server              |
|  +---------------------+                                            |
|  | *handlers.BaseAPI   |  SDK-level handler with coreManager ref    |
|  |   Handler           |                                            |
|  +---------------------+                                            |
|  | *config.Config      |  Current server configuration              |
|  +---------------------+                                            |
|  | *sdkaccess.Manager  |  Request authentication (API key check)    |
|  +---------------------+                                            |
|  | *managementHandlers |  Management API handler group              |
|  |   .Handler          |                                            |
|  +---------------------+                                            |
|  | *bridgemodule.BridgeModule|  Provider bridge routing module                    |
|  +---------------------+                                            |
|  | logging.Request     |  File-based request logger                 |
|  |   Logger            |                                            |
|  +---------------------+                                            |
|  | wsRoutes map        |  Registered WebSocket paths                |
|  +---------------------+                                            |
|  | keepAlive channels  |  TUI keep-alive heartbeat                  |
|  +---------------------+                                            |
|                                                                     |
|  Middleware Chain (in order):                                        |
|  +--------------------------------------------------------------+   |
|  | [1] gin.Recovery (logrus-based)                               |   |
|  | [2] gin.Logger   (logrus-based)                               |   |
|  | [3] Extra middleware (from ServerOption)                       |   |
|  | [4] Request Logging (file-based, unless commercial-mode)      |   |
|  | [5] CORS Middleware                                           |   |
|  +--------------------------------------------------------------+   |
|                                                                     |
|  Per-route middleware:                                               |
|  +--------------------------------------------------------------+   |
|  | [6] AuthMiddleware (API key validation via accessManager)     |   |
|  | [7] Management Middleware (secret key + locality check)       |   |
|  +--------------------------------------------------------------+   |
+====================================================================+
```

## Control Flow

### Server Construction

```
  NewServer(cfg, authManager, accessManager, configFilePath, opts...)
    |
    +-- Apply ServerOption callbacks
    +-- Set gin.ReleaseMode (unless debug)
    +-- Create gin.New() engine
    +-- Apply engineConfigurator (if provided)
    +-- Add middleware stack:
    |     logging.GinLogrusLogger()
    |     logging.GinLogrusRecovery()
    |     extraMiddleware...
    |     middleware.RequestLoggingMiddleware()  (unless commercial-mode)
    |     corsMiddleware()
    |
    +-- Create Server struct
    +-- Create BaseAPIHandlers (wraps coreManager)
    +-- Create management handler
    +-- setupRoutes()
    +-- Register Bridge module (V2 interface)
    +-- Apply routerConfigurator
    +-- Register management routes (if secret key present)
    +-- Enable keep-alive (if configured)
    +-- Create http.Server{Addr: host:port, Handler: engine}
    +-- Return *Server
```

### Request Processing

```
  Incoming HTTP Request
        |
        v
  [gin.Engine middleware chain]
        |
        v
  [Route matching]
        |
        +-- /v1/models ----------> unifiedModelsHandler()
        |                            |
        |                            +-- User-Agent: "claude-cli*" -> ClaudeModels()
        |                            +-- else -> OpenAIModels()
        |
        +-- /v1/chat/completions -> OpenAIHandler.ChatCompletions()
        +-- /v1/completions -----> OpenAIHandler.Completions()
        +-- /v1/messages --------> ClaudeHandler.ClaudeMessages()
        +-- /v1/messages/count_tokens -> ClaudeHandler.ClaudeCountTokens()
        +-- /v1/responses -------> OpenAIResponsesHandler.Responses()
        +-- /v1/responses (GET) -> OpenAIResponsesHandler.ResponsesWebsocket()
        +-- /v1/responses/compact -> OpenAIResponsesHandler.Compact()
        +-- /v1beta/models ------> GeminiHandler.GeminiModels()
        +-- /v1beta/models/* ----> GeminiHandler.GeminiHandler()
        +-- /v1internal:method --> GeminiCLIHandler.CLIHandler()
        +-- /v1/ws (GET) -------> WebSocket upgrade (runtime relay)
        +-- /v1/management/* ---> Management handlers
        +-- /management.html ----> serveManagementControlPanel()
        +-- / ------------------> Root JSON info
        +-- /anthropic/callback -> OAuth callback (Claude)
        +-- /codex/callback -----> OAuth callback (Codex)
        +-- /google/callback ----> OAuth callback (Gemini)
        +-- /iflow/callback -----> OAuth callback (iFlow)
        +-- /antigravity/callback > OAuth callback (Antigravity)
        +-- /keep-alive ---------> TUI heartbeat endpoint
```

## Runtime Sequence Flow

```
  api.Server.Start()
    |
    +-- Check TLS configuration
    |
    +-- [if TLS enabled]
    |     http.Server.ListenAndServeTLS(cert, key)
    |
    +-- [if TLS disabled]
    |     http.Server.ListenAndServe()
    |
    +-- BLOCK until error or shutdown
    |
    v
  api.Server.Stop(ctx)
    |
    +-- Close keep-alive stop channel
    +-- http.Server.Shutdown(ctx)    (graceful, 30s timeout)
    +-- Return error
```

## Data Flow Diagram

```
  Client Request
    |
    |  Headers: Authorization, User-Agent, Content-Type
    |  Body: JSON payload (model, messages, etc.)
    |
    v
  +------------------+     +------------------+     +-------------------+
  | Auth Middleware   | --> | Route Handler    | --> | BaseAPIHandler    |
  | (validate API    |     | (detect protocol |     | .Execute() or    |
  |  key from header |     |  extract model)  |     | .ExecuteStream() |
  |  or query param) |     +------------------+     +--------+----------+
  +------------------+                                       |
                                                             v
                                                    +------------------+
                                                    | coreauth.Manager |
                                                    | (conductor)      |
                                                    +------------------+
                                                             |
                                                             v
                                                    Upstream Provider
                                                             |
                                                             v
                                                    Response to client
```

## Dependencies

- `github.com/gin-gonic/gin` - HTTP framework
- `sdk/api/handlers` - Protocol-specific handler implementations
- `pkg/goproxy/auth` - Core auth manager for request execution
- `sdk/access` - API key validation
- `internal/api/middleware` - Request logging middleware
- `internal/api/modules/bridge` - Bridge CLI integration module
- `internal/api/handlers/management` - Management API handlers
- `internal/managementasset` - Control panel asset management
- `internal/logging` - Structured logging

## Error Handling

- Middleware recovery catches panics and returns 500
- Auth middleware returns 401 for invalid API keys
- Management middleware returns 404 when management is disabled
- Management middleware returns 403 for non-localhost when remote not allowed
- TLS misconfiguration returns startup error

## Configuration

| Field | YAML Key | Description |
|---|---|---|
| Host | `host` | Bind address (default: all interfaces) |
| Port | `port` | Listen port (default: 8080) |
| TLS | `tls.enable/cert/key` | HTTPS settings |
| Debug | `debug` | Enable debug mode / verbose logging |
| CommercialMode | `commercial-mode` | Disable request logging middleware |
| WebsocketAuth | `ws-auth` | Require auth for WebSocket endpoint |
| PassthroughHeaders | `passthrough-headers` | Forward upstream headers |
| NonstreamKeepalive | `nonstream-keepalive-interval` | Blank line interval for long requests |

## Edge Cases

- **Port already in use**: `ListenAndServe` returns error, propagated via `serverErr`
- **TLS cert missing**: Error returned before listening
- **Management secret not set**: Management routes return 404
- **WebSocket auth toggle**: Existing sessions terminated when auth enabled
- **Unified /v1/models**: Routes to Claude or OpenAI based on User-Agent prefix
