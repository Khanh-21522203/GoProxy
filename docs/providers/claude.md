# Claude Provider

## Assumptions

- Claude API access is via API key or OAuth session key
- The executor supports both standard Claude Messages API and Claude Code CLI format
- Cloaking mode optionally disguises non-Claude-Code clients

## Code Files / Modules Referenced

- `internal/runtime/executor/claude_executor.go` - ClaudeExecutor
- `internal/runtime/executor/cloak_obfuscate.go` - Sensitive word obfuscation
- `internal/runtime/executor/cloak_utils.go` - Claude cloaking utilities
- `internal/runtime/executor/user_id_cache.go` - Cached user ID for cloaking
- `internal/auth/claude/` - Anthropic OAuth authenticator
- `internal/registry/model_definitions_static_data.go` - Static Claude model list
- `sdk/api/handlers/claude/` - Claude API handler
- `internal/translator/claude/` - Claude protocol translation

## Overview

The Claude provider enables proxying requests to Anthropic's Claude API. It supports both **API key** and **OAuth session key** authentication. A notable feature is **cloaking mode**, which optionally transforms requests to appear as if they originate from Claude Code CLI, enabling access to Claude Code-specific model endpoints.

## Responsibilities

- Execute requests against Anthropic's Messages API
- Handle streaming via SSE (Server-Sent Events)
- Support Claude-specific features (thinking tokens, tool use, system prompts)
- Manage OAuth session key refresh
- Implement cloaking mode for Claude Code compatibility
- Handle Claude-specific error codes and rate limits

## Architecture Role

The Claude executor is one of the primary provider adapters. It handles the Claude Messages API format and integrates with the protocol translation layer for cross-format requests.

## Component Structure Diagram

```
+=====================================================================+
|                     Claude Provider                                   |
+=====================================================================+
|                                                                      |
|  +---------------------------+                                       |
|  | ClaudeExecutor            |                                       |
|  | Provider: "claude"        |                                       |
|  +---------------------------+                                       |
|  | Auth types:               |                                       |
|  |   API key -> Authorization: x-api-key header                     |
|  |   OAuth   -> Authorization: Bearer {session_key}                  |
|  +---------------------------+                                       |
|  | API endpoint:             |                                       |
|  |   Default: https://api.anthropic.com/v1/messages                  |
|  |   Custom:  auth.Attributes["base_url"]/v1/messages                |
|  +---------------------------+                                       |
|  | Features:                 |                                       |
|  |   Cloaking mode (auto/on/off)                                     |
|  |   Thinking token support                                          |
|  |   Tool use support                                                |
|  |   System prompt handling                                          |
|  |   Per-key custom headers                                          |
|  +---------------------------+                                       |
|                                                                      |
|  Cloaking System:                                                    |
|  +--------------------------------------------------------------+   |
|  | cloak_utils.go:                                               |   |
|  |   - Detect if request looks like Claude Code                  |   |
|  |   - Apply Claude Code User-Agent and headers                  |   |
|  |   - Set x-claude-client-type header                           |   |
|  |                                                               |   |
|  | cloak_obfuscate.go:                                           |   |
|  |   - Replace sensitive words in system prompts                 |   |
|  |   - Obfuscate tool/function names that reveal non-Code usage  |   |
|  |                                                               |   |
|  | user_id_cache.go:                                             |   |
|  |   - Cache user IDs to avoid repeated API calls                |   |
|  |   - Used for consistent cloaking identity                     |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### ClaudeExecutor Request

```
  ClaudeExecutor.Execute(ctx, auth, req, opts)
    |
    +-- [1] Extract model name
    +-- [2] Resolve base URL:
    |        auth.Attributes["base_url"]
    |        OR default: "https://api.anthropic.com"
    |
    +-- [3] Build URL: {base}/v1/messages
    |
    +-- [4] Inject auth:
    |        [API key] Header: x-api-key: {key}
    |        [OAuth]   Header: Authorization: Bearer {session_key}
    |
    +-- [5] Apply cloaking (if enabled):
    |        +-- Check cloak_mode: "auto" | "on" | "off"
    |        +-- [auto] Detect if request already looks like Claude Code
    |        +-- [on/auto-triggered]
    |        |     Set User-Agent: "claude-cli/1.x"
    |        |     Set x-claude-client-type: "claude_code"
    |        |     Obfuscate sensitive system prompt words
    |        +-- [strict mode]
    |              Apply additional obfuscation rules
    |
    +-- [6] Translate request body to Claude format (if needed)
    +-- [7] Apply thinking token budget
    +-- [8] Set required headers:
    |        anthropic-version: 2023-06-01
    |        Content-Type: application/json
    +-- [9] Apply custom headers from auth.Attributes["headers"]
    +-- [10] Send request, parse response
    +-- [11] Translate response back to caller's format
