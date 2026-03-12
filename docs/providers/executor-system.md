# Executor System

## Assumptions

- Each provider has exactly one executor implementation registered at runtime
- Executors are stateless with respect to individual requests (state lives in Auth)
- Executor registration is idempotent; re-registration replaces the previous instance

## Code Files / Modules Referenced

- `pkg/goproxy/auth/conductor.go` - `ProviderExecutor` interface, `ExecutionSessionCloser`
- `pkg/goproxy/executor/` - Request, Response, Options, StreamResult types
- `internal/runtime/executor/` - All executor implementations
- `pkg/goproxy/service.go` - `ensureExecutorsForAuth()`, `rebindExecutors()`

## Overview

The executor system provides a **pluggable provider abstraction** that separates request execution logic from credential management. Each AI provider (Gemini, Claude, Codex, etc.) has a dedicated executor that knows how to build HTTP requests, inject credentials, send them upstream, and parse responses. The conductor (auth manager) dispatches to executors based on the provider field of the selected credential.

## Responsibilities

- Build provider-native HTTP requests from generic executor Request
- Inject authentication credentials (tokens, API keys, headers)
- Send requests to upstream provider APIs
- Parse responses into generic executor Response format
- Handle streaming responses via chunk channels
- Refresh expiring credentials
- Count tokens for token estimation endpoints
- Execute raw HTTP requests with credential injection

## Architecture Role

Executors are the **provider-specific adapters** in the system. They implement the `ProviderExecutor` interface and are registered with the conductor's executor map keyed by provider name.

## Component Structure Diagram

```
+=====================================================================+
|                    ProviderExecutor Interface                         |
+=====================================================================+
|                                                                      |
|  Identifier() string                                                 |
|  Execute(ctx, auth, req, opts) -> (Response, error)                 |
|  ExecuteStream(ctx, auth, req, opts) -> (*StreamResult, error)      |
|  Refresh(ctx, auth) -> (*Auth, error)                               |
|  CountTokens(ctx, auth, req, opts) -> (Response, error)             |
|  HttpRequest(ctx, auth, *http.Request) -> (*http.Response, error)   |
|                                                                      |
+=====================================================================+

  Implementations:
  +--------------------------------------------------------------------+
  |                                                                     |
  |  +-----------------------+  +-----------------------+               |
  |  | GeminiExecutor        |  | GeminiVertexExecutor  |               |
  |  | Provider: "gemini"    |  | Provider: "vertex"    |               |
  |  | API: googleapis.com   |  | API: Vertex AI        |               |
  |  +-----------------------+  +-----------------------+               |
  |                                                                     |
  |  +-----------------------+  +-----------------------+               |
  |  | GeminiCLIExecutor     |  | WSRuntimeExecutor      |               |
  |  | Provider: "gemini-cli"|  | Provider: "wsruntime"  |               |
  |  | API: Gemini CLI native|  | API: WebSocket relay   |               |
  |  +-----------------------+  +-----------------------+               |
  |                                                                     |
  |  +-----------------------+  +-----------------------+               |
  |  | ClaudeExecutor        |  | CodexAutoExecutor     |               |
  |  | Provider: "claude"    |  | Provider: "codex"     |               |
  |  | API: api.anthropic.com|  | API: api.openai.com   |               |
  |  +-----------------------+  | (REST + WebSocket)    |               |
  |                              +-----------------------+               |
  |                                                                     |
  |  +-----------------------+  +-----------------------+               |
  |  | AntigravityExecutor   |  | QwenExecutor          |               |
  |  | Provider: "antigravity"|  | Provider: "qwen"     |               |
  |  | API: Antigravity       |  | API: Qwen             |               |
  |  +-----------------------+  +-----------------------+               |
  |                                                                     |
  |  +-----------------------+  +-----------------------+               |
  |  | IFlowExecutor         |  | KimiExecutor          |               |
  |  | Provider: "iflow"     |  | Provider: "kimi"      |               |
  |  +-----------------------+  +-----------------------+               |
  |                                                                     |
  |  +-----------------------+                                          |
  |  | OpenAICompatExecutor  |  (dynamic provider key)                  |
  |  | Provider: varies      |  e.g., "openrouter", "deepseek"         |
  |  +-----------------------+                                          |
  +--------------------------------------------------------------------+

  Shared Helpers:
  +--------------------------------------------------------------------+
  | logging_helpers.go    | Structured execution logging                |
  | payload_helpers.go    | Payload rule application (default/override) |
  | proxy_helpers.go      | Per-auth proxy URL resolution               |
  | token_helpers.go      | Token counting and estimation               |
  | usage_helpers.go      | Usage statistics reporting                  |
  | cache_helpers.go      | Response caching utilities                  |
  | user_id_cache.go      | Cached user ID for Claude cloaking         |
  | cloak_obfuscate.go    | Sensitive word obfuscation                  |
  | cloak_utils.go        | Claude request cloaking utilities           |
  | thinking_providers.go | Thinking token support registration         |
  +--------------------------------------------------------------------+
```

## Control Flow

### Executor Registration

