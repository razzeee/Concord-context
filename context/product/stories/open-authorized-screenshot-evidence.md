---
concord_version: 1
id: open-authorized-screenshot-evidence
type: story
title: "Open screenshot evidence with current access"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/story-browser-checks.md
---

# Open screenshot evidence with current access

## Description

A reviewer opens the screenshot belonging to a particular browser check from the story. If capture is unavailable, the result tells the reviewer whether the check still reached a conclusion.

## Acceptance criteria

- Store the captured screenshot as private evidence owned by the attempt. Show it alongside that attempt's observation and viewport without requiring Workbench thread membership.
- Recheck story and evidence permissions when serving both the result and the image bytes. Test a copied screenshot link as an authorized reviewer, a reader from another workspace, and a reader whose access was revoked.
- If capture fails after a conclusive nonvisual observation, retain the result with **Screenshot unavailable**. If the required visual evidence could not be captured, report **Blocked** and explain why.
- Verify PNG capture on the disposable preview, authorized viewing from the story, and both missing-image outcomes at the result ingestion boundary. Capturing a screenshot does not publish an artifact.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/story-browser-checks/issues/04-open-authorized-screenshot-evidence.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
