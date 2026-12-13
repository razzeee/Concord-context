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

A personal owner or organization Owner can offer a transfer to another person or organization. The destination owner must accept. Both parties see the resulting visibility, membership, policy and resource changes. The sender can cancel before acceptance.

Keep the visibility setting. Highlight that all destination members can read a private organization workspace. Resolve incompatible policies before completing the transfer. Preserve permitted direct roles and remove access inherited from the source organization. Show the previous personal owner's default workspace administrator role and allow the destination to change it.

Keep workspace identifiers, URLs, Stories, drafts, shared conversation history, pending questions and attribution. Leave external Git ownership unchanged and verify destination repository access. Disable personal credentials, personal runners and inherited resources until their owners explicitly authorize use under the new ownership.

Pause schedules and block new runs during handover. Invalidate outstanding execution approvals. Wait for in-flight operations to reach a safe stopping point before changing ownership. Revalidate permissions and resources before resuming work.

## Revocation and recovery

Leaving an organization removes inherited access and direct roles in its workspaces unless an administrator explicitly retains the person as an outside collaborator. Apply revocations immediately to active sessions, tokens, threads and runners. Recheck access before returning results.

Before removing a shared resource, show affected workspaces and schedules. Disable dependent operations immediately on removal. Retain configuration references for repair without retaining access.

Keep at least one active human Owner per organization. Recommend two. Block departure, demotion or account deletion that would remove the last Owner. If all Owners become unavailable, an instance administrator can recover access after verifying identity, recording the reason and notifying existing Owners. Inactivity alone never transfers ownership.

Require people to transfer or explicitly delete personal workspaces before deleting their accounts. Preserve attribution under a deleted-user identity. Require organizations to transfer or explicitly delete every workspace before deletion.

Consolidate ownership, membership, policy, resource grant and transfer events in the organization audit log. Record actor, time, action, resource and relevant changes without secret values.
