# Protocol Translation Matrix

## Assumptions

- Translators are registered via side-effect imports in `internal/translator/init.go`
- Translation is bidirectional: request format A -> provider format B, response format B -> format A
- Not all format combinations require translation (e.g., OpenAI request to Codex executor is native)

## Code Files / Modules Referenced

- `internal/translator/init.go` - Side-effect registration of all translator packages
- `internal/translator/claude/` - Claude <-> {Gemini, OpenAI, GeminiCLI} translators
- `internal/translator/codex/` - Codex <-> {Claude, Gemini, OpenAI, GeminiCLI} translators
- `internal/translator/gemini/` - Gemini <-> {Claude, OpenAI, GeminiCLI} translators
- `internal/translator/gemini-cli/` - GeminiCLI <-> {Claude, Gemini, OpenAI} translators
- `internal/translator/openai/` - OpenAI <-> {Claude, Gemini, GeminiCLI} translators
- `internal/translator/antigravity/` - Antigravity <-> {Claude, Gemini, OpenAI} translators

## Overview

The protocol translation layer enables **cross-format proxying**: a client sending an OpenAI-format request can have it served by a Gemini backend, or a Claude-format request can be routed to an OpenAI-compatible endpoint. Each translator converts between two specific wire formats, handling both request and response transformation including streaming.

Translators are registered at init time via blank imports and are looked up dynamically by the executor based on the source request format and the target provider format.

## Responsibilities

- Convert request bodies between API wire formats
- Map model names, message roles, and content structures
- Handle format-specific features (tool calls, system prompts, thinking tokens)
- Transform streaming chunks between formats
- Preserve semantic meaning across format boundaries

## Architecture Role

The translator layer sits **between the HTTP handler and the provider executor**. When a request arrives in format A but must be served by a provider using format B, the translator converts the request before execution and the response after.

## Component Structure Diagram

```
+=====================================================================+
|                   Protocol Translation Matrix                        |
+=====================================================================+
|                                                                      |
|  Source Format   Target Provider    Translator Package                |
|  ============    ===============    ====================             |
|                                                                      |
|  OpenAI -------> Gemini             translator/openai/to_gemini      |
|  OpenAI -------> Claude             translator/openai/to_claude      |
|  OpenAI -------> GeminiCLI          translator/openai/to_gemini_cli  |
|                                                                      |
|  Claude -------> Gemini             translator/claude/to_gemini      |
|  Claude -------> OpenAI/Codex       translator/claude/to_openai      |
|  Claude -------> GeminiCLI          translator/claude/to_gemini_cli  |
|                                                                      |
|  Gemini -------> Claude             translator/gemini/to_claude      |
|  Gemini -------> OpenAI/Codex       translator/gemini/to_openai      |
|  Gemini -------> GeminiCLI          translator/gemini/to_gemini_cli  |
|                                                                      |
|  GeminiCLI ----> Claude             translator/gemini-cli/to_claude  |
|  GeminiCLI ----> Gemini             translator/gemini-cli/to_gemini  |
|  GeminiCLI ----> OpenAI/Codex       translator/gemini-cli/to_openai  |
|                                                                      |
|  Codex --------> Claude             translator/codex/to_claude       |
|  Codex --------> Gemini             translator/codex/to_gemini       |
|  Codex --------> OpenAI             translator/codex/to_openai       |
|  Codex --------> GeminiCLI          translator/codex/to_gemini_cli   |
|                                                                      |
|  Antigravity --> Claude             translator/antigravity/to_claude |
|  Antigravity --> Gemini             translator/antigravity/to_gemini |
|  Antigravity --> OpenAI             translator/antigravity/to_openai |
+=====================================================================+

  Translation Flow:
  +--------------------------------------------------------------+
  | init.go (blank imports)                                       |
  |   _ "translator/claude/to_gemini"                             |
  |   _ "translator/claude/to_openai"                             |
  |   _ "translator/claude/to_gemini_cli"                         |
  |   _ "translator/codex/to_claude"                              |
  |   _ "translator/codex/to_gemini"                              |
  |   _ "translator/codex/to_openai"                              |
  |   _ "translator/codex/to_gemini_cli"                          |
  |   _ "translator/gemini/to_claude"                             |
  |   _ "translator/gemini/to_openai"                             |
  |   _ "translator/gemini/to_gemini_cli"                         |
  |   _ "translator/gemini-cli/to_claude"                         |
  |   _ "translator/gemini-cli/to_gemini"                         |
  |   _ "translator/gemini-cli/to_openai"                         |
  |   _ "translator/openai/to_claude"                             |
  |   _ "translator/openai/to_gemini"                             |
  |   _ "translator/openai/to_gemini_cli"                         |
  |   _ "translator/antigravity/to_claude"                        |
  |   _ "translator/antigravity/to_gemini"                        |
  |   _ "translator/antigravity/to_openai"                        |
  +--------------------------------------------------------------+
```

