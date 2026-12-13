# ADR-0001: Product scope and shared tenant infrastructure

## Status
Proposed

## Date
2026-12-13

## Context
The product is a simpler alternative to feature-heavy productivity tools for
small and medium teams. Independent organizations must be isolated while
sharing a hosted service. Initial planning targets are approximately 100
organizations and 10,000 total users; these are not tested capacity guarantees.
Tenant privacy and reliable notifications take priority over feature breadth.

## Decision
- An organization is a tenant. A verified user may create an organization or
  join one by invitation, and may belong to multiple organizations. The creator
  becomes its first super admin.
- Organizations share application infrastructure and a PostgreSQL database.
  Every tenant request and agent action operates within an explicitly selected
  organization.
- Enforce tenant isolation in both the application and PostgreSQL row-level
  security (RLS). Set tenant context per transaction and fail closed when it is
  missing. Use tenant-scoped foreign keys and cross-tenant authorization tests.
  RLS does not replace user- and resource-level authorization.
- The first release includes accounts, organizations, workspaces, tasks and
  subtasks, dependencies, Markdown notes, projects, a basic calendar, email
  reminders, organization-scoped clients, project commercial components and
  manual invoices, and authenticated MCP access. It includes Google and
  Microsoft sign-in and permits links to external documents.
- Defer calendar synchronization, richer document integration, automated
  invoicing, payment-provider integration, tax-rule automation, Telegram, and
  unofficial WhatsApp notifications. These remain target capabilities, not
  first-release commitments.
- Protect ordinary business data without claiming regulated-data suitability or
  a particular compliance certification.

## Alternatives considered
- **Database per organization:** stronger physical separation but higher
  provisioning, migration, and operational overhead.
- **Single-organization installation:** simpler tenant boundaries, but does not
  meet the hosted multi-organization goal.

## Consequences
- Tenant boundaries must be maintained in every data access path, background
  job, integration, and MCP action. Connection pooling must not leak tenant
  context between transactions.
- Shared infrastructure reduces initial operating complexity but increases the
  importance of isolation testing and limits independent tenant-level recovery.
- Capacity targets and regulatory suitability require separate validation.

## Open questions
- How will anonymous share tokens securely resolve their organization before
  tenant-scoped RLS is applied, without exposing other organizations?
- What tenant-specific quotas and onboarding limits are appropriate after
  observing actual usage?
- Which data residency or regulatory requirements, if any, apply to customers?
