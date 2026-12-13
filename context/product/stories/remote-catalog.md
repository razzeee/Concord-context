---
concord_version: 1
id: remote-catalog
type: story
title: "Remote catalog"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/workbench-tool-extensions.md
---

# Remote catalog

## Description

Let a workspace administrator test a disabled HTTPS MCP connection and review the read operations it offers.

## Acceptance criteria

- Show origin, last check, status, approved operations and affected profiles. Discover metadata without business calls. Distinguish disabled, unreachable, unauthenticated and changed connections.
- Require explicit review of public or read-only access. Reject reliance on server hints. Namespace by stable connection identity, reject collisions and pin descriptions and input and output contracts.
- Test additions, changes and removals with a controlled server. Withdraw missing or changed operations immediately and require review before use. Treat remote metadata as untrusted.
- Enforce destination rules and bounded requests at the connection boundary. Keep credentials in the secret store, show only rotation status and a reference, and reject concurrent stale edits.

## Source

[Original record](https://github.com/razzeee/Concord/blob/f0f8c006bda604b7dba5561ddbb9d8da79432b8b/.scratch/workbench-tool-extensions/issues/02-remote-catalog.md) records the tracker status as `ready-for-agent`.
