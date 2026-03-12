# Threat Model

## Purpose

Define key assets, trust boundaries, threats, and mitigations for GoProxy.

## Critical Assets

- provider API keys and OAuth tokens
- management secrets
- auth/config artifacts
- request/response payloads
- operational logs

## Trust Boundaries

- external clients -> GoProxy API
- operators -> management API
- GoProxy -> provider upstream APIs
- GoProxy -> token store backends

## Threat Categories

- spoofing (invalid auth impersonation)
- tampering (config/auth artifact manipulation)
- repudiation (insufficient audit trail)
- information disclosure (secret leakage)
- denial of service (retry amplification, ws flood)
- elevation of privilege (management route abuse)

## Primary Mitigations

- strict API and management authentication
- least-privilege deployment and secret access
- input validation and schema enforcement
- rate limiting and timeout controls
- structured logging with secret redaction
- encrypted transport for all external and backend links

## Security Test Requirements

- auth bypass tests
- management policy enforcement tests
- secret redaction tests
- malformed payload and protocol abuse tests

## Review Cadence

- update threat model at each major release
- mandatory review after security incident
