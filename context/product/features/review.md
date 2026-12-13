---
concord_version: 1
id: review
type: feature
title: "Pull request review"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: implements
    target: ../requirements/revision.md
---

# Pull request review

A reviewer can trace a finding to the reviewed revision, the requested change and the merge decision.

## For review

- [Copy the reviewed revision](../stories/copy-review-revision.md)
- [Link a finding to its Workbench request and record decision notes](../stories/link-finding-requests-and-record-decision-notes.md)

## Historical scope

- [Upgrade diff viewer with `@pierre/diffs`](../stories/upgrade-diff-viewer-with-pierre-diffs.md)
- [Style code inside the diff sidebar with proper code typography and syntax highlighting](../stories/syntax-highlight-diff-sidebar-code.md)
- [Complete the Build → Review → Merge loop inside Workbench](../stories/workbench-pr-review-and-merge-loop.md)
