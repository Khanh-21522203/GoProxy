# Gemini Providers

## Assumptions

- Gemini API access can be via API key (direct), OAuth token (Gemini CLI), Vertex AI service account, or WebSocket runtime
- Each access method has a dedicated executor implementation
- Model definitions are sourced from a static registry and can be overridden per API key in config

## Code Files / Modules Referenced

- `internal/runtime/executor/gemini_executor.go` - GeminiExecutor (API key + OAuth)
- `internal/runtime/executor/gemini_vertex_executor.go` - GeminiVertexExecutor
- `internal/runtime/executor/gemini_cli_executor.go` - GeminiCLIExecutor
- `internal/runtime/executor/wsruntime_executor.go` - WSRuntimeExecutor (WebSocket relay)
- `internal/auth/gemini/` - Google OAuth authenticator
- `internal/registry/model_definitions_static_data.go` - Static Gemini model list
- `sdk/api/handlers/gemini/` - Gemini API handler
- `internal/translator/gemini/` - Gemini protocol translation

## Overview

Gemini support is implemented via **four distinct executors**, each targeting a different access path to Google's AI models:

1. **GeminiExecutor** - Standard Gemini API via API keys or OAuth tokens
2. **GeminiVertexExecutor** - Vertex AI API via service account credentials
3. **GeminiCLIExecutor** - Gemini CLI native protocol via OAuth tokens
4. **WSRuntimeExecutor** - WebSocket runtime access via WebSocket relay bridge

All four executors expose Gemini models through the proxy's unified API surface.

## Responsibilities

- Execute requests against Gemini-family APIs
- Handle Gemini-native request/response format translation
- Manage API key injection and OAuth token refresh
- Support streaming via SSE and Gemini's native streaming format
- Handle Vertex AI service account authentication
- Bridge WebSocket runtime connections

## Architecture Role

The Gemini executors are the most diverse set of provider adapters, covering four distinct access methods to Google's AI. They form the primary execution path for Gemini models.

## Component Structure Diagram

```
+=====================================================================+
|                   Gemini Provider Family                              |
+=====================================================================+
|                                                                      |
|  +-------------------------+    +-------------------------+          |
|  | GeminiExecutor          |    | GeminiVertexExecutor    |          |
|  | Provider: "gemini"      |    | Provider: "vertex"      |          |
|  | Auth: API key / OAuth   |    | Auth: Service account   |          |
|  | API:                    |    | API:                    |          |
|  |  generativelanguage.    |    |  {region}-aiplatform.   |          |
|  |  googleapis.com         |    |  googleapis.com         |          |
|  +-------------------------+    +-------------------------+          |
|                                                                      |
|  +-------------------------+    +-------------------------+          |
|  | GeminiCLIExecutor       |    | WSRuntimeExecutor        |          |
|  | Provider: "gemini-cli"  |    | Provider: "wsruntime"    |          |
|  | Auth: OAuth token       |    | Auth: WebSocket session |          |
|  | API:                    |    | Transport:              |          |
|  |  Gemini CLI native      |    |  wsrelay.Manager.Send() |          |
|  |  endpoint               |    |  (no direct HTTP)       |          |
|  +-------------------------+    +-------------------------+          |
|                                                                      |
|  Shared:                                                             |
|  +--------------------------------------------------------------+   |
|  | Gemini model registry  (internal/registry)                    |   |
|  | Gemini API handler     (sdk/api/handlers/gemini)              |   |
|  | Protocol translators   (internal/translator/gemini)           |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### GeminiExecutor Request

```
  GeminiExecutor.Execute(ctx, auth, req, opts)
    |
    +-- [1] Extract model name
    +-- [2] Resolve base URL:
    |        auth.Attributes["base_url"]
    |        OR default: "https://generativelanguage.googleapis.com"
    |
    +-- [3] Build URL:
    |        {base}/v1beta/models/{model}:generateContent
    |        OR {base}/v1beta/models/{model}:streamGenerateContent
    |
    +-- [4] Inject auth:
    |        [API key] Header: x-goog-api-key: {key}
    |        [OAuth]   Header: Authorization: Bearer {token}
    |
    +-- [5] Translate request body to Gemini format
    |        (if source is OpenAI/Claude format)
    |
    +-- [6] Apply custom headers from auth.Attributes["headers"]
    +-- [7] Apply proxy transport
    +-- [8] Send request, parse response
    +-- [9] Translate response back to caller's expected format
