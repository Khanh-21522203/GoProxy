# Codex Provider

## Assumptions

- Codex (OpenAI) access is via API key or OAuth token (authorization code or device code flow)
- The CodexAutoExecutor selects between REST and WebSocket execution based on model capabilities
- Codex models are exposed through the OpenAI-compatible API surface

## Code Files / Modules Referenced

- `internal/runtime/executor/codex_executor.go` - CodexAutoExecutor (REST mode)
- `internal/runtime/executor/codex_websockets_executor.go` - CodexAutoExecutor (WebSocket mode)
- `internal/auth/codex/` - OpenAI OAuth + device code authenticator
- `internal/registry/model_definitions_static_data.go` - Static OpenAI model list
- `sdk/api/handlers/openai/` - OpenAI API handler
- `internal/translator/codex/` - Codex protocol translation

## Overview

The Codex provider enables proxying requests to OpenAI's API. It uses a **CodexAutoExecutor** that automatically selects between REST API calls and WebSocket-based execution depending on the model and request type. This allows transparent support for both standard chat completions and OpenAI's Responses API (which may use WebSockets for certain operations).

## Responsibilities

- Execute requests against OpenAI's Chat Completions and Responses APIs
- Automatically select REST or WebSocket execution mode
- Handle OAuth token refresh for device code and authorization code flows
- Manage per-session WebSocket connections for stateful operations
- Support streaming via SSE

## Architecture Role

The Codex executor is the primary adapter for OpenAI-native requests. It sits alongside the OpenAI API handler and handles the native OpenAI wire format without translation when the source format matches.

## Component Structure Diagram

```
+=====================================================================+
|                     Codex (OpenAI) Provider                          |
+=====================================================================+
|                                                                      |
|  +---------------------------+                                       |
|  | CodexAutoExecutor         |                                       |
|  | Provider: "codex"         |                                       |
|  +---------------------------+                                       |
|  | Auth types:               |                                       |
|  |   API key -> Authorization: Bearer {api_key}                      |
|  |   OAuth   -> Authorization: Bearer {access_token}                 |
|  +---------------------------+                                       |
|  | Execution modes:          |                                       |
|  |   REST:      Standard HTTP POST to /v1/chat/completions           |
|  |   WebSocket: Persistent connection for Responses API              |
|  +---------------------------+                                       |
|  | API endpoints:            |                                       |
|  |   Default: https://api.openai.com                                 |
|  |   Custom:  auth.Attributes["base_url"]                            |
|  +---------------------------+                                       |
|                                                                      |
|  Execution Mode Selection:                                           |
|  +--------------------------------------------------------------+   |
|  | CodexAutoExecutor.Execute()                                   |   |
|  |   |                                                           |   |
|  |   +-- [model supports WS && request is Responses API]         |   |
|  |   |     -> Use WebSocket executor path                        |   |
|  |   |                                                           |   |
|  |   +-- [else]                                                  |   |
|  |         -> Use REST executor path                             |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  WebSocket Session Management:                                       |
|  +--------------------------------------------------------------+   |
|  | - Sessions keyed by auth.ID + model                           |   |
|  | - Persistent connection reused across requests                |   |
|  | - Implements ExecutionSessionCloser for cleanup               |   |
|  | - Session closed on auth disable or config reload             |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### REST Execution

```
  CodexAutoExecutor.Execute(ctx, auth, req, opts)
    |
    +-- [1] Determine execution mode -> REST
    +-- [2] Extract model name
    +-- [3] Resolve base URL:
    |        auth.Attributes["base_url"]
    |        OR default: "https://api.openai.com"
    |
    +-- [4] Build URL: {base}/v1/chat/completions
    |
    +-- [5] Inject auth:
    |        Header: Authorization: Bearer {api_key or access_token}
    |
    +-- [6] Build request body (OpenAI native format)
    +-- [7] Apply proxy transport
    +-- [8] Send request, parse response
    +-- [9] Return executor Response
```

### WebSocket Execution

```
  CodexAutoExecutor.Execute(ctx, auth, req, opts)  [WS mode]
    |
    +-- [1] Determine execution mode -> WebSocket
    +-- [2] Get or create WebSocket session
    |        Key: auth.ID + model
    |        URL: wss://{base}/v1/realtime?model={model}
    |
    +-- [3] Send request message through WebSocket
    +-- [4] Wait for response messages
    +-- [5] Aggregate response chunks
    +-- [6] Return executor Response
    |
    +-- [on session error]
          Close session, retry with new connection
```

## Runtime Sequence Flow

```
  POST /v1/chat/completions
  Authorization: Bearer sk-...
  Body: {"model":"o3","messages":[...],"stream":true}

  [1] OpenAIAPIHandler.ChatCompletions(c)
      |  Parse OpenAI request
      v
  [2] BaseAPIHandler.ExecuteStream(ctx, req, opts)
      |  provider = "codex", model = "o3"
      v
  [3] Conductor.ExecuteStream()
      |  Select codex auth (round-robin)
      |  Look up CodexAutoExecutor
      v
  [4] CodexAutoExecutor.ExecuteStream()
      |  Mode: REST (standard chat completion)
      |  URL: api.openai.com/v1/chat/completions
      |  Headers: Authorization: Bearer sk-...
      |  POST to upstream
      v
  [5] Stream SSE chunks back
      |  data: {"choices":[{"delta":{"content":"..."}}]}
      |  data: [DONE]
      v
  [6] Handler writes SSE to client
```

## Data Flow Diagram

```
  +------------------+     +------------------+     +-------------------+
  | Client Request   |     | CodexAutoExecutor|     | OpenAI API        |
  | (OpenAI format)  | --> |                  | --> | api.openai.com    |
  +------------------+     | [select mode]    |     +-------------------+
                           | [REST or WS]     |             |
                           | [inject Bearer]  |             v
                           +--------+---------+     +-------------------+
                                    |               | OpenAI Response   |
                                    v               | (native format)   |
                           +------------------+     +-------------------+
                           | executor.Response| <-----------|
                           +------------------+
```

## Dependencies

- `internal/registry` - OpenAI model definitions
- `internal/translator/codex` - Codex protocol translators (codex -> gemini, claude, etc.)
- `github.com/gorilla/websocket` - WebSocket client for Responses API
- `internal/util` - HTTP client utilities

## Error Handling

- 401: API key or token invalid -> trigger refresh for OAuth auths
- 429: Rate limited -> cooldown with retry-after hint
- 500/502/503: Server error -> retry with different credential
- WebSocket disconnection: Session closed, new session created on next request

## Configuration

| Key | Description |
|---|---|
| `codex-api-key[].api-key` | OpenAI API key |
| `codex-api-key[].base-url` | Custom API base URL |
| `codex-api-key[].models[]` | Restrict to specific models |
| `codex-api-key[].excluded-models[]` | Exclude specific models |
| `codex-api-key[].prefix` | Model namespace prefix |
| `codex-api-key[].proxy-url` | Per-key proxy override |
| `codex-api-key[].headers` | Custom HTTP headers |

## Edge Cases

- **Auto mode selection**: REST is default; WebSocket only for specific Responses API patterns
- **WebSocket session reuse**: Persistent connections avoid reconnection overhead
- **Session cleanup on auth disable**: `ExecutionSessionCloser.CloseExecutionSession()` called
- **Device code vs auth code**: OAuth flow variant depends on CLI flag used during login
- **Custom base URL**: Supports OpenAI-compatible third-party endpoints via base URL override
