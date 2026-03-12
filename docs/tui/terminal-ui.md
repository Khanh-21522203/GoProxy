# Terminal Management UI

## Assumptions

- The TUI is built with the Bubble Tea framework (charmbracelet/bubbletea)
- It can run in standalone mode (embedded server) or connect to an existing running server
- The TUI communicates with the server via the Management API

## Code Files / Modules Referenced

- `internal/tui/` - TUI application package
- `internal/cmd/tui.go` - TUI entry point, standalone vs connected mode
- `internal/cmd/run.go` - StartServiceBackground() for standalone mode
- `internal/api/server.go` - Keep-alive endpoint for TUI heartbeat

## Overview

The Terminal Management UI provides a text-based interface for monitoring and managing the GoProxy server directly from the terminal. It supports two operation modes:

1. **Standalone mode** (`--tui --standalone`): Starts an embedded server in the background and connects the TUI to it
2. **Connected mode** (`--tui`): Connects to an already-running server instance via the Management API

The TUI provides real-time visibility into credential status, model availability, usage statistics, and allows configuration changes without editing files.

## Responsibilities

- Display server status, active credentials, and model availability
- Provide interactive management operations (enable/disable credentials, trigger refresh)
- Show real-time usage statistics and error logs
- Maintain keep-alive heartbeat with the server (standalone mode)
- Support OAuth login flows from within the TUI

## Architecture Role

The TUI is an **optional operator interface** that sits above the Management API. It does not modify server internals directly; all operations go through the Management API endpoints.

## Component Structure Diagram

```
+=====================================================================+
|                    Terminal UI Architecture                           |
+=====================================================================+
|                                                                      |
|  Standalone Mode:                                                    |
|  +-------------------+     +-------------------+                     |
|  | TUI Application   | --> | Embedded Server   |                     |
|  | (Bubble Tea)      |     | (background)      |                     |
|  +-------------------+     +-------------------+                     |
|        |                          |                                  |
|        | Management API calls     | Keep-alive heartbeat             |
|        |<------------------------>| /keep-alive                      |
|                                                                      |
|  Connected Mode:                                                     |
|  +-------------------+     +-------------------+                     |
|  | TUI Application   | --> | Remote Server     |                     |
|  | (Bubble Tea)      |     | (already running) |                     |
|  +-------------------+     +-------------------+                     |
|        |                          |                                  |
|        | Management API calls     |                                  |
|        |------------------------->| /v1/management/*                 |
|                                                                      |
|  Keep-Alive Mechanism:                                               |
|  +--------------------------------------------------------------+   |
|  | Server side:                                                  |   |
|  |   enableKeepAlive() -> Start background timer (10s idle)      |   |
|  |   /keep-alive endpoint resets timer on each call              |   |
|  |   If no heartbeat for 10s -> trigger graceful shutdown        |   |
|  |                                                               |   |
|  | TUI side:                                                     |   |
|  |   Periodic keep-alive calls to /keep-alive                    |   |
|  |   If TUI exits -> heartbeat stops -> server shuts down        |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### TUI Startup

```
  --tui flag detected
    |
    +-- [--standalone]
    |     |
    |     +-- Generate random local management password
    |     +-- cmd.StartServiceBackground(cfg, password)
    |     |     Build service with keep-alive enabled
    |     |     Start service.Run() in goroutine
    |     |     Wait for server to be ready
    |     +-- tui.Run(serverURL, password, standalone=true)
    |           Initialize Bubble Tea program
    |           Start keep-alive ticker
    |           Enter TUI event loop
    |
    +-- [connected mode]
          |
          +-- Detect running server (port check or config)
          +-- Prompt for management password (if needed)
          +-- tui.Run(serverURL, password, standalone=false)
                Initialize Bubble Tea program
                Enter TUI event loop
```

### Keep-Alive Flow

```
  Standalone mode:

  TUI Process                          Server Process
     |                                    |
     | POST /keep-alive                   |
     |----------------------------------->| Reset idle timer
     |                                    |
     | (every ~5 seconds)                 |
     | POST /keep-alive                   |
     |----------------------------------->| Reset idle timer
     |                                    |
     | [TUI exits or crashes]             |
     |                                    | Timer fires (10s idle)
     |                                    | Trigger graceful shutdown
     |                                    | Server exits
```

## Runtime Sequence Flow

```
  $ goproxy --tui --standalone

  [1] main() detects --tui + --standalone
  [2] Generate localPassword = random string
  [3] StartServiceBackground(cfg, localPassword)
      |  service = builder.Build()
      |  go service.Run(ctx)
      |  Wait for /keep-alive to respond (readiness probe)
  [4] tui.Run("http://localhost:8080", localPassword, true)
      |
      |  Bubble Tea Init:
      |    Fetch server status via Management API
      |    Fetch credential list
      |    Fetch usage statistics
      |    Render initial screen
      |
      |  Bubble Tea Update loop:
      |    [key press] -> Navigate, trigger actions
      |    [timer tick] -> Refresh status, send keep-alive
      |    [API response] -> Update display
      |
      |  User exits (Ctrl+C or q)
      |
  [5] TUI cleanup
  [6] Keep-alive stops -> server shuts down (10s timeout)
  [7] Process exits
```

## Dependencies

- `github.com/charmbracelet/bubbletea` - TUI framework
- `github.com/charmbracelet/lipgloss` - TUI styling
- `github.com/charmbracelet/bubbles` - TUI components (tables, spinners, etc.)
- Management API client (HTTP calls to /v1/management/*)

## Error Handling

- Server unreachable: TUI shows connection error, retries
- Management password invalid: TUI shows auth error
- Keep-alive failure: Server initiates shutdown after timeout
- TUI crash: Standalone server detects missing heartbeat and shuts down

## Configuration

| Flag | Description |
|---|---|
| `--tui` | Enable terminal UI mode |
| `--standalone` | Start embedded server (with --tui) |
| `--tui-port` | Override server port for TUI connection |

## Edge Cases

- **TUI without standalone**: Requires server already running with management secret
- **Multiple TUIs**: Only one standalone TUI per server (keep-alive is singular)
- **Server crash in standalone**: TUI detects via failed API calls
- **Terminal resize**: Bubble Tea handles terminal resize events for responsive layout
- **Non-interactive terminal**: TUI may not function in non-TTY environments
