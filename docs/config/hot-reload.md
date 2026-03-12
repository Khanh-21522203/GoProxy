# Hot Reload (Watcher)

## Assumptions

- The watcher uses `fsnotify` for OS-level file system notifications
- Config changes are debounced at 150ms to avoid multiple rapid reloads
- Auth file changes are batched and dispatched via a dedicated queue

## Code Files / Modules Referenced

- `internal/watcher/watcher.go` - Watcher struct, Start(), Stop(), event loop
- `internal/watcher/dispatcher.go` - AuthUpdate dispatch, batching, deduplication
- `internal/watcher/synthesizer/` - Config and file synthesizers for auth entries
- `pkg/goproxy/types.go` - WatcherWrapper, WatcherFactory
- `pkg/goproxy/service.go` - reloadCallback, ensureAuthUpdateQueue

## Overview

The hot-reload system monitors the configuration file and authentication directory for changes using OS-level file system notifications (`fsnotify`). When changes are detected, the system reloads the configuration or re-synthesizes auth entries without requiring a server restart. Auth updates are batched, deduplicated, and dispatched through a channel to the service's auth update consumer.

## Responsibilities

- Watch `config.yaml` for modifications (debounced at 150ms)
- Watch the auth directory for file additions, modifications, and deletions
- Synthesize auth entries from changed files
- Batch and deduplicate auth updates
- Dispatch updates to the service via a buffered channel
- Support runtime auth entries (e.g., WebSocket providers) alongside file-based entries
- Persist auth state changes to the backing token store

## Architecture Role

The watcher is a **background subsystem** that bridges the file system with the runtime auth registry. It operates independently of HTTP request processing but directly influences credential availability.

## Component Structure Diagram

```
+=====================================================================+
|                    Watcher Subsystem                                  |
+=====================================================================+
|                                                                      |
|  +---------------------------+                                       |
|  | watcher.Watcher           |                                       |
|  +---------------------------+                                       |
|  | Fields:                   |                                       |
|  |   fsWatcher  *fsnotify    |  OS-level file notifications          |
|  |   configPath string       |  Path to config.yaml                  |
|  |   authDir    string       |  Path to auth directory               |
|  |   reloadCfg  func(Config) |  Config reload callback               |
|  |   cfgDebounce *time.Timer |  150ms config reload debounce         |
|  |   cfg        *Config      |  Current config reference             |
|  |   persister  storePersist.|  Token store for auth persistence     |
|  |   authDirProv authDirProv.|  Auth directory file access           |
|  +---------------------------+                                       |
|                                                                      |
|  +---------------------------+                                       |
|  | Dispatcher                |                                       |
|  +---------------------------+                                       |
|  | Fields:                   |                                       |
|  |   updateQueue chan<-Update|  Output channel to service             |
|  |   pending     map[id]Upd  |  Pending updates for batching         |
|  |   runtimeAuths map[id]Auth|  Runtime (non-file) auth entries      |
|  |   batchTimer  *time.Timer |  Batch flush timer                    |
|  +---------------------------+                                       |
|                                                                      |
|  +---------------------------+                                       |
|  | Synthesizer Pipeline      |                                       |
|  +---------------------------+                                       |
|  | ConfigSynthesizer:        |                                       |
|  |   Reads config API keys   |                                       |
|  |   -> Auth structs          |                                       |
|  | FileSynthesizer:          |                                       |
|  |   Reads auth dir files    |                                       |
|  |   -> Auth structs          |                                       |
|  +---------------------------+                                       |
+=====================================================================+
```

## Control Flow

### Watcher Event Loop

