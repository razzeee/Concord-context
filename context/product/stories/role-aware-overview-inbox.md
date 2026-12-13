---
concord_version: 1
id: role-aware-overview-inbox
type: story
title: 'Turn Workspace Overview into a role-aware "Needs your attention" inbox'
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/navigation.md
---

# Turn Workspace Overview into a role-aware "Needs your attention" inbox

## Description

Replace the generic top section of Overview (`WorkspacePage` in `apps/web/src/main.tsx`) with a concise, **role-aware** _"Needs your attention"_ inbox so each user immediately sees their next actionable items.

## Acceptance criteria

- Each role lands on an Overview page that surfaces only relevant, permitted items with one-click navigation.
- Empty queues collapse cleanly so the page never shows walls of "0 items" cards.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/45-role-aware-overview-inbox.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
