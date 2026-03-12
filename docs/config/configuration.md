# Configuration System

## Assumptions

- Configuration is loaded from `config.yaml` (or path specified via `--config` flag)
- Environment variables from `.env` file are loaded before config parsing
- Remote token stores may override the local config file as the source of truth

## Code Files / Modules Referenced

- `internal/config/config.go` - Config struct, sub-structs, parsing
- `config.example.yaml` - Full configuration reference
- `.env.example` - Environment variable examples
- `cmd/goproxy/main.go` - Config loading and flag parsing
- `sdk/config/` - SDK-level config wrapper

## Overview

The configuration system uses a **layered approach**: CLI flags, environment variables, and a YAML configuration file. The `config.yaml` file is the primary configuration source, defining server settings, authentication credentials, provider configurations, routing strategies, and operational parameters. The configuration is loaded at startup and can be hot-reloaded at runtime via the file watcher.

## Responsibilities

- Define all configurable aspects of the system in a typed struct hierarchy
- Parse YAML configuration files with defaults
- Load environment variables for token store selection
- Provide runtime access to configuration via thread-safe references
- Support hot-reload when the config file changes

## Architecture Role

The configuration system is the **foundational layer** that all other components depend on. It is injected at build time via the Builder and propagated to the server, conductor, executors, and watcher.

## Component Structure Diagram

```
+=====================================================================+
|                    Configuration Hierarchy                            |
+=====================================================================+
|                                                                      |
|  config.Config (top-level)                                           |
|  +--------------------------------------------------------------+   |
|  | Server:                                                       |   |
|  |   Host           string    Bind address (default: "")        |   |
|  |   Port           int       Listen port (default: 8080)       |   |
|  |   Debug          bool      Verbose logging                   |   |
|  |   CommercialMode bool      Disable request logging           |   |
|  +--------------------------------------------------------------+   |
|  | TLS:                                                          |   |
|  |   Enable         bool      HTTPS mode                        |   |
|  |   Cert           string    Certificate file path             |   |
|  |   Key            string    Private key file path             |   |
|  +--------------------------------------------------------------+   |
|  | RemoteManagement:                                             |   |
|  |   AllowRemote    bool      Allow non-localhost mgmt          |   |
|  |   SecretKey      string    Mgmt auth key (bcrypt hashed)     |   |
|  |   DisablePanel   bool      Skip management HTML              |   |
|  |   PanelGitHubRepo string   Custom panel source               |   |
|  +--------------------------------------------------------------+   |
|  | Authentication:                                               |   |
|  |   AuthDir        string    Auth file directory                |   |
|  |   APIKeys        []string  Proxy API keys                    |   |
|  +--------------------------------------------------------------+   |
|  | Provider Keys:                                                |   |
|  |   GeminiKey      []GeminiKey    Gemini API keys              |   |
|  |   ClaudeKey      []ClaudeKey    Claude API keys              |   |
|  |   CodexKey       []CodexKey     Codex/OpenAI API keys        |   |
|  |   VertexCompatKey []VertexKey   Vertex AI API keys           |   |
|  |   OpenAICompat   []OpenAICompat OpenAI-compat providers      |   |
|  +--------------------------------------------------------------+   |
|  | Operational:                                                  |   |
|  |   ProxyURL       string    Global HTTP/SOCKS proxy           |   |
|  |   RequestRetry   int       Max retries per request           |   |
|  |   MaxRetryInterval int     Max cooldown wait (seconds)       |   |
|  |   MaxRetryCredentials int  Max different creds to try        |   |
|  |   ForceModelPrefix bool   Always apply model prefixes        |   |
|  +--------------------------------------------------------------+   |
|  | Logging:                                                      |   |
|  |   LoggingToFile  bool      Write logs to file                |   |
|  |   LogsMaxTotalSizeMB int   Log rotation size limit           |   |
|  |   ErrorLogsMaxFiles int    Error log retention count         |   |
|  |   RequestLog     RequestLogConfig  Request logging settings  |   |
|  +--------------------------------------------------------------+   |
|  | Quota:                                                        |   |
|  |   SwitchProject  bool      Switch project on quota exceed    |   |
|  |   SwitchPreviewModel bool  Fallback to preview model         |   |
|  +--------------------------------------------------------------+   |
|  | Routing:                                                      |   |
|  |   Strategy       string    "round-robin" or "fill-first"     |   |
|  +--------------------------------------------------------------+   |
|  | WebSocket:                                                    |   |
|  |   WebsocketAuth  bool      Require auth for WS endpoint      |   |
|  +--------------------------------------------------------------+   |
|  | OAuth:                                                        |   |
|  |   OAuthModelAlias []OAuthModelAlias  Model renaming rules    |   |
|  |   OAuthExcludedModels map   Per-provider excluded models     |   |
|  +--------------------------------------------------------------+   |
|  | Bridge:                                                      |   |
|  |   UpstreamURL    string    Bridge upstream URL                  |   |
|  |   UpstreamAPIKey string    Bridge upstream API key              |   |
|  |   ModelMappings  map       Bridge model routing                 |   |
|  |   ForceModelMappings bool  Always use mappings               |   |
|  |   RestrictToLocalhost bool Localhost-only management         |   |
|  +--------------------------------------------------------------+   |
|  | Payload:                                                      |   |
|  |   PayloadConfig  PayloadConfig  Request modification rules   |   |
|  |     Default      map       Set if missing                    |   |
|  |     Override     map       Always set                        |   |
|  |     Filter       []string  Remove paths                      |   |
|  +--------------------------------------------------------------+   |
|  | SDK:                                                          |   |
|  |   SDKConfig      sdkconfig.Config  SDK-level settings        |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### Config Loading at Startup

```
  main()
    |
    +-- [1] godotenv.Load(".env")
    |        Load environment variables
    |
    +-- [2] Parse CLI flags:
    |        --config <path>  (default: "config.yaml")
    |        --port <port>
    |        --host <host>
    |        --login, --claude-login, etc.
    |
    +-- [3] Detect token store from env:
    |        TOKEN_STORE_POSTGRES_URL -> PostgresStore
    |        TOKEN_STORE_OBJECT_*     -> ObjectStore
    |        TOKEN_STORE_GIT_URL      -> GitStore
    |        (none)                   -> FileStore (default)
    |
    +-- [4] config.LoadConfigOptional(configPath)
    |        Parse YAML file into Config struct
    |        Apply defaults for missing fields
    |
    +-- [5] Override config from flags:
    |        config.Port = flagPort (if set)
    |        config.Host = flagHost (if set)
    |
    +-- [6] config.SetupLogging(cfg)
    |        Configure logrus based on config
    |
    +-- [7] Pass cfg to Builder
