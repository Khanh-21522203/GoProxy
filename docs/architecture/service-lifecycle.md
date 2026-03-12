# Service Lifecycle

## Assumptions

- Service is created by `goproxy.NewBuilder().Build()`.
- `service.Run(ctx)` blocks until shutdown.
- Shutdown must be graceful and idempotent.

## Core Files

- `pkg/goproxy/builder.go`
- `pkg/goproxy/service.go`
- `pkg/goproxy/types.go`
- `internal/cmd/run.go`

## Lifecycle Phases

## 1) Build

`Builder.Build()` should:

- Validate config inputs
- Apply defaults for providers/watcher/access manager
- Create core auth manager and wire selector strategy
- Register static dependencies (model registry, access providers)
- Return initialized `Service`

## 2) Run

`Service.Run(ctx)` should:

1. Start usage/metrics subsystem.
2. Ensure auth directory exists.
3. Load persisted auth state.
4. Load config-based API keys.
5. Create and start HTTP server.
6. Start file watcher for config/auth updates.
7. Start background refresh loops.
8. Block on `ctx.Done()` or server error.

## 3) Shutdown

`Service.Shutdown(ctx)` should stop in reverse order:

1. Cancel watcher context.
2. Stop refresh loops.
3. Stop watcher.
4. Stop WebSocket relay (if active).
5. Stop auth update workers.
6. Gracefully shutdown HTTP server.
7. Flush usage/metrics and return first error.

## Sequence

```
main
  -> builder.Build
  -> service.Run
      -> init subsystems
      -> start server + watcher + background workers
      -> wait for signal/error
      -> service.Shutdown
```

## Concurrency Model

- HTTP: goroutine per request
- Watcher: background event loop
- Refresh: ticker-based background worker
- Auth update queue: buffered channel
- Shutdown: `sync.Once` guarded

## Failure Handling

- Build failure: return error, process exits.
- Run startup failure: return error and execute cleanup.
- Runtime server error: bubble to `Run` and trigger shutdown path.
- Partial shutdown failures: best-effort cleanup, return first error.

## Operational Notes

- Default shutdown timeout: 30s
- Service must tolerate config/auth churn during traffic
- All long-running goroutines must be bound to cancellable contexts
