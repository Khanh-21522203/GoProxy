# OpenAI Compatibility Provider

## Assumptions

- Any third-party endpoint that implements the OpenAI API contract can be configured as a compatibility provider
- Each compatibility entry in config produces a dynamically-keyed executor
- Model lists are defined per-entry in config (no static registry fallback)

## Code Files / Modules Referenced

- `internal/runtime/executor/openai_compat_executor.go` - OpenAICompatExecutor
- `internal/config/config.go` - `OpenAICompatibility` struct, `OpenAICompatModel`
- `pkg/goproxy/service.go` - `ensureExecutorsForAuth()` (default case), `registerModelsForAuth()` (compat branch)

## Overview

The OpenAI Compatibility provider enables proxying requests to **any endpoint that implements the OpenAI API specification**. This includes services like OpenRouter, DeepSeek, Groq, Together AI, or self-hosted models behind an OpenAI-compatible gateway. Each compatibility entry in the configuration defines a named provider with its own base URL, API key, and model list.

## Responsibilities

- Execute requests against arbitrary OpenAI-compatible API endpoints
- Support multiple named compatibility providers simultaneously
- Dynamically register models from per-entry configuration
- Handle per-provider API key injection
- Support model aliasing (config model name mapped to upstream model name)

## Architecture Role

The OpenAI Compatibility executor is the **catch-all provider adapter**. When an auth entry's provider does not match any known provider key, the system falls back to creating an `OpenAICompatExecutor` with the provider key as its identifier.

## Component Structure Diagram

```
+=====================================================================+
|                  OpenAI Compatibility Provider                        |
+=====================================================================+
|                                                                      |
|  +---------------------------+                                       |
|  | OpenAICompatExecutor      |                                       |
|  | Provider: <dynamic>       |  e.g., "openrouter", "deepseek"      |
|  +---------------------------+                                       |
|  | Auth types:               |                                       |
|  |   API key -> Authorization: Bearer {api_key}                      |
|  +---------------------------+                                       |
|  | API endpoint:             |                                       |
|  |   auth.Attributes["base_url"]/v1/chat/completions                 |
|  +---------------------------+                                       |
|                                                                      |
|  Config Structure:                                                   |
|  +--------------------------------------------------------------+   |
|  | openai-compatibility:                                         |   |
|  |   - name: "openrouter"                                        |   |
|  |     api-key: "sk-or-v1-..."                                   |   |
|  |     base-url: "https://openrouter.ai/api/v1"                  |   |
|  |     models:                                                   |   |
|  |       - name: "anthropic/claude-3.5-sonnet"                   |   |
|  |         alias: "or-claude-3.5-sonnet"                         |   |
|  |       - name: "google/gemini-pro"                             |   |
|  |         alias: "or-gemini-pro"                                |   |
|  |   - name: "deepseek"                                          |   |
|  |     api-key: "sk-..."                                         |   |
|  |     base-url: "https://api.deepseek.com"                      |   |
|  |     models:                                                   |   |
|  |       - name: "deepseek-chat"                                 |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Model Resolution:                                                   |
|  +--------------------------------------------------------------+   |
|  | 1. Client requests model by alias (e.g., "or-claude-3.5")    |   |
|  | 2. Model registry maps alias -> provider key "openrouter"     |   |
|  | 3. Conductor selects auth with provider_key="openrouter"      |   |
|  | 4. Executor resolves alias -> upstream name from config       |   |
|  | 5. Request sent to upstream with original model name          |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### Model Registration

```
  service.registerModelsForAuth(auth)  [compat branch]
    |
    +-- Detect compat provider:
    |     auth.Attributes["compat_name"] OR auth.Provider
    |
    +-- Find matching config entry:
    |     cfg.OpenAICompatibility[i].Name == compatName
    |
    +-- For each config model:
    |     modelID = model.Alias || model.Name
    |     Create ModelInfo{
    |       ID:      modelID,
    |       OwnedBy: compat.Name,
    |       Type:    "openai-compatibility",
    |     }
    |
    +-- Register in GlobalModelRegistry:
          RegisterClient(auth.ID, providerKey, models)
