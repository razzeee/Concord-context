---
concord_version: 1
id: acp-bridge-questions-approvals-and-multiplayer
type: story
title: "concord-acp parked questions, command approvals (allow_always), and multiplayer cancellation"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/acp-workbench-bridge.md
  - type: depends-on
    target: thread-scoped-always-allow-command-grants.md
  - type: depends-on
    target: acp-bridge-interactive-turns.md
---

# concord-acp parked questions, command approvals (allow_always), and multiplayer cancellation

## Description

Developers using `concord-acp` can resolve every human-in-the-loop pause on a **Workbench thread** directly from their ACP client while staying in sync with teammates in the Concord web UI. Parked `question` tool calls are sent as ACP `elicitation/create` (`mode: "form"`) requests when supported (falling back to `session/request_permission` for single-choice questions or a notice with a direct Concord web link for richer forms). Pending sandboxed command approvals are sent as ACP `session/request_permission` prompts offering `allow_once`, `allow_always`, and `reject_once` when the token has `workbench:approve` (or a notice + web link otherwise). If a teammate resolves a pending command or question in the Concord web UI first, the bridge immediately cancels the stale ACP client request (`$/cancel_request`) and streams the resolved state.

## Acceptance criteria

- When a **Workbench thread** parks on a `question` tool call and the ACP client advertised `clientCapabilities.elicitation.form`, the bridge sends `elicitation/create` (`mode: "form"`) and forwards accepted answers or decline/cancel dismissals to Concord's question-response endpoint.
- When the ACP client does not advertise `elicitation.form`, single-choice parked questions fall back to `session/request_permission`, and multi-question or free-text parked questions emit a clear notice / agent message containing a direct link to the **Workbench thread** in the Concord web UI.
- When a sandboxed command enters `waiting_for_approval` and the token carries `workbench:approve` (and the user has approval rights), the bridge sends `session/request_permission` with `allow_once`, `allow_always`, and `reject_once` options and forwards the decision to Concord's command approve/deny endpoint (setting `alwaysAllow: true` for `allow_always`).
- When the token lacks `workbench:approve` (or approval fails due to insufficient workspace permissions), pending command approvals degrade gracefully to a clear notice with a direct link to the **Workbench thread** in the Concord web UI instead of hanging.
- When an SSE update shows a pending command approval or parked question was resolved externally (e.g., by a teammate in the web Workbench), the bridge sends `$/cancel_request` for the matching in-flight ACP client request and streams the updated state so the client never hangs on a stale prompt.
- Stdio protocol tests cover `elicitation/create`, both question fallbacks, `session/request_permission` (`allow_once`, `allow_always`, `reject_once`, and no-approve fallback), and multiplayer `$/cancel_request`; an end-to-end live API integration test verifies full command approval (`allow_always`) and question resolution round-trips through `concord-acp`.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/acp-workbench-bridge/issues/06-acp-bridge-questions-approvals-and-multiplayer.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
