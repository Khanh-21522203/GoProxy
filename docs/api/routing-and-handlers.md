# Routing and Handlers

## Assumptions

- All API routes require API key authentication (via `AuthMiddleware`)
- The `/v1/models` endpoint dynamically routes based on `User-Agent` header
- Protocol handlers delegate execution to `BaseAPIHandler`, which invokes the core auth conductor

## Code Files / Modules Referenced

- `internal/api/server.go` - `setupRoutes()`, `unifiedModelsHandler()`
- `sdk/api/handlers/base.go` - `BaseAPIHandler`
- `sdk/api/handlers/openai/` - `OpenAIAPIHandler`, `OpenAIResponsesAPIHandler`
- `sdk/api/handlers/gemini/` - `GeminiAPIHandler`, `GeminiCLIAPIHandler`
- `sdk/api/handlers/claude/` - `ClaudeCodeAPIHandler`

## Overview

The routing layer maps incoming HTTP requests to protocol-specific handler functions. Each handler interprets the request according to its wire format (OpenAI, Gemini, Claude), extracts the model name, and delegates to the `BaseAPIHandler` which drives execution through the core auth conductor.

## Responsibilities

- Define HTTP route groups (`/v1`, `/v1beta`, `/v1internal`)
- Map endpoints to protocol-specific handler methods
- Apply per-group authentication middleware
- Route `/v1/models` dynamically based on client identity
- Handle OAuth callback endpoints for all providers

## Architecture Role

The routing layer is the **dispatch table** between the network boundary (Gin engine) and the execution pipeline (BaseAPIHandler -> Conductor -> Executor).

## Component Structure Diagram

```
+=====================================================================+
|                          Route Groups                                |
+=====================================================================+
|                                                                      |
|  /v1 (OpenAI-compatible) ---- [AuthMiddleware] ----+                |
|  |                                                   |                |
|  +-- GET  /models -----> unifiedModelsHandler()      |                |
|  +-- POST /chat/completions -> OpenAI.ChatCompletions|                |
|  +-- POST /completions -----> OpenAI.Completions     |                |
|  +-- POST /messages --------> Claude.ClaudeMessages   |                |
|  +-- POST /messages/count_tokens -> Claude.CountTokens|                |
|  +-- GET  /responses -------> OpenAI.ResponsesWS      |                |
|  +-- POST /responses -------> OpenAI.Responses         |                |
|  +-- POST /responses/compact > OpenAI.Compact          |                |
|                                                                      |
|  /v1beta (Gemini-compatible) ---- [AuthMiddleware] ----+            |
|  |                                                      |            |
|  +-- GET  /models -----------> Gemini.GeminiModels      |            |
|  +-- POST /models/*action ----> Gemini.GeminiHandler     |            |
|  +-- GET  /models/*action ----> Gemini.GeminiGetHandler  |            |
|                                                                      |
|  /v1internal:method (Gemini CLI) --- [no group auth] ----+          |
|  +-- POST -------------------> GeminiCLI.CLIHandler       |          |
|                                                                      |
|  /v1/ws (WebSocket) ---- [Conditional Auth] ----+                   |
|  +-- GET ----> wsrelay.Manager.Handler()          |                   |
|                                                                      |
|  /v1/management/* ---- [Management Auth] ----+                      |
|  +-- (see Management API doc)                  |                      |
|                                                                      |
|  OAuth Callbacks (no auth) ----+                                    |
|  +-- GET /anthropic/callback   |                                    |
|  +-- GET /codex/callback       |                                    |
|  +-- GET /google/callback      |                                    |
|  +-- GET /iflow/callback       |                                    |
|  +-- GET /antigravity/callback |                                    |
|                                                                      |
|  Provider Bridge Routes ---- [AuthMiddleware] ----+                      |
|  +-- (registered via modules.RegisterModule)  |                      |
+=====================================================================+
```

## Control Flow

### Handler Execution Chain

