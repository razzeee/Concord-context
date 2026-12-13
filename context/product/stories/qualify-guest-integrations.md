---
concord_version: 1
id: qualify-guest-integrations
type: story
title: "Qualify grants and browser checks in command guests"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/runner.md
---

# Qualify grants and browser checks in command guests

## Description

Preserve reviewed access and browser evidence on the replacement runner.

## Acceptance criteria

- Run [Issue #15](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/15-control-network-secret-access.md) through the guest boundary. Verify one-use HTTPS and sealed secrets, denial, redaction and cleanup after cancellation or failure.
- Run [Issue #1](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/story-browser-checks/issues/01-qualify-a-disposable-preview.md) against the pinned browser image. Record passed, failed and blocked results with authorized evidence.
- Run isolation and signed-command acceptance on a disposable deployment. Record the revision, image identity and results.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/52-qualify-guest-integrations.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
