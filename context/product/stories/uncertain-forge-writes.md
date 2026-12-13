---
concord_version: 1
id: uncertain-forge-writes
type: story
title: "Reconcile uncertain forge writes"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Reconcile uncertain forge writes

## Description

An engineer can recover after a lost Forgejo or GitLab response without duplicating an external action or overwriting another contributor's edits.

## Acceptance criteria

- Drop responses after successful issue creation, comments, pull request creation and CI retries. Retry with the original identity and verify remote counts on both providers.
- Verify that comments reconcile against the intended issue or pull request even when their numbers match. Keep writes scoped to the original actor and repository.
- Exercise edits, close and reopen where conditional writes are supported. Reject stale revisions and offer a direct link when safe editing is unavailable.
- Report a newer CI attempt separately from proof that the caller requested it. Leave uncertain results unconfirmed without submitting another retry.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/12-uncertain-forge-writes.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
