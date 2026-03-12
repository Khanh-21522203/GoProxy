# WebSocket Relay Protocol

## Purpose

Specify the application protocol used over `/v1/ws` between GoProxy and runtime relay clients.

## Connection Model

1. Client connects to `GET /v1/ws`.
2. Optional API key auth based on `ws-auth` setting.
3. Server sends `hello` frame.
4. Client sends `register` frame.
5. Session becomes routable by `provider_key` and `session_id`.

## Frame Format

All frames are JSON objects.

```json
{
  "type": "request|response|error|ping|pong|hello|register|ack|close",
  "id": "msg_...",
  "session_id": "ws_...",
  "provider_key": "wsruntime",
  "timestamp": "2026-03-11T08:00:00Z",
  "payload": {},
  "error": {
    "code": "RELAY_TIMEOUT",
    "message": "Timeout waiting for response"
  }
}
```

## Required Fields by Type

- `hello`: `type`, `session_id`, `payload.server_version`
- `register`: `type`, `id`, `provider_key`, `payload.capabilities`
- `request`: `type`, `id`, `provider_key`, `payload.request`
- `response`: `type`, `id`, `payload.response`
- `error`: `type`, `id`, `error.code`, `error.message`
- `ping`/`pong`: `type`, `id` optional
- `close`: `type`, `error` optional

## Correlation and Timeouts

- `request.id` must be unique among inflight requests for a session.
- `response.id` or `error.id` must match an inflight `request.id`.
- Server timeout for inflight request is configurable (default recommended: 30s).
- On timeout:
  - server emits local error to executor path
  - inflight entry is removed

## Heartbeats

- Server sends `ping` every `heartbeat_interval` (default 15s).
- Client must reply `pong` within `heartbeat_timeout` (default 10s).
- Missing heartbeat triggers session close and runtime auth removal.

## Session Replacement

If a new connection registers same `provider_key` + identity:
- old session is closed with `close` frame and reason `SESSION_REPLACED`
- new session becomes active

## Error Codes

- `RELAY_BAD_FRAME`
- `RELAY_UNAUTHORIZED`
- `RELAY_UNREGISTERED`
- `RELAY_TIMEOUT`
- `RELAY_INTERNAL`
- `SESSION_REPLACED`

## Security Requirements

- Validate max frame size.
- Reject unknown frame `type`.
- Validate required fields by frame type.
- Sanitize logged frame payloads for secrets.

## Compatibility Rules

- Unknown optional fields must be ignored.
- Unknown required fields for a known type cause `RELAY_BAD_FRAME`.
- Breaking protocol changes require protocol version bump in `hello.payload.server_version`.
