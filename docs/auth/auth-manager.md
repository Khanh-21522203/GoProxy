# Auth Manager (Conductor)

## Assumptions

- The Manager (conductor) is the single point of request execution for all providers
- Credential selection and retry logic are centralized in the conductor
- Auto-refresh runs every 15 minutes with max 16 concurrent refresh goroutines

## Code Files / Modules Referenced

- `pkg/goproxy/auth/conductor.go` - Manager struct, Execute(), ExecuteStream(), Register(), Update(), Refresh()
- `pkg/goproxy/auth/types.go` - Auth, QuotaState, ModelState, Result
- `pkg/goproxy/auth/selector.go` - RoundRobinSelector, FillFirstSelector
- `pkg/goproxy/auth/status.go` - Status constants (Active, Disabled, etc.)
- `pkg/goproxy/auth/store.go` - Store interface
- `pkg/goproxy/auth/persist_policy.go` - Persistence skip context
- `pkg/goproxy/auth/oauth_model_alias.go` - OAuth model alias resolution

## Overview

The Auth Manager (internally called "conductor") is the **central orchestrator** for all AI provider interactions. It manages the full lifecycle of credentials (registration, selection, execution, retry, refresh, cooldown) and routes requests to the appropriate `ProviderExecutor` based on model name resolution.

## Responsibilities

- Register and update auth credentials from config and file watchers
- Resolve model names through aliases, prefixes, and provider mappings
- Select credentials using configurable strategies (round-robin, fill-first)
- Execute requests via provider-specific executors
- Handle retries with credential rotation on failure
- Track quota state with exponential backoff cooldown
- Auto-refresh expiring credentials on a 15-minute cycle
- Persist auth state changes to the backing store
- Apply payload rules (default, override, filter) to requests

## Architecture Role

The conductor is the **execution engine** of the proxy. It sits between the HTTP handlers and the provider executors, managing the full request lifecycle including credential selection, protocol translation triggers, and failure recovery.

## Component Structure Diagram

```
+=====================================================================+
|                    coreauth.Manager (Conductor)                      |
+=====================================================================+
|                                                                      |
|  +--------------------+                                              |
|  | Fields:            |                                              |
|  |   store     Store  |  Persistence backend (file/git/pg/s3)       |
|  |   executors map    |  provider -> ProviderExecutor                |
|  |   selector  Select.|  RoundRobin or FillFirst                    |
|  |   hook      Hook   |  Lifecycle event callbacks                   |
|  |   auths     map    |  id -> *Auth (in-memory registry)           |
|  +--------------------+                                              |
|                                                                      |
|  Atomic fields:                                                      |
|  +--------------------+                                              |
|  | requestRetry       |  Max retry count per request                 |
|  | maxRetryCredentials|  Max different credentials to try            |
|  | maxRetryInterval   |  Max wait for cooled-down credential         |
|  | oauthModelAlias    |  channel -> {alias -> upstream}              |
|  | apiKeyModelAlias   |  authID -> {alias -> upstream}               |
|  | providerOffsets    |  model -> rotation index                     |
|  +--------------------+                                              |
|                                                                      |
|  +--------------------+                                              |
|  | config       *Config  Runtime configuration reference             |
|  | rtProvider   *RTP     Per-auth HTTP transport provider            |
|  | refreshCancel func    Auto-refresh cancellation                   |
|  +--------------------+                                              |
|                                                                      |
|  Interfaces:                                                         |
|  +--------------------------------------------------------------+   |
|  | ProviderExecutor:                                             |   |
|  |   Identifier() string                                        |   |
|  |   Execute(ctx, auth, req, opts) (Response, error)            |   |
|  |   ExecuteStream(ctx, auth, req, opts) (*StreamResult, error) |   |
|  |   Refresh(ctx, auth) (*Auth, error)                          |   |
|  |   CountTokens(ctx, auth, req, opts) (Response, error)        |   |
|  |   HttpRequest(ctx, auth, *http.Request) (*http.Response, err)|   |
|  +--------------------------------------------------------------+   |
|  | Selector:                                                     |   |
|  |   Pick(ctx, provider, model, opts, auths) (*Auth, error)     |   |
|  +--------------------------------------------------------------+   |
|  | Hook:                                                         |   |
|  |   OnAuthRegistered(ctx, auth)                                 |   |
|  |   OnAuthUpdated(ctx, auth)                                    |   |
|  |   OnResult(ctx, result)                                       |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### Request Execution

```
  Manager.Execute(ctx, provider, model, req, opts)
    |
    +-- [1] Resolve model alias
    |        Check oauthModelAlias / apiKeyModelAlias
    |        Map client alias -> upstream model name
    |
    +-- [2] Resolve provider from model
    |        Check GlobalModelRegistry for model -> provider mapping
    |        Handle prefix routing (e.g., "teamA/gemini-2.5-pro")
    |
    +-- [3] Filter auths by provider + model
    |        Exclude disabled auths
    |        Exclude unavailable auths (unless past retry time)
    |        Exclude quota-exceeded auths (unless past recovery time)
    |
    +-- [4] Select auth via Selector.Pick()
    |        RoundRobin: rotate through available auths
    |        FillFirst: prefer first available auth
    |
    +-- [5] Apply payload rules
    |        Default rules: set if missing
    |        Override rules: always set
    |        Filter rules: remove specified paths
    |
    +-- [6] Look up executor for provider
    |        executors[provider]
    |
    +-- [7] Execute request
    |        executor.Execute(ctx, auth, req, opts)
    |        or executor.ExecuteStream(ctx, auth, req, opts)
    |
    +-- [8] Record result
    |        Manager.RecordResult(ctx, Result{...})
    |          |
    |          +-- [success] Clear quota state, update timestamps
    |          +-- [failure] Check if retryable
    |                |
    |                +-- [quota exceeded] Apply cooldown backoff
    |                +-- [retryable HTTP status] Retry with new credential
    |                +-- [non-retryable] Return error to caller
    |
    +-- [9] Retry loop (if applicable)
    |        Repeat steps 3-8 with different credential
    |        Max retries: requestRetry (default: 3)
    |        Max credentials: maxRetryCredentials
    |
    +-- [10] Return response or final error
