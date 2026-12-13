---
concord_version: 1
id: public-workspaces
type: decision
title: "Let visitors explore public workspaces and contribute"
status: active
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: workspace-ownership.md
  - type: depends-on
    target: ../requirements/authorization.md
---

# Let visitors explore public workspaces and contribute

## What visitors can read

Keep workspace visibility independent of both Git repositories. A private workspace exposes nothing anonymously through Concord. Hiding an artifact in Concord cannot hide a copy already in public Git.

In a public workspace, apply both rules independently:

- For public context repositories, show published Features, Stories, Requirements, decisions, personas and journeys by default. Maintainers can exclude individual artifacts. For private context repositories, require explicit selection of what to show. Never expose drafts.
- For public application repositories, allow browsing indexed files and symbols, linked public pull requests, CI status and merge history. For private repositories, hide repository details, paths, symbols and related activity. Maintainers can still publish a Story's delivery status separately.

Show the project description, roadmap, progress, public repositories and public activity. Attribute public contributions using display names and avatars. Omit email addresses, private activity, administrative permissions, permission changes and audit events.

Require separate publication of reviewed Penpot snapshots, test results, Browser checks, screenshots, shared Workbench conversations, AI findings, implementation plans and impact reviews. Preview and redact conversations first. Identify generated findings separately from accepted decisions.

## Publication and withdrawal

Before making a workspace public, show maintainers the anonymous view, including attachments, links, contributors and repository information. Block detected secrets. Flag possible personal information and private repository references for review.

Show history and comparisons only for revisions made public. Omit hidden relationships entirely, including titles, URLs, identifiers and counts. Check attachment access independently on every request and require the parent publication to remain public.

When access changes, immediately stop serving withdrawn content through pages, direct links, cached responses, search, attachments, APIs and feeds. Remove it from discovery and pending notifications. Require explicit confirmation before restoring it, including after transfers, source visibility changes or edits made while private.

## Discovery

Make ordinary public pages readable without sign-in, tracking cookies or JavaScript. Give them stable URLs, metadata and sitemap entries. Allow separate opt-outs from search engine indexing and the hosted Explore directory. Let visitors browse projects by name, description, topic and recent public activity.

Apply the same public access checks to search suggestions, snippets, counts, related artifacts and a rate-limited read-only API. Generate public feeds only from public events. Apply the same rules to a future anonymous read-only MCP endpoint.

## Participation and moderation

Registered users can follow public workspaces, Features and Stories and configure notifications. Maintainers can enable comments, suggested edits, proposed Stories and expressions of interest independently for nonmembers. Interest informs priorities without setting them.

For each contribution type, allow immediate posting, approval of the first contribution, approval of every external contribution or no participation. Posting a proposal never bypasses review of changes to canonical context.

Support reporting, hiding comments, locking discussions and blocking contributors. Audit moderator actions at workspace and instance level. Allow moderators to silence or block remote actors and domains.

Keep the author's usual display name during and after a suspension. Only account deletion changes the author to **Ghost**. Keep public comments, replies, proposals and other published contributions visible at the same links and in the same threads. Account deletion must not publish private content or restore hidden, withdrawn or deleted contributions.

## Federation after the pilot

Reserve stable identities for people, workspaces and public content during the pilot. Existing installations remain disconnected. Require both the operator and the workspace maintainer to enable federation. Public visibility and directory listing do not grant that consent.

Use [ActivityPub](https://www.w3.org/TR/activitypub/) for direct interactions without a required central service. Use [WebFinger](https://docs.joinmastodon.org/spec/webfinger/) for discovery. Self-hosted workspaces can opt into the hosted directory independently.

Let remote participants follow, comment and express interest through their home instance without a second account. Support mentions, favourites and boosts where appropriate. Verify that a Mastodon reply appears under the correct Story and a Concord reply reaches the same conversation.

Support proposed Stories and edits between Concord installations with readable fallbacks for clients that lack those extensions. Apply local moderation and review. Send withdrawal requests to remote instances and explain before publication that Concord cannot guarantee deletion of remote copies.
