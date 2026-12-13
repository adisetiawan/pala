# AGENTS.md

Pala: multi-tenant productivity web app with a built-in MCP server. Design phase; no application code yet.

- Read [CONSTITUTION.md](CONSTITUTION.md) before writing code. Meet its bar without editing it to pass a change.
- Read the relevant [ADR](docs/adr/) before changing tenancy, access, collaboration, MCP, notifications, or operations. ADRs are Proposed: list conflicts and ask, then update the ADR in the same change as any decision change.
- Stack: Bun, ElysiaJS with Eden, Vue, PostgreSQL and NATS JetStream on the host, Docker Compose, Resend.

## Rules that are easy to miss

- Privacy beats convenience: admins cannot read private workspaces, and restricted tasks leak nothing to anyone without access, including agents.
- Resolve the organization explicitly on every request, job, and MCP call.
- MCP acts as the authorizing user and never exceeds their permissions.
- Mark unresolved choices as open in the ADR rather than inventing answers.

## Workflow

- Write the failing test first for behavior and bug fixes.
- Commit small, using `type: subject` messages. Do not push without being asked.
- Keep this file short; put reasons and detail in the ADRs and the constitution.
