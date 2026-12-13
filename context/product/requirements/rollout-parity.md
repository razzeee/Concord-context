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

Apply these checks to each independently deployed change, including intermediate migrations and configuration changes. A later release cannot supply a missing compatibility fix.

## Same features on premises

Ship the same images and migrations. An operator can enable every product feature using infrastructure they control. Never require a hosted Concord account, subscription, license key, entitlement service or connection to Concord-operated infrastructure. Charge for operating resources only. Hosted quotas and billing state cannot disable local resources.

Keep authorization, operator policy and technical prerequisites in force. Explain unmet prerequisites and how an operator can provide them. Test both the UI and direct API with an authorized user. Test denial for an unauthorized user too.

## Before each rollout

1. Identify the deployed and candidate image digests, affected workflows, expected results, stop conditions and recovery procedure. Exercise the workflows on the previous release to establish a baseline.
2. Test the candidate on a hosted staging installation and a fresh on-premises Compose installation. Upgrade a populated disposable copy of the previous on-premises release with its existing environment, volumes and configured runners. Block access to Concord-operated services. Require no new account, pairing or mandatory configuration.
3. Check sign-in, permissions, repository access, publication, background jobs and Workbench recovery. Verify that pending questions resume once and that retries do not duplicate external actions. Confirm that registration, public access and federation remain closed unless explicitly enabled.
4. Exercise each affected feature on premises with its prerequisites supplied locally or by the operator. Check the existing default configuration separately. For example, exhausting hosted compute must not stop a configured instance runner or prevent repository publication.
5. Test every supported intermediate version combination. When mixed versions are unsafe, drain affected services before upgrading. Keep a verified recovery point before destructive changes. Rehearse rollback or restore with matching images, data, keys and journals. Reconcile uncertain external actions before resuming execution.

## During rollout

Start with limited exposure. Compare affected workflows, errors, latency and job progress against the baseline before expanding. Stop on lost access, unexpected exposure, missing data, duplicate execution or failed health checks. Use the rehearsed recovery procedure and verify the restored workflows.

Record results for each deployment path and candidate revision. A failed or skipped required check blocks promotion. Keep the last working release available until verification succeeds.