```
  Client Request
    |
    v
  [AuthMiddleware]
    |  Validate API key from:
    |    - Authorization: Bearer <key>
    |    - x-goog-api-key header
    |    - ?key= query parameter
    |
    v
  [Route Handler Method]
    |
    |  e.g., OpenAI.ChatCompletions()
    |
    +-- Parse request body (JSON)
    +-- Extract model name
    +-- Determine streaming mode
    +-- Build executor Request
    |
    v
  [BaseAPIHandler.Execute() or .ExecuteStream()]
    |
    +-- Invoke coreauth.Manager.Execute()
    |     |
    |     +-- Resolve model (alias, prefix, provider)
    |     +-- Select auth credential (Selector.Pick)
    |     +-- Apply payload rules (default/override/filter)
    |     +-- Call ProviderExecutor.Execute()
    |     +-- Record result (success/failure)
    |     +-- Retry on retryable errors
    |
    v
  [Response Serialization]
    |
    +-- [Non-streaming] Return JSON response
    +-- [Streaming] Return SSE stream (text/event-stream)
```

### Unified Models Handler

```
  GET /v1/models
    |
    v
  unifiedModelsHandler(openaiHandler, claudeHandler)
    |
    +-- Read User-Agent header
    |
    +-- [User-Agent starts with "claude-cli"]
    |     |
    |     v
    |   claudeHandler.ClaudeModels(c)
    |     Returns Claude-format model list
    |
    +-- [else]
          |
          v
        openaiHandler.OpenAIModels(c)
          Returns OpenAI-format model list
```

## Runtime Sequence Flow

```
  POST /v1/chat/completions
    |
    | Headers: Authorization: Bearer sk-xxx
    | Body: {"model":"gemini-2.5-pro","messages":[...],"stream":true}
    |
    v
  [1] AuthMiddleware
    |  accessManager.Validate("sk-xxx") -> OK
    v
  [2] openaiHandlers.ChatCompletions(c)
    |  Parse body -> OpenAI ChatCompletion request
    |  model = "gemini-2.5-pro"
    |  stream = true
    v
  [3] baseHandler.ExecuteStream(ctx, req)
    |  provider = "gemini" (resolved from model registry)
    |  auth = selector.Pick("gemini", "gemini-2.5-pro", auths)
    v
  [4] geminiExecutor.ExecuteStream(ctx, auth, req, opts)
    |  Translate OpenAI -> Gemini native format
    |  POST to https://generativelanguage.googleapis.com/...
    |  Stream chunks back
    v
  [5] Response written as SSE events
    |  data: {"choices":[{"delta":{"content":"..."}}]}
    |  ...
    |  data: [DONE]
```

## Data Flow Diagram

```
  +----------------+     +------------------+     +------------------+
  | HTTP Request   | --> | Route Handler    | --> | BaseAPIHandler   |
  | (wire format)  |     | (parse, extract) |     | (orchestrate)    |
  +----------------+     +------------------+     +--------+---------+
                                                           |
                                                           v
  +----------------+     +------------------+     +------------------+
  | HTTP Response  | <-- | Handler format   | <-- | Executor resp.   |
  | (wire format)  |     | (serialize)      |     | (provider native)|
  +----------------+     +------------------+     +------------------+
```

## Dependencies

- `sdk/api/handlers` - BaseAPIHandler (wraps coreauth.Manager)
- `sdk/api/handlers/openai` - OpenAI protocol handlers
- `sdk/api/handlers/gemini` - Gemini protocol handlers
- `sdk/api/handlers/claude` - Claude protocol handlers
- `sdk/access` - API key validation manager

## Error Handling

- 401 Unauthorized: Invalid or missing API key
- 400 Bad Request: Malformed request body
- 404 Not Found: Unknown model or disabled provider
- 429 Too Many Requests: All credentials quota-exceeded
- 500 Internal Server Error: Executor failure after retries
- 502/503: Upstream provider unavailable

## Edge Cases

- **Model not found**: Returns error with available model list hint
- **All credentials exhausted**: Returns 429 with retry-after hint
- **Streaming + error mid-stream**: Error event sent in SSE format
- **Claude CLI on /v1/models**: Routes to Claude handler based on User-Agent
- **Gemini CLI internal endpoint**: Uses separate handler without group auth
- **Empty model name**: Handler attempts to infer from request context
