---
concord_version: 1
id: milestone-feed
type: story
title: "Milestone feed"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
  - type: depends-on
    target: shared-tasks.md
---

# Milestone feed

## Description

Let a scoped external subscriber resume read-only updates for authorized Workbench threads and Runs.

## Acceptance criteria

- Return only event ID, resource identity, state and time. Exclude prompts, answers, tool payloads and private links. Keep subscription access separate from webhook delivery.
- Recheck access on connection and each delivery. Test cross-workspace denial and mid-stream revocation through the public HTTP boundary.
- Exercise reconnect, cursor replay and duplicate suppression. Explain how to resynchronize after cursor expiry.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/16-milestone-feed.md) records the tracker status as `ready-for-agent`.
