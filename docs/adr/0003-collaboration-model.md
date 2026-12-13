# ADR-0003: Workspace-scoped collaboration model

## Status
Proposed

## Date
2026-12-13

## Context
Teams need a simple way to organize tasks, notes, projects, and calendar items
without weakening workspace and task privacy boundaries.

## Decision
- An organization can have multiple public or private workspaces. A workspace
  may contain zero or more projects, and each project belongs to exactly one
  workspace; cross-workspace projects are deferred. Tasks may exist without a
  project. Project tasks and calendar items remain within the project's
  workspace.
- Projects have a name, configurable status, optional start and end dates, one
  owner, and one person in charge (PIC). Both are workspace members and may be
  the same person. The owner is accountable; the PIC coordinates execution.
- A project may have one optional primary Client. Clients are organization
  owned, organization-admin managed, and never become workspace members or
  gain implicit project access by being selected for a project.
- Projects may contain project pricing components for one-time fees, retainers,
  or subscriptions. Components may reference reusable Products or
  ServicePlans, but store a snapshot of the name, description, unit, cadence,
  unit price and currency. Catalog edits and archived versions do not change
  existing project snapshots.
- Project totals sum quantity multiplied by unit price. Tax and discount
  automation is deferred; project currency is explicit and all component
  currencies must match it.
- Organizations may create manual invoices and invoice line items for a project.
  Lines may be free-form or snapshot a project component. Invoice records use
  Draft, Finalized, Paid and Voided states, organization-unique numbering,
  issue and due dates, and manually recorded tax, discount or payment data.
  Payment-provider integration and automatic recurring invoice generation are
  deferred.
- Client, Product and ServicePlan deletion is blocked while referenced.
  Deactivate these records instead, while preserving immutable commercial
  snapshots on projects and finalized invoices.
- Tasks have workspace-configurable statuses, a creator, at most one assignee,
  an optional due date, and activity history, including ownership and status
  changes. Provide a small default status set.
- Tasks support subtasks, dependencies such as blockers, and multiple linked
  Markdown notes. Dependencies and subtasks stay within a workspace. Creating a
  dependency requires access to both tasks; inaccessible related tasks must not
  disclose their details.
- Treat Markdown and links as untrusted input. Render sanitized Markdown without
  executing scripts or arbitrary HTML, including in anonymous views.
- Calendar views show manually created events and authorized task due dates.
  Events belong to one workspace and may belong to one of its projects; they
  may be restricted to explicitly invited workspace members. A task due date is
  a calendar representation of the task, not a duplicate event. Recurring
  events are deferred.
- Users can schedule multiple reminders relative to task due dates or event
  start times. Store timestamps in UTC and display them in the user's time zone.
  Use email initially.
- Tasks and projects have a 30-day soft-delete recovery period; permanent
  deletion remains subject to backup expiration.

## Alternatives considered
- **Projects span workspaces:** flexible, but complicates access rules and
  project visibility in the first release.
- **Create a separate event for every task due date:** duplicates state and
  risks inconsistent calendar data.
- **Allow relationships to grant implicit access:** convenient, but could leak
  restricted content.

## Consequences
- Calendar views, project summaries, relationships, and notifications must
  filter results according to the requesting user's access.
- Date and time handling, particularly daylight-saving transitions, needs
  explicit validation.
- Changes to task dates must update their calendar representation without
  synchronizing a duplicate event.

## Open questions
- What default statuses and allowed status transitions should workspaces use?
- What happens to dependent tasks, subtasks, notes, and events when a task or
  project is deleted or restored?
- How should cycles in task dependencies and subtask hierarchies be handled?
