---
concord_version: 1
id: registration-and-launch
type: decision
title: "Keep registration under operator control and qualify the hosted pilot"
status: active
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: ../requirements/private-by-default.md
  - type: depends-on
    target: ../requirements/rollout-parity.md
  - type: depends-on
    target: shared-installation.md
---

# Keep registration under operator control and qualify the hosted pilot

## Registration on every installation

Offer closed, invitation-only and public registration. Instance administrators choose the mode in Concord unless deployment configuration enforces it. Default to closed. Preserve administrator-created accounts, existing sign-in and explicitly configured OIDC provisioning with its domain restrictions.

Only instance administrators invite new users during the hosted pilot. Operators can explicitly delegate invitations to workspace and organization administrators. Existing users can still receive membership invitations. Bind each invitation to the intended email address, protect its token and allow revocation. An invitation expires after one use or seven days.

Support passwords, GitHub, GitLab and configured OIDC. Require verified email for public signup. Accept verification from a trusted identity provider or verify the address directly. Link sign-in methods only through an explicit authenticated action. Never merge accounts by email alone. Sign-in grants no repository access.

Create no sample resources or automatic memberships. Apply only grants from explicitly accepted invitations. Let operators stop registration and invitations independently without interrupting existing users. Check the current policy on the server at the start and before completing each flow, including stale forms, verification links and pending identity callbacks. Fail closed if policy is unavailable or invalid.

## Abuse and account status

Set configurable rate limits for signup, sign-in attempts, invitations, verification and expensive requests. Avoid revealing account existence in authentication, recovery and registration responses. Start without CAPTCHA. Essential controls must work without commercial services.

Allow private reports about accounts, public workspaces and public content. Restrict reports to authorized moderators. Record the actor, time, reason and effect of each moderation action. Limit automatic enforcement to temporary restrictions. Permanent suspension or deletion requires human action.

Instance administrators can suspend an account, workspace or organization without deleting content. Immediately invalidate a suspended user's sessions and block new activity. Keep their usual display name on contributions. Only [account deletion](workspace-ownership.md#revocation-and-recovery) changes attribution to **Ghost**.

## Hosted launch checks

Before the first external invitation, restore a complete backup into a disposable installation. Verify accounts, workspaces, drafts, attachments, conversations and pending work. Keep [risk-based recovery checks](../requirements/rollout-parity.md) for individual releases. Rehearse the existing production upgrade on a disposable copy first. After deployment, verify real accounts, permissions, repository connections, runners and existing workflows on that installation.

Run an invitation-only pilot with external users. Evaluate onboarding, collaboration, isolation and actual resource use. Before opening public signup:

- Obtain an independent review of authentication, authorization, tenant isolation, repository permissions, credential handling, runner communication, abuse controls and public exposure. Resolve critical and high-severity findings.
- Pass automated cross-workspace tests with simultaneous users, revoked memberships, private repositories, background jobs, live updates and direct API requests. Verify fresh and upgraded private installations stay closed and on-premises operators can enable the same signup flow.
- Run realistic load tests on the intended production infrastructure. Establish capacity, bottlenecks and operating costs. Verify monitoring, backups, abuse reporting and emergency controls, including shutdown with signups and invitations in progress.
- Publish the hosted service's privacy policy, terms, acceptable-use policy, abuse contact and imprint where applicable.

Use the evidence rather than a fixed pilot duration or launch date. Passing checks never opens registration automatically. The operator must explicitly enable it.

Self-hosted operators supply their own infrastructure, email service and legal information. Hosted launch checks are recommendations for them. Enabling registration requires no approval, audit certificate or connection to Concord-operated services.
