# Retry and Quota Management

## Assumptions

- Retry logic is centralized in the conductor (auth manager), not in individual executors
- Quota tracking is per-credential and per-model, with exponential backoff cooldown
- Configuration hot-reload updates retry parameters without server restart

## Code Files / Modules Referenced

- `pkg/goproxy/auth/conductor.go` - Execute() retry loop, RecordResult(), quota cooldown logic
- `pkg/goproxy/auth/types.go` - QuotaState, ModelState structs
- `pkg/goproxy/auth/selector.go` - Selector.Pick() filters cooled-down credentials
- `internal/config/config.go` - RequestRetry, MaxRetryInterval, MaxRetryCredentials
- `pkg/goproxy/service.go` - applyRetryConfig()

## Overview

The retry and quota management system provides **resilient request execution** by automatically retrying failed requests with different credentials and tracking provider-imposed rate limits. When a credential hits a quota limit (HTTP 429), it enters a cooldown period with exponential backoff. The conductor rotates through available credentials on each retry, maximizing throughput across the credential pool.

## Responsibilities

- Retry failed requests with credential rotation
- Track per-credential quota state (exceeded, recovery time, backoff level)
- Track per-model availability state within each credential
- Apply exponential backoff for quota-exceeded credentials
- Filter cooled-down credentials during selection
- Support configurable retry count, max credentials, and max wait time

## Architecture Role

Retry and quota management is embedded within the **conductor's execution pipeline**. It is not a separate component but a core behavior of the `Manager.Execute()` and `Manager.RecordResult()` methods.

## Component Structure Diagram

```
+=====================================================================+
|                 Retry and Quota Management                           |
+=====================================================================+
|                                                                      |
|  Conductor Retry Parameters (atomic fields):                         |
|  +--------------------------------------------------------------+   |
|  | requestRetry        int    Max retries per request (default 3)|   |
|  | maxRetryCredentials  int    Max different creds to try        |   |
|  | maxRetryInterval     int    Max wait for cooled cred (seconds)|   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Per-Credential Quota State:                                         |
|  +--------------------------------------------------------------+   |
|  | Auth.Quota.Exceeded      bool        Currently quota-limited  |   |
|  | Auth.Quota.Reason        string      Provider error message   |   |
|  | Auth.Quota.NextRecoverAt time.Time   When to retry this cred  |   |
|  | Auth.Quota.BackoffLevel  int         Exponential backoff step |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Per-Model State (within each Auth):                                 |
|  +--------------------------------------------------------------+   |
|  | ModelState.Unavailable    bool        Model blocked           |   |
|  | ModelState.NextRetryAfter time.Time   Per-model retry time    |   |
|  | ModelState.Quota          QuotaState  Model-specific quota    |   |
|  | ModelState.LastError      *Error      Last model error        |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Backoff Constants:                                                  |
|  +--------------------------------------------------------------+   |
|  | Base cooldown:     ~1 second                                  |   |
|  | Backoff multiplier: 2x per level                              |   |
|  | Max cooldown:      ~30 minutes                                |   |
|  | Levels:            0, 1, 2, ..., N                            |   |
|  | Formula:           base * 2^level (capped at max)             |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### Retry Loop

```
  Manager.Execute(ctx, provider, model, req, opts)
    |
    +-- retryCount = 0
    +-- credentialsTried = set{}
    |
    +-- RETRY LOOP:
    |     |
    |     +-- [1] Filter available auths:
    |     |     Exclude disabled auths
    |     |     Exclude auths in credentialsTried (unless no others)
    |     |     Exclude quota-exceeded auths (unless past recovery time)
    |     |     Exclude model-unavailable auths (unless past retry time)
    |     |
    |     +-- [2] Selector.Pick(available auths)
    |     |     [no auths available]
    |     |       Check if any cooled-down auths will recover soon
    |     |       [within maxRetryInterval] -> wait, then retry
    |     |       [not within interval]     -> return ErrNoAuth
    |     |
    |     +-- [3] Execute with selected auth
    |     |
    |     +-- [4] RecordResult(result)
    |     |     |
    |     |     +-- [success]
    |     |     |     Clear quota state for auth
    |     |     |     Clear model state if applicable
    |     |     |     Return response
    |     |     |
    |     |     +-- [retryable error]
    |     |     |     credentialsTried.add(auth.ID)
    |     |     |     retryCount++
    |     |     |     |
    |     |     |     +-- [429 quota exceeded]
    |     |     |     |     auth.Quota.Exceeded = true
    |     |     |     |     auth.Quota.BackoffLevel++
    |     |     |     |     auth.Quota.NextRecoverAt = now + backoff(level)
    |     |     |     |
    |     |     |     +-- [model-specific error]
    |     |     |     |     modelState.Unavailable = true
    |     |     |     |     modelState.NextRetryAfter = now + interval
    |     |     |     |
    |     |     |     +-- [retryCount < requestRetry &&
    |     |     |     |    len(credentialsTried) < maxRetryCredentials]
    |     |     |     |     -> CONTINUE RETRY LOOP
    |     |     |     |
    |     |     |     +-- [limits exceeded]
    |     |     |           -> return last error
    |     |     |
    |     |     +-- [non-retryable error]
    |     |           Return error immediately (no retry)