```

### WSRuntimeExecutor Request

```
  WSRuntimeExecutor.Execute(ctx, auth, req, opts)
    |
    +-- [1] Build wsrelay.Message from request
    +-- [2] wsGateway.Send(ctx, auth.ID, message)
    |        |
    |        +-- Find active WebSocket session for auth.ID
    |        +-- Send message through WebSocket
    |        +-- Wait for response channel
    |
    +-- [3] Receive response messages from channel
    +-- [4] Translate to executor Response format
```

## Runtime Sequence Flow

```
  POST /v1beta/models/gemini-2.5-pro:generateContent

  [1] GeminiAPIHandler.GeminiHandler(c)
      |  Parse Gemini-native request
      v
  [2] BaseAPIHandler.Execute(ctx, req, opts)
      |  provider = "gemini", model = "gemini-2.5-pro"
      v
  [3] Conductor.Execute()
      |  Select gemini auth (round-robin)
      |  Look up GeminiExecutor
      v
  [4] GeminiExecutor.Execute()
      |  Build URL: googleapis.com/v1beta/models/gemini-2.5-pro:generateContent
      |  Set x-goog-api-key header
      |  POST to upstream
      v
  [5] Parse upstream response
      |  Return Gemini-native response
      v
  [6] GeminiAPIHandler writes response to client
```

## Data Flow Diagram

```
  +------------------+     +------------------+     +-------------------+
  | Client Request   |     | Gemini Executor  |     | Google API        |
  | (OpenAI/Gemini   | --> |                  | --> | generativelanguage|
  |  /Claude format) |     | [translate if    |     | .googleapis.com   |
  +------------------+     |  needed]         |     +-------------------+
                           | [inject api key] |             |
                           | [apply proxy]    |             v
                           +--------+---------+     +-------------------+
                                    |               | API Response      |
                                    v               | (Gemini native)   |
                           +------------------+     +-------------------+
                           | Translated resp  | <-----------|
                           | (caller format)  |
                           +------------------+
```

## Dependencies

- `internal/registry` - Gemini model definitions
- `internal/translator/gemini` - Protocol translators (gemini -> openai, claude, etc.)
- `internal/thinking` - Thinking token budget for Gemini 2.x models
- `internal/wsrelay` - WebSocket relay (WSRuntimeExecutor only)
- `golang.org/x/oauth2/google` - Google OAuth (GeminiCLI, Vertex)

## Error Handling

- 401/403: Token expired -> trigger refresh
- 429: Quota exceeded -> cooldown with backoff
- 500/503: Upstream error -> retry with different credential
- WebSocket disconnection: WebSocket runtime auth removed from pool

## Configuration

| Key | Description |
|---|---|
| `gemini-api-key[].api-key` | Gemini API key |
| `gemini-api-key[].base-url` | Custom API base URL |
| `gemini-api-key[].models[]` | Restrict to specific models |
| `gemini-api-key[].excluded-models[]` | Exclude specific models |
| `gemini-api-key[].prefix` | Model namespace prefix |
| `gemini-api-key[].proxy-url` | Per-key proxy override |
| `gemini-api-key[].headers` | Custom HTTP headers |
| `vertex-api-key[].api-key` | Vertex API key |
| `vertex-api-key[].base-url` | Vertex API base URL |

## Edge Cases

- **Virtual primary Gemini auth**: `gemini_virtual_primary: true` attribute skips model registration
- **Per-key model restrictions**: Config `models[]` limits which models a key can access
- **Vertex regional endpoints**: Base URL includes region (e.g., `us-central1-aiplatform`)
- **WebSocket runtime session replacement**: New WebSocket connection replaces existing session for same provider
- **Gemini CLI internal endpoint**: Uses `/v1internal:method` path, separate from standard Gemini API
