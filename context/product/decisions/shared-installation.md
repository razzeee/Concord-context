---
concord_version: 1
id: shared-installation
type: decision
title: "Operate the shared Concord pilot on one Linux host"
status: active
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: hosted-concord.md
  - type: depends-on
    target: runner-execution.md
  - type: depends-on
    target: ../requirements/rollout-parity.md
---

# Operate the shared Concord pilot on one Linux host

Start with the existing Compose stack, filesystem storage, PostgreSQL and shared workers. Accept scheduled downtime and best-effort availability. Teams connect external Git and Penpot installations and supply their own execution runners. Preserve bundled services and instance runners on premises. Keep scheduling, capacity, backup, retention and deletion policies under operator control. Upgrades preserve existing defaults.

## Workspace isolation

Scope private records, artifacts, indexes, caches and AI results to a workspace, even when two workspaces reference the same repository. Share only explicitly trusted, immutable public resources across workspaces. Organization membership grants access according to policy. Shared resources require explicit grants. Keep execution journals on the runner.

Each job identifies its workspace and initiating user or schedule. Check permissions before work starts and before delivering results. Test cross-workspace denial on every rollout through the API, database queries, jobs, search, attachments, previews, exports, Workbench, AgentsView and live updates. Include revocation and concurrent transfers. Require a demonstrated need before adding database row-level security.

Hosted administrators have no routine application access to private content. Require explicit, time-limited, audited access for exceptional support or incident investigation. Tell users that infrastructure operators control the underlying storage.

## Capacity and outages

Operators use their existing infrastructure for TLS termination, reverse proxies and monitoring where practical. They track availability, database health, disk, memory, CPU and estimated costs. Concord supplies application health, latency, error, queue and usage signals without recording content or secrets in metrics.

Schedule background work fairly by workspace owner. Protect sign-in, reading, editing, saving, publication and recovery before indexing and scheduled work.

Use these provisional disk thresholds on the hosted installation. Check them against actual growth and the free space needed to keep PostgreSQL healthy.

| Disk used | Operator response                                           |
| --------- | ----------------------------------------------------------- |
| 70%       | Investigate growth and reclaim reproducible caches.         |
| 80%       | Review capacity and slow storage-intensive background work. |
| 90%       | Pause registration and large imports.                       |
| 95%       | Restrict nonessential writes.                               |

Pause registration sooner if serving new users would threaten reliability. Reopen when capacity recovers. Optimize measured bottlenecks and increase host capacity before considering distributed infrastructure.

When a dependency fails, preserve drafts and pending work. Continue only operations whose permissions and prerequisites can still be verified. Show unavailable operations and incomplete results. Never report a failed write as successful.

## Backups and recovery

Installation operators schedule, encrypt, store, rotate, monitor, restore and verify backups with their own tools. They coordinate PostgreSQL, filesystem volumes, keys and separately operated services at a consistent recovery point. Self-hosters choose their own schedules and retention.

Concord documents the required state and how to stop writes and resume safely. It supports compatible migrations, checks restored state against deletion records and reconciles interrupted jobs and execution journals before allowing further external effects.

The hosted operator runs the existing coordinated backup procedure daily. Target at most 24 hours of data loss after a disaster and restoration within 24 hours. Keep two independent copies away from the production host and protect recovery keys separately. Retain seven daily and four weekly backups plus the last verified pre-upgrade backup.

Restore into a disposable installation monthly and before significant storage changes or migrations. Verify sign-in, drafts, artifacts, pending questions and execution receipts. Apply the [rollout recovery rules](../requirements/rollout-parity.md) to individual releases. Explain which Git, Penpot and runner state their operators must back up separately. Synchronized history cannot recover unsynchronized work.

## Deletion and shutdown

Never delete a workspace for inactivity. On explicit deletion, revoke ordinary access and stop execution immediately. Show the permanent deletion date. Authorized owners have 30 days to restore the workspace before permanent deletion.

Let backup copies expire through rotation. Document the maximum retention period, including pre-upgrade copies. Apply deletion records before reopening a restored installation so deleted workspaces do not reappear.

Give at least 90 days' notice before a voluntary shutdown. Preserve access and exports throughout that period and provide instructions for moving to self-hosted Concord.
