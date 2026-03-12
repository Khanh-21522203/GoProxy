# Deployment Topologies

## Purpose

Define supported deployment patterns for development, staging, and production.

## Topology A: Single-Node (Dev)

- one GoProxy process
- local file token store
- local config and auth dir

Use when:
- local development
- CI smoke tests

## Topology B: Single Instance Production

- one GoProxy instance behind reverse proxy/LB
- durable token store (Postgres/object/git)
- centralized logs

Use when:
- low-to-medium traffic
- simple operational model

## Topology C: Active-Active Multi-Instance

- multiple GoProxy instances behind LB
- shared durable token store
- shared config distribution process
- sticky websocket routing if ws relay heavily used

Use when:
- high availability required
- burst traffic or multi-region edge ingress

## Critical Deployment Decisions

- token store backend and durability
- TLS termination point
- management API exposure policy (prefer internal-only)
- websocket relay routing and session stickiness

## Baseline Environment Requirements

- health/readiness probing
- graceful shutdown timeout configuration
- request timeout and upstream timeout alignment
- centralized metrics and logs

## Rollout Strategy

- canary one instance
- verify SLOs and error matrix
- progressive traffic shift
- rollback on threshold breach
