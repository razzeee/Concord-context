---
concord_version: 1
id: responsive-interactions
type: story
title: "Explore responsive interactions"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
  - type: depends-on
    target: isolated-preview.md
---

# Explore responsive interactions

## Description

A tester can inspect an accessibility snapshot, interact with controls and compare layouts without restarting the preview or losing the current page.

## Acceptance criteria

- Use the current snapshot to click, type, select and wait for a control that appears after an interaction.
- Switch between desktop and narrow viewports and between light and dark themes. Verify that the session and capture stay the same.
- Report stale controls and timed-out waits without acting on another control. Reject actions after expiry, cancellation or loss of access.
- Exercise the flow in a browser and verify that exploration neither creates a Browser check nor changes a Story's acceptance.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/07-responsive-interactions.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
