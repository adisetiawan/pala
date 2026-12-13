# ADR-0005: Phased integrations and observable notifications

## Status
Proposed

## Date
2026-12-13

## Context
Users need reminders and links to external work, while Google Calendar,
document-provider integrations, and additional messaging channels introduce
consent, availability, privacy, and operational risks.

## Decision
- Use Resend for first-release email notifications. Users may configure
  multiple reminders relative to a task due date or event start time.
- Check recipient authorization again when sending; do not send pending
  notifications after access is revoked. Avoid sensitive notification content.
- Treat delivery as best effort: retry observable failures, suppress duplicate
  sends where feasible, and surface permanent failures. Do not promise
  exactly-once delivery or delivery at a precise time.
- Initially support links to Google Docs and Microsoft 365 documents without
  importing content or changing provider-side permissions. Richer integration
  and provider-authorized discovery are future work.
- Add Google Calendar integration later, beginning with one-way export to a
  user-selected Google calendar under per-user consent. Document disconnect and
  synchronization failure behavior.
- Defer optional organization-configured Telegram and unofficial WhatsApp
  notifications. Warn about unofficial WhatsApp delivery and account risks;
  neither channel is required during registration.
- Encrypt external-provider credentials at rest, request minimum necessary
  scopes, support revocation, and remove or invalidate credentials on
  disconnect. Provider failures must be visible.
- Defer invoicing details; do not assume payment processing, tax compliance, or
  accounting integration.

## Alternatives considered
- **Two-way Google Calendar sync first:** richer collaboration, but adds
  conflict resolution and external change handling before the basic product is
  validated.
- **Import document contents and manage provider permissions:** deeper
  integration, but expands data handling and permissions complexity.
- **Require messaging integration at registration:** adds onboarding friction
  and depends on channels with different reliability and account risks.

## Consequences
- Notifications are asynchronous and must respect current access, not only
  access at scheduling time. External provider delivery is outside direct
  control of the application.
- Calendar exports need reconciliation, disconnect behavior, and error reporting
  before implementation.
- Unofficial WhatsApp support requires a separate feasibility and risk review.

## Open questions
- Which notification events, recipient preferences, and failure surfaces are
  required beyond scheduled reminders?
- How should calendar export handle edits, deletion, conflicts, and disconnect?
- What are the business workflows, tax requirements, and data model for
  project invoices?
