---
concord_version: 1
id: contribution-proposals
type: decision
title: "Let people propose changes without learning Git"
status: active
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: git-onboarding.md
  - type: depends-on
    target: public-workspaces.md
---

# Let people propose changes without learning Git

## Suggest a change

Where maintainers allow contributions, a registered person can open a public Story, Feature, Requirement, document or design, choose **Suggest a change**, edit, preview and select **Submit proposal**. No Git account or upstream workspace membership is required. Start from the public revision without exposing private source material.

Save the suggestion as a non-authoritative draft. Show Draft, Submitted, Changes requested, Accepted, Declined or Withdrawn. Let contributors revise their proposal in response to feedback. Record publication separately. Acceptance alone never changes the original.

An authorized maintainer can publish the accepted change through the project's normal workflow. Preserve contributor, reviewer and publisher attribution separately. If the original changes, retain the proposal and show the differences. Offer field-level or visual reconciliation where possible.

For design changes, use an isolated copy or proposed snapshot where Penpot permits it. Show visual comparisons, annotations and rationale without editing the original. Apply the same review and moderation rules to future proposals from federated participants.

## When Git operations are available

With appropriate credentials and plain-language consent, Concord can manage branches, forks, commits and pull requests. Keep technical details optional in the authoring flow. Let experienced contributors inspect and manage repositories, branches, commits, diffs and requests.

Contributors can work in their own workspace and reference upstream public Stories, Requirements and acceptance criteria without copying them. Support contributions to application and context repositories across GitHub, GitLab and Forgejo where supported.

1. Check upstream write access and confirm the target branch and base revision.
2. If a fork is needed, offer an existing personal or organization fork. Confirm before creating a new one.
3. Show divergence and conflicts before synchronizing. Preserve local changes.
4. Work on a branch, push to the selected destination and open the authorized request against upstream. Apply review fixes to the same branch.

Treat external fork code as untrusted. Never grant it upstream secrets, credentials or privileged runners automatically.
