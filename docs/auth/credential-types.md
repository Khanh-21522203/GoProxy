# Credential Types

## Assumptions

- All credentials are represented uniformly by the `coreauth.Auth` struct regardless of provider
- Credentials are synthesized from two sources: config file (API keys) and auth directory (OAuth tokens)
- The synthesizer merges both sources into a unified auth registry

## Code Files / Modules Referenced

- `pkg/goproxy/auth/types.go` - Auth, QuotaState, ModelState, Error structs
- `pkg/goproxy/auth/status.go` - Status constants
- `internal/watcher/synthesizer/` - ConfigSynthesizer, FileSynthesizer
- `internal/config/config.go` - GeminiKey, ClaudeKey, CodexKey, OpenAICompatibility, VertexCompatKey

## Overview

The credential system uses a **unified `Auth` struct** to represent all forms of authentication across providers. Whether a credential originates from an API key in `config.yaml`, an OAuth token file in the auth directory, or a runtime WebSocket connection, it is normalized into the same structure. This enables uniform selection, execution, quota tracking, and lifecycle management.

## Responsibilities

- Define the canonical credential representation
- Track credential lifecycle state (active, disabled, refreshing, error)
- Store provider-specific metadata (tokens, cookies, project IDs)
- Track per-credential and per-model quota/availability state
- Support cloning for safe concurrent access

## Architecture Role

`Auth` is the **core data model** that flows through the entire system: from synthesis (watcher/config) through selection (conductor) to execution (executor) and back to state recording.

## Component Structure Diagram

```
+=====================================================================+
|                         coreauth.Auth                                |
+=====================================================================+
|                                                                      |
|  Identity:                                                           |
|  +--------------------------------------------------------------+   |
|  | ID        string    Unique identifier (stable across restarts)|   |
|  | Index     string    SHA256-derived stable runtime index       |   |
|  | Provider  string    Provider key: gemini, claude, codex, etc. |   |
|  | Prefix    string    Model namespace (e.g., "teamA")           |   |
|  | FileName  string    Backing auth file path                    |   |
|  | Label     string    Human-readable label for logging          |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Lifecycle:                                                          |
|  +--------------------------------------------------------------+   |
|  | Status       Status    active/disabled/refreshing/error       |   |
|  | StatusMsg    string    Short description of current status    |   |
|  | Disabled     bool      Intentionally disabled by operator     |   |
|  | Unavailable  bool      Transient provider unavailability      |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Configuration:                                                      |
|  +--------------------------------------------------------------+   |
|  | ProxyURL     string              Per-credential proxy override|   |
|  | Attributes   map[string]string   Immutable config metadata    |   |
|  |   api_key, base_url, project_id, auth_kind, prefix,          |   |
|  |   provider_key, compat_name, excluded_models, headers, ...   |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Runtime State:                                                      |
|  +--------------------------------------------------------------+   |
|  | Metadata     map[string]any      Mutable runtime state        |   |
|  |   access_token, refresh_token, email, cookie, session_id, ...|   |
|  | Quota        QuotaState          Quota tracking data          |   |
|  | LastError    *Error              Last failure details         |   |
|  | ModelStates  map[string]*ModelState  Per-model availability   |   |
|  | Runtime      any                 Non-serializable runtime data|   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Timestamps:                                                         |
|  +--------------------------------------------------------------+   |
|  | CreatedAt        time.Time   First registration time          |   |
|  | UpdatedAt        time.Time   Last modification time           |   |
|  | LastRefreshedAt  time.Time   Last successful refresh          |   |
|  | NextRefreshAfter time.Time   Earliest next refresh trigger    |   |
|  | NextRetryAfter   time.Time   Earliest retry time              |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+

+=============================================+
| QuotaState                                   |
+=============================================+
| Exceeded      bool        Recently hit quota |
| Reason        string      Provider message   |
| NextRecoverAt time.Time   Recovery time      |
| BackoffLevel  int         Exponential level  |
+=============================================+

+=============================================+
| ModelState                                   |
+=============================================+
| Status         Status       Model lifecycle  |
| StatusMessage  string       Description      |
| Unavailable    bool         Blocked for retry|
| NextRetryAfter time.Time   Per-model retry   |
| LastError      *Error       Model error      |
| Quota          QuotaState   Model quota      |
| UpdatedAt      time.Time   Last update       |
+=============================================+

+=============================================+
| Status Constants                             |
+=============================================+
| StatusActive      "active"                   |
| StatusDisabled    "disabled"                 |
| StatusRefreshing  "refreshing"               |
| StatusError       "error"                    |
+=============================================+
```

## Control Flow

### Credential Synthesis

