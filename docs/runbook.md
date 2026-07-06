# Runbook

Quick lookup for common situations. If it's not here, check `rollback.md`
for anything deploy-related, or the ArgoCD UI for sync/health state.

| Situation | What to do | Notes |
|---|---|---|
| Need to deploy a new dev build | Merge to `main` on `sample-app` | CI builds, scans, pushes, and bumps the dev overlay automatically |
| Need to promote dev → staging or staging → prod | Run `promote.yml` (workflow_dispatch) on `sample-app` with the target env + `sha-xxxxxxx` tag | Requires the GitHub Environment approval for that env |
| A bad version is live in an environment | See `rollback.md` | Prefer `git revert` over direct kubectl |
| CI is failing on the "Scan image" step | Check the Anchore scan output in the Actions log for the CVE(s); either fix the base image / deps, or if it's an accepted risk, adjust `severity-cutoff` in `ci.yml` | Currently failing as of the last two runs — unresolved |
| ArgoCD shows an app `OutOfSync` | Check what changed: `git diff` between the last synced revision and `main` for that overlay | Dev/staging auto-sync; prod auto-syncs too but won't prune deleted resources |
| ArgoCD shows an app `Degraded`/`Unhealthy` | `kubectl -n sample-app-<env> get pods,events` first, then check the Deployment's image tag actually exists in GHCR | A pinned `sha-` tag that was never successfully pushed will manifest as `ImagePullBackOff` |
| Need to add/change a new environment | Copy an existing overlay under `apps/sample-app/overlays/`, add matching ArgoCD `Application` under `argocd/apps/`, add it to `argocd/app-of-apps.yaml` | Keep `namespace:` unique per env |
| Bootstrapping ArgoCD on a fresh cluster | Follow "Bootstrap ArgoCD" section in `README.md` | |
| Rotating/adding a secret the app needs | Not yet supported — no secrets management is wired up in this repo yet (tracked separately, likely External Secrets Operator + SSM Parameter Store) | Don't hand-roll a Secret manifest into git in the meantime |

## Bad rollout containment

- **Rollout strategy**: `Deployment.spec.strategy` is `RollingUpdate` with
  `maxUnavailable: 0, maxSurge: 1` — a bad rollout won't take down existing
  healthy pods until the new ones pass readiness. Combined with the readiness
  probe, a crash-looping new version stalls the rollout instead of replacing
  the whole fleet.
- **PodDisruptionBudget**: `maxUnavailable: 1` on `sample-app` protects
  against voluntary disruptions (node drains, cluster-autoscaler, manual
  `kubectl delete`) stacking with an in-progress bad rollout and taking out
  every pod at once. In `dev` (1 replica) this still allows full disruption
  when the single pod is intentionally evicted — that's expected there.
- **Not yet wired**: the `PodCrashLooping` alert (in `cluster-observability`)
  doesn't yet carry a `runbook_url` annotation pointing back here, and there's
  no automated rollback (no Argo Rollouts analysis step) — today, detection
  is automatic but response is still a human reading this doc. Out of scope
  for this repo/PR; tracked separately.
