---
concord_version: 1
id: schedule-clock-changes
type: story
title: "Verify Schedules across clock changes"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Verify Schedules across clock changes

## Description

A Schedule owner can use the preview to predict when recurring work will run, including across daylight saving changes.

## Acceptance criteria

- Compare previewed occurrences with persisted Run history for a skipped local hour, a repeated local hour and a time zone without daylight saving.
- Trigger the same occurrence concurrently and replay it after a worker restart. Verify one Run for each intended occurrence.
- Verify the owner sees the correct next local time and Run outcome after reopening the Schedule. Record the time zones and dates used.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/13-schedule-clock-changes.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
