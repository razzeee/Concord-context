---
concord_version: 1
id: publish-forgejo-context-review
type: story
title: "Publish context changes for Forgejo review"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/context.md
  - type: depends-on
    target: resolve-stale-drafts-conflicts.md
  - type: depends-on
    target: connect-forgejo-repository.md
---

# Publish context changes for Forgejo review

## Description

Let workspace policy route a validated context draft through a Forgejo pull request so users can inspect review state in Concord before any change becomes authoritative.

## Acceptance criteria

- Workspace policy can require a Forgejo pull request instead of a direct context-repository commit.
- Publishing records the remote branch and pull-request identifiers before retryable processing continues.
- Retries do not create duplicate branches, commits, or pull requests.
- Concord shows open, approved, merged, closed, stale, and unavailable review states from authenticated webhook updates.
- Merge records the resulting context revision and triggers reindexing; closure leaves the draft history intact.
- Integration tests cover review creation, webhook duplication, stale targets, approval, merge, closure, and remote failure recovery.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/08-publish-forgejo-context-review.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
