---
concord_version: 1
id: story-lifecycle-hub-and-role-aware-next-action
type: story
title: "Make the Story page a lifecycle hub with a role-aware primary next action"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/po-story-authoring.md
---

# Make the Story page a lifecycle hub with a role-aware primary next action

## Description

Turn the Story detail page (`ArtifactPage` in `apps/web/src/main.tsx`) into the single hub for a unit of work, showing its live computed stage and a single **role-aware** primary next action.

## Acceptance criteria

- Every role sees only actions they are permitted to perform, with the highest-leverage next step visually primary.
- Stage indicators reflect real backend state (threads, PRs, validation sessions, design links) rather than static step numbers.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/42-story-lifecycle-hub-and-role-aware-next-action.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
