---
concord_version: 1
id: complete-walking-skeleton-acceptance
type: story
title: "Complete the walking-skeleton acceptance gate"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/platform.md
---

# Complete the walking-skeleton acceptance gate

## Description

Make the existing walking skeleton reproducible and automatically verified. From a fresh self-hosted deployment, an administrator can bootstrap an account, sign in, create a workspace, and watch its durable setup activity without manual database work or duplicate effects.

## Acceptance criteria

- A fresh Compose deployment migrates its empty PostgreSQL database and reports healthy API, worker, runner, web, PostgreSQL, and object-storage services.
- The bootstrap command is idempotent, and the administrator can sign in through the production web origin.
- Workspace creation atomically records the workspace, owner membership, audit event, activity event, and job outbox entry.
- Automated tests prove successful outbox dispatch, retry safety, and one visible worker result per logical operation.
- Automated tests prove SSE replay after a supplied event ID and rejection of unauthorized or invalid-origin requests.
- Browser tests cover sign-in, workspace creation, activity replay, sign-out, keyboard navigation, and desktop and narrow-screen layouts.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/01-complete-walking-skeleton-acceptance.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
