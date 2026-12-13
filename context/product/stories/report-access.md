---
concord_version: 1
id: report-access
type: story
title: "Verify report access after restart"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Verify report access after restart

## Description

A report author can control a shared report after a restart. An authorized ACP reader can inspect the complete report without rendering HTML.

## Acceptance criteria

- Require the author's own preview before sharing. Verify that another participant cannot share a private preview.
- Share, restart, revoke and restore access. Test a stale concurrent change and verify the next read reflects the latest authorized state.
- Verify isolated HTML rendering and compare the complete paged text through scoped ACP with the same report revision. Check page boundaries for missing or duplicated text.
- Confirm a revoked reader cannot fetch another page or reopen the report through a saved link.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/15-report-access.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
