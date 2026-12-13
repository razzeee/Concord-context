---
concord_version: 1
id: back-up-restore-platform
type: story
title: "Back up and restore the self-hosted platform"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/operations.md
  - type: depends-on
    target: map-penpot-product-workflows.md
  - type: depends-on
    target: operate-failed-jobs-sessions.md
---

# Back up and restore the self-hosted platform

## Description

Give administrators documented, tested procedures to back up and restore every authoritative or operational state category needed to recover a Concord installation.

## Acceptance criteria

- Backup procedures cover PostgreSQL, local artifact storage, Forgejo repositories and state, Penpot data, context repositories, and encrypted connector credentials.
- Each state category has a named owner, retention rule, consistency requirement, and integrity check.
- Backups do not expose plaintext passwords, session tokens, provider credentials, or scoped secrets.
- A restore into an empty reference deployment recovers users, workspaces, repositories, artifacts, mappings, jobs, sessions, audit records, and evidence links.
- Post-restore synchronization detects source changes and marks stale or unavailable data without silently replacing restored evidence.
- Automated or scripted restore verification records recovery duration, integrity results, and any operator actions required.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/23-back-up-restore-platform.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
