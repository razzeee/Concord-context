---
concord_version: 1
id: story-to-acceptance
type: journey
title: "Follow one Story through acceptance"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: ../personas/contributor.md
  - type: depends-on
    target: ../personas/engineer.md
  - type: depends-on
    target: ../personas/reviewer.md
  - type: depends-on
    target: ../features/po-story-authoring.md
  - type: depends-on
    target: ../features/review.md
---

# Follow one Story through acceptance

1. The product contributor publishes an observable outcome and selects the application repository.
2. The engineer opens a Workbench thread against the intended revision, inspects the diff and submits the change for review.
3. The reviewer checks CI at the current head and requests a fix for any unresolved finding. A new push calls for a Recheck.
4. An authorized maintainer merges the reviewed revision. The contributor compares the result with each criterion and records gaps separately.
