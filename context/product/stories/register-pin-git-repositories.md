---
concord_version: 1
id: register-pin-git-repositories
type: story
title: "Register and pin Git repositories"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/platform.md
  - type: depends-on
    target: enforce-workspace-roles-capabilities.md
---

# Register and pin Git repositories

## Description

Let a workspace owner register one context repository and one primary application repository, verify access, and pin each source to a recorded revision that users and later jobs can inspect.

## Acceptance criteria

- An owner can register, update, and remove the context and primary application repository connections allowed by V1.
- Concord verifies repository access before accepting a connection and never exposes stored credentials in responses or audit metadata.
- Each successful synchronization records the exact repository revision and source timestamp.
- Repository-dependent operations can request an immutable checkout of a recorded revision through the runner boundary.
- The UI distinguishes current, stale, unavailable, and never-synchronized sources.
- Tests use local Git fixtures to cover valid access, invalid access, missing revisions, and source changes during an operation.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/03-register-pin-git-repositories.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
