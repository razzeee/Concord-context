# Concord product context

## Try it in Workbench

After synchronizing this repository, open a new thread against the Concord application. Type `$` to select a skill. Start with one of these prompts:

- `$concord-story Check copy-review-revision against the current application. What still needs work?`
- `$concord-impact Which Stories would a change to the revision Requirement affect?`
- `$concord-deliver Implement copy-review-revision. Stop before opening a pull request.`
- `$concord-verify Check the stale-head criterion for copy-review-revision in the disposable preview.`
- `$concord-review Compare the current diff with copy-review-revision. Keep findings in this thread.`
- `$concord-retro Where did we have to leave Concord during this delivery?`

[Agent instructions](AGENTS.md) and [design guidance](DESIGN.md) apply across the workspace. The six Concord workflows live in [shared skills](.agents/skills). [Sync lockfile](skills-lock.json) covers the upstream writing skill. Concord reads the local workflows directly.

## First delivery

Start with the [first delivery](context/delivery/plans/pilot.md) and [Copy the reviewed revision](context/product/stories/copy-review-revision.md). This new proposal gives the team a small change to verify against a real pull request.

## How to read this snapshot

The baseline is [Concord at f0f8c006](https://github.com/razzeee/Concord/tree/f0f8c006bda604b7dba5561ddbb9d8da79432b8b). Each imported Story links to the original scope, discussion and verification notes. The tracker called completed work `completed`. Those Stories are archived here, even where an old checklist still has empty boxes. Proposed Stories need a check against current code before scheduling. The tracker can lag implementation.

The [code review decision](context/product/decisions/keep-code-review-on-pi-durable.md) explains why the rejected RevEngine integration is absent. The [qualification record](context/delivery/acceptance-evidence/qualification-record.md) describes an earlier build.

Use `razzeee` as the initial owner until the team assigns each Story. Select the application repository in the workspace before starting work. Repository IDs belong to that workspace.

## Proposed Stories

### Portable hosting

[Hosted Concord](context/product/decisions/hosted-concord.md) records the agreed service model, ownership rules and funding constraints.

Follow the [hosting decision](context/product/decisions/portable-hosting.md) and [registration policy](context/product/requirements/private-by-default.md). Establish the upgrade check first.

- [Upgrade a private installation without opening registration](context/product/stories/upgrade-private-installation.md)
- [Open and close public registration deliberately](context/product/stories/opt-in-registration.md)

### [Service operation and recovery](context/product/features/operations.md)

- [Qualify the V1 operational release](context/product/stories/qualify-v1-operational-release.md)

### [Isolated command execution](context/product/features/runner.md)

- [Approve and execute an isolated command](context/product/stories/approve-execute-isolated-command.md)
- [Control session network and secret access](context/product/stories/control-network-secret-access.md)
- [Run Pi Durable against pinned repositories](context/product/stories/run-pi-durable-pinned-repositories.md)

### [Pull request review](context/product/features/review.md)

- [Copy the reviewed revision](context/product/stories/copy-review-revision.md)
- [Link a finding to its Workbench request and record decision notes](context/product/stories/link-finding-requests-and-record-decision-notes.md)

### [Browser checks for acceptance criteria](context/product/features/story-browser-checks.md)

- [Qualify one disposable app on the real runner](context/product/stories/qualify-a-disposable-preview.md)

### [Reliable Workbench sessions](context/product/features/workbench-production-readiness.md)

- [Qualify the release revision](context/product/stories/release-qualification.md)

### [Workbench message search](context/product/features/workbench-thread-search.md)

- [Find and open a newly submitted message](context/product/stories/find-and-open-a-new-message.md)
- [Find a passage from remembered words or a code identifier](context/product/stories/find-a-passage-from-remembered-words.md)
- [Search existing history and show when coverage is incomplete](context/product/stories/search-existing-thread-history.md)
- [Find the answer someone gave to a structured question](context/product/stories/find-an-answered-structured-question.md)
- [Share an older passage and return to the search](context/product/stories/share-an-older-passage.md)

### [Workbench tools and approvals](context/product/features/workbench-tool-extensions.md)

- [Thread restrictions](context/product/stories/thread-restrictions.md)
- [Remote catalog](context/product/stories/remote-catalog.md)
- [Profile and skill limits](context/product/stories/profile-and-skill-limits.md)
- [Approved calls](context/product/stories/approved-calls.md)
- [Public fetch](context/product/stories/public-fetch.md)
- [Web search](context/product/stories/web-search.md)
- [Revocation check](context/product/stories/revocation-check.md)
- [Code intelligence](context/product/stories/code-intelligence.md)
- [Structured results](context/product/stories/structured-results.md)
- [Structured questions](context/product/stories/structured-questions.md)
- [Thread import](context/product/stories/thread-import.md)
- [Command progress](context/product/stories/command-progress.md)
- [Shared tasks](context/product/stories/shared-tasks.md)
- [Webhook preview](context/product/stories/webhook-preview.md)
- [Webhook delivery](context/product/stories/webhook-delivery.md)
- [Milestone feed](context/product/stories/milestone-feed.md)
- [PR stacks and guides](context/product/stories/pr-stacks-and-guides.md)
- [Lifecycle watches](context/product/stories/lifecycle-watches.md)
- [Metadata changes](context/product/stories/metadata-changes.md)
- [Published reviews](context/product/stories/published-reviews.md)
- [Workspace isolation](context/product/stories/workspace-isolation.md)
- [External evidence](context/product/stories/external-evidence.md)
- [Event recovery](context/product/stories/event-recovery.md)
- [Forge lifecycle](context/product/stories/forge-lifecycle.md)
- [Runner recovery](context/product/stories/runner-recovery.md)

## Initiatives

- [Deliver Concord with Concord](context/product/initiatives/deliver-concord.md)

## Personas

- [Product contributor](context/product/personas/contributor.md)
- [Engineer](context/product/personas/engineer.md)
- [Reviewer](context/product/personas/reviewer.md)
- [Designer](context/product/personas/designer.md)
- [Workspace operator](context/product/personas/operator.md)

## Journeys

- [Follow one Story through acceptance](context/product/journeys/story-to-acceptance.md)

## Features

- [Workspace setup and access](context/product/features/platform.md)
- [Product knowledge in Git](context/product/features/context.md)
- [Analysis and planning](context/product/features/analysis.md)
- [Service operation and recovery](context/product/features/operations.md)
- [Penpot collaboration](context/product/features/penpot.md)
- [Isolated command execution](context/product/features/runner.md)
- [External tools and APIs](context/product/features/integrations.md)
- [Workspace navigation and feedback](context/product/features/navigation.md)
- [Pull request review](context/product/features/review.md)
- [Workbench in external editors](context/product/features/acp-workbench-bridge.md)
- [Scheduled Workbench runs](context/product/features/ai-schedules.md)
- [Workbench conversation recovery](context/product/features/pi-durable-upgrades.md)
- [Story authoring](context/product/features/po-story-authoring.md)
- [Browser checks for acceptance criteria](context/product/features/story-browser-checks.md)
- [Reliable Workbench sessions](context/product/features/workbench-production-readiness.md)
- [Workbench message search](context/product/features/workbench-thread-search.md)
- [Workbench tools and approvals](context/product/features/workbench-tool-extensions.md)
- [Workspace import](context/product/features/workspace-import-build.md)

## Requirements

- [Check access on the server](context/product/requirements/authorization.md)
- [Keep published Git revisions authoritative](context/product/requirements/publication.md)
- [Preserve attribution in shared work](context/product/requirements/attribution.md)
- [Run only the reviewed capture](context/product/requirements/isolation.md)
- [Keep private values out of shared records](context/product/requirements/secrets.md)
- [Tie evidence to the exact revision](context/product/requirements/revision.md)
- [Keep actions usable on narrow screens](context/product/requirements/accessibility.md)

## Decisions

- [Connect external ACP clients through a scoped Workbench API bridge](context/product/decisions/acp-bridge-via-scoped-workbench-api.md)
- [Keep code review on Pi Durable](context/product/decisions/keep-code-review-on-pi-durable.md)

## Flows

- [Compare a reviewed commit with CI](context/design/flows/review-revision-flow.md)

## Import research

- [Forgejo & Git import mechanics](context/design/research/forgejo-git-import-mechanics.md)
- [Jira, GitHub, and GitLab issue APIs](context/design/research/issue-tracker-apis-jira-github-gitlab.md)
- [Code import behavior and overwrite safety](context/design/research/code-import-behavior-and-safety.md)
- [Story import mapping and canonical context publication](context/design/research/story-import-mapping-and-publication.md)
- [Shared Import UX and async job lifecycle](context/design/research/shared-import-ux-and-async-jobs.md)
- [One-time credential transport and redaction](context/design/research/one-time-credential-transport-and-redaction.md)
- [Verification and testing strategy](context/design/research/verification-and-testing-strategy.md)
