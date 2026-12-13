---
concord_version: 1
id: operations
type: feature
title: "Service operation and recovery"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: implements
    target: ../requirements/revision.md
---

# Service operation and recovery

Operators can identify interrupted work, recover data and verify a release on the intended host.

## For review

- [Qualify the V1 operational release](../stories/qualify-v1-operational-release.md)

## Historical scope

- [Operate failed jobs and interrupted sessions](../stories/operate-failed-jobs-sessions.md)
- [Back up and restore the self-hosted platform](../stories/back-up-restore-platform.md)
- [Audit codebase for loose ends and clean them up](../stories/audit-and-remove-loose-ends.md)
