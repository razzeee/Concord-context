# Deliver Concord with Concord

Use the shared Workbench thread for questions, decisions and handoffs. Prefer Concord's Story, draft, review and Browser check actions when available. If a step requires another tool, record the missing action, where you went and what brought you back. Keep private responses and credentials out of the thread.

For product intent, read the indexed Story with `workspace_context` using `action: "get"` and `idOrPath` set to its stable ID. Use `search` with a `query` if you only know the title. In a context checkout, read the corresponding Markdown. Follow the parent Feature and relevant Requirements. Report missing access or a stale index before relying on an excerpt.

Archived Stories describe historical scope. Proposed Stories need a check against the current application. Keep the context revision separate from the application base, reviewed head and deployed revision.

## Choose a workflow

- Capture a bug, refine a Story or turn findings into a draft: `concord-story`.
- Assess a changed Requirement or design: `concord-impact`.
- Implement a Story in the application repository: `concord-deliver`.
- Check a criterion in a preview: `concord-verify`.
- Review a change or recheck a finding: `concord-review`.
- Summarize a delivery attempt or repeated friction: `concord-retro`.

In Workbench, load the matching skill by name with `skill`. The first pilot Story is `copy-review-revision`. Use `pilot` for the delivery plan.

Follow the application repository's instructions for code and checks. Keep internal backlog work in Concord Stories. Create an external Forge issue only when asked. Get explicit permission for each pull request, public comment, posted review, label change and merge. A proposal, test result or agent finding cannot stand in for human approval.

For every rollout step, apply `rollout-parity` to planning, implementation and review. Require evidence for hosted production and on-premises upgrades before recommending promotion. Check `upgrade-private-installation` against the existing Compose path.
