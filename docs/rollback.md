# Rollback

This repo is the source of truth: what's in `main` is what ArgoCD applies.
That means rolling back is a **git operation**, not a `kubectl` operation —
if you fix it only in the cluster, ArgoCD will just re-apply the bad state on
its next sync.

## 1. Preferred: revert the git commit

Every deploy to an environment is one commit that bumps `newTag:` in that
overlay's `kustomization.yaml` (see `ci.yml` / `promote.yml` in `sample-app`).
So the fastest safe rollback is reverting that commit:

```bash
# find the commit that bumped the bad tag in, e.g., prod
git log --oneline -- apps/sample-app/overlays/prod/kustomization.yaml

# revert it
git revert <bad-commit-sha>
git push
```

ArgoCD picks up the revert on its next sync (dev/staging: automatic;
prod: automatic but not self-pruning — see README) and rolls the Deployment
back to the previous `sha-` tag.

## 2. Roll forward to a known-good tag via `promote.yml`

If you know the exact `sha-xxxxxxx` tag that was last good (check
`kustomization.yaml` history or ArgoCD's sync history for that app), you can
skip the revert and just re-promote it:

1. GitHub → `sample-app` → Actions → **Promote** → Run workflow
2. `environment`: the broken one (`staging` or `prod`)
3. `image_tag`: the last known-good `sha-xxxxxxx`

This runs `kustomize edit set image` and commits, same as a normal promotion,
so it stays auditable.

## 3. Break-glass: direct kubectl/ArgoCD rollback

Only if the above two are too slow for the incident (e.g. prod is down and
git/CI is unavailable):

```bash
kubectl -n sample-app-<env> rollout undo deployment/sample-app
# or: argocd app rollback sample-app-<env> <history-id>
```

**This does not touch git.** ArgoCD will drift-detect and try to re-sync to
whatever `main` says on its next pass, which can silently undo your
break-glass fix. Treat this as a stopgap only — follow up immediately with
option 1 or 2 so git matches reality again.

## Finding "last known good"

- `git log -p -- apps/sample-app/overlays/<env>/kustomization.yaml` — full
  history of every tag that's ever been deployed to that environment.
- ArgoCD UI → app → History and Rollback — shows synced revisions with
  timestamps, useful for correlating "when did this start breaking".