```
  service.ensureExecutorsForAuth(auth)
    |
    +-- Determine provider from auth.Provider
    |
    +-- Switch on provider:
    |     "gemini"     -> coreManager.RegisterExecutor(NewGeminiExecutor(cfg))
    |     "vertex"     -> coreManager.RegisterExecutor(NewGeminiVertexExecutor(cfg))
    |     "gemini-cli" -> coreManager.RegisterExecutor(NewGeminiCLIExecutor(cfg))
    |     "wsruntime"   -> coreManager.RegisterExecutor(NewWSRuntimeExecutor(cfg, id, wsGateway))
    |     "antigravity" -> coreManager.RegisterExecutor(NewAntigravityExecutor(cfg))
    |     "claude"     -> coreManager.RegisterExecutor(NewClaudeExecutor(cfg))
    |     "codex"      -> coreManager.RegisterExecutor(NewCodexAutoExecutor(cfg))
    |     "qwen"       -> coreManager.RegisterExecutor(NewQwenExecutor(cfg))
    |     "iflow"      -> coreManager.RegisterExecutor(NewIFlowExecutor(cfg))
    |     "kimi"       -> coreManager.RegisterExecutor(NewKimiExecutor(cfg))
    |     default      -> coreManager.RegisterExecutor(NewOpenAICompatExecutor(key, cfg))
    |
    +-- (registered in conductor's executors map)
```

### Executor Execution Flow

```
  ProviderExecutor.Execute(ctx, auth, req, opts)
    |
    +-- [1] Extract model from request
    +-- [2] Resolve upstream model name (alias handling)
    +-- [3] Build upstream URL
    |        e.g., https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent
    |
    +-- [4] Build HTTP request
    |        +-- Set method (POST)
    |        +-- Set URL
    |        +-- Set headers (Content-Type, Authorization, custom headers)
    |        +-- Translate request body to provider format
    |        +-- Apply proxy settings
    |
    +-- [5] Inject credentials
    |        +-- [API key] Set x-goog-api-key header or Authorization header
    |        +-- [OAuth]   Set Authorization: Bearer <access_token>
    |        +-- [Cookie]  Set Cookie header
    |
    +-- [6] Send HTTP request to upstream
    |        +-- Use per-auth transport (proxy-aware)
    |        +-- Handle TLS fingerprinting (utls)
    |
    +-- [7] Parse response
    |        +-- Check HTTP status code
    |        +-- Parse response body
    |        +-- Translate to executor Response format
    |
    +-- [8] Return (Response, error)
```

### Streaming Execution Flow

```
  ProviderExecutor.ExecuteStream(ctx, auth, req, opts)
    |
    +-- [1-6] Same as non-streaming (build + send request)
    |
    +-- [7] Read SSE stream
    |        +-- Create chunk channel
    |        +-- Start goroutine to read response body
    |        +-- For each SSE event:
    |        |     Parse event data
    |        |     Translate to executor StreamChunk
    |        |     Send to channel
    |        +-- On stream end: close channel
    |
    +-- [8] Return &StreamResult{
    |          Headers: upstream response headers,
    |          Chunks:  <-chan StreamChunk,
    |        }
```

## Runtime Sequence Flow

```
  POST /v1/chat/completions
  model: "gemini-2.5-pro"

  [Handler] -> [Conductor]
    |
    | Pick auth: gemini_auth_01 (provider="gemini")
    | Look up executor: executors["gemini"] = GeminiExecutor
    |
    v
  GeminiExecutor.Execute(ctx, auth, req, opts)
    |
    | [1] model = "gemini-2.5-pro"
    | [2] url = "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-pro:generateContent"
    | [3] headers = {x-goog-api-key: "AIzaSy...", Content-Type: "application/json"}
    | [4] body = translate(openai_request -> gemini_native_request)
    | [5] transport = proxyTransport(auth.ProxyURL || cfg.ProxyURL)
    | [6] resp = httpClient.Do(req)
    | [7] result = translate(gemini_native_response -> executor_response)
    |
    v
  [Conductor] -> [Handler] -> Client
```

## Data Flow Diagram

```
  +------------------+     +------------------+     +-------------------+
  | executor.Request |     | ProviderExecutor |     | Upstream API      |
  | {                | --> | .Execute()       | --> | (HTTP POST)       |
  |   Model: "..."   |     |                  |     |                   |
  |   Body: []byte   |     | [translate req]  |     | [provider-native  |
  |   Path: "..."    |     | [inject creds]   |     |  request format]  |
  |   Headers: {...} |     | [send HTTP]      |     +-------------------+
  | }                |     | [parse response] |             |
  +------------------+     +--------+---------+             v
                                    |              +-------------------+
                                    v              | HTTP Response     |
                           +------------------+    | [provider-native  |
                           | executor.Response|    |  response format] |
                           | {                | <--+-------------------+
                           |   StatusCode: 200|
                           |   Body: []byte   |
                           |   Headers: {...}  |
                           | }                |
                           +------------------+
```

## Dependencies

- `pkg/goproxy/executor` - Request/Response/Options/StreamResult types
- `internal/config` - Provider configuration (base URLs, headers, models)
- `internal/thinking` - Thinking token budget handling
- `internal/util` - HTTP client utilities, proxy configuration
- `github.com/tidwall/gjson` - JSON path querying
- `github.com/tidwall/sjson` - JSON path setting
- `github.com/refraction-networking/utls` - TLS fingerprinting

## Error Handling

- **HTTP 4xx/5xx**: Wrapped in executor error with status code and body
- **Network timeout**: Context deadline exceeded error
- **Invalid response**: Parse error with raw body for debugging
- **Quota exceeded (429)**: Special handling with retry-after header extraction
- **Auth expired (401/403)**: Triggers credential refresh
- **Stream interruption**: Channel closed with error

## Edge Cases

- **CodexAutoExecutor**: Automatically selects REST or WebSocket based on model capabilities
- **WSRuntimeExecutor**: Routes through WebSocket relay instead of direct HTTP
- **OpenAICompatExecutor**: Dynamic provider key supports arbitrary OpenAI-compatible endpoints
- **Antigravity model fetch**: Makes network call to fetch available models per-credential
- **Claude cloaking**: Optionally disguises non-Claude-Code clients as Claude Code
- **Per-auth proxy**: Each credential can override the global proxy URL
- **Config hot-reload**: `rebindExecutors()` replaces all executors with fresh instances
