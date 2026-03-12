# Secret Rotation

## Purpose

Define safe rotation procedures for credentials and secrets without prolonged downtime.

## Secrets in Scope

- management secret key/password
- provider API keys
- OAuth refresh credentials
- token store backend credentials
- TLS certificates/keys

## Rotation Principles

- prefer overlap windows (old + new accepted during transition)
- verify before revoke
- roll gradually and monitor error rates

## Management Secret Rotation

1. Add new secret in secure source.
2. Deploy config/env update.
3. Verify management auth with new secret.
4. Revoke old secret.
5. Confirm no operator lockout.

## Provider Key Rotation

1. Add new key alongside old key.
2. Mark old key lower priority or disabled after validation.
3. Monitor provider success/error metrics.
4. Remove old key once stable.

## OAuth Credential Rotation

- trigger re-login or refresh flow for affected providers
- verify auth file/schema validity after update
- ensure watcher applies updates without race conditions

## Emergency Rotation

For suspected leak:
- revoke immediately
- force reload auth state
- invalidate related sessions
- run incident process and impact analysis

## Verification Checklist

- success rates unchanged after rotation
- no spike in 401/403/429 due to bad cutover
- logs show no secret exposure during process