```
  Watcher.Start(ctx)
    |
    +-- Add config.yaml to fsnotify watch list
    +-- Add auth directory to fsnotify watch list
    |
    +-- goroutine: event loop
          |
          for {
            select {
            case event := <-fsWatcher.Events:
              |
              +-- [event.Name == configPath]
              |     +-- Reset debounce timer (150ms)
              |     +-- On timer fire:
              |           +-- Parse new config.yaml
              |           +-- Call reloadCfg(newConfig)
              |           +-- Re-synthesize auth entries from new config
              |           +-- Dispatch changes
              |
              +-- [event.Name in authDir]
              |     +-- Determine action:
              |     |     Create/Write -> Add/Modify
              |     |     Remove/Rename -> Delete
              |     |
              |     +-- Synthesize auth from file
              |     +-- Queue AuthUpdate in dispatcher
              |
              +-- [event is directory watch update]
                    +-- Re-add watch if directory recreated
              |
            case err := <-fsWatcher.Errors:
              |  Log error, continue
              |
            case <-ctx.Done():
              |  Return (shutdown)
            }
          }
```

### Dispatcher Batching

```
  Dispatcher.enqueue(update)
    |
    +-- Store in pending map (keyed by auth ID)
    |     (overwrites previous pending update for same ID)
    |
    +-- [batch timer not started]
    |     Start batch timer (short delay)
    |
    +-- On batch timer fire:
          |
          +-- Collect all pending updates
          +-- Clear pending map
          +-- For each update:
          |     Send to updateQueue channel
          |
          +-- [channel full]
                Log warning, apply inline
```

### Auth Update Processing (Service Side)

```
  service.consumeAuthUpdates(ctx)
    |
    for {
      select {
      case update := <-authUpdates:
        |
        +-- handleAuthUpdate(ctx, update)
        |     |
        |     +-- [Add/Modify]
        |     |     applyCoreAuthAddOrUpdate(ctx, auth)
        |     |       +-- ensureExecutorsForAuth(auth)
        |     |       +-- coreManager.Register/Update(auth)
        |     |       +-- registerModelsForAuth(auth)
        |     |
        |     +-- [Delete]
        |           applyCoreAuthRemoval(ctx, id)
        |             +-- GlobalModelRegistry.UnregisterClient(id)
        |             +-- coreManager.Update(auth{Disabled:true})
        |
        +-- Drain remaining queued updates (batch processing)
              for { select { case next := <-authUpdates: handle; default: break } }
        |
      case <-ctx.Done():
        return
      }
    }
```

## Runtime Sequence Flow

```
  Time --->

  [User edits config.yaml]
    |
    v
  fsnotify event: WRITE config.yaml
    |
    v
  [Watcher] Reset debounce timer (150ms)
    |
    +-- [150ms elapsed, no more events]
    |
    v
  [Watcher] Parse config.yaml -> newConfig
    |
    v
  [Watcher] reloadCallback(newConfig)
    |
    +-- Compare routing strategy (changed? swap selector)
    +-- applyRetryConfig(newConfig)
    +-- Reload API key clients
    +-- server.UpdateClients(newConfig)
    +-- Swap cfg reference (mutex)
    +-- coreManager.SetConfig(newConfig)
    +-- rebindExecutors()
    |
    v
  [Watcher] Re-synthesize config auth entries
    |
    v
  [Dispatcher] Diff old vs new auths
    |  Added auths   -> enqueue AuthUpdate(Add)
    |  Modified auths -> enqueue AuthUpdate(Modify)
    |  Removed auths  -> enqueue AuthUpdate(Delete)
    |
    v
  [Dispatcher] Batch timer fires
    |
    v
  [Service] consumeAuthUpdates
    |  For each update:
    |    Register/Update/Disable auth in coreManager
    |    Register/Unregister models in GlobalModelRegistry
    |
    v
  [System ready with new config]
```

```
  [User adds new auth file to auth directory]
    |
    v
  fsnotify event: CREATE auth_dir/gemini_new.json
    |
    v
  [Watcher] Synthesize auth from file
    |
    v
  [Dispatcher] enqueue AuthUpdate(Add, auth)
    |
    v
  [Dispatcher] Batch timer fires
    |
    v
  [Service] consumeAuthUpdates
    |  handleAuthUpdate(Add):
    |    ensureExecutorsForAuth() -> register GeminiExecutor
    |    coreManager.Register(auth)
    |    registerModelsForAuth(auth) -> add to GlobalModelRegistry
    |
    v
  [New credential available for request routing]
```

