---
concord_version: 1
id: connect-forgejo-repository
type: story
title: "Connect a Forgejo repository"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/platform.md
  - type: depends-on
    target: register-pin-git-repositories.md
---

# Connect a Forgejo repository

## Description

Let a workspace owner connect Forgejo with scoped credentials, select repositories, and keep recorded source revisions current through authenticated, durable webhook processing.

## Acceptance criteria

- An owner can test and save an encrypted Forgejo connection without exposing its credential afterward.
- Concord lists only repositories the credential may access and records the selected context and application repositories.
- Authenticated webhook deliveries are persisted before processing and deduplicated by delivery ID.
- Branch and push events update recorded revisions and stale-source state through retryable jobs.
- Invalid signatures, revoked credentials, rate limits, and unavailable Forgejo instances produce visible source status and audit events.
- Integration tests use a disposable Forgejo instance for connection, permissions, revisions, webhooks, and retries.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/07-connect-forgejo-repository.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