```
  Config + Auth Files  --->  Synthesizers  --->  Auth structs

  +--------------------+          +----------------------------+
  | config.yaml        |          | ConfigSynthesizer          |
  | gemini-api-key:    | -------> | For each GeminiKey:        |
  |   - api-key: "AI.."| -------> |   Create Auth{             |
  | claude-api-key:    | -------> |     Provider: "gemini",    |
  |   - api-key: "sk.."| -------> |     Attributes: {api_key}, |
  | codex-api-key:     |          |     auth_kind: "apikey"    |
  |   - api-key: "sk.."| -------> |   }                       |
  | openai-compat:     |          +----------------------------+
  |   - name: "openr." | -------> |
  | vertex-api-key:    |          |
  |   - api-key: "vk.."| -------> |
  +--------------------+          |
                                  v
  +--------------------+          +----------------------------+
  | auth dir files     |          | FileSynthesizer            |
  | gemini_xxx.json    | -------> | For each JSON file:        |
  | claude_yyy.json    | -------> |   Parse file content       |
  | codex_zzz.json     | -------> |   Create Auth{             |
  | vertex_sa.json     | -------> |     Provider: <from file>, |
  +--------------------+          |     Metadata: {tokens},    |
                                  |     auth_kind: "oauth"     |
                                  |   }                        |
                                  +----------------------------+
                                            |
                                            v
                                  +----------------------------+
                                  | Combined Auth list         |
                                  | (passed to coreManager)    |
                                  +----------------------------+
```

### Auth ID Generation

```
  StableIDGenerator
    |
    +-- For file-based auths:
    |     seed = "file:" + relative_path
    |     ID = SHA256(seed)[:16]  (hex encoded)
    |
    +-- For API key auths:
    |     seed = "api_key:" + api_key_value
    |     ID = SHA256(seed)[:16]
    |
    +-- For runtime auths (WebSocket):
          ID = channel_id (e.g., "wsruntime-abc123")
```

## Data Flow Diagram

```
  Sources:                    Synthesis:              Registration:

  +------------+
  | config.yaml| --+
  | (API keys) |   |     +------------------+     +------------------+
  +------------+   +---> | ConfigSynthesizer| --> |                  |
                   |     +------------------+     |  coreauth.Manager|
  +------------+   |                              |  .Register()     |
  | auth dir   | --+     +------------------+     |  .Update()       |
  | (JSON files)|  +---> | FileSynthesizer  | --> |                  |
  +------------+         +------------------+     +--------+---------+
                                                           |
  +------------+                                           v
  | WebSocket  | ------> emitAuthUpdate(Add) -----------> |
  | (runtime)  |                                           |
  +------------+                                           v
                                                  +------------------+
                                                  | In-memory auths  |
                                                  | map[id]*Auth     |
                                                  +------------------+
```

## Config-Based Credential Types

### GeminiKey
```
  Auth{
    Provider:   "gemini",
    Attributes: {
      "api_key":   "AIzaSy...",
      "base_url":  "https://generativelanguage.googleapis.com",
      "auth_kind": "apikey",
      "prefix":    "test",       // optional
      "headers":   "json:{...}", // optional custom headers
      "proxy_url": "socks5://...",// optional per-key proxy
    },
  }
```

### ClaudeKey
```
  Auth{
    Provider:   "claude",
    Attributes: {
      "api_key":   "sk-ant-...",
      "base_url":  "https://api.anthropic.com",
      "auth_kind": "apikey",
      "cloak_mode":       "auto",    // optional cloaking
      "cloak_strict_mode":"false",
      "cache_user_id":    "true",
    },
  }
```

### CodexKey
```
  Auth{
    Provider:   "codex",
    Attributes: {
      "api_key":   "sk-...",
      "base_url":  "https://api.openai.com",
      "auth_kind": "apikey",
    },
  }
```

### OpenAICompatibility
```
  Auth{
    Provider:   "openai-compatibility",
    Attributes: {
      "api_key":      "sk-or-v1-...",
      "base_url":     "https://openrouter.ai/api/v1",
      "auth_kind":    "apikey",
      "compat_name":  "openrouter",
      "provider_key": "openrouter",
    },
  }
```

### VertexCompatKey
```
  Auth{
    Provider:   "vertex",
    Attributes: {
      "api_key":   "vk-123...",
      "base_url":  "https://example.com/api",
      "auth_kind": "apikey",
    },
  }
```

## File-Based Credential Types (OAuth)

### Gemini OAuth
```
  Auth{
    Provider: "gemini-cli",
    Metadata: {
      "access_token":  "ya29...",
      "refresh_token": "1//0...",
      "email":         "user@gmail.com",
      "project_id":    "my-project",
    },
  }
```

### Claude OAuth
```
  Auth{
    Provider: "claude",
    Metadata: {
      "session_key": "sk-ant-sid01-...",
      "email":       "user@example.com",
    },
  }
```

### Vertex Service Account
```
  Auth{
    Provider: "vertex",
    Metadata: {
      "service_account_json": "{...}",
      "project_id":          "my-gcp-project",
    },
  }
```

## Dependencies

- `internal/auth` - TokenStorage interface for persistence
- `internal/watcher/synthesizer` - Config and file synthesizers
- `internal/config` - Configuration key types

## Error Handling

- Invalid auth files are logged and skipped during synthesis
- Missing required fields (API key, provider) result in synthesis errors
- Clone() is used extensively to prevent data races on concurrent access

## Edge Cases

- **Duplicate auth IDs**: Last-write-wins in the auths map
- **Auth file renamed**: Treated as delete + add (new ID generated)
- **Empty API key**: Skipped during synthesis
- **Auth with no models**: Registered but never selected (no model match)
- **Runtime auth (WebSocket)**: Has `runtime_only: true` attribute, not persisted
