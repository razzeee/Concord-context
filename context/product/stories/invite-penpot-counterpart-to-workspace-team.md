---
concord_version: 1
id: invite-penpot-counterpart-to-workspace-team
type: story
title: "Invite provisioned Penpot user counterparts to the workspace's Penpot team"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/penpot.md
---

# Invite provisioned Penpot user counterparts to the workspace's Penpot team

## Description

When a user's Penpot counterpart is provisioned from a workspace (or when a user with an existing Penpot counterpart is added to a workspace with Penpot configured), automatically invite and add them to that workspace's Penpot team so they immediately have access to the workspace's Penpot projects and files.

## Acceptance criteria

- Provisioning a Penpot counterpart from a workspace's Design tab adds the user to that workspace's Penpot team.
- Opening the workspace's Penpot project URL while signed in as the user's Penpot counterpart succeeds without permission errors.
- Re-running provisioning or adding an existing user to a second workspace with Penpot configured idempotently invites them to the new workspace's Penpot team without failing on duplicate registration.
- Integration/unit tests cover `team-id` resolution, role mapping, invitation RPC calls, and idempotent re-invokes.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/31-invite-penpot-counterpart-to-workspace-team.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
