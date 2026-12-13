---
concord_version: 1
id: workbench-question-tool-composer-dock
type: story
title: "Add a Workbench question tool docked above the composer"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/pi-durable-upgrades.md
---

# Add a Workbench question tool docked above the composer

## Description

Give Workbench agents a durable `question` tool that pauses execution until the user answers, and present pending questions in a T3 Code-style card docked directly above the bottom composer alongside command approvals.

## Acceptance criteria

- When a Workbench agent invokes the `question` tool, the run pauses without failing and the question card appears docked directly above the bottom composer.
- Users can answer single-select or multi-select questions by clicking an option, pressing `1`–`9`, or entering a custom answer in the composer, and the agent immediately resumes with the submitted answer.
- Users can dismiss a pending question without answering so the agent receives the dismissal and continues or stops cleanly.
- Pending questions survive a page reload or server restart and remain clear and usable on both desktop and narrow viewports.
- Users without `engineering.use` cannot submit answers or dismiss questions; the API enforces authorization fail-closed.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/47-workbench-question-tool-composer-dock.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
