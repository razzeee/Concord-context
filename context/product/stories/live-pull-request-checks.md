---
concord_version: 1
id: live-pull-request-checks
type: story
title: "Qualify live pull request checks"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Qualify live pull request checks

## Description

A reviewer can trust that reviews, checks and log excerpts refer to the selected repository and pull request head on Forgejo and GitLab.

## Acceptance criteria

- Use disposable repositories with overlapping pull request numbers on both providers. Verify review decisions, comments and job links against the remote records.
- Push a new head during a wait. Verify that earlier checks and logs cannot be reported as current.
- For a failed job, verify a bounded, redacted excerpt and a link. If logs are unavailable, show the reason and a usable fallback link.
- Record host versions, repository identities, revisions and outcomes. Mark unavailable live environments as blockers rather than counting simulated results.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/11-live-pull-request-checks.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
