---
concord_version: 1
id: connect-synchronize-penpot
type: story
title: "Connect and synchronize Penpot"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/penpot.md
  - type: depends-on
    target: connect-forgejo-repository.md
---

# Connect and synchronize Penpot

## Description

Let a workspace owner connect Penpot and import revisioned design snapshots through authenticated, deduplicated, retryable synchronization without making Penpot authoritative for product context.

## Acceptance criteria

- An owner can test and save encrypted workspace-scoped Penpot credentials and see connection health without seeing the credential.
- Concord imports supported files, boards, flows, components, and snapshots with external IDs, source links, checksums, source revisions, and provenance.
- Native webhook access is authenticated with a high-entropy secret callback URL. Deliveries are persisted before processing and deduplicated by payload checksum; polling reconciles missed notifications. Callback credentials are redacted from logs.
- Imports are idempotent, retryable, revisioned, and never silently overwrite conflicting imported context.
- The UI distinguishes current, stale, unavailable, and failed Penpot sources while retaining prior snapshots for evidence.
- Tests use fixtures first and a disposable Penpot deployment for supported connection, snapshot, webhook, retry, and failure paths.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/20-connect-synchronize-penpot.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
