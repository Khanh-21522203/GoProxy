# WebSocket Relay

## Purpose

The WebSocket relay allows GoProxy to use runtime-connected browser/agent sessions as temporary execution channels.

## Assumptions

- Relay endpoint is exposed at `/v1/ws`.
- Sessions are ephemeral and exist only while connected.
- Connected sessions can be registered as runtime auth/providers.

## Responsibilities

- Upgrade HTTP to WebSocket
- Track active relay sessions by provider/session ID
- Forward executor requests over WebSocket and return responses
- Register/unregister runtime auth entries on connect/disconnect

## Core Components

- `internal/wsrelay/manager.go`
- `internal/runtime/executor/wsrelay_executor.go` (or equivalent)
- `pkg/goproxy/service.go` callbacks for connect/disconnect events

## Connection Lifecycle

1. Client connects to `GET /v1/ws`.
2. Server upgrades the connection and creates a session.
3. Session is indexed in relay manager and optionally bound to a provider key.
4. Service receives `onConnected` and registers runtime auth.
5. On close/error, service receives `onDisconnected` and removes runtime auth.

## Forwarding Flow

1. Auth manager selects runtime provider.
2. Relay executor calls `wsGateway.Send(ctx, provider, payload)`.
3. Manager routes payload to active session.
4. Session returns response payload.
5. Executor converts response back to handler format.

## Configuration

- `ws-auth`: require API key for WebSocket connections

## Security Notes

- Enable `ws-auth` in non-local environments.
- Enforce origin checks if browser-origin trust boundaries matter.
- Expire stale sessions aggressively on disconnect/read errors.

## Failure Modes

- Provider not connected: execution returns relay unavailable error.
- Send timeout: request fails and conductor may retry with other credentials.
- Session replacement: previous session is closed and unregistered cleanly.
