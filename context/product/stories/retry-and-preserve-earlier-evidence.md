---
concord_version: 1
id: retry-and-preserve-earlier-evidence
type: story
title: "Retry without losing earlier evidence"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/story-browser-checks.md
  - type: depends-on
    target: confirm-a-criterion-and-record-a-blocked-attempt.md
---

# Retry without losing earlier evidence

## Description

A contributor can retry a browser check while a reviewer can still inspect the original attempt, including after the criterion changes or the story is archived.

## Acceptance criteria

- Require execution permission and confirmation for a retry. Create a distinct attempt; preserve the prior actor, expectation, revisions, observation, outcome, and any screenshot with its original attempt.
- Show each attempt with its original criterion wording. Label an older Passed or Failed result **Tested an earlier story revision**. For Pending or Blocked attempts, use **Confirmed against an earlier story revision**. Editing, reordering, or removing criteria must not move an earlier result to another criterion.
- Keep attempt history and its evidence accessible to authorized reviewers after archival. Shared links continue to check current access; history does not require joining the originating Workbench thread.
- Demonstrate the retry, revision change, and archival journey with two blocked attempts, without waiting for a qualified preview. Verify through the HTTP API that a reviewer can inspect permitted history but cannot retry without execution permission.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/story-browser-checks/issues/05-retry-and-preserve-earlier-evidence.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
