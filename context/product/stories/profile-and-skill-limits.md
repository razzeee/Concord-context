---
concord_version: 1
id: profile-and-skill-limits
type: story
title: "Profile and skill limits"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: thread-restrictions.md
---

# Profile and skill limits

## Description

Let profile owners narrow available tools and skills. Let participants further restrict skills for one Workbench thread.

## Acceptance criteria

- Intersect profile ownership, repository binding and current grants with thread choices. Restoring inheritance never expands the parent grant.
- Recheck initiating authority for children and Runs. Deny a cached selection after a profile change, workspace archive or access loss, including during result delivery.
- Test conflicting changes by two participants, attributed live updates, restoration and cross-workspace isolation through the API and settings views.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/03-profile-and-skill-limits.md) records the tracker status as `ready-for-agent`.
