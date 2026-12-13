---
concord_version: 1
id: upgrade-private-installation
type: story
title: "Upgrade a private installation without opening registration"
status: proposed
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: part-of
    target: ../features/operations.md
  - type: implements
    target: ../requirements/private-by-default.md
---

# Upgrade a private installation without opening registration

## Description

As an operator, I want to upgrade with my existing Compose configuration and keep control of who can join. Establish this regression check before adding a hosted signup path.

## Acceptance criteria

- Start the previous release with disposable volumes. Create an administrator, a member, a workspace, a draft and a pending Workbench question. Upgrade with the same environment and volumes. No cloud credentials or new required variables are necessary.
- Existing users can sign in. The member can reopen the draft and answer the pending question once. The administrator can still create an account.
- On the upgraded instance and a fresh default install, anonymous visitors see no signup action on desktop or narrow screens. Opening the signup URL directly offers no form.
- Submit an anonymous signup request directly to the API. Verify that no account, session, membership, verification email or provisioning job results. Repeat with forwarded headers and malformed registration settings.
- Verify that an unknown OIDC identity cannot join when automatic provisioning is off. With provisioning explicitly enabled, check an allowed and a disallowed domain.
- Restore the backup on another Linux host without provider services. Verify access, draft contents and the pending question against the backup point.
