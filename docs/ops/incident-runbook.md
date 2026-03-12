# Incident Runbook

## Purpose

Provide a standard response process for operational incidents.

## Severity Levels

- `SEV1`: major outage or critical security issue
- `SEV2`: significant degradation, partial outage
- `SEV3`: minor degradation, workaround available

## Global Incident Flow

1. Detect and acknowledge alert.
2. Assign incident commander.
3. Stabilize service (mitigate first, then root cause).
4. Communicate status updates.
5. Recover and verify SLO return.
6. Run postmortem with action items.

## Common Incidents

### Provider 429 Storm

Immediate actions:
- verify cooldown and retry parameters
- reduce retry pressure if amplification observed
- enable fallback providers if configured

### Management API Lockout

Immediate actions:
- validate secret source precedence
- verify remote-management policy flags
- use local-only recovery path

### Token Store Unavailable

Immediate actions:
- confirm backend health
- switch to fallback strategy if defined
- prevent destructive auth operations until consistency confirmed

### WebSocket Relay Instability

Immediate actions:
- inspect session churn and heartbeat failures
- verify LB stickiness and timeout settings
- disable relay path if causing broad request failures

## Postmortem Requirements

- timeline
- root cause
- customer impact
- what detection missed
- prevention actions with owners and due dates
