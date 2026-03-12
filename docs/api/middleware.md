# Middleware

## Assumptions

- Middleware execution order is deterministic (added sequentially to Gin engine)
- Request logging middleware is disabled in `commercial-mode` to reduce memory overhead
- The response writer wrapper captures status codes and body sizes for logging

## Code Files / Modules Referenced

- `internal/api/server.go` - Middleware registration, `corsMiddleware()`, `AuthMiddleware()`
- `internal/api/middleware/request_logging.go` - `RequestLoggingMiddleware()`
- `internal/api/middleware/response_writer.go` - Response writer wrapper
- `internal/logging/` - Logger setup, `GinLogrusLogger()`, `GinLogrusRecovery()`

## Overview

The middleware layer provides cross-cutting request processing capabilities including panic recovery, structured logging, CORS handling, request/response capture, and API key authentication. Middleware is applied globally to the Gin engine or per-route-group depending on scope.

## Responsibilities

- Recover from panics and log stack traces
- Log all HTTP requests with structured fields (method, path, status, latency)
- Handle CORS preflight and response headers
- Capture request/response data for file-based request logging
- Validate API keys for protected route groups
- Validate management secret keys for management routes

## Architecture Role

Middleware sits between the **network boundary** (Gin engine) and **route handlers**. It forms a pipeline that processes every request before it reaches a handler and every response before it reaches the client.

## Component Structure Diagram

```
+=====================================================================+
|                      Middleware Pipeline                              |
+=====================================================================+
|                                                                      |
|  Request --> [1] --> [2] --> [3] --> [4] --> [5] --> [6] --> Handler  |
|                                                                      |
|  [1] GinLogrusRecovery     Global: panic recovery with logrus        |
|  [2] GinLogrusLogger       Global: structured request logging        |
|  [3] Extra Middleware       Global: user-supplied via ServerOption    |
|  [4] RequestLogging MW     Global: file-based request/response log   |
|  [5] CORS Middleware        Global: cross-origin resource sharing     |
|  [6] AuthMiddleware         Per-group: API key validation            |
|                                                                      |
|  Response <-- [1] <-- [2] <-- [3] <-- [4] <-- [5] <-- [6] <--       |
+=====================================================================+

Per-group middleware:
+---------------------------------------------+
| /v1 group:      AuthMiddleware(accessManager)|
| /v1beta group:  AuthMiddleware(accessManager)|
| /v1/ws:         Conditional AuthMiddleware   |
| /v1/management: availabilityMW + mgmt.MW    |
+---------------------------------------------+
```

## Control Flow

### Request Logging Middleware

```
  RequestLoggingMiddleware(logger)
    |
    +-- Wrap c.Writer with captureResponseWriter
    |     (captures status code, body bytes, response body)
    |
    +-- Read and buffer request body
    |     (store in context for handler access)
    |
    +-- c.Next()  -----> Handler processes request
    |
    +-- After handler returns:
    |     +-- Collect request metadata:
    |     |     method, path, status, latency,
    |     |     client IP, user-agent, request body,
    |     |     response body (if captured)
    |     |
    |     +-- logger.Log(entry)
    |           Writes to rotating log file
```

### Auth Middleware

```
  AuthMiddleware(accessManager)
    |
    +-- Extract API key from:
    |     [1] Authorization: Bearer <key>
    |     [2] x-goog-api-key header
    |     [3] ?key= query parameter
    |
    +-- [key empty?]
    |     +-- Return 401 "API key is required"
    |
    +-- accessManager.Validate(key)
    |     +-- Check against all registered providers
    |     +-- Each provider checks its key list
    |
    +-- [valid?]
    |     +-- c.Next()  (proceed to handler)
    |
    +-- [invalid?]
          +-- Return 401 "Invalid API key"
```

### CORS Middleware

```
  corsMiddleware()
    |
    +-- Set response headers:
    |     Access-Control-Allow-Origin: *
    |     Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
    |     Access-Control-Allow-Headers: Content-Type, Authorization, ...
    |     Access-Control-Max-Age: 86400
    |
    +-- [OPTIONS request?]
    |     +-- Return 204 No Content (preflight response)
    |
    +-- [else]
          +-- c.Next()  (proceed to next middleware)
```

## Runtime Sequence Flow

```
  POST /v1/chat/completions
  Authorization: Bearer sk-test-key
  Content-Type: application/json
  Body: {"model":"gemini-2.5-pro","messages":[...]}

  Time --->

  [1] GinLogrusRecovery
       |  (defer: catch panics)
       v
  [2] GinLogrusLogger
       |  Start timer
       v
  [3] RequestLoggingMiddleware
       |  Wrap response writer
       |  Buffer request body
       v
  [4] corsMiddleware
       |  Set CORS headers
       v
  [5] AuthMiddleware (/v1 group)
       |  Extract "sk-test-key"
       |  accessManager.Validate() -> OK
       v
  [6] openaiHandlers.ChatCompletions()
       |  Process request...
       |  Write response...
       v
  [5] AuthMiddleware returns
  [4] corsMiddleware returns
  [3] RequestLoggingMiddleware
       |  Log: method=POST path=/v1/chat/completions
       |       status=200 latency=1.2s body_size=4096
       v
  [2] GinLogrusLogger
       |  Log: 200 | 1.2s | POST /v1/chat/completions
       v
  [1] GinLogrusRecovery returns

  Response sent to client
```

## Data Flow Diagram

```
  +------------------+     +---------------------+     +------------------+
  | Incoming Request | --> | Middleware Pipeline  | --> | Route Handler    |
  | Headers + Body   |     |                     |     |                  |
  +------------------+     | [Recovery]          |     +--------+---------+
                           | [Logger] (timer)    |              |
                           | [ReqLog] (capture)  |              v
                           | [CORS] (headers)    |     +------------------+
                           | [Auth] (validate)   |     | Response Body    |
                           +----------+----------+     +--------+---------+
                                      |                         |
                                      v                         v
                           +---------------------+     +------------------+
                           | Response Passthrough | <-- | captureResponse  |
                           | (status, headers)    |     | Writer (wrap)    |
                           +---------------------+     +------------------+
```

## Dependencies

- `github.com/gin-gonic/gin` - Framework middleware interfaces
- `github.com/sirupsen/logrus` - Structured logging backend
- `sdk/access` - API key validation manager
- `internal/logging` - Request logger, log formatters

## Error Handling

- **Panic recovery**: Logs full stack trace, returns 500 with error body
- **Auth failure**: Returns 401 JSON error, aborts middleware chain
- **Request body read error**: Logged, original body still passed to handler
- **Response capture failure**: Non-fatal, logging may be incomplete

## Configuration

| Feature | Config Key | Description |
|---|---|---|
| Commercial Mode | `commercial-mode` | Disables request logging middleware entirely |
| Request Log | `request-log` | File-based request/response logging settings |
| Debug | `debug` | Enables verbose gin logging |
| Passthrough Headers | `passthrough-headers` | Forward filtered upstream headers |

## Edge Cases

- **Large request bodies**: Request logging captures full body (memory consideration)
- **Streaming responses**: Response body capture may be incomplete for SSE streams
- **Concurrent preflight**: CORS middleware handles OPTIONS without auth
- **WebSocket auth toggle**: `/v1/ws` uses conditional auth that checks `wsAuthEnabled` flag at runtime
- **Management routes disabled**: `managementAvailabilityMiddleware` returns 404 before auth check
