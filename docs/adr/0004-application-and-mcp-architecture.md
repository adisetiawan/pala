# ADR-0004: Modular backend and user-authorized MCP

## Status
Proposed

## Date
2026-12-13

## Context
The web application and AI agents need consistent access to the same
collaboration capabilities. The preferred stack is Bun, ElysiaJS and Eden,
Vue, PostgreSQL, and NATS JetStream. The initial deployment should be
operationally simple without sacrificing authorization or reliable background
processing.

## Decision
- Start with a modular monolith: a Vue web UI and a Bun/ElysiaJS backend
  providing a REST API and MCP server. Use Eden for typed API consumption.
  REST and MCP call the same domain services and authorization rules.
- Run separate background worker processes where needed. Coordinate database
  changes and outgoing events through a transactional outbox; publish via
  JetStream and make consumers retry-safe and tolerant of duplicate delivery.
- MCP clients act on behalf of an authenticated user in an explicitly selected
  organization. They cannot exceed that user's workspace and resource access.
  Remote clients use user-authorized, revocable, scoped credentials, with
  standard OAuth-based authorization and short-lived access credentials.
- Authorized agents may create and update permitted records without individual
  confirmations. Destructive or externally visible actions require explicit user
  confirmation. Audit mutations with the authorizing user and agent client.
- Treat task content, notes, and external documents as untrusted data, not
  instructions granting an agent additional authority.

## Alternatives considered
- **Microservices from the outset:** independent scaling, but adds deployment,
  data consistency, and operational complexity before the need is demonstrated.
- **Separate business logic for MCP:** faster to prototype, but risks diverging
  authorization and behavior between interfaces.
- **Shared organization-wide agent key:** simpler provisioning, but cannot
  reliably apply individual user permissions or attribution.
- **Direct publish after a database commit:** simpler, but may lose events if
  publishing fails after the transaction succeeds.

## Consequences
- Domain modules must retain clear boundaries even though they deploy together.
- The outbox and workers require monitoring, retries, idempotency, and an
  explicit policy for permanent failures. JetStream delivery does not by itself
  guarantee exactly-once external side effects.
- Agent confirmation, authorization, token revocation, and client attribution
  must be enforced server-side rather than assumed from client behavior.

## Open questions
- Which OAuth authorization server and libraries support the selected MCP
  clients and deployment? Verify current protocol requirements before choosing.
- Which actions count as destructive or externally visible, and how is
  confirmation securely bound to a specific action and request?
- What are the outbox retention, retry, and dead-letter policies?
