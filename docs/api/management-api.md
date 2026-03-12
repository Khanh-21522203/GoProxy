# Management API

## Assumptions

- Management routes are only registered when a secret key is configured (config, env, or local password)
- Remote management access requires `remote-management.allow-remote: true`
- All management endpoints are grouped under `/v1/management/*`

## Code Files / Modules Referenced

- `internal/api/server.go` - `registerManagementRoutes()`, `managementAvailabilityMiddleware()`
- `internal/api/handlers/management/` - All management handler implementations
- `internal/config/config.go` - `RemoteManagement` struct

## Overview

The Management API provides a RESTful interface for runtime configuration, monitoring, and credential management. It is protected by a separate authentication layer (management secret key) independent of the API key system used for proxy requests. The API supports full CRUD operations on configuration values, credential management, log access, usage statistics, and OAuth login flows.

## Responsibilities

- Authenticate management requests via secret key (bcrypt hashed or plaintext)
- Restrict remote access based on configuration
- Provide CRUD endpoints for all configuration sections
- Enable OAuth login flows via browser redirect
- Manage auth files (upload, download, delete, status toggle)
- Export/import usage statistics
- Serve log files and request logs

## Architecture Role

The Management API is a **sidecar control plane** within the same HTTP server. It operates on a separate route group (`/v1/management`) with its own authentication middleware.

## Component Structure Diagram

```
+=====================================================================+
|                    Management API Layer                               |
+=====================================================================+
|                                                                      |
|  +-------------------------------+                                   |
|  | managementHandlers.Handler    |                                   |
|  +-------------------------------+                                   |
|  | Fields:                       |                                   |
|  |   cfg       *config.Config    |  Current server config            |
|  |   configPath string           |  YAML file path for persistence   |
|  |   authMgr   *coreauth.Manager|  Auth conductor reference         |
|  |   logDir    string           |  Log directory path                |
|  |   localPwd  string           |  TUI local-only password          |
|  |   postHook  PostAuthHook     |  Post-auth creation hook          |
|  +-------------------------------+                                   |
|                                                                      |
|  Authentication Flow:                                                |
|  +--------------------------------------------------------------+   |
|  | [1] managementAvailabilityMiddleware()                        |   |
|  |     - Check managementRoutesEnabled flag                      |   |
|  |     - Return 404 if management is disabled                    |   |
|  |                                                               |   |
|  | [2] mgmt.Middleware()                                         |   |
|  |     - Extract key from Authorization header or query param    |   |
|  |     - Check localhost-only restriction                        |   |
|  |     - Validate against:                                       |   |
|  |       (a) MANAGEMENT_PASSWORD env var                         |   |
|  |       (b) config remote-management.secret-key (bcrypt)        |   |
|  |       (c) localPassword (TUI mode, localhost only)            |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### Route Registration

```
  registerManagementRoutes()    (called once via CompareAndSwap)
    |
    +-- Create route group: /v1/management
    +-- Apply middleware:
    |     managementAvailabilityMiddleware()
    |     mgmt.Middleware()
    |
    +-- Register endpoints:
          |
          +-- Configuration CRUD:
          |     GET/PUT/PATCH  /config, /config.yaml
          |     GET/PUT/PATCH  /debug
          |     GET/PUT/PATCH  /logging-to-file
          |     GET/PUT/PATCH  /proxy-url, DELETE /proxy-url
          |     GET/PUT/PATCH  /request-retry
          |     GET/PUT/PATCH  /routing/strategy
          |     GET/PUT/PATCH  /force-model-prefix
          |     GET/PUT/PATCH  /ws-auth
          |     GET/PUT/PATCH  /usage-statistics-enabled
          |     GET/PUT/PATCH  /nonstream-keepalive-interval (inferred)
          |
          +-- Credential Management:
          |     GET/PUT/PATCH/DELETE /api-keys
          |     GET/PUT/PATCH/DELETE /gemini-api-key
          |     GET/PUT/PATCH/DELETE /claude-api-key
          |     GET/PUT/PATCH/DELETE /codex-api-key
          |     GET/PUT/PATCH/DELETE /openai-compatibility
          |     GET/PUT/PATCH/DELETE /vertex-api-key
          |
          +-- OAuth Model Configuration:
          |     GET/PUT/PATCH/DELETE /oauth-excluded-models
          |     GET/PUT/PATCH/DELETE /oauth-model-alias
          |
          +-- Auth File Operations:
          |     GET    /auth-files          (list)
          |     GET    /auth-files/models   (models per auth)
          |     GET    /auth-files/download (download file)
          |     POST   /auth-files          (upload)
          |     DELETE /auth-files          (delete)
          |     PATCH  /auth-files/status   (enable/disable)
          |     PATCH  /auth-files/fields   (update fields)
          |     POST   /vertex/import       (import SA key)
          |
          +-- OAuth Login:
          |     GET  /anthropic-auth-url
          |     GET  /codex-auth-url
          |     GET  /gemini-cli-auth-url
          |     GET  /antigravity-auth-url
          |     GET  /qwen-auth-url
          |     GET  /kimi-auth-url
          |     GET  /iflow-auth-url
          |     POST /iflow-auth-url       (cookie auth)
          |     POST /oauth-callback       (manual callback)
          |     GET  /get-auth-status      (poll login status)
          |
          +-- Bridge Configuration:
          |     GET             /bridge
          |     GET/PUT/PATCH   /bridge/upstream-url
          |     GET/PUT/PATCH/DELETE /bridge/upstream-api-key
          |     GET/PUT/PATCH   /bridge/restrict-management-to-localhost
          |     GET/PUT/PATCH/DELETE /bridge/model-mappings
          |     GET/PUT/PATCH   /bridge/force-model-mappings
          |     GET/PUT/PATCH/DELETE /bridge/upstream-api-keys
          |
          +-- Monitoring:
          |     GET    /usage
          |     GET    /usage/export
          |     POST   /usage/import
          |     GET    /logs
          |     DELETE /logs
          |     GET    /request-error-logs
          |     GET    /request-error-logs/:name
          |     GET    /request-log-by-id/:id
          |     GET/PUT/PATCH /request-log
          |
          +-- System:
                GET  /latest-version
                GET  /model-definitions/:channel
                POST /api-call
                GET  /quota-exceeded/switch-project
                GET  /quota-exceeded/switch-preview-model
