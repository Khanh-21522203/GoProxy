# OAuth Login Flows

## Assumptions

- CLI-based login flows open a browser for user authentication (unless `--no-browser`)
- Management API login flows use file-based state polling instead of direct callback servers
- Each provider has its own OAuth implementation with provider-specific endpoints

## Code Files / Modules Referenced

- `internal/cmd/login.go` - `DoLogin()` (Gemini/Google OAuth)
- `internal/cmd/anthropic_login.go` - `DoClaudeLogin()`
- `internal/cmd/openai_login.go` - `DoCodexLogin()`
- `internal/cmd/openai_device_login.go` - `DoCodexDeviceLogin()`
- `internal/cmd/antigravity_login.go` - `DoAntigravityLogin()`
- `internal/cmd/qwen_login.go` - `DoQwenLogin()`
- `internal/cmd/iflow_login.go` - `DoIFlowLogin()`
- `internal/cmd/iflow_cookie.go` - `DoIFlowCookieAuth()`
- `internal/cmd/kimi_login.go` - `DoKimiLogin()`
- `internal/cmd/vertex_import.go` - `DoVertexImport()`
- `internal/cmd/auth_manager.go` - Shared auth manager utilities
- `internal/auth/` - Provider-specific auth implementations
- `internal/api/server.go` - OAuth callback endpoints

## Overview

GoProxy supports multiple OAuth login flows for authenticating with AI service providers. These flows can be triggered via CLI flags (e.g., `--login`, `--claude-login`) or through the Management API. Each provider implements its own OAuth flow variant (authorization code, device code, cookie-based), but all persist the resulting credentials as JSON files in the auth directory.

## Responsibilities

- Initiate OAuth authorization flows for each supported provider
- Handle OAuth callback redirects (browser-based flows)
- Exchange authorization codes for access/refresh tokens
- Persist authenticated credentials to the auth directory
- Support both CLI and Management API login interfaces

## Architecture Role

OAuth login flows are **one-time setup operations** that produce auth files consumed by the watcher/synthesizer during normal server operation. They run as separate command modes (not during proxy serving).

## Component Structure Diagram

```
+=====================================================================+
|                    OAuth Login Flow Architecture                     |
+=====================================================================+
|                                                                      |
|  CLI Mode:                                                           |
|  +-------------------+     +-------------------+                     |
|  | --login           | --> | DoLogin()         | --> Google OAuth     |
|  | --claude-login    | --> | DoClaudeLogin()   | --> Anthropic OAuth  |
|  | --codex-login     | --> | DoCodexLogin()    | --> OpenAI OAuth     |
|  | --codex-device    | --> | DoCodexDevice()   | --> OpenAI Device    |
|  | --antigravity     | --> | DoAntigravity()   | --> Antigravity OAuth|
|  | --qwen-login      | --> | DoQwenLogin()     | --> Qwen OAuth       |
|  | --iflow-login     | --> | DoIFlowLogin()    | --> iFlow OAuth      |
|  | --iflow-cookie    | --> | DoIFlowCookie()   | --> iFlow Cookie     |
|  | --kimi-login      | --> | DoKimiLogin()     | --> Kimi OAuth       |
|  | --vertex-import   | --> | DoVertexImport()  | --> Vertex SA Import |
|  +-------------------+     +-------------------+                     |
|                                    |                                 |
|                                    v                                 |
|                            +-------------------+                     |
|                            | auth directory    |                     |
|                            | (~/.goproxy)|                     |
|                            | xxx_token.json    |                     |
|                            +-------------------+                     |
|                                                                      |
|  Management API Mode:                                                |
|  +-------------------+     +-------------------+                     |
|  | GET /anthropic-   | --> | Generate auth URL | --> Return to UI    |
|  |   auth-url        |     | + state parameter |                     |
|  +-------------------+     +-------------------+                     |
|           |                                                          |
|           v                                                          |
|  +-------------------+     +-------------------+                     |
|  | Browser redirect  | --> | /anthropic/callback| --> Write state file|
|  | (user authorizes) |     | (on proxy server)  |                    |
|  +-------------------+     +-------------------+                     |
|           |                                                          |
|           v                                                          |
|  +-------------------+     +-------------------+                     |
|  | GET /get-auth-    | --> | Poll state file   | --> Exchange tokens |
|  |   status?state=xx |     | Complete auth flow |     Persist file   |
|  +-------------------+     +-------------------+                     |
+=====================================================================+
```

