<p align="center">
  <img src="docs/pala-banner.png" alt="Pala banner" width="100%">
</p>

# Pala

Pala is a planned multi-tenant, web-based productivity tool for small and medium teams. It aims to be simpler than feature-heavy task managers such as ClickUp, and includes a built-in MCP server so AI agents can work with the same data as users.

> **Status:** Design phase. No application code exists yet. The decisions below come from [proposed ADRs](docs/adr/) and may change before acceptance.

## Goals

- Keep task and project collaboration simple.
- Prioritize tenant privacy and reliable notifications over feature breadth.
- Give AI agents user-scoped access through MCP, never broader than the authorizing user.
- Start with simple single-host operations, with planning targets of about 100 organizations and 10,000 users. These are not validated capacity guarantees.

## Planned features

### First release

- Email/password (verified, with reset), Google, and Microsoft sign-in.
- Organizations as tenants. Users may belong to several organizations; the creator becomes the first super admin. Roles: super admin, admin, member.
- Public and private workspaces within an organization.
- Tasks with statuses, one assignee, due dates, activity history, subtasks, dependencies (such as blockers), and linked Markdown notes.
- Read-only anonymous task links for tasks in public workspaces, plus restricted tasks visible only to selected workspace members.
- Projects scoped to one workspace, with status, start/end dates, an owner, and a person in charge (PIC).
- Basic calendar with manual events and task due dates, and multiple email reminders.
- Links to Google Docs and Microsoft 365 documents.
- Authenticated MCP server with user-authorized, revocable, scoped access.

### Later phases

- One-way Google Calendar export, then richer document integrations.
- Recurring events.
- Invoicing (requirements not yet defined).
- Optional Telegram and unofficial WhatsApp notifications, configured per organization.

## Key design decisions

| Area | Decision | ADR |
| --- | --- | --- |
| Tenancy | Shared PostgreSQL database and application, with row-level security, tenant-scoped keys, and application authorization. | [0001](docs/adr/0001-product-scope-and-tenancy.md) |
| Access | Private workspaces are not readable by organization admins by default. Exceptional super admin recovery is audited and notifies members. | [0002](docs/adr/0002-identity-and-access.md) |
| Collaboration | Projects, subtasks, dependencies, and events stay within one workspace; Markdown is sanitized. | [0003](docs/adr/0003-collaboration-model.md) |
| Architecture | Modular monolith; REST and MCP share domain services. Outbox with NATS JetStream and retry-safe workers. | [0004](docs/adr/0004-application-and-mcp-architecture.md) |
| Notifications | Resend email first; best-effort, observable delivery rechecking access when sending. | [0005](docs/adr/0005-integrations-and-notifications.md) |
| Operations | Single-host Docker Compose, daily encrypted off-host backups, and defined retention targets. | [0006](docs/adr/0006-operations-and-data-lifecycle.md) |

## Tech stack

- **Backend:** Bun and ElysiaJS (REST API, MCP server), with Eden for typed clients.
- **Frontend:** Vue.
- **Data and messaging:** PostgreSQL and NATS JetStream, both running on the host.
- **Deployment:** Docker Compose behind an HTTPS reverse proxy.
- **Email:** Resend.

## Operations targets

These are targets to validate, not service guarantees:

- Recovery point objective: 24 hours.
- Recovery time objective: one business day.
- No uptime SLA in the first release.
- 30-day recovery for deleted tasks, projects, and organizations; backups containing deleted data expire within 90 days.
- One-year retention for security audit events.

## Not guaranteed

- Suitability for regulated data or any compliance certification.
- Exactly-once or exact-time notification delivery.
- Unofficial WhatsApp reliability or account safety.

## Architecture decision records

All ADRs are currently **Proposed** and list their open questions.

1. [Product scope and shared tenant infrastructure](docs/adr/0001-product-scope-and-tenancy.md)
2. [Identity, workspace privacy, and sharing](docs/adr/0002-identity-and-access.md)
3. [Workspace-scoped collaboration model](docs/adr/0003-collaboration-model.md)
4. [Modular backend and user-authorized MCP](docs/adr/0004-application-and-mcp-architecture.md)
5. [Phased integrations and observable notifications](docs/adr/0005-integrations-and-notifications.md)
6. [Single-host operations and data lifecycle](docs/adr/0006-operations-and-data-lifecycle.md)