```

## Runtime Sequence Flow

### Example: OAuth Login via Management UI

```
  Management UI (browser)
    |
    | GET /v1/management/anthropic-auth-url
    | Header: Authorization: Bearer <mgmt-secret>
    |
    v
  [1] managementAvailabilityMiddleware() -> OK
  [2] mgmt.Middleware() -> validate secret -> OK
  [3] mgmt.RequestAnthropicToken(c)
    |
    +-- Generate state parameter
    +-- Build OAuth authorization URL
    +-- Return { "url": "https://console.anthropic.com/oauth/...", "state": "..." }
    |
    v
  Management UI opens URL in browser
    |
    v
  User authenticates at Anthropic
    |
    v
  Anthropic redirects to /anthropic/callback?code=xxx&state=yyy
    |
    v
  [4] OAuth callback handler (no auth required)
    +-- Write callback file to auth dir (state, code)
    +-- Return success HTML
    |
    v
  Management UI polls: GET /v1/management/get-auth-status?state=yyy
    |
    v
  [5] mgmt.GetAuthStatus(c)
    +-- Check for callback file
    +-- Exchange code for tokens
    +-- Create auth entry
    +-- Apply PostAuthHook (if configured)
    +-- Persist to auth directory
    +-- Return { "status": "success", "auth_id": "..." }
```

## Data Flow Diagram

```
  Management Client              GoProxy Server
  (Browser/TUI/API)              (Management Handler)
       |                                |
       |  GET /config                   |
       |------------------------------->|
       |                                +-- Read cfg struct
       |<-------------------------------|
       |  { port: 8080, ... }           |
       |                                |
       |  PUT /config.yaml              |
       |  Body: <full YAML>             |
       |------------------------------->|
       |                                +-- Parse YAML
       |                                +-- Validate
       |                                +-- Write to config file
       |                                +-- Trigger reload callback
       |<-------------------------------|
       |  { status: "ok" }              |
```

## Dependencies

- `internal/config` - Configuration types and persistence
- `pkg/goproxy/auth` - Core auth manager for credential operations
- `internal/managementasset` - Control panel asset management
- `internal/logging` - Log file access
- `internal/usage` - Usage statistics

## Error Handling

- 404: Management routes disabled (no secret key configured)
- 401: Invalid management secret key
- 403: Remote access denied (allow-remote is false and request is non-localhost)
- 400: Invalid request body or parameters
- 500: Internal error during config persistence or auth operations

## Security Considerations

- Management secret key is bcrypt-hashed on first use (plaintext auto-converted)
- `MANAGEMENT_PASSWORD` env var takes precedence over config file secret
- Local password (TUI mode) only accepted from localhost connections
- OAuth state parameter prevents CSRF on callback endpoints
- Config YAML modifications trigger full validation before persistence

## Configuration

| Field | YAML Key | Description |
|---|---|---|
| AllowRemote | `remote-management.allow-remote` | Allow non-localhost management access |
| SecretKey | `remote-management.secret-key` | Management authentication key |
| DisableControlPanel | `remote-management.disable-control-panel` | Skip management HTML serving |
| PanelGitHubRepository | `remote-management.panel-github-repository` | Custom panel asset source |

## Edge Cases

- **Secret key set at runtime**: Management routes registered lazily on first config with key
- **Config file write failure**: Error returned, in-memory config not updated
- **OAuth callback race**: File-based state ensures at-most-once token exchange
- **Concurrent config writes**: Mutex-protected config reload path
- **Panel asset missing**: Synchronous download on first `/management.html` access
