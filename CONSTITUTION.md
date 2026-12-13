# Constitution

The project's quality bar. Numbers have reasons; changing the bar needs its own reviewed change, never the change that is failing it.

Status: no application code exists yet. Tool choices below are defaults to confirm when the first package is scaffolded; until a command exists, the rule still applies by review.

## Floor (always enforced)

- No new suppressions: `@ts-ignore`, `@ts-expect-error` without a reason, `eslint-disable`, `biome-ignore`, `istanbul ignore`, `c8 ignore`.
- No stubs that throw "not implemented", no empty `catch`, no `TODO` standing in for an implementation.
- No skipped or deleted tests without the reason in the commit message.
- No secrets in source or fixtures; configuration comes from the environment.
- This file is not weakened in the same change that fails it.

## Coding standards

- TypeScript `strict` everywhere, Bun runtime. No `any`; use `unknown` and narrow.
- Validate every external input (REST, MCP, webhooks, provider callbacks) at the boundary with a schema; derive types from the schema.
- REST and MCP call the same domain services. Authorization lives in the domain layer, never only in a route or tool handler ([ADR-0004](docs/adr/0004-application-and-mcp-architecture.md)).
- Every tenant-scoped query runs inside a transaction with the organization context set, so row-level security applies; a missing context fails closed ([ADR-0001](docs/adr/0001-product-scope-and-tenancy.md)).
- Workspace and task restrictions are checked on every read path, including activity, relations, calendar, notifications, public links, and MCP ([ADR-0002](docs/adr/0002-identity-and-access.md)).
- Store timestamps in UTC; convert for display only.
- Treat Markdown, task text, and external documents as untrusted: sanitize on render, and never let it widen agent authority.
- Side effects (email, JetStream publish) go through the outbox; consumers are idempotent.
- Modules own their data; cross-module calls go through exported service interfaces, not table access.
- Comment only the non-obvious why. Delete dead code.
- Prefer small commits using `type: subject` messages (`feat`, `fix`, `docs`, `test`, `refactor`, `chore`).

## Test coverage

| Rule | Threshold | Reason |
| --- | --- | --- |
| Coverage of changed lines | ≥ 80% | Forces a test for new behavior while allowing config lines |
| Project coverage | Never below the recorded value | A ratchet needs no up-front target |
| Authorization and tenant-isolation code | Every rule has a deny test and an allow test | A leak is the product's worst failure |

Mandatory tests:

- **Cross-tenant:** a user in organization A cannot read or mutate organization B data through REST, MCP, workers, or public links.
- **Privacy:** organization admins cannot read private-workspace content; restricted tasks, subtasks, dependencies, and activity do not leak titles or existence to unauthorized users.
- **Public links:** revoked when a task becomes restricted or moves to a private workspace; expose only the agreed fields.
- **MCP:** acts within the authorizing user's permissions; destructive actions require confirmation.
- **Notifications:** access is rechecked at send time; duplicate delivery is harmless.
- **Time:** reminders and due dates across time zones and daylight-saving changes.

Test practice:

- Unit tests for domain logic; integration tests against a real PostgreSQL (with RLS enabled) and NATS JetStream rather than mocks of them.
- Mock only external providers (Resend, Google, Microsoft).
- A bug fix starts with a test that fails first.
- Tests are deterministic: no real clocks, network, or shared state between tests.

## Checks

| Stage | Runs | Budget |
| --- | --- | --- |
| After edit | Typecheck, lint, secrets scan | seconds, changed files |
| Task end | Related tests plus coverage of changed lines | under 90 seconds |
| CI | Everything, plus dependency and static security scans | unlimited |

Default tools to confirm at scaffolding: `tsc --noEmit`, `biome check`, `bun test --coverage`, `gitleaks detect --redact`, `osv-scanner` (nothing high or above), and Semgrep for code findings. Add accessibility checks (axe, zero critical or serious) once the web UI has a preview URL. Whatever is chosen, record the exact commands here and mirror them in package scripts.

## Exceptions

| ID | Rule | Path | Reason | Owner | Expires |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

Every exception needs an owner and an expiry within 90 days.
