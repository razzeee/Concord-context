---
concord_version: 1
id: thread-restrictions
type: story
title: "Thread restrictions"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
---

# Thread restrictions

## Description

Let participants inspect effective built-in tools before sending a message, disable a tool for one Workbench thread and restore the inherited setting.

## Acceptance criteria

- Show the source and reason for each restriction without revealing inaccessible resources. Preserve existing defaults and other threads.
- Use one operation identity, input contract, source, permission and retry policy across discovery, direct calls, tool search and code composition. Recheck membership, role, capability, archive state, token scope and repository access at discovery, dispatch and delivery.
- Test denial of a previously discovered call through web and scoped ACP. Keep thread-only operations unavailable to external MCP clients.
- Verify live attributed updates with two participants. Reject stale edits. Exercise disable and restore by keyboard on desktop and narrow screens in supported color schemes with reduced motion.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/01-thread-restrictions.md) records the tracker status as `ready-for-agent`.
