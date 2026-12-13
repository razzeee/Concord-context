---
concord_version: 1
id: enforce-workspace-roles-capabilities
type: story
title: "Enforce workspace roles and capabilities"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/platform.md
  - type: depends-on
    target: complete-walking-skeleton-acceptance.md
---

# Enforce workspace roles and capabilities

## Description

Let workspace owners manage members and roles while Concord consistently limits actions and navigation to each member's permissions and the workspace's enabled capabilities.

## Acceptance criteria

- An owner can add a member, change the member's role, and remove the member, with every change audited.
- Administrators, owners, product contributors, designers, engineers, reviewers, and viewers receive the documented permissions.
- Product, design, and delivery controls appear only when their capability is enabled and the member is permitted to use them.
- API authorization rejects direct requests that the UI hides, including access across workspace boundaries.
- Queued work rechecks membership and capabilities when execution starts.
- Automated tests cover every role and code-only, product-enabled, design-enabled, and delivery-enabled workspaces.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/02-enforce-workspace-roles-capabilities.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
