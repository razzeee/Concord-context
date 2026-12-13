---
concord_version: 1
id: private-response
type: story
title: "Deliver one private response"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
  - type: depends-on
    target: review-private-request.md
---

# Deliver one private response

## Description

An eligible responder can supply a private value outside the composer. Only the approved command can consume it, once, on the dedicated runner.

## Acceptance criteria

- Bind the response to the workspace, pending command digest, permitted use, responder policy and expiry. Recheck authorization before consumption.
- Accept only the first authorized response. Other responders see that the request has been answered without seeing the value.
- Deliver the value through a sealed one-use file. Reject changed commands, expired or revoked grants, cancellation and unavailable runners.
- Withhold secret-bearing output. Keep the value out of chat, model inputs, execution journals, URLs, caches, logs, receipts, audit metadata and artifacts.
- A runner acceptance test verifies one consumption and shows who requested, answered and consumed the grant. External MCP cannot request or submit private input.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/04-private-response.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
