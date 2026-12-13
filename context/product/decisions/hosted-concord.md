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

Start with an invitation-only pilot for individuals, open-source maintainers and small teams. Offer ongoing free collaboration with no workspace or seat limit. Open public signup only after independent verification of tenant isolation and abuse controls. Require verified identity, rate limits and resource quotas.

Support GitHub and GitLab sign-in alongside passwords and OIDC. Signing in grants no repository access.

## Ownership and visibility

A person or a Concord organization can own a workspace. A person can transfer a workspace to an organization. Organizations can grant selected workspaces access to runners, provider configurations, skills and policies. Allow workspace restrictions and revocation.

GitHub organizations, GitLab groups and Forgejo organizations are external sources of repository access. Linking one does not create Concord membership. Membership synchronization is optional.

Support every combination of public and private application and context repositories. Keep workspace visibility independent. Default to private. A maintainer can publish selected artifacts for anonymous readers while keeping others private in Concord. Explain that Concord cannot conceal material already published in public Git.

Let maintainers separately enable suggestions, comments and proposed context changes for registered contributors. Maintainers retain publication control.

## Hosted resources

Use the team's Git host. Offer to create a private context repository with starter guidance and skills or connect an existing one. Support GitHub, GitLab and Forgejo. Connect external Penpot instances. Preserve bundled options for self-hosting.

People can collaborate, browse indexed code, review changes and work with designs without connecting a personal runner. Show which operations need a runner. Support scheduled work with frequency and concurrency limits.

Personal runners connect outbound and require explicit, revocable workspace authorization. Workspace membership alone grants no machine access. Support personal API keys, provider-permitted subscription authentication and local models. Keep credentials private by default. Allow runner-local secrets and inference without uploading secret values. Design a private execution option that keeps application source on user infrastructure and explains what metadata leaves it.

## Operating limits

Target less than EUR 50 per month for the initial shared installation, excluding user-provided resources. Measure cost per active workspace. Start with a provisional 1 GB of hosted artifacts per workspace, excluding Git content. Display usage and warn before limits. Resolve aggregate abuse controls before launch.

Reclaim rebuildable caches, indexes and temporary previews first. Preserve authored content and conversation history. Require advance notice of permanent deletion. Support moving repositories, context, skills and conversation history between hosted and self-hosted installations.

Collect operational metrics without code, prompts, conversations or secrets. Make product analytics optional. Self-hosted installations send no telemetry by default.

## Distribution and funding

Use the same images and migrations for hosted and self-hosted Concord. Share the application, PostgreSQL and workers across hosted workspaces. Retain Fastify, React and the existing job system unless measurements justify a change.

Keep all product capabilities available to self-hosters. Explore sponsorships, donations and paid operation of managed resources. Do not subsidize inference at launch. Plan for open source. Compare AGPL-3.0 with permissive options before choosing a license.