```

### Quota Recovery

```
  Credential enters quota cooldown:
    |
    |  BackoffLevel 0: NextRecoverAt = now + 1s
    |  BackoffLevel 1: NextRecoverAt = now + 2s
    |  BackoffLevel 2: NextRecoverAt = now + 4s
    |  BackoffLevel 3: NextRecoverAt = now + 8s
    |  ...
    |  BackoffLevel N: NextRecoverAt = now + min(2^N seconds, 30 minutes)
    |
    v
  Next request for this credential:
    |
    +-- [now < NextRecoverAt]
    |     Skip this credential in selection
    |
    +-- [now >= NextRecoverAt]
    |     Include in selection pool
    |     Quota.Exceeded remains true until success
    |
    +-- [successful request]
          Quota.Exceeded = false
          Quota.BackoffLevel = 0
          Quota.NextRecoverAt = zero time
```

### Retryable vs Non-Retryable Errors

```
  Error Classification:
    |
    +-- Retryable (trigger retry with different credential):
    |     HTTP 429 (Too Many Requests / Quota Exceeded)
    |     HTTP 500 (Internal Server Error)
    |     HTTP 502 (Bad Gateway)
    |     HTTP 503 (Service Unavailable)
    |     HTTP 529 (Overloaded - Anthropic specific)
    |     Network timeout / connection refused
    |     Token refresh failure (specific cases)
    |
    +-- Non-Retryable (return immediately):
          HTTP 400 (Bad Request - client error)
          HTTP 401 (Unauthorized - triggers refresh, not retry)
          HTTP 403 (Forbidden - access denied)
          HTTP 404 (Not Found - model doesn't exist)
          Context cancelled (client disconnected)
          Request body parse errors
```

## Runtime Sequence Flow

```
  POST /v1/chat/completions  model="gemini-2.5-pro"

  Attempt 1:
    Select auth #1 (gemini_key_abc)
    Execute -> HTTP 429 (quota exceeded)
    Record: auth #1 quota exceeded, backoff level 0 (1s cooldown)
    credentialsTried = {auth #1}
    retryCount = 1

  Attempt 2:
    Select auth #2 (gemini_key_def)  (skip auth #1, cooling down)
    Execute -> HTTP 429 (quota exceeded)
    Record: auth #2 quota exceeded, backoff level 0 (1s cooldown)
    credentialsTried = {auth #1, auth #2}
    retryCount = 2

  Attempt 3:
    Select auth #3 (gemini_key_ghi)  (skip auth #1, #2)
    Execute -> HTTP 200 (success)
    Record: auth #3 success, clear quota state
    Return response to client

  ---

  Next request (within 1s):
    Auth #1 still cooling down (NextRecoverAt not reached)
    Auth #2 still cooling down
    Auth #3 available -> selected
    Execute -> success
```

## Data Flow Diagram

```
  Request Execution Pipeline:

  +------------------+     +------------------+     +------------------+
  | HTTP Handler     |     | Conductor        |     | Selector         |
  | (parse request)  | --> | .Execute()       | --> | .Pick()          |
  +------------------+     | [retry loop]     |     | [filter cooled]  |
                           +--------+---------+     +--------+---------+
                                    |                         |
                                    v                         v
                           +------------------+     +------------------+
                           | Executor         |     | Auth (selected)  |
                           | .Execute()       | <-- | Quota: OK        |
                           +--------+---------+     +------------------+
                                    |
                              [result]
                                    |
                           +--------+---------+
                           | RecordResult()   |
                           +------------------+
                           | [success]        |
                           |   Clear quota    |
                           |   Return resp    |
                           | [429 error]      |
                           |   Set cooldown   |
                           |   Retry loop     |
                           | [non-retryable]  |
                           |   Return error   |
                           +------------------+
```

## Configuration

| Key | YAML Key | Description | Default |
|---|---|---|---|
| RequestRetry | `request-retry` | Max retries per request | 3 |
| MaxRetryCredentials | `max-retry-credentials` | Max different credentials to try | (all available) |
| MaxRetryInterval | `max-retry-interval` | Max seconds to wait for cooled credential | 30 |
| DisableCooling | `disable-cooling` | Disable quota cooldown globally | false |

Per-credential overrides via auth attributes:
| Attribute | Description |
|---|---|
| `disable-cooling` | Disable cooldown for this specific credential |
| `cooldown-base` | Override base cooldown duration |
| `cooldown-max` | Override max cooldown duration |

## Dependencies

- `pkg/goproxy/auth/conductor.go` - Core retry and quota logic
- `pkg/goproxy/auth/types.go` - QuotaState, ModelState data structures
- `pkg/goproxy/auth/selector.go` - Credential filtering during selection
- `internal/config` - Retry configuration parameters

## Error Handling

- All credentials exhausted: Returns 429 with descriptive error message
- Max retries exceeded: Returns last error from final attempt
- Context cancelled during retry wait: Returns context error immediately
- Cooldown overflow: Capped at max cooldown duration (30 minutes)

## Edge Cases

- **Single credential**: Retries with same credential after cooldown wait
- **All credentials cooled down**: Waits for earliest recovery time (up to maxRetryInterval)
- **Disable cooling globally**: All credentials always available, no backoff
- **Per-credential disable**: Specific credential skips cooldown, others still cool
- **Model-specific quota**: Model blocked on one credential but available on another
- **Concurrent requests**: Atomic quota state updates prevent race conditions
- **Config hot-reload**: Retry parameters updated atomically, affects next request
- **Streaming + retry**: Retry only occurs before stream starts; mid-stream errors are not retried
