# Feature: Management API Control Plane

## 1. Purpose

Implement authenticated management endpoints for runtime configuration, credential operations, logs, usage data, and OAuth helpers.

Source doc: docs/api/management-api.md

## 2. Responsibilities

- Protect management routes with secret-key auth and locality rules
- Expose CRUD endpoints for config and auth files
