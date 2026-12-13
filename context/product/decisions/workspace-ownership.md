---
concord_version: 1
id: workspace-ownership
type: decision
title: "Keep workspace ownership separate from access"
status: active
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: portable-hosting.md
  - type: depends-on
    target: ../requirements/authorization.md
---

# Keep workspace ownership separate from access

Each workspace has one owner, either a person or a Concord organization. The owner controls transfers and accounts for resource use. Multiple people can administer the workspace. Personal workspaces support the same collaboration features as organization workspaces.

Upgrades preserve existing ownership, permissions and instance administrator authority. Operators need no new organization. Registered users can create organizations without a count limit by default. Apply rate limits and abuse controls. Self-hosted operators can restrict creation.

## Membership and visibility

- Members can read all organization workspaces, including private ones. This covers Stories, designs, shared Workbench threads and code subject to repository permissions. Personal secrets and private conversations stay private.
- Admins also manage members, workspaces and shared resources. Owners also control transfers and organization deletion. Administrative authority alone grants no extra content access. Record explicit grants to oneself in the audit log.
- Outside collaborators receive only their direct workspace roles. Private personal workspaces admit only their owner and invited collaborators.
- Public and private are the only workspace visibility settings. Anonymous visitors see only published content in public workspaces. Repository visibility is independent.
- Combine organization defaults and direct workspace roles within enabled capabilities. Reading alone grants no right to write, execute commands or manage resources. Use individual assignments without teams.

Organizations can require publication review and restrict public visibility, AI providers and outside collaborators. Workspaces can tighten those restrictions. Enforce the strictest applicable policy and show where it comes from.

## Transfer

A personal owner or organization Owner can offer a transfer to another person or organization. The workspace remains fully usable until the destination owner accepts. The sender can withdraw the offer. Unaccepted offers expire after seven days without changing access.

Show both parties the resulting visibility, membership, policy and resource changes. Recheck them at acceptance and before changing ownership. If the consequences change materially, show the differences and require renewed confirmation.

Keep the visibility setting. Highlight that all destination members can read a private organization workspace. Resolve incompatible policies before completing the transfer. Preserve permitted direct roles and remove access inherited from the source organization. Show the previous personal owner's default workspace administrator role and allow the destination to change it.

### Handover

Record transfer progress in PostgreSQL. Acceptance starts the handover. The original owner remains responsible until Concord changes ownership, membership and applicable policies together in one transaction. Exactly one person or organization owns the workspace at any time.

Pause schedules and block new agent runs and external writes. Allow authorized reads and prevent conflicting edits and permission changes during finalization. Apply security revocations immediately. Let active operations reach a verified safe stopping point before changing ownership. Show participants the transfer status, blockers and who can resolve them. Restrict sensitive details to authorized people.

After acceptance, either party can cancel until ownership changes. Reconcile outstanding work and recheck permissions before resuming under the original owner. After ownership changes, reversal requires a new transfer.

### Interrupted transfers

After a restart, upgrade, rollback or lost response, check the recorded owner and transfer progress. Use the existing job system to resume safe internal steps automatically from the last verified state. Never repeat a command, Git push, proposal submission or other external action to replace a missing acknowledgement.

An idle offline runner does not block transfer. If work might still be running, wait for evidence that it stopped and establish the outcome of external writes. A timeout or disconnect proves neither. On reconnection, automatically reconcile original operation IDs, both command journals and receipts. Check the Pi Durable journal before resuming a Workbench thread.

If a machine is permanently unavailable, independently verify that it cannot continue execution, revoke affected credentials and reconcile external effects. Identify affected threads, working copies and pending results. Require explicit acknowledgement of potential loss before proceeding. Acknowledgement cannot replace proof that execution is safe.

Instance administrators can assist with recovery locally without a hosted service or automatic access to workspace content. Record their justification. They cannot override transfer consent or execution safety.

### After ownership changes

Keep workspace identifiers, URLs, Stories, drafts, shared conversations, findings, synchronized outputs, pending questions and attribution. Apply the new access rules. Personal conversations stay private.

Keep Git and Penpot references and historical mappings. Leave external ownership and permissions unchanged. Recheck individual Git access before exposing private repository content, indexes or derived results. Require valid Penpot authorization for protected design material and synchronization.

Credentials, secrets and runners stay with their owners. Require fresh grants for their use. Remove access inherited from the previous organization, including provider configurations, skills and policies. Keep references for repair without retaining access. Apply destination policies and permissions immediately. Check each shared resource's own grants.

Invalidate outstanding execution approvals but retain their history. Preserve schedules, configuration and past runs. Let authorized users resume schedules after checking permissions and dependencies. Never automatically replay missed runs.

Resume a pending question only after verifying the execution journal, runner grant and participant access. Without the journal, keep the synchronized question and conversation readable to authorized users. Explain why execution cannot resume and let them start a new thread with available context.

Keep an audit history with the workspace covering offers, acceptance, cancellation, recovery, ownership changes and resource invalidations. Record actors and times without exposing secrets or unrelated private data. Show the new owner disconnected resources, unavailable repositories, paused schedules, missing execution state and required authorizations. Link to existing repair actions where available.

## Revocation and recovery

Leaving an organization removes inherited access and direct roles in its workspaces unless an administrator explicitly retains the person as an outside collaborator. Apply revocations immediately to active sessions, tokens, threads and runners. Recheck access before returning results.

Before removing a shared resource, show affected workspaces and schedules. Disable dependent operations immediately on removal. Retain configuration references for repair without retaining access.

Keep at least one active human Owner per organization. Recommend two. Block departure, demotion or account deletion that would remove the last Owner. If all Owners become unavailable, an instance administrator can recover access after verifying identity, recording the reason and notifying existing Owners. Inactivity alone never transfers ownership.

People can delete their own accounts after transferring or explicitly deleting personal workspaces and resolving any last-Owner responsibilities. Require organizations to transfer or explicitly delete every workspace before deletion.

Keep retained contributions under their existing access rules. Show **Ghost** as the author in Concord without the former name, handle, avatar or profile link. Explain before deletion that [public contributions remain visible](public-workspaces.md#participation-and-moderation).

Consolidate ownership, membership, policy, resource grant and transfer events in the organization audit log. Record actor, time, action, resource and relevant changes without secret values.
