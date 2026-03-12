# Logging

## Assumptions

- Structured logging is provided by logrus throughout the codebase
- Request logging writes to rotating log files (separate from application logs)
- Commercial mode disables request logging middleware to reduce overhead

## Code Files / Modules Referenced

- `internal/logging/logger.go` - Logger setup, SetupLogging(), GinLogrusLogger(), GinLogrusRecovery()
- `internal/logging/request_logger.go` - RequestLogger, file-based request/response capture
- `internal/api/middleware/request_logging.go` - RequestLoggingMiddleware integration
- `internal/config/config.go` - Logging configuration fields

## Overview

The logging system operates at two levels:

1. **Application logging** - Structured logging via logrus for operational events, errors, and diagnostics
2. **Request logging** - File-based capture of HTTP request/response pairs for debugging and audit

Application logs go to stdout (and optionally to rotating log files). Request logs are written to a dedicated directory with per-request detail including headers, bodies, latency, and status codes.

## Responsibilities

- Configure logrus with appropriate log level and format
- Provide Gin-compatible middleware for request/response logging
- Write request logs to rotating files with size-based retention
- Support file-based error logging with configurable retention
- Integrate with the management API for log retrieval and cleanup

## Architecture Role

Logging is a **cross-cutting concern** that spans all layers. Application logging is used everywhere; request logging is middleware-specific and only active in the HTTP pipeline.

## Component Structure Diagram

```
+=====================================================================+
|                    Logging System                                     |
+=====================================================================+
|                                                                      |
|  Application Logging (logrus):                                       |
|  +--------------------------------------------------------------+   |
|  | log.Info("message")   -> stdout + optional file               |   |
|  | log.Error("message")  -> stderr + optional file               |   |
|  | log.WithFields(...)   -> structured key-value pairs           |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Gin Middleware:                                                     |
|  +--------------------------------------------------------------+   |
|  | GinLogrusLogger()     -> Request method, path, status, latency|   |
|  | GinLogrusRecovery()   -> Panic stack traces via logrus        |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Request Logging:                                                    |
|  +--------------------------------------------------------------+   |
|  | RequestLogger struct:                                         |   |
|  |   logDir     string      Log directory path                   |   |
|  |   maxSize    int         Max total size (MB) for rotation     |   |
|  |   maxFiles   int         Max error log files to retain        |   |
|  +--------------------------------------------------------------+   |
|  | Per-request log entry:                                        |   |
|  |   Request ID, timestamp, method, path                         |   |
|  |   Request headers and body                                    |   |
|  |   Response status, headers, body                              |   |
|  |   Latency, client IP, user agent                              |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Management API Integration:                                         |
|  +--------------------------------------------------------------+   |
|  | GET /v1/management/logs              List log files           |   |
|  | DELETE /v1/management/logs           Clear logs               |   |
|  | GET /v1/management/request-error-logs  List error logs        |   |
|  | GET /v1/management/request-error-logs/:name  Get specific log |   |
|  | GET /v1/management/request-log-by-id/:id    Get by request ID |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### Logger Setup

```
  config.SetupLogging(cfg)
    |
    +-- Set logrus log level:
    |     cfg.Debug -> DebugLevel
    |     else      -> InfoLevel
    |
    +-- [cfg.LoggingToFile]
    |     Configure file output with rotation
    |     Set max total size from cfg.LogsMaxTotalSizeMB
    |
    +-- Set logrus formatter (text or JSON)
```

### Request Logging Flow

```
  HTTP Request arrives
    |
    v
  RequestLoggingMiddleware(requestLogger)
    |
    +-- [1] Wrap response writer (capture status + body)
    +-- [2] Buffer request body
    +-- [3] c.Next() -> handler executes
    +-- [4] After handler:
    |     Collect:
    |       requestID, timestamp, method, path
    |       request headers, request body
    |       response status, response body (if captured)
    |       latency, client IP, user-agent
    |
    +-- [5] requestLogger.Log(entry)
    |     Write to log file
    |     Rotate if size exceeded
```

## Configuration

| Key | Description | Default |
|---|---|---|
| `debug` | Enable debug-level logging | false |
| `logging-to-file` | Write application logs to file | false |
| `logs-max-total-size-mb` | Max log directory size before rotation | 100 |
| `error-logs-max-files` | Max error log files to retain | 10 |
| `commercial-mode` | Disable request logging middleware | false |
| `request-log.enabled` | Enable/disable request logging | true |
| `request-log.max-body-size` | Max request/response body to capture | - |

## Dependencies

- `github.com/sirupsen/logrus` - Structured logging library
- `github.com/gin-gonic/gin` - Gin middleware integration
- `internal/api/middleware` - Response writer wrapper for capture

## Error Handling

- Log file write failure: Logged to stderr, request processing continues
- Log rotation failure: Logged, old files may accumulate
- Request body read error: Logged, original body still passed to handler

## Edge Cases

- **Large request/response bodies**: May be truncated or skipped based on max-body-size
- **Streaming responses**: Body capture may be incomplete for SSE streams
- **Commercial mode**: Request logging middleware entirely skipped
- **Log directory missing**: Created automatically on first write
- **Concurrent log writes**: File-level locking prevents corruption
