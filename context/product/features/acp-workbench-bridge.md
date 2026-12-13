---
concord_version: 1
id: acp-workbench-bridge
type: feature
title: "Workbench in external editors"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: implements
    target: ../requirements/authorization.md
---

# Workbench in external editors

An editor user can join a shared Workbench thread through the scoped ACP bridge.

## Historical scope

- [Workspace Access Tokens management and fail-closed bearer authentication](../stories/workspace-access-tokens-and-bearer-auth.md)
- [Bearer-authenticated Workbench write, idle thread creation, and command approval API](../stories/bearer-workbench-write-and-idle-threads.md)
- [Server-side thread-scoped "Always allow" command grants (API + Web Workbench)](../stories/thread-scoped-always-allow-command-grants.md)
- [concord-acp stdio bridge — session discovery, replay, and live streaming](../stories/acp-bridge-read-and-stream.md)
- [concord-acp interactive turns — session/new, session/prompt, session/cancel, and model switching](../stories/acp-bridge-interactive-turns.md)
- [concord-acp parked questions, command approvals (allow_always), and multiplayer cancellation](../stories/acp-bridge-questions-approvals-and-multiplayer.md)
