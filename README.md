# GitOps on Kubernetes with Argo CD + Kustomize

Configuration-management exercise that introduces a **GitOps** workflow: Argo CD watches this repository and continuously reconciles the cluster state against the manifests defined here. Multiple environments (`dev` / `prod`) are managed through **Kustomize** overlays.

Part of the **IKT210 — Cloud Infrastructure** course at the University of Agder.

## Repository layout

```
argocd/                      Argo CD bootstrap (App-of-Apps pattern)
├── application.yaml         Root Argo CD Application
└── argo-kustom/             Kustomize overlay installing Argo CD into the cluster

beetroot/                    Beetroot Go app managed by Argo CD
├── application.yaml         Argo CD Application pointing at this folder
├── beetroot.yaml            Deployment + Service
└── kustomization.yaml

nginx/                       Nginx with dev/prod environment overlays
├── base/                    Shared Deployment + Service + Kustomization
├── dev/                     Dev overlay (custom index.html + patch)
├── prod/                    Prod overlay (custom index.html + patch)
└── nginx-application/       Argo CD Applications (one per env + a shared one)

nginx-beetroot/              Combined demo: Nginx fronting Beetroot
├── application.yaml
├── beetroot-nginx-proxy.yaml
├── nginx.yaml
└── kustomization.yaml
```

## How it works

1. **Bootstrap Argo CD** into the cluster via the `argocd/argo-kustom` overlay.
2. The root `argocd/application.yaml` is an *App-of-Apps* — it points Argo CD at the other folders, so each (`beetroot/`, `nginx/`, `nginx-beetroot/`) becomes its own Argo CD `Application`.
3. Argo CD continuously syncs the cluster to match Git. Any change pushed here is automatically rolled out.

## Install Argo CD

```bash
kubectl apply -k argocd/argo-kustom
```

Wait for the `argocd` namespace pods to be ready, then port-forward the UI:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Login with the default `admin` user; the initial password is in the `argocd-initial-admin-secret` Secret.

## Bootstrap the applications

Apply the root Application — it will create all the others:

```bash
kubectl apply -f argocd/application.yaml
```

## Promoting changes between environments

Edit the overlay for the target environment (e.g. `nginx/dev/patch.yaml` or `nginx/prod/patch.yaml`), commit, and push. Argo CD detects the change and rolls it out.

## Verify

```bash
kubectl get applications -n argocd
kubectl get pods --all-namespaces
```

All Argo CD Applications should report `Synced` and `Healthy`.