## Data Flow Diagram

```
  +------------------+                    +------------------+
  | config.yaml      |                    | auth directory   |
  | (file system)    |                    | (file system)    |
  +--------+---------+                    +--------+---------+
           |                                       |
           v                                       v
  +------------------+                    +------------------+
  | fsnotify WRITE   |                    | fsnotify CREATE  |
  | event            |                    | /WRITE/REMOVE    |
  +--------+---------+                    +--------+---------+
           |                                       |
           v                                       v
  +------------------+                    +------------------+
  | Debounce (150ms) |                    | Synthesize auth  |
  | Parse YAML       |                    | from JSON file   |
  +--------+---------+                    +--------+---------+
           |                                       |
           v                                       v
  +------------------+                    +------------------+
  | reloadCallback() |                    | Dispatcher       |
  | (swap config)    |                    | (batch + dedup)  |
  +--------+---------+                    +--------+---------+
           |                                       |
           +-------------------+-------------------+
                               |
                               v
                      +------------------+
                      | authUpdates chan  |
                      | (buffered 256)   |
                      +--------+---------+
                               |
                               v
                      +------------------+
                      | consumeAuthUpdates|
                      | (service goroutine)|
                      +------------------+
```

## Concurrency / Async Flow

```
  +--------------------+     +--------------------+     +--------------------+
  | Watcher goroutine  |     | Dispatcher batch   |     | Consumer goroutine |
  | (fsnotify events)  |     | (timer-triggered)  |     | (auth processing)  |
  +--------+-----------+     +--------+-----------+     +--------+-----------+
           |                          |                          |
  [event]  |                          |                          |
           +--enqueue(update)-------->|                          |
           |                          |                          |
  [event]  |                          |                          |
           +--enqueue(update)-------->|                          |
           |                   [batch timer fires]               |
           |                          +--send to channel-------->|
           |                          |                   [process batch]
           |                          |                          |
           |                          |                   [register auths]
           |                          |                          |
  [config] |                          |                          |
           +--reloadCallback()        |                          |
           |  (synchronous)           |                          |
           |                          |                          |
```

## Dependencies

- `github.com/fsnotify/fsnotify` - File system notification library
- `internal/watcher/synthesizer` - Auth entry synthesis from config and files
- `pkg/goproxy/auth` - Auth struct for update payloads
- `internal/config` - Configuration parsing
- `sdk/auth` - Token store for persistence

## Error Handling

- fsnotify error: Logged, watcher continues operating
- Config parse error on reload: Logged, old config retained
- Auth file parse error: Logged, file skipped (other files still processed)
- Channel full: Update applied inline with log warning
- Watch directory deleted: Watcher handles and re-adds when recreated

## Security Considerations

- File permissions on auth directory should restrict access (user-only)
- Config file may contain API keys; protect with appropriate permissions
- Watcher does not follow symlinks outside the auth directory

## Configuration

| Aspect | Value | Source |
|---|---|---|
| Config debounce | 150ms | Hardcoded in watcher.go |
| Auth update queue | 256 buffer | Hardcoded in service.go |
| Batch timer | Short delay | Hardcoded in dispatcher.go |
| Auto-refresh interval | 15 minutes | Hardcoded in service.go |

## Edge Cases

- **Rapid config edits**: Debounce timer resets on each event, only last version loaded
- **Auth dir recreated**: Watcher re-adds directory watch after deletion event
- **Atomic file writes**: Editors using rename-based saves trigger two events (debounced)
- **Runtime auths + file auths**: Dispatcher maintains separate runtime auth map, merges during dispatch
- **Watcher start failure**: Error propagated to Service.Run(), server does not start
- **Store persistence skip**: Watcher-driven updates use WithSkipPersist context to avoid redundant writes
