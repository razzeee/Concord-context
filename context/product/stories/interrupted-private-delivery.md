---
concord_version: 1
id: interrupted-private-delivery
type: story
title: "Test interrupted private delivery"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
  - type: depends-on
    target: private-response.md
---

# Test interrupted private delivery

## Description

An operator can demonstrate that competing responses, interruptions and retries never expose a private value or let a command consume it twice.

## Acceptance criteria

- Race two authorized responders using distinct synthetic values. Verify that only the winning value reaches the command once.
- Interrupt delivery before and after consumption, restart the affected service and retry. Record the observed command count and outcome for each case.
- Revoke access, cancel, expire the request and disconnect the runner in separate cases. Verify that no pending grant can be consumed afterward.
- Inspect retained client, agent, server and runner data for both values. Record zero matches and verify cleanup of one-use files.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/05-interrupted-private-delivery.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
