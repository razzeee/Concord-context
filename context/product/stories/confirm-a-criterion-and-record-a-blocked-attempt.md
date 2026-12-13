---
concord_version: 1
id: confirm-a-criterion-and-record-a-blocked-attempt
type: story
title: "Confirm a criterion and record a blocked attempt"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/story-browser-checks.md
---

# Confirm a criterion and record a blocked attempt

## Description

A person selects one story acceptance criterion and confirms an editable browser check. If the application has no configured preview, a reviewer can see why the attempt was blocked directly from the story.

## Acceptance criteria

- Let the person edit the proposed action, viewport, and expected outcome before confirming. Dismissing an unconfirmed proposal starts no browser action.
- Enforce workspace permission for sandboxed execution on the server before starting an attempt. Capture the confirming actor, confirmed proposal, tested application revision, story identity and context revision, and exact selected passage.
- With no configured preview, record **Blocked: no preview configured** and display the result on the story. Do not execute against any substitute target.
- An authorized reviewer without execution permission can read the attempt without joining its originating Workbench thread. Deny unauthorized and cross-workspace reads.
- Exercise the story flow in the browser and the permission boundaries through the HTTP API. Verify that recording the attempt neither edits the criterion nor publishes evidence or changes story status.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/story-browser-checks/issues/02-confirm-a-criterion-and-record-a-blocked-attempt.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
