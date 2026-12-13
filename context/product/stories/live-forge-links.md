---
concord_version: 1
id: live-forge-links
type: story
title: "Refresh linked forge issues live"
status: archived
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-production-readiness.md
---

# Refresh linked forge issues live

## Description

A teammate can link or unlink an external forge issue in a Workbench thread. Participants viewing the thread or its Story see the change without reloading.

## Acceptance criteria

- With two signed-in participants, linking an issue updates both views once. Reconnecting restores the current links without duplicates.
- Unlinking removes the association without closing the issue. A Story retains the link if another readable thread still references it.
- The server checks access and repository generation before returning links. A participant who loses access receives no private issue details.
- Test Forgejo and GitLab links with matching issue numbers in different repositories. Verify the actor and outcome for each change.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-production-readiness/issues/02-live-forge-links.md) records the tracker status as `completed`. This historical scope does not establish current behavior.
