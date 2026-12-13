---
concord_version: 1
id: rollout-parity
type: requirement
title: "Keep production working and every feature available on premises"
status: active
owners:
  - razzeee
capabilities:
  - product
relationships:
  - type: depends-on
    target: ../decisions/portable-hosting.md
  - type: depends-on
    target: private-by-default.md
---

# Keep production working and every feature available on premises

Ship independently usable steps, including intermediate migrations and configuration changes. Each implementation ticket names the existing workflows at risk, regression tests, on-premises checks and any migration or recovery work. A later release cannot supply a missing compatibility fix.

## Same features on premises

Ship the same images and migrations. An operator can enable every product feature using infrastructure they control. Never require a hosted Concord account, subscription, license key, entitlement service or connection to Concord-operated infrastructure. Hosted quotas cannot disable local resources.

Keep authorization, operator policy and technical prerequisites in force. Explain unmet prerequisites and how an operator can provide them. Test both the UI and direct API with an authorized user. Test denial for an unauthorized user too.

## Before each rollout

1. Identify the deployed and candidate image digests, affected workflows, expected results and stop conditions. Exercise the workflows on the previous release to establish a baseline.
2. Test the same candidate images on a hosted staging installation and a fresh on-premises Compose installation. Upgrade a populated disposable copy of the previous on-premises release with its existing environment, volumes and configured runners. Block access to Concord-operated services on both on-premises paths. Preserve identities, ownership, permissions and resource access. Require no new account, organization, pairing or mandatory configuration.
3. Check sign-in, permissions, repository access, publication, background jobs and Workbench recovery. Verify that pending questions resume once and that retries do not duplicate external actions. Confirm that registration, public access and federation remain closed unless explicitly enabled.
4. Exercise each affected feature on premises with its prerequisites supplied locally or by the operator. Check the existing default configuration separately. For example, exhausting hosted compute must not stop a configured instance runner or prevent repository publication.
5. Test every supported intermediate version combination. When mixed versions are unsafe, drain affected services before upgrading. Introduce new structures first, migrate and verify existing data, then switch behavior. Remove obsolete structures in a later release.

## Recovery while production has one user

- For ordinary changes that leave persistent state compatible, keep the previous working images available. Revert if needed. No per-release recovery plan or rehearsal is required.
- Check database migrations for compatibility. Before a change that could lose or damage persistent data, take a verified backup and account for writes after the backup point.
- Before a destructive or irreversible change, document and verify recovery with matching images, data, keys and journals. Test significant storage changes and migrations with a disposable restore.

Reassess these rules before inviting the first external user. Keep periodic backup checks separate from release checks.

## During rollout

Start with limited exposure. When activation needs separate control, let the operator enable the behavior explicitly. Compare affected workflows, errors, latency and job progress against the baseline before expanding.

Stop on changed permissions, cross-workspace exposure, broken sign-in or repository access, lost or corrupt data, duplicate execution or external writes, on-premises feature lockout, unexpected hosted dependencies, failed health checks, significant slowdown or sustained job failures. Verify affected workflows after recovery. Reconcile uncertain external actions before resuming execution.

Record results for each deployment path and candidate revision. Publishing images does not qualify them for deployment. A failed or skipped required check blocks promotion.
