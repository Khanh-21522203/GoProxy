# Auth File Schema

## Purpose

Define the versioned JSON schema for persisted authentication artifacts used by watcher, management API, and token stores.

## File Location

- Default local path: `~/.goproxy`
- Remote stores keep the same logical file format.

## Versioned Envelope

```json
{
  "schema_version": 1,
  "auth": {
    "id": "auth_...",
    "provider": "gemini",
    "status": "active",
    "attributes": {},
    "metadata": {},
    "created_at": "2026-03-11T08:00:00Z",
    "updated_at": "2026-03-11T08:00:00Z"
  }
}
```

## Required Fields

Top-level:
- `schema_version` (integer)
- `auth` (object)

Inside `auth`:
- `provider`
- `status`
- `attributes` (object)
- `metadata` (object)

## Provider-Specific Requirements

- `gemini`:
  - OAuth path: `metadata.access_token`
  - API-key path: `attributes.api_key`
- `claude`:
  - API-key path: `attributes.api_key`
  - OAuth path: `metadata.session_key` or equivalent provider token
- `codex`:
  - API-key path: `attributes.api_key`
  - OAuth path: `metadata.access_token`
- `openai-compatibility`:
  - `attributes.api_key`
  - `attributes.base_url`
  - `attributes.provider_key`

## Status Enum

Allowed values:
- `active`
- `disabled`
- `refreshing`
- `error`

## Validation Rules

- Unknown top-level keys are allowed but ignored unless reserved.
- Unknown providers are rejected unless registered as compatibility provider.
- Missing provider-required keys reject file load.
- `schema_version` missing -> treat as v1 for backwards compatibility in v1.

## Migration Rules

- Reader must support at least current and previous schema version.
- On successful load of older version, runtime may normalize in-memory shape.
- Persisted rewrite to latest version only when explicit migration or mutation occurs.

## Security and Redaction

- File exports from management API must support redacted mode.
- Logs must never print token fields.

## Conformance Tests

- parse/validate for each provider type
- unknown-key tolerance tests
- version fallback tests
- redacted export tests
