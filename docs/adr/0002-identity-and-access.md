# ADR-0002: Identity, workspace privacy, and sharing

## Status
Proposed

## Date
2026-12-13

## Context
Users need access to multiple organizations while private workspaces and
restricted tasks must remain private from other organization members, including
administrators. Some tasks also need optional anonymous read-only sharing.

## Decision
### Identity and roles
- Support verified email and password with password reset, plus Google and
  Microsoft OAuth sign-in. Do not rely on unverified provider email addresses.
- Link a provider identity to an existing account only through an authenticated,
  explicit linking flow; do not merge accounts automatically by email.
- Each organization has super admin, admin, and member roles. Super admins
  control organization ownership and security settings; admins handle delegated
  routine administration. Custom roles are deferred.
- Only a super admin may appoint or remove a super admin. Prevent removal or
  deactivation of the last active super admin.

### Resource access
- Public workspaces are open to organization members, not to the internet.
  Private workspaces require an explicit invitation. An organization admin has
  no automatic access to their contents.
- Every private workspace has at least one designated workspace manager who
  controls invitations. Prevent removal of the last manager.
- A super admin may initiate an exceptional, audited recovery when workspace
  managers are unavailable. Notify existing workspace members; recovery can
  grant the initiating super admin access to private content. The verification
  procedure remains open.
- A restricted task is visible only to its creator and explicitly granted
  workspace members; its assignee must have access. Task sharing does not grant
  workspace access. Authorization applies to the task's activity and related
  content as well.
- A subtask requires authorization to both itself and its parent. Relationships
  must not reveal inaccessible task details or bypass restrictions.

### Anonymous task links
- Allow a task in a public workspace to be shared with a revocable, unguessable
  anonymous read-only link. Public workspace membership alone does not publish
  any task.
- A restricted task cannot be anonymously shared. Restricting a task or moving
  it into a private workspace revokes existing public links.
- Links expose only basic task details and explicitly selected notes, not
  activity history, internal user details, or linked private resources.

## Alternatives considered
- **Organization admins can always read private workspaces:** easier recovery,
  but contradicts the privacy boundary.
- **Automatic account linking by matching email:** convenient, but risks
  incorrectly merging identities or enabling account takeover.
- **Public links override all restrictions:** simpler sharing, but undermines
  users' expectations of private content.

## Consequences
- Every read and mutation must enforce organization, workspace, and relevant
  resource restrictions, including anonymous link and agent access.
- Workspace recovery is intentionally exceptional and can expose private
  content to the initiating super admin; its controls must be visible and
  auditable.
- Link views must not leak details through related resources or activity.

## Open questions
- What verification and notification procedure authorizes workspace recovery?
- What exact routine administration and member capabilities do the default roles
  have, and who can create workspaces?
- Which basic task fields and explicit note-selection controls are exposed by
  a public link?
