---
concord_version: 1
id: runner-execution
type: decision
title: "Run Workbench on personal, organization and instance runners"
status: active
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: portable-hosting.md
  - type: depends-on
    target: workspace-ownership.md
  - type: depends-on
    target: ../requirements/isolation.md
  - type: depends-on
    target: ../requirements/secrets.md
---

# Run Workbench on personal, organization and instance runners

## Ownership and upgrades

Use one execution protocol. Ownership determines who manages a runner. Grants determine who can use it.

- A person can register several personal runners and explicitly grant selected workspaces or people access. Workspace membership alone grants no machine access.
- An organization can operate runners for selected workspaces independently of the person who registered them.
- An instance administrator can offer runners across the installation or restrict them to organizations, workspaces or users. Future hosted compute uses this same model.

Existing configured runners appear as instance runners on upgrade. Preserve configuration, grants, journals, pending work and bundled execution. Require no new installation, pairing, cloud account or change to registration policy. Keep deployment configuration available alongside administration in Concord.

## Choosing and managing runners

Offer a desktop application and headless CLI. Pair new devices through short-lived browser confirmation. Connect outbound, reconnect automatically and require no inbound ports. Start with Linux. Require equivalent isolation before enabling command execution on other platforms. A device without secure execution can still advertise local inference.

Group eligible runners into pools by capabilities such as architecture, GPU, browser support or memory. Show ownership, availability and potential costs before execution. Remember user preferences. For new work without a selection, check grants, repository access, required capabilities, trust, capacity and preferences. Never silently move work to a less trusted machine.

Show connectivity, versions, capabilities, usage, active work, grants, configured limits and recent failures centrally. Owners set CPU, memory, disk, concurrency and availability limits. Pausing stops new work and lets current tasks finish. Leave host diagnostics and historical resource monitoring to the owner's tools.

Publish signed releases for manual upgrades during the pilot. Check compatibility and support version pinning. Evaluate existing distribution mechanisms before considering automatic idle upgrades.

Operators can set execution minutes, concurrency, storage and resource allowances for instance pools. Exhausting optional compute must not stop repository synchronization, indexing or publication. Preserve browser access to authorized browsing, product work, design, proposals and review without a personal runner.

## Standard execution and AgentsView

The runner hosts the agent, file operations and isolated commands. It calls the selected model provider directly, including local services such as Ollama or llama.cpp. Keep device-local Git credentials, inference keys and execution secrets in operating-system credential storage where available. Advertise their capabilities without uploading secret values to Concord. Support offline self-hosting with local Git, models, runners and provisioned dependencies.

Concord retains the authorized source index, conversation history, diffs, command output and execution status. The runner retains working copies, dependencies and execution journals. A hosted transcript cannot resume a pending question by itself. Defer runner-only private history and encrypted private multiplayer.

Synchronize sanitized session events for AgentsView when enabled. Include model, provider, input, output and cached token counts, reported cost when available, timing and user, workspace and runner attribution. Buffer disconnected events and deduplicate on replay. Keep unknown cost distinct from zero. Preview and redact sensitive output before publication.

## Isolation and previews

Allow an existing local repository as a source. Use isolated worktrees and preserve uncommitted changes in the active checkout. Retain thread state between sessions. Separate writable state, caches and credentials across tenants. Share only explicitly trusted immutable resources.

Run approved commands against reviewed captures in fresh pinned QEMU/KVM guests. Never fall back to the host. Review repository environment declarations and setup instructions before use. Evaluate Dev Container compatibility separately. Restrict network access by default and require explicit grants for dependencies. Provide scoped, short-lived secret grants without exposing values to the agent.

Offer read-only operation, approval for each command, matching thread grants and administrator-approved policies. Enforce workspace and organization restrictions in every mode. Unattended schedules must stay inside existing grants. Show missed runs and unavailable runners.

Forward isolated previews through the authenticated outbound connection. Require explicit, expiring grants for teammates and revoke access immediately. Keep the host network inaccessible.

## Disconnection and recovery

While offline, authorized users can read synchronized history. Wait for reconnection and reconcile original operation IDs, journals and receipts. Never relaunch uncertain work elsewhere.

Moving a thread requires a verified handover of worktree state, pending questions and execution journals. Stop the old executor, reauthorize credentials and invalidate outstanding execution approvals before resuming.

Revocation immediately stops new dispatch and access to shared resources. Recheck permissions before delivering results. Preserve synchronized conversations, results and historical attribution. Identify unsynchronized state that requires the original machine.
