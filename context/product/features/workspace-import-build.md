---
concord_version: 1
id: workspace-import-build
type: feature
title: "Workspace import"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: implements
    target: ../requirements/publication.md
  - type: implements
    target: ../requirements/secrets.md
---

# Workspace import

A member can bring existing code and stories into a workspace and resolve import failures.

## Historical scope

- [End-to-end Code import into a seed-only managed Forgejo repo](../stories/code-import-seed-only-tracer-bullet.md)
- [Destructive Code replacement, cancellation, and retry recovery](../stories/code-destructive-replace-cancel-retry.md)
- [GitHub Story import into canonical context](../stories/github-story-import-tracer-bullet.md)
- [Jira Cloud & Data Center Story import](../stories/jira-story-import.md)
- [GitLab Story import](../stories/gitlab-story-import.md)
- [Empty-workspace onboarding prompt & Playwright E2E coverage](../stories/onboarding-prompt-and-e2e.md)
