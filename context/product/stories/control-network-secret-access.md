---
concord_version: 1
id: control-network-secret-access
type: story
title: "Control session network and secret access"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/runner.md
---

# Control session network and secret access

## Description

Let reviewers grant narrowly scoped network or secret access to one approved command while Concord denies undeclared access and removes granted material after execution.

## Acceptance criteria

- Workspace policy defines network allowlists and which scoped secrets a command may request.
- Approval clearly identifies the command, destination or secret, session, actor, expiry, and one-time scope.
- The runner denies network and secret access when no matching valid approval exists.
- Approved secrets are mounted only for the command, redacted from logs and audit metadata, and removed afterward.
- Approved network access is limited to declared destinations and closes when execution ends.
- Security tests cover approval reuse, changed commands, denied destinations, secret leakage, cleanup after failure, and cross-workspace access.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/product-context-platform/issues/15-control-network-secret-access.md) records the tracker status as `ready-for-agent`.
