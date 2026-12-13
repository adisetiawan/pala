# ADR-0006: Single-host operations and data lifecycle

## Status
Proposed

## Date
2026-12-13

## Context
The initial deployment targets a modest hosted service with limited operational
complexity. A single host introduces availability and recovery limitations that
must be explicit.

## Decision
- Deploy application components with Docker Compose on one host. Run
  PostgreSQL and NATS JetStream on that host outside the containers.
- Terminate HTTPS at a reverse proxy, keep PostgreSQL and NATS off the public
  internet, and keep credentials outside source control.
- Take daily encrypted backups and store them separately from the host. Initial
  recovery targets are a 24-hour recovery point and one business day recovery
  time; validate both with restore tests. They are targets, not guarantees.
- Monitor application health, background-job failures, backup freshness, and
  disk usage. The first release has no promised uptime SLA.
- Organization super admins can request organization deletion. Provide a
  30-day recovery grace period and expire backups containing deleted data within
  90 days, subject to legal obligations and verified backup procedures.
- Record security-sensitive audit events separately from task activity. Retain
  security audit events for one year; allow organization admins to view them
  without exposing private content. Limit task activity details to authorized
  viewers.

## Alternatives considered
- **Multi-host highly available deployment immediately:** improves resilience,
  but increases operating complexity beyond the initial target.
- **Backups only on the application host:** convenient, but does not protect
  against host loss.
- **No defined retention targets:** simpler initially, but leaves deletion,
  recovery, and customer expectations unclear.

## Consequences
- Host failure can cause an outage and data loss within the recovery window.
  Restore procedures must account for both database data and pending background
  work; backups alone do not prove recoverability.
- Deletion, backup expiry, and one-year audit retention need a compatible
  implementation and must not silently contradict legal obligations.
- Operational targets require monitoring, periodic restoration exercises, and
  revision if actual results do not meet them.

## Open questions
- What backup schedule and recovery procedure can consistently meet the
  stated objectives, including pending outbox and JetStream work?
- What fields may security audit events contain without leaking private content?
- What specific legal retention requirements and alert thresholds apply?