```

### Executor Execution

```
  OpenAICompatExecutor.Execute(ctx, auth, req, opts)
    |
    +-- [1] Extract model name from request
    +-- [2] Resolve upstream model name:
    |        Check config models[] for alias -> name mapping
    |        If alias matches, use original name for upstream
    |
    +-- [3] Resolve base URL:
    |        auth.Attributes["base_url"]
    |
    +-- [4] Build URL: {base}/v1/chat/completions
    |
    +-- [5] Inject auth:
    |        Header: Authorization: Bearer {api_key}
    |
    +-- [6] Forward request body (OpenAI native format)
    +-- [7] Apply proxy transport
    +-- [8] Send request, parse response
    +-- [9] Return executor Response
```

## Runtime Sequence Flow

```
  POST /v1/chat/completions
  Authorization: Bearer sk-proxy-key
  Body: {"model":"or-claude-3.5-sonnet","messages":[...]}

  [1] OpenAIAPIHandler.ChatCompletions(c)
      |  Parse request, model = "or-claude-3.5-sonnet"
      v
  [2] Conductor.Execute()
      |  Model registry: "or-claude-3.5-sonnet" -> provider "openrouter"
      |  Select auth with provider_key="openrouter"
      |  Look up OpenAICompatExecutor("openrouter")
      v
  [3] OpenAICompatExecutor.Execute()
      |  Resolve alias: "or-claude-3.5-sonnet" -> "anthropic/claude-3.5-sonnet"
      |  URL: openrouter.ai/api/v1/chat/completions
      |  Headers: Authorization: Bearer sk-or-v1-...
      |  Body: {"model":"anthropic/claude-3.5-sonnet","messages":[...]}
      |  POST to upstream
      v
  [4] Parse response, return to client
```

## Data Flow Diagram

```
  +------------------+     +------------------+     +-------------------+
  | Client Request   |     | OpenAICompat     |     | Third-Party API   |
  | model: alias     | --> | Executor         | --> | (OpenRouter,      |
  +------------------+     | [resolve alias]  |     |  DeepSeek, etc.)  |
                           | [inject Bearer]  |     +-------------------+
                           | [forward body]   |             |
                           +--------+---------+             v
                                    |               +-------------------+
                                    v               | OpenAI-format     |
                           +------------------+     | response          |
                           | executor.Response| <---+-------------------+
                           +------------------+
```

## Dependencies

- `internal/config` - OpenAICompatibility configuration entries
- `internal/util` - HTTP client utilities
- `pkg/goproxy/service.go` - Model registration logic for compat providers

## Error Handling

- 401: API key invalid for third-party provider
- 429: Rate limited by third-party -> cooldown
- Network errors: Upstream unreachable -> retry with different credential (if multiple)
- Model not found: Provider returns 404 -> error with model hint

## Configuration

| Key | Description |
|---|---|
| `openai-compatibility[].name` | Provider display name (used as provider key) |
| `openai-compatibility[].api-key` | API key for the provider |
| `openai-compatibility[].base-url` | Base URL for API calls |
| `openai-compatibility[].prefix` | Model namespace prefix |
| `openai-compatibility[].proxy-url` | Per-provider proxy override |
| `openai-compatibility[].headers` | Custom HTTP headers |
| `openai-compatibility[].models[].name` | Upstream model name |
| `openai-compatibility[].models[].alias` | Client-facing model alias |

## Edge Cases

- **No models configured**: Auth registered but never selected (no model match); stale registrations cleared
- **Multiple keys for same provider**: Each key becomes a separate auth, load-balanced by conductor
- **Alias collision**: Last config entry wins in model registry
- **Config reload removes entry**: GlobalModelRegistry.UnregisterClient() clears models
- **Empty provider key**: Falls back to "openai-compatibility" as key
- **iFlow/custom OAuth providers**: May register as compat providers with dynamic provider keys
