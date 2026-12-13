---
concord_version: 1
id: bearer-workbench-write-and-idle-threads
type: story
title: "Bearer-authenticated Workbench write, idle thread creation, and command approval API"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/acp-workbench-bridge.md
  - type: depends-on
    target: workspace-access-tokens-and-bearer-auth.md
---

# Bearer-authenticated Workbench write, idle thread creation, and command approval API

## Description

External clients authenticated with a scoped **Workspace Access Token** can create a new idle **Workbench thread** without supplying an upfront prompt (with the default title automatically updated from the first prompt), send user-attributed messages (including `follow-up` messages on busy threads and switching among authorized agent profiles/models), abort active turns, answer or dismiss parked questions, and approve or deny pending Workbench commands. All mutations preserve server-side workspace RBAC, `user_agent` profile ownership checks, multiplayer actor attribution, and audit logging, while bearer-authenticated command approval requests bypass cookie-only browser `Origin` CSRF checks.

## Acceptance criteria

- Creating a **Workbench thread** accepts an omitted `prompt`, immediately allocating the thread worktree and session storage in an active idle state with a default title that updates from the first submitted user message if no custom title was provided.
- Workbench write endpoints (create thread, send message, abort turn, respond to parked question) accept `concord_pat_...` tokens carrying `workbench:write` scope and enforce the user's current `engineering.use` permission, archived-workspace status, and `user_agent` profile ownership (blocking access to another user's `user_agent` profile).
- Messages, aborts, and question responses sent via bearer token attribute the action to the token's owning user in the thread transcript and audit log, matching multiplayer web Workbench behavior.
- Command approve and deny endpoints accept `concord_pat_...` tokens carrying `workbench:approve` scope without requiring a browser `Origin` header, while still enforcing command-review RBAC and workspace membership; browser-cookie requests continue enforcing the `Origin` CSRF check.
- Read-only (`workbench:read`) tokens are rejected with clear permission errors on all Workbench write and command approval endpoints, and `workbench:write` tokens without `workbench:approve` are rejected on command approval endpoints.
- Shared contracts, OpenAPI spec, and Orval hooks are regenerated if request schemas change, and DB-backed API integration tests cover idle thread creation, title update on first prompt, bearer-authenticated writes/aborts/question responses, `user_agent` isolation, and bearer command approval/denial.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/acp-workbench-bridge/issues/02-bearer-workbench-write-and-idle-threads.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
