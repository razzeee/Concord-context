---
concord_version: 1
id: review-revision-flow
type: flow
title: "Compare a reviewed commit with CI"
status: proposed
owners:
  - razzeee
capabilities:
  - design
relationships:
  - type: implements
    target: ../../product/stories/copy-review-revision.md
---

# Compare a reviewed commit with CI

1. Open a pull request review. Read the reviewed revision next to the current head.
2. Copy the reviewed revision. Keep focus on the control and announce success only after the clipboard write succeeds.
3. If the write fails, select the full revision and copy it manually.
4. Compare the pasted ID with the CI run. When the IDs differ, return to the review and inspect the newer change before deciding.
