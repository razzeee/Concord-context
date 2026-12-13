---
concord_version: 1
id: approved-calls
type: story
title: "Approved calls"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: remote-catalog.md
  - type: depends-on
    target: profile-and-skill-limits.md
---

# Approved calls

## Description

Let an administrator enable reviewed operations for selected repositories and profiles. Let a participant approve what leaves a Workbench thread.

## Acceptance criteria

- Show destination and outbound fields before first use. Require participant consent or a fixed template approved by the Schedule owner. Keep writes and command approvals unavailable.
- Use only the approved origin credential. Never forward cookies, user tokens or command secrets. Validate contracts and treat results as untrusted. Keep large evidence in protected storage.
- Exercise rotation, disabling and schema changes during a controlled call. Cancel where possible, suppress revoked results and disclose that cancellation cannot retract sent data.
- Test version conflicts and live updates. Audit actor, workspace, thread or Run, connection version, operation, timing and outcome. Check logs and audit records for secrets, private URLs and payloads.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/04-approved-calls.md) records the tracker status as `ready-for-agent`.