## Control Flow

### CLI Login Flow (Google/Gemini)

```
  DoLogin(cfg, projectID, options)
    |
    +-- [1] Resolve auth directory
    +-- [2] Check for existing token file
    |
    +-- [3] Generate OAuth state + code verifier (PKCE)
    +-- [4] Build authorization URL:
    |        https://accounts.google.com/o/oauth2/v2/auth
    |        ?client_id=xxx&scope=xxx&redirect_uri=xxx
    |        &state=xxx&code_challenge=xxx
    |
    +-- [5] Start local HTTP callback server (if not using proxy port)
    |        OR use proxy server callback endpoint
    |
    +-- [6] Open browser to authorization URL
    |        (skip if --no-browser, print URL instead)
    |
    +-- [7] Wait for callback with authorization code
    |        Poll callback file OR listen on local server
    |
    +-- [8] Exchange code for tokens:
    |        POST https://oauth2.googleapis.com/token
    |        {code, redirect_uri, client_id, code_verifier, grant_type}
    |
    +-- [9] Persist token to auth directory:
    |        ~/.goproxy/gemini_<hash>.json
    |        {access_token, refresh_token, email, project_id, ...}
    |
    +-- [10] Log success, exit
```

### Management API Login Flow (Anthropic/Claude)

```
  Management UI                Proxy Server                  Anthropic
       |                           |                            |
       | GET /anthropic-auth-url   |                            |
       |-------------------------->|                            |
       |                           | Generate state + URL       |
       |<--------------------------|                            |
       | {url: "https://...",      |                            |
       |  state: "abc123"}         |                            |
       |                           |                            |
       | Open URL in browser       |                            |
       |-------------------------------------------------------->
       |                           |                            |
       |                           |     User authorizes        |
       |                           |                            |
       |                           | GET /anthropic/callback    |
       |                           |  ?code=xxx&state=abc123    |
       |                           |<---------------------------|
       |                           |                            |
       |                           | Write callback file:       |
       |                           | auth_dir/pending/          |
       |                           |   anthropic_abc123.json    |
       |                           |                            |
       | GET /get-auth-status      |                            |
       |   ?state=abc123           |                            |
       |-------------------------->|                            |
       |                           | Read callback file         |
       |                           | Exchange code for tokens   |
       |                           | Persist auth file          |
       |                           | Delete callback file       |
       |<--------------------------|                            |
       | {status: "success",       |                            |
       |  auth_id: "xxx"}          |                            |
```

### Device Code Flow (Codex)

```
  DoCodexDeviceLogin(cfg, options)
    |
    +-- [1] Request device code:
    |        POST https://auth0.openai.com/oauth/device/code
    |        {client_id, scope, audience}
    |
    +-- [2] Receive:
    |        {device_code, user_code, verification_uri, interval}
    |
    +-- [3] Display user_code and verification_uri
    |        (open browser if allowed)
    |
    +-- [4] Poll for token:
    |        POST https://auth0.openai.com/oauth/token
    |        {grant_type: "device_code", device_code, client_id}
    |        Repeat every {interval} seconds
    |
    +-- [5] Receive tokens on success
    |
    +-- [6] Persist to auth directory
```

## Runtime Sequence Flow

