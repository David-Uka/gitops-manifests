# gitops-manifests

GitOps source of truth for Kubernetes workloads, deployed via ArgoCD onto the
cluster provisioned by [`terraform-eks-cluster`](https://github.com/David-Uka/terraform-eks-cluster).

## Layout
```
apps/sample-app/
  base/                # shared Deployment, Service, HPA, NetworkPolicy
  overlays/dev/         # namespace: sample-app-dev,     1 replica
  overlays/staging/      # namespace: sample-app-staging, 2 replicas
  overlays/prod/         # namespace: sample-app-prod,    3 replicas, higher limits

argocd/
  apps/                 # one ArgoCD Application per environment
  app-of-apps.yaml      # bootstraps all Application manifests above
```

## How it flows
1. CI builds/pushes an image tagged `dev` / `staging` / `prod` to GHCR.
2. Overlay's `kustomization.yaml` pins that tag via `images:`.
3. ArgoCD watches this repo; on merge to `main` it auto-syncs dev/staging.
   Prod sync is automated but **not self-pruning** — promote deliberately.

## Bootstrap ArgoCD
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply -f argocd/app-of-apps.yaml
```

## Local preview
```bash
kustomize build apps/sample-app/overlays/dev
```

## CI
`.github/workflows/validate.yml` runs `kustomize build` + `kubeconform`
against every overlay on each PR.
