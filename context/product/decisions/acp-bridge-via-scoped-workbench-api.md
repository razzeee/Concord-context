---
concord_version: 1
id: acp-bridge-via-scoped-workbench-api
type: decision
title: "Connect external ACP clients through a scoped Workbench API bridge"
status: active
owners:
  - razzeee
capabilities:
  - product
---

# Connect external ACP clients through a scoped Workbench API bridge

External Agent Client Protocol (ACP) clients such as T3 Code or Zed connect to Concord through a local stdio bridge (`concord-acp`) that talks HTTPS and SSE to Concord's Workbench HTTP API using user-scoped and workspace-scoped bearer tokens (`concord_pat_...`). Clients do not connect to `@earendil-works/pi-durable` or read `CONCORD_WORKTREE_ROOT`.

[Original decision](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/docs/adr/0001-acp-bridge-via-scoped-workbench-api.md)
