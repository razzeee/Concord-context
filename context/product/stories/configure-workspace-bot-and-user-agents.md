---
concord_version: 1
id: configure-workspace-bot-and-user-agents
type: story
title: "Configure workspace bot and user-specific AI agents"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/integrations.md
  - type: depends-on
    target: run-pi-durable-pinned-repositories.md
---

# Configure workspace bot and user-specific AI agents

## Description

Allow each workspace to configure AI agent profiles—both a workspace-level bot agent for shared/automated workflows and user-specific agent profiles so individual members can configure their own model providers, credentials, and preferences—wired cleanly into Pi Durable sessions and Concord's MCP server.

## Acceptance criteria

- Workspace owners can create, test, update, rotate credentials for, enable/disable, and delete a workspace-level **bot agent** configuration (provider, model, encrypted credential, allowed capabilities, and bounded policy ceiling).
- Workspace members with agent-use permissions can create, test, update, rotate credentials for, and delete their own **user-specific agent** configuration scoped to `(user, workspace)`.
- Starting a session in the web UI (or via MCP) lets an authorized user select their own user-specific agent or the workspace bot agent (when permitted by workspace policy); automated/webhook-triggered runs use the workspace bot agent explicitly.
- Credentials are encrypted at rest, redacted from API responses and logs, and never mounted into untrusted `apps/runner` containers. No member—including a workspace owner—can read, test, or run another user's personal agent credential.
- Effective permissions are strictly bounded: a user-specific agent cannot exceed its owner's current workspace role/capabilities, and a workspace bot agent cannot exceed its configured capability/policy ceiling. Neither can self-approve command requests or bypass Forgejo PR review.
- Revoking a credential, disabling a profile, or removing a member from a workspace immediately prevents new dispatches using that profile while retaining historical session receipts and audit records.
- Session records, findings, drafts, and audit logs explicitly record agent ownership (`workspace_bot` vs. `user_agent`), profile ID, initiating human or trigger, and resolved provider/model.
- Automated tests cover encrypted storage, secret non-disclosure, cross-user and cross-workspace isolation, role-downgrade/removal revocation, connection testing, and provenance recording.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/27-configure-workspace-bot-and-user-agents.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
