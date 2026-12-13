---
concord_version: 1
id: webhook-delivery
type: story
title: "Webhook delivery"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: webhook-preview.md
---

# Webhook delivery

## Description

Let a Schedule owner activate an approved mapping, pause delivery and inspect receipts for accepted, skipped and rejected requests.

## Acceptance criteria

- Reserve the Run and enqueue durable work once. Store a digest per Schedule and delivery ID. Return the prior outcome for matching retries and reject conflicting reuse.
- Apply pause, overlap, owner access and capability checks at receipt and execution. Do not replay skipped events on resume.
- Exercise simultaneous signed requests, invalid signatures, changed permissions and worker restart through HTTP. Verify one terminal outcome and preserve recurring and one-off Schedules.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/15-webhook-delivery.md) records the tracker status as `ready-for-agent`.
