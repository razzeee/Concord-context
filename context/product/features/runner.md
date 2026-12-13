---
concord_version: 1
id: runner
type: feature
title: "Isolated command execution"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: implements
    target: ../requirements/isolation.md
  - type: implements
    target: ../requirements/secrets.md
---

# Isolated command execution

A participant can inspect the files and permissions a command will use before granting access.

## For review

- [Approve and execute an isolated command](../stories/approve-execute-isolated-command.md)
- [Control session network and secret access](../stories/control-network-secret-access.md)
- [Run Pi Durable against pinned repositories](../stories/run-pi-durable-pinned-repositories.md)

## Historical scope

- [Exercise Pi in a disposable guest](../stories/probe-pi-guest.md)
- [Open a Workbench thread in a pinned editing guest](../stories/workbench-editing-guest.md)
- [Run a reviewed capture in a fresh guest](../stories/execute-reviewed-capture.md)
- [Prove guest isolation and recover interrupted execution](../stories/recover-guest-execution.md)
- [Qualify grants and browser checks in command guests](../stories/qualify-guest-integrations.md)
- [Retire the Podman and XFS command pool](../stories/retire-command-pool.md)
