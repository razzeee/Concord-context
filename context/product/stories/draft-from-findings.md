---
concord_version: 1
id: draft-from-findings
type: story
title: "Propose a Context draft from findings"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Propose a Context draft from findings

## Description

A product owner can turn selected analysis findings into a Context draft. Reviewers can see the evidence and the revision the agent used before deciding whether to publish.

## Acceptance criteria

- An authorized editor can select findings, preview the proposed changes and save a draft without publishing or accepting a Story.
- Reopening the draft shows the selected findings, their source revision and links to evidence the viewer can access.
- If the source changes, the editor sees which findings are stale before saving. A concurrent draft edit prompts the editor to review the newer version without losing either proposal.
- Two participants reproduce both conflicts and verify that the published revision stays unchanged.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/01-draft-from-findings.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
