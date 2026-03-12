# SLO and Capacity

## Purpose

Define measurable reliability goals and capacity planning baselines.

## Service Level Indicators (SLIs)

- request success rate
- p95 and p99 latency
- management API availability
- websocket relay session stability

## Suggested SLO Targets (Initial)

- API availability: `>= 99.9%` monthly
- p95 latency (non-streaming): `<= 1200ms` (excluding upstream model compute variance if separated)
- management API availability: `>= 99.9%`
- unexpected 5xx rate: `<= 0.2%`

## Error Budget Policy

- monthly error budget tied to availability SLO
- burn-rate alerts for short and long windows
- rollback or freeze on sustained budget burn

## Capacity Inputs

Track:
- requests/sec by endpoint family
- concurrent streams
- provider distribution
- retry amplification factor
- websocket active session count

## Capacity Planning Loop

1. Baseline current traffic and headroom.
2. Forecast quarterly growth.
3. Run load tests against forecast + safety margin.
4. Update scaling thresholds and infra limits.

## Required Dashboards

- ingress request rate and status
- latency percentiles by route
- retry/quota counters
- token store latency/error rates
- websocket session count and failure reasons
