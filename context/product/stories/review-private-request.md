---
concord_version: 1
id: review-private-request
type: story
title: "Review or decline a private request"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Review or decline a private request

## Description

An eligible participant can inspect a pending command's request for a private value and decide whether to decline it or cancel the command without entering anything in chat.

## Acceptance criteria

- Show the exact command, requester, purpose, permitted use or destination, eligible responders and expiry.
- Check eligibility on the server before offering a response. Reject Workbench captures and keep configured secrets separate.
- Declining the request and cancelling the command produce distinct outcomes. Both prevent later consumption and tell the agent why work stopped.
- Two participants see the same outcome after reopening the thread. The audit record identifies the actor and action.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/03-review-private-request.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
