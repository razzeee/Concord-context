---
concord_version: 1
id: git-onboarding
type: decision
title: "Connect projects without granting implicit repository access"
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

# Connect projects without granting implicit repository access

## Starting a workspace

Let people join a workspace, connect an existing project or start a new one without code. Offer a disposable demonstration with sample content before connecting Git. Durable canonical context needs Git storage.

Suggest an editable workspace name, description and avatar from repository metadata. Allow multiple application repositories across hosts and let each Story target a repository. Support GitHub Apps, GitLab, Forgejo and generic Git. Explain which operations each connection supports.

Confirm the destination owner, name and visibility before creating a repository. Default to private.

- **Application repository:** Create it empty. No README, license, CI configuration, scaffolding or initial commit. Even when the team chooses embedded context, writing the first files is a separate action.
- **Separate context repository:** Connect an existing repository or suggest an editable `<project>-context` name. Offer optional initialization with the product structure, `AGENTS.md`, design guidance and editable, removable skills for Story refinement, impact analysis, implementation, verification, review and retrospectives.
- **Embedded context:** Use the application's `context/` directory. Enforce permitted document paths on the server. An authoring proposal cannot modify application code, agent instructions or executable configuration.

Existing self-hosted installations keep their provisioning behavior, Forgejo integration, connections and administration. The new flow requires no migration or new external account for them.

## Authorizing access

Separate sign-in from repository authorization. Allow anonymous read-only connections to public repositories where supported. Start with read access and request additional permissions only for the chosen operation. Show what the credential can access separately from the repositories selected in Concord.

For private repository content, require both Concord permission and the individual's current Git host permission. Organization membership and access to a shared connection cannot substitute for either. This applies to indexed and cached content too. If authorization cannot be verified, withhold that content. Independently published material follows the [public workspace rules](public-workspaces.md).

Let workspaces and organizations manage connections. Prefer installation credentials or service accounts for shared operations. Personal credentials remain individually owned and revocable. Respect branch protection and review policies. Default application changes to pull requests. Allow direct context publication when policy permits. Attribute commits to the acting person where possible. Otherwise identify the Concord bot and record the responsible person.

Preview optional membership synchronization with GitHub organizations, GitLab groups or Forgejo organizations. Add synchronized users as Members, never Owners. Revoke inherited access on removal and preserve independent grants subject to organization policy. Reconcile periodically when webhooks are unavailable.

## Discovering existing work

Index in the background. Show progress, partial results, failures and retry actions. Discover documentation, glossaries, decisions, specs, roadmaps, milestones, issues, pull requests, existing context, agent instructions, design guidance, skills and lockfiles. Show skill sources, scope and conflicts. Offer promotion to workspace skills without moving application skills automatically.

Offer optional analysis to propose Features, Stories, Requirements, personas, journeys and decisions. Cite sources and distinguish inferences from documented facts. Let reviewers accept, edit, exclude or regenerate individual proposals. Require review before publication. Suggest later updates when sources change.

Offer issue import from GitHub, GitLab, Forgejo and Jira. Preserve source identities, references, relationships, status and available attribution. Avoid duplicates on repeat imports. Offer closed issues and merged pull requests separately as historical evidence. Archive completed work by default.

## Recovery and migration

Resume interrupted setup from the last verified step. Check for an existing repository before retrying creation. Never overwrite existing content. Explain missing permissions in plain language and offer a [proposal](contribution-proposals.md) where permitted.

Revocation immediately stops indexing and dependent operations and hides private source material. Disconnecting leaves external repositories intact. Preserve independently authored Stories, drafts, proposals, attribution and historical relationships. Mark unavailable references without leaking private details. Permit independent drafting during outages.

Follow a rename or transfer automatically only when stable provider identity and authorization remain unchanged. For replacement, verify identity, preview changes and confirm relationship remapping. Preserve artifact IDs and historical references across provider migrations. Identify unsupported steps explicitly.