## Control Flow

### Translation Decision

```
  Executor receives request
    |
    +-- Determine source format from request path/handler:
    |     /v1/chat/completions     -> OpenAI format
    |     /v1/messages             -> Claude format
    |     /v1beta/models/*         -> Gemini format
    |     /v1internal:method       -> GeminiCLI format
    |
    +-- Determine target format from executor:
    |     GeminiExecutor           -> Gemini format
    |     ClaudeExecutor           -> Claude format
    |     CodexAutoExecutor        -> OpenAI format
    |     GeminiCLIExecutor        -> GeminiCLI format
    |     WSRuntimeExecutor         -> Gemini format
    |     AntigravityExecutor      -> Antigravity format
    |     OpenAICompatExecutor     -> OpenAI format
    |
    +-- [source == target]
    |     No translation needed (pass-through)
    |
    +-- [source != target]
          Look up translator: translate(source, target)
          Transform request body
          Execute against upstream
          Transform response body back to source format
```

### Request Translation Example (OpenAI -> Gemini)

```
  OpenAI Request:
  {
    "model": "gemini-2.5-pro",
    "messages": [
      {"role": "system", "content": "You are helpful."},
      {"role": "user", "content": "Hello"}
    ],
    "temperature": 0.7,
    "max_tokens": 1024,
    "stream": true
  }

        |  translator/openai/to_gemini
        v

  Gemini Request:
  {
    "contents": [
      {"role": "user", "parts": [{"text": "Hello"}]}
    ],
    "systemInstruction": {
      "parts": [{"text": "You are helpful."}]
    },
    "generationConfig": {
      "temperature": 0.7,
      "maxOutputTokens": 1024
    }
  }
```

### Response Translation Example (Gemini -> OpenAI)

```
  Gemini Response:
  {
    "candidates": [{
      "content": {
        "parts": [{"text": "Hi there!"}],
        "role": "model"
      },
      "finishReason": "STOP"
    }]
  }

        |  translator (reverse)
        v

  OpenAI Response:
  {
    "choices": [{
      "message": {
        "role": "assistant",
        "content": "Hi there!"
      },
      "finish_reason": "stop"
    }]
  }
```

## Runtime Sequence Flow

```
  POST /v1/chat/completions  (OpenAI format)
  model: "gemini-2.5-pro"    (Gemini provider)

  [1] OpenAIHandler receives request
      |  source_format = "openai"
      v
  [2] Conductor routes to GeminiExecutor
      |  target_format = "gemini"
      v
  [3] GeminiExecutor detects format mismatch
      |  Look up: translator["openai"]["gemini"]
      v
  [4] Translate request: OpenAI -> Gemini native
      |  messages[] -> contents[] + systemInstruction
      |  max_tokens -> maxOutputTokens
      |  temperature, top_p -> generationConfig
      v
  [5] Send Gemini-native request to upstream
      v
  [6] Receive Gemini-native response
      v
  [7] Translate response: Gemini -> OpenAI
      |  candidates[] -> choices[]
      |  finishReason -> finish_reason
      |  content.parts -> message.content
      v
  [8] Return OpenAI-format response to client
```

## Data Flow Diagram

```
  +------------------+     +------------------+     +------------------+
  | Client Request   |     | Request          |     | Provider-Native  |
  | (Format A)       | --> | Translator       | --> | Request          |
  |                  |     | (A -> B)         |     | (Format B)       |
  +------------------+     +------------------+     +--------+---------+
                                                             |
                                                      [Upstream API]
                                                             |
  +------------------+     +------------------+     +--------+---------+
  | Client Response  |     | Response         |     | Provider-Native  |
  | (Format A)       | <-- | Translator       | <-- | Response         |
  |                  |     | (B -> A)         |     | (Format B)       |
  +------------------+     +------------------+     +------------------+
```

## Dependencies

- `github.com/tidwall/gjson` - JSON path querying for field extraction
- `github.com/tidwall/sjson` - JSON path setting for field modification
- `internal/thinking` - Thinking token handling across formats

## Error Handling

- Unknown format combination: Fallback to pass-through (may cause upstream errors)
- Missing required fields after translation: Error returned to client
- Streaming translation errors: Error chunk sent in stream, connection closed
- Unsupported features: Silently dropped or mapped to closest equivalent

## Edge Cases

- **Tool calls**: Different formats for function calling; translators map between them
- **System prompts**: OpenAI uses `system` role message; Gemini uses `systemInstruction`
- **Thinking tokens**: Claude thinking blocks mapped to Gemini thinking config or vice versa
- **Multi-modal content**: Image/file parts translated between format-specific representations
- **Streaming chunks**: Each chunk individually translated to maintain streaming semantics
- **Finish reasons**: Mapped between format-specific constants (STOP/stop, LENGTH/length, etc.)
- **Token counting**: Translated requests may have different token counts than originals