```

## Runtime Sequence Flow

```
  POST /v1/messages
  x-api-key: sk-ant-...
  Body: {"model":"claude-sonnet-4-20250514","messages":[...],"stream":true}

  [1] ClaudeCodeAPIHandler.ClaudeMessages(c)
      |  Parse Claude Messages request
      v
  [2] BaseAPIHandler.ExecuteStream(ctx, req, opts)
      |  provider = "claude", model = "claude-sonnet-4-20250514"
      v
  [3] Conductor.ExecuteStream()
      |  Select claude auth (round-robin)
      |  Look up ClaudeExecutor
      v
  [4] ClaudeExecutor.ExecuteStream()
      |  URL: api.anthropic.com/v1/messages
      |  Headers: x-api-key, anthropic-version
      |  [cloaking check] -> not needed (native Claude request)
      |  POST to upstream
      v
  [5] Stream SSE chunks back
      |  event: message_start
      |  event: content_block_start
      |  event: content_block_delta
      |  event: message_stop
      v
  [6] Handler writes SSE to client
```

## Data Flow Diagram

```
  +------------------+     +------------------+     +-------------------+
  | Client Request   |     | ClaudeExecutor   |     | Anthropic API     |
  | (Claude/OpenAI   | --> |                  | --> | api.anthropic.com |
  |  format)         |     | [cloak if needed]|     | /v1/messages      |
  +------------------+     | [translate body] |     +-------------------+
                           | [inject API key] |             |
                           | [set headers]    |             v
                           +--------+---------+     +-------------------+
                                    |               | Claude SSE stream |
                                    v               | or JSON response  |
                           +------------------+     +-------------------+
                           | Translated resp  | <-----------|
                           | (caller format)  |
                           +------------------+
```

## Dependencies

- `internal/registry` - Claude model definitions
- `internal/translator/claude` - Protocol translators
- `internal/thinking` - Thinking token handling
- `internal/util` - HTTP client utilities

## Error Handling

- 401: API key invalid or session expired -> trigger refresh
- 403: Access denied (model not available for key type)
- 429: Rate limited -> cooldown with retry-after hint
- 529: Overloaded -> retry with different credential

## Configuration

| Key | Description |
|---|---|
| `claude-api-key[].api-key` | Claude API key |
| `claude-api-key[].base-url` | Custom API base URL |
| `claude-api-key[].models[]` | Restrict to specific models |
| `claude-api-key[].excluded-models[]` | Exclude specific models |
| `claude-api-key[].prefix` | Model namespace prefix |
| `claude-api-key[].proxy-url` | Per-key proxy override |
| `claude-api-key[].headers` | Custom HTTP headers |
| `claude-api-key[].cloak-mode` | Cloaking: auto/on/off |
| `claude-api-key[].cloak-strict-mode` | Strict obfuscation |
| `claude-api-key[].cache-user-id` | Cache user ID for cloaking |

## Edge Cases

- **Cloaking auto-detection**: Examines User-Agent and request structure to decide
- **Strict cloaking**: Aggressively obfuscates system prompts to avoid detection
- **Custom base URL**: Supports Claude-compatible third-party endpoints
- **Session key expiry**: OAuth session keys may expire; refresh attempts reconnection
- **Thinking tokens**: Claude models with thinking support get budget injected