```

### Auto-Refresh Cycle

```
  Manager.StartAutoRefresh(ctx, interval=15min)
    |
    +-- goroutine: ticker loop
          |
          +-- Every 15 minutes:
          |     |
          |     +-- Scan all registered auths
          |     +-- For each auth:
          |     |     +-- Check if refresh needed:
          |     |     |     now > auth.NextRefreshAfter
          |     |     |     OR RefreshEvaluator.ShouldRefresh()
          |     |     |
          |     |     +-- [needs refresh]
          |     |           Submit to semaphore (max 16 concurrent)
          |     |           executor.Refresh(ctx, auth)
          |     |             |
          |     |             +-- [success] Update auth, set NextRefreshAfter
          |     |             +-- [failure] Set NextRefreshAfter = now + 5min
          |     |
          |     +-- Wait for all refreshes to complete
          |
          +-- [ctx.Done()] -> return
```

## Runtime Sequence Flow

```
  POST /v1/chat/completions  model="gemini-2.5-pro"

  Time --->

  [Handler] ---> Manager.Execute("", "gemini-2.5-pro", req, opts)
    |
    |  [1] Resolve alias: "gemini-2.5-pro" -> "gemini-2.5-pro" (no alias)
    |  [2] Resolve provider: model registry -> "gemini"
    |  [3] Filter auths: 3 gemini auths available
    |  [4] Pick: RoundRobin -> auth #2 (index rotation)
    |  [5] Payload: apply default thinkingBudget=32768
    |  [6] Executor: geminiExecutor
    |  [7] Execute: POST to googleapis.com
    |
    |  --- upstream returns 429 (quota exceeded) ---
    |
    |  [8] Record: quota exceeded, apply cooldown to auth #2
    |  [9] Retry: pick auth #3, execute again
    |
    |  --- upstream returns 200 ---
    |
    |  [8] Record: success, clear quota state for auth #3
    |  [10] Return response
    |
    v
  [Handler] <--- Response
```

## Data Flow Diagram

```
  +---------------+     +------------------+     +------------------+
  | HTTP Handler  | --> | Manager.Execute  | --> | Selector.Pick    |
  | (model, req)  |     | (resolve, route) |     | (choose auth)    |
  +---------------+     +--------+---------+     +--------+---------+
                                 |                         |
                                 v                         v
                        +------------------+     +------------------+
                        | PayloadRules     |     | Auth credential  |
                        | (modify request) |     | (tokens, keys)   |
                        +--------+---------+     +--------+---------+
                                 |                         |
                                 v                         v
                        +------------------------------------------+
                        | ProviderExecutor.Execute()                |
                        | (build HTTP req, send, parse response)    |
                        +------------------------------------------+
                                 |
                                 v
                        +------------------+
                        | Result           |
                        | (success/error)  |
                        +------------------+
                                 |
                   +-------------+-------------+
                   |                           |
                   v                           v
          +----------------+         +------------------+
          | Update auth    |         | Retry with       |
          | quota state    |         | different auth   |
          +----------------+         +------------------+
```

## Dependencies

- `pkg/goproxy/executor` - Request/Response types
- `internal/config` - Configuration for payload rules
- `internal/registry` - Model definitions and lookup
- `internal/thinking` - Thinking token handling
- `internal/util` - Utility functions

## Error Handling

- **No available credentials**: Returns `ErrNoAuth` error
- **All credentials exhausted**: Returns last error after max retries
- **Quota exceeded**: Applies exponential backoff (1s base, 30min max)
- **Refresh failure**: Sets NextRefreshAfter = now + 5min, logs error
- **Executor not found**: Returns error indicating missing provider
- **Model not found**: Returns error with hint about available models

## Transactions

Auth state updates are persisted to the backing store after each modification (unless `WithSkipPersist` context is set). The watcher-driven update path uses `WithSkipPersist` to avoid redundant writes since the source of truth is the file system.

## Async / Background Behavior

| Goroutine | Purpose | Concurrency Limit |
|---|---|---|
| Auto-refresh ticker | Refresh expiring credentials | 16 concurrent |
| Dispatch loop | Process auth updates from watcher | 1 (serialized batches) |

## Edge Cases

- **Model served by multiple providers**: Provider rotation via `providerOffsets` map
- **Prefix routing**: Model "teamA/gemini-2.5-pro" routes to auth with prefix "teamA"
- **Disabled auth mid-request**: Checked at selection time, skipped
- **Quota cooldown disabled globally**: `disable-cooling: true` in config
- **Per-auth cooldown override**: Auth attributes can override global cooldown
- **API key model aliases**: Per-credential alias resolution before global
