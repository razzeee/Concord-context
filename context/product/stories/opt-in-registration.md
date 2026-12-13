---
concord_version: 1
id: opt-in-registration
type: story
title: "Open and close public registration deliberately"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/platform.md
  - type: implements
    target: ../requirements/private-by-default.md
  - type: depends-on
    target: upgrade-private-installation.md
---

# Open and close public registration deliberately

## Description

As a service operator, I want to admit new users during a pilot and stop new signups without disrupting existing teams.

## Acceptance criteria

- Only explicit operator configuration enables signup. Confirm this on the same build with and without a reverse proxy.
- An eligible new user can register once. Repeating the request cannot create duplicate accounts or workspaces. The new user cannot list or join another team's private workspace.
- Turn registration off while a visitor has a form open and another has an unfinished signup. Both attempts fail on the server without creating accounts. Fresh visitors see no signup link.
- Existing users can still sign in. Reopening registration restores the signup flow without changing existing roles or OIDC policy.
