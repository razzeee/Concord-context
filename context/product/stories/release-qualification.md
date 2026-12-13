---
concord_version: 1
id: release-qualification
type: story
title: "Qualify the release revision"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
  - type: depends-on
    target: draft-from-findings.md
  - type: depends-on
    target: live-forge-links.md
  - type: depends-on
    target: review-private-request.md
  - type: depends-on
    target: private-response.md
  - type: depends-on
    target: interrupted-private-delivery.md
  - type: depends-on
    target: isolated-preview.md
  - type: depends-on
    target: responsive-interactions.md
  - type: depends-on
    target: exploratory-evidence.md
  - type: depends-on
    target: shared-waits.md
  - type: depends-on
    target: wait-recovery.md
  - type: depends-on
    target: live-pull-request-checks.md
  - type: depends-on
    target: uncertain-forge-writes.md
  - type: depends-on
    target: schedule-clock-changes.md
  - type: depends-on
    target: handoff-and-undo.md
  - type: depends-on
    target: report-access.md
  - type: depends-on
    target: workbench-access-changes.md
  - type: depends-on
    target: staging-recovery.md
  - type: verified-by
    target: ../../delivery/acceptance-evidence/qualification-record.md
---

# Qualify the release revision

## Description

A release owner can decide whether to approve production deployment from evidence tied to the exact candidate revision.

## Acceptance criteria

- Record the candidate revision, environment, commands, results and skipped checks. Run repository checks, database integration and affected browser flows on desktop and narrow screens in both themes.
- Verify live forge results, pinned KVM guest isolation, preallocated disk limits and signed-command acceptance on the release revision.
- Attach the independent security review and successful staging restore evidence. Confirm that both apply to the release candidate.
- Identify missing infrastructure, skipped required checks and unresolved findings as release blockers. Record the release decision separately from the evidence.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/18-release-qualification.md) records the tracker status as `ready-for-agent`.
