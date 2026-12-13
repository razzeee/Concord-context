---
concord_version: 1
id: link-finding-requests-and-record-decision-notes
type: story
title: "Link a finding to its Workbench request and record decision notes"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/review.md
---

# Link a finding to its Workbench request and record decision notes

## Description

A reviewer can send an editable request from a finding, reopen the exact attributed Workbench message from that finding, and record the reason for a decision. See the [review findings spec](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/revengine-review-findings/spec.md).

## Acceptance criteria

- In Workbench, use the current applicable thread. In Delivery, offer the matching thread, a choice among eligible threads, or a new thread when no match exists. Support application and context review findings. Editing the request preserves its finding reference. Opening or cancelling the composer leaves the finding unchanged.
- On send, check workspace and thread permissions, the repository and review request identity, the current head, and the finding's current decision. A moved head or concurrent resolution returns a conflict. Persist the link to the attributed message and return that same message after an interrupted send is retried.
- From the finding, open the exact sent message after reload or reconnect if the viewer still has access to the thread. From the message, open the finding at its reviewed revision. A failed send, failed agent run, or empty change leaves the finding open.
- Require a nonblank reason for dismissal and a short note when closing against a recheck verdict. Enforce both requirements on the server and prompt for them in Delivery and Workbench. Keep the note, actor, time, and inspected revision in decision history. Detect stale decisions and show the current decision in both views. Decisions do not approve a merge or publish context.
- Exercise the handoff and decisions through the normal HTTP and browser entry points. Cover a stale head, a second reviewer resolving first, a lost send response, revoked transcript access, and two repositories with the same request number. Verify that closing a context finding leaves the authoritative revision unchanged.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/revengine-review-findings/issues/01-link-finding-requests-and-record-decision-notes.md) records the tracker status as `ready-for-agent`.
