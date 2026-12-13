---
concord_version: 1
id: workbench-access-changes
type: story
title: "Verify access changes across Workbench"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Verify access changes across Workbench

## Description

A workspace member's current access determines what they can read, change or receive, even in a session opened before their permissions changed.

## Acceptance criteria

- Change membership, role, capability, profile access and archive state while two participants are active. Verify the next affected read or write enforces the change.
- Try to forward a private attachment or open a saved result link after revocation. Verify that neither content nor private metadata reaches the other participant.
- Revoke access while a notification is pending. Verify that delivery does not expose a private result and the audit record identifies the actor and outcome.
- Exercise the web and scoped ACP clients. Verify that external MCP cannot discover or invoke thread-only tools or private input.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/16-workbench-access-changes.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
