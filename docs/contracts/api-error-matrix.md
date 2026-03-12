# API Error Matrix

## Purpose

Define a single error contract for all GoProxy HTTP surfaces so clients, operators, and tests can rely on deterministic status codes, error bodies, and retry behavior.

## Scope

Covered endpoints:
- `/v1/*`
- `/v1beta/*`
- `/v1internal*`
- `/v1/management/*`
- `/v1/ws` (HTTP upgrade failures only)

## Canonical Error Envelope

```json
{
  "error": {
    "code": "AUTH_INVALID_API_KEY",
    "message": "Invalid API key",
    "category": "auth",
    "retryable": false,
    "http_status": 401,
    "request_id": "req_01H...",
    "provider": "gemini",
    "model": "gemini-2.5-pro",
    "details": {
      "hint": "Use Authorization: Bearer <key>"
    }
  }
}
```

## Error Categories

- `auth`: credential missing/invalid/expired
- `input`: malformed payload, unsupported params
- `routing`: model/provider not found, no credential available
- `quota`: quota exceeded, cooldown active
- `upstream`: provider/network failures
- `internal`: unexpected runtime error
- `management`: management auth/policy failures

## Standard Status Mapping

- `400`: invalid request body/params (`input`)
- `401`: missing/invalid API key or management secret (`auth`, `management`)
- `403`: policy denied (remote mgmt disabled, origin restricted)
- `404`: unknown route/model/resource
- `409`: state conflict (schema/version/state mutation conflict)
- `422`: semantically invalid payload (valid JSON but invalid contract)
- `429`: quota exceeded or all credentials cooling down
- `500`: internal unexpected error
- `502`: upstream gateway/protocol error
- `503`: upstream unavailable
- `504`: upstream or relay timeout

## Retryability Rules

Retryable by default:
- `429`, `500`, `502`, `503`, `504`
- network timeout/reset

Non-retryable by default:
- `400`, `401`, `403`, `404`, `409`, `422`

Overrides:
- provider-specific classifiers may mark particular responses retryable/non-retryable.
- final `retryable` flag in response must reflect actual conductor decision path.

## Endpoint-Specific Notes

- `/v1/models`:
  - unknown user-agent branch should fallback to OpenAI model format, not error.
- `/v1/management/*`:
  - never leak whether secret exists; return generic auth failure.
- `/v1/ws`:
  - upgrade auth failure returns HTTP envelope; websocket-level errors use ws protocol doc.

## Logging Requirements

Every error log entry must include:
- `request_id`
- `route`
- `status`
- `error.code`
- `provider` (if known)
- `model` (if known)
- `auth_id` (if known and safe)

Never log:
- raw access tokens
- API keys
- management secret values

## Test Conformance

Must have tests for:
- envelope shape per endpoint family
- status/code mapping
- retryable flag correctness
- sensitive data redaction in logs

## Change Management

- Adding a new `error.code` requires updating this matrix and tests.
- Existing `error.code` semantics are backwards compatible within major version.
