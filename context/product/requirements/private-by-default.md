---
concord_version: 1
id: private-by-default
type: requirement
title: "Require explicit operator opt-in for public registration"
status: active
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: ../decisions/portable-hosting.md
---

# Require explicit operator opt-in for public registration

Fresh installations and upgrades keep public registration closed unless the operator explicitly enables it. Treat missing, empty, unrecognized or unreadable configuration as closed. Ship no enabled example, default or migration.

Enforce this on the server before starting signup and again before account creation. A direct request, stale page or pending verification link cannot bypass a disabled policy. Hide signup links and forms when closed or when the client cannot determine the policy.

Keep administrator bootstrap, administrator-created accounts, existing sign-in and explicitly configured OIDC provisioning independent. Preserve OIDC domain restrictions. Public registration grants neither administrator privileges nor membership in an existing workspace.
