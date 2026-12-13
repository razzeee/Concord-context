---
concord_version: 1
id: hosted-concord
type: decision
title: "Offer free collaboration with user-provided compute"
status: active
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: portable-hosting.md
  - type: depends-on
    target: ../requirements/private-by-default.md
---

# Offer free collaboration with user-provided compute

These are product decisions for the hosted service. They describe the target, not current availability.

## Who can use it

Start with an invitation-only pilot for individuals, open-source maintainers and small teams. Offer ongoing free collaboration with no workspace or seat limit. Open public signup only after independent verification of tenant isolation and abuse controls. Require verified identity, rate limits and safeguards against resource abuse.

Support GitHub and GitLab sign-in alongside passwords and OIDC. Signing in grants no repository access.

## Ownership and visibility

Follow the [workspace ownership decision](workspace-ownership.md) for membership, transfers and revocation. Organizations can grant selected workspaces access to runners, provider configurations, skills and policies.

GitHub organizations, GitLab groups and Forgejo organizations are external sources of repository access. Linking one does not create Concord membership. Membership synchronization is optional.

Default to private. Follow the [public workspace decision](public-workspaces.md) for anonymous access, contributions, moderation and opt-in federation.

## Hosted resources

Use the team's Git host. Follow [Git onboarding](git-onboarding.md) for repository setup and provider permissions. Support [contribution proposals](contribution-proposals.md) without a Git account. Connect external Penpot instances. Preserve bundled options for self-hosting.

People can collaborate, browse indexed code, review changes and work with designs without connecting a personal runner. Show which operations need a runner. Support scheduled work with frequency and concurrency limits.

Use [standard runner execution](runner-execution.md) for the pilot. Support personal API keys, provider-permitted subscription authentication and local models. Keep runner-local credentials on the device. Defer private execution mode.

## Operating limits

Follow the [shared installation decision](shared-installation.md) for workspace isolation, capacity thresholds, backups and deletion.

Aim to spend less than EUR 50 per month on the initial shared installation, excluding user-provided resources. Track usage and estimated cost per active workspace internally. Exceeding the target calls for a review, not a service cutoff. The pilot needs no billing system.

Show hosted artifact usage per workspace, excluding Git content. Warn as usage approaches 1 GB and when it exceeds that amount. Keep uploads available and review excess usage manually. Apply abuse controls to invitations and resource use without pooling storage into a user or organization quota.

Schedule background work fairly across the installation. Limit concurrent operations and slow expensive jobs, including scheduled runs, before disrupting ordinary collaboration. If reliability or the cost of continued hosting puts service at risk, optimize infrastructure first. Temporarily pause new registrations if needed. Protect existing users' access, data, exports and migration options.

Retain authored content, conversations and evidence until explicitly deleted. Automatically reclaim only reproducible caches, rebuildable indexes and temporary execution environments. Preserve the journals needed to resume work. Require advance notice of permanent deletion.

Defer workspace export, import and moves between installations. Neither the pilot nor public registration requires these features. Preserve existing installation backups and recovery.

Collect operational metrics without code, prompts, conversations or secrets. Make product analytics optional. Self-hosted installations send no telemetry by default.

## Distribution and funding

Use the same images and migrations for hosted and self-hosted Concord. Share the application, PostgreSQL and workers across hosted workspaces. Retain Fastify, React and the existing job system unless measurements justify a change.

Follow the [licensing and funding decision](licensing-and-funding.md). The maintainers cover pilot costs. Users supply their own inference. Keep every feature available on premises.
