---
concord_version: 1
id: workbench-pr-review-and-merge-loop
type: story
title: "Complete the Build → Review → Merge loop inside Workbench"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/review.md
---

# Complete the Build → Review → Merge loop inside Workbench

## Description

Allow engineers (and reviewers who open a thread) to trigger **Review PR**, inspect attached code review findings, and merge in tandem directly from the Workbench thread header / Diff sheet, while keeping **Delivery** as the cross-story PR and release queue for reviewers and owners.

## Acceptance criteria

- Engineers can code, inspect diffs, push a PR, run AI code review, fix findings, and re-push without leaving Workbench.
- **Delivery** remains the focused multi-story PR & review hub for reviewers and leads.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/44-workbench-pr-review-and-merge-loop.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