```

### Config Hot-Reload

```
  File watcher detects config.yaml change
    |
    v
  reloadCallback(newCfg)
    |
    +-- [1] Parse new YAML file
    +-- [2] Compare routing strategy
    |        If changed: update conductor selector
    |
    +-- [3] Apply retry config
    +-- [4] Apply pprof config
    +-- [5] Reload API key clients
    +-- [6] Update server config
    +-- [7] Swap config reference (mutex-protected)
    +-- [8] Update conductor config + OAuth aliases
    +-- [9] Rebind all executors (fresh instances with new config)
```

## Data Flow Diagram

```
  +------------+     +------------+     +-----------------+
  | .env file  | --> | OS environ | --> | main() flag     |
  +------------+     +------------+     | parsing         |
                                        +--------+--------+
                                                 |
  +------------+     +------------+              v
  | config.yaml| --> | YAML parser| --> +-----------------+
  +------------+     +------------+     | config.Config   |
                                        +--------+--------+
                                                 |
                     +---------------------------+---------------------------+
                     |              |              |              |           |
                     v              v              v              v           v
              +-----------+  +----------+  +-----------+  +----------+  +--------+
              | Builder   |  | Server   |  | Conductor |  | Watcher  |  | Executor|
              | .WithCfg()|  | .cfg     |  | .config   |  | .SetCfg()|  | .cfg    |
              +-----------+  +----------+  +-----------+  +----------+  +--------+
```

## Provider Key Sub-Structures

### GeminiKey
```yaml
gemini-api-key:
  - api-key: "AIzaSy..."
    base-url: "https://generativelanguage.googleapis.com"  # optional
    prefix: "team-a"                                        # optional
    proxy-url: "socks5://proxy:1080"                        # optional
    headers:                                                # optional
      x-custom: "value"
    models:                                                 # optional, restrict models
      - "gemini-2.5-pro"
      - "gemini-2.5-flash"
    excluded-models:                                        # optional
      - "gemini-1.0-pro"
    model-alias:                                            # optional
      "my-pro": "gemini-2.5-pro"
    disable-cooling: false                                  # optional
```

### ClaudeKey
```yaml
claude-api-key:
  - api-key: "sk-ant-..."
    base-url: "https://api.anthropic.com"                  # optional
    cloak-mode: "auto"                                     # auto/on/off
    cloak-strict-mode: false
    cache-user-id: true
    models: [...]                                          # optional
    excluded-models: [...]                                 # optional
```

### OpenAICompatibility
```yaml
openai-compatibility:
  - name: "openrouter"
    api-key: "sk-or-v1-..."
    base-url: "https://openrouter.ai/api/v1"
    prefix: ""
    proxy-url: ""
    models:
      - name: "anthropic/claude-3.5-sonnet"
        alias: "or-claude-3.5-sonnet"
```

## Dependencies

- `gopkg.in/yaml.v3` - YAML parsing (inferred)
- `github.com/joho/godotenv` - .env file loading
- `internal/config` - Config struct definitions
- `sdk/config` - SDK-level config wrapper

## Error Handling

- Missing config file: `LoadConfigOptional` returns nil config (cloud deploy mode)
- Invalid YAML: Parse error returned, server does not start
- Missing required fields: Defaults applied where possible
- Hot-reload parse error: Logged, old config retained

## Edge Cases

- **No config file**: System waits for cloud deploy configuration or uses defaults
- **Empty API keys list**: Server starts but rejects all API requests (no valid key)
- **Config file permissions**: Must be readable by the process user
- **Concurrent reload**: Mutex-protected config swap prevents data races
- **Environment variable precedence**: Store selection from env overrides any config
- **BCrypt secret key**: Plaintext secret auto-converted to bcrypt hash on first use
