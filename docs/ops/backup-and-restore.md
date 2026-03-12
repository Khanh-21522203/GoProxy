# Backup and Restore

## Purpose

Define what state must be backed up and how to restore safely.

## Backup Scope

Always backup:
- `config.yaml` and related config artifacts
- auth artifacts from active token store
- management-specific operational exports (if enabled)

Optionally backup:
- request/error logs (for audit/compliance)

## Backup Frequency

Recommended:
- config: every change + daily snapshot
- auth/token state: hourly snapshots + WAL/binlog strategy if DB-backed
- logs: per retention policy

## Restore Procedure (High-Level)

1. Stop write traffic to management/auth mutation paths.
2. Restore config and token store state.
3. Start one instance in validation mode.
4. Run conformance checks:
- auth entries load correctly
- model registry populated
- management auth works
5. Reintroduce traffic gradually.

## Post-Restore Validation Checklist

- API success rate baseline restored
- no auth parse errors
- no unexpected schema migration errors
- management API available to operators

## Disaster Recovery Drill

Perform quarterly drill:
- simulate token store loss
- restore from backup
- measure RTO and RPO
