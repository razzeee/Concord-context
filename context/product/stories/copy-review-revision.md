---
concord_version: 1
id: copy-review-revision
type: story
title: "Copy the reviewed revision"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/review.md
  - type: implements
    target: ../requirements/revision.md
  - type: implements
    target: ../requirements/accessibility.md
---

# Copy the reviewed revision

## Description

When I compare a pull request with a CI run, I want to copy the full reviewed commit ID without leaving Delivery or guessing which short hash I saw.

## Acceptance criteria

- Open a review at revision A. Activate Copy reviewed revision by keyboard and paste into a text field. The field contains the full commit ID for A.
- Push revision B while the review still shows A. The action copies A and labels it as the reviewed revision. It never silently substitutes B.
- If the reviewed revision is unavailable, the view explains why the action is unavailable. A failed clipboard write offers selectable text.
- On desktop and narrow screens, the result is visible in both themes and announced to assistive technology. Reduced motion keeps the feedback.

## Before implementation

Check the current review view for an equivalent action. If it already meets these criteria, record the evidence and choose another Story.
