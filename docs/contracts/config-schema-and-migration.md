# Config Schema and Migration

## Purpose

Define a versioned configuration contract and migration rules for `config.yaml`.

## Version Field

Add explicit field:
- `config-version: 1`

If missing:
- treat as `1` during v1 lifecycle
- warn once at startup

## Schema Principles

- Strict validation for known critical keys.
- Safe defaults for optional keys.
- Deprecated keys accepted for one major version with warning.

## Compatibility Policy

- Patch/minor releases: backwards compatible config keys.
- Major release: deprecated keys may be removed.

## Migration Workflow

1. Load raw config.
2. Detect `config-version`.
3. Apply migration transforms in order (`vN -> vN+1`).
4. Validate normalized config.
5. Start service.

## Example Migration Table

- `v1 -> v2` (example future):
  - rename `request-retry` -> `retry.max-attempts`
  - map old value if new missing
  - emit deprecation warning

## Validation Levels

- `error`: startup blocked
- `warning`: startup allowed, operator should fix soon
- `info`: recommended cleanup only

## Required Validation Coverage

- listener config (`host`, `port`, tls keys)
- management auth config
- provider key sections
- retry/quota limits
- token store selectors

## Tooling Requirement

Provide a config migration command:
- `goproxy config migrate --in config.yaml --out config.migrated.yaml`

## Tests

- schema validation tests
- migration transform tests
- warning/error level tests
