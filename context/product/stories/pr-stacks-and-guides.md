---
concord_version: 1
id: pr-stacks-and-guides
type: story
title: "PR stacks and guides"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
---

# PR stacks and guides

## Description

Let participants link, reorder and unlink pull requests in a Workbench thread and request a review guide for each change.

## Acceptance criteria

- Keep links separate from forge writes. Test concurrent updates and permission checks with two participants.
- Key each guide by repository, base and head. Mark it stale after a revision change and identify PR code-review findings that need a Recheck.
- Verify that refreshing a guide neither resolves findings nor performs a Recheck. Show a reason and manual forge link for unavailable capabilities.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/17-pr-stacks-and-guides.md) records the tracker status as `ready-for-agent`.