```
  CLI: ./goproxy --claude-login

  [1] Parse flags -> claudeLogin = true
  [2] Load config
  [3] cmd.DoClaudeLogin(cfg, options)
  [4]   |
  [5]   +-- auth.NewClaudeAuthenticator()
  [6]   +-- Generate OAuth URL for Anthropic
  [7]   +-- Start callback listener
  [8]   +-- Open browser (or print URL)
  [9]   +-- Wait for callback...
  [10]  +-- [User authorizes in browser]
  [11]  +-- Receive code via callback
  [12]  +-- Exchange code for session key
  [13]  +-- Write ~/.goproxy/claude_xxx.json
  [14]  +-- Log: "Claude login successful"
  [15] Exit
```

## Data Flow Diagram

```
  +-------------------+     +-------------------+     +-------------------+
  | User (browser)    | --> | OAuth Provider    | --> | Callback Endpoint |
  | Authorize access  |     | (Google/Anthropic |     | /xxx/callback     |
  +-------------------+     |  /OpenAI/etc.)    |     | ?code=x&state=y   |
                            +-------------------+     +---------+---------+
                                                                |
                                                                v
                                                      +-------------------+
                                                      | Token Exchange    |
                                                      | POST /token       |
                                                      | {code, verifier}  |
                                                      +---------+---------+
                                                                |
                                                                v
                                                      +-------------------+
                                                      | Auth File         |
                                                      | (JSON persisted   |
                                                      |  to auth dir)     |
                                                      +-------------------+
                                                                |
                                                                v
                                                      +-------------------+
                                                      | File Watcher      |
                                                      | Detects new file  |
                                                      | -> AuthUpdate(Add)|
                                                      +-------------------+
```

## Dependencies

- `internal/auth/gemini` - Google OAuth implementation
- `internal/auth/claude` - Anthropic OAuth implementation
- `internal/auth/codex` - OpenAI OAuth + device code
- `internal/auth/antigravity` - Antigravity OAuth
- `internal/auth/qwen` - Qwen OAuth
- `internal/auth/iflow` - iFlow OAuth + cookie
- `internal/auth/kimi` - Kimi OAuth
- `internal/auth/vertex` - Vertex SA import
- `sdk/auth` - Token store and authenticator interfaces
- `internal/browser` - Browser open utility
- `golang.org/x/oauth2` - OAuth2 library

## Error Handling

- Browser fails to open: URL printed to console for manual navigation
- Callback timeout: Login aborted with error message
- Token exchange failure: Error logged with provider-specific details
- Existing token file: May prompt to overwrite or skip
- Network errors: Logged with retry suggestion

## Security Considerations

- PKCE (Proof Key for Code Exchange) used where supported
- State parameter validated on callbacks to prevent CSRF
- Tokens stored with filesystem permissions (user-only read/write)
- Callback servers bind to localhost only
- Device code flow avoids redirect-based attacks

## Configuration

| CLI Flag | Provider | Flow Type |
|---|---|---|
| `--login` | Google/Gemini | Authorization code + PKCE |
| `--claude-login` | Anthropic | Authorization code |
| `--codex-login` | OpenAI | Authorization code |
| `--codex-device-login` | OpenAI | Device code |
| `--antigravity-login` | Antigravity | Authorization code |
| `--qwen-login` | Qwen | Authorization code |
| `--iflow-login` | iFlow | Authorization code |
| `--iflow-cookie` | iFlow | Cookie-based |
| `--kimi-login` | Kimi | Authorization code |
| `--vertex-import` | Vertex AI | Service account JSON import |

| Option | Description |
|---|---|
| `--no-browser` | Don't open browser automatically |
| `--oauth-callback-port` | Override callback port |
| `--project_id` | Gemini project ID |

## Edge Cases

- **Multiple logins for same provider**: Creates separate auth files with different IDs
- **Login while server running**: Auth file detected by watcher, credential hot-loaded
- **Callback port conflict**: Fallback to proxy server callback endpoint
- **Expired refresh token**: Re-login required (auto-refresh cannot recover)
- **iFlow cookie auth**: Bypasses OAuth entirely, uses browser cookie extraction
- **Vertex import**: Not OAuth; imports a GCP service account JSON key file
