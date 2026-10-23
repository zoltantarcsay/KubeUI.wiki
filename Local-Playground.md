A local [kind](https://kind.sigs.k8s.io) cluster for trying KubeUI without touching real clusters.
The screenshots in this wiki come from it.

## Cluster and demo pods

```bash
brew install kind && kind create cluster --name kubeui-dev
```

`kind create cluster` switches your kubeconfig's current context to the new cluster. Switch back
with `kubectl config use-context <previous>` if you rely on it in a terminal.

```bash
kubectl --context kind-kubeui-dev create namespace demo
```

```bash
kubectl --context kind-kubeui-dev -n demo run alpine --image=alpine:3.20 --command -- sleep infinity
```

```bash
kubectl --context kind-kubeui-dev -n demo run debian --image=debian:bookworm-slim --command -- sleep infinity
```

`alpine` uses BusyBox tools and `debian` uses GNU coreutils, so between them they cover both kinds
of file browsing and uploads.

## Argo CD and a GitOps repo

```bash
scripts/kind-gitops-demo/setup.sh ~/Projects/kubeui-demo-gitops
```

The script:

- installs Argo CD and a small in-cluster git server (`git daemon`)
- seeds a repo shaped like a typical ApplicationSet-based GitOps repo: a chart, a `defaults/` →
  `clusters/` → `clients/` chain of value files, and an ApplicationSet that generates two
  applications, `demo-ops-app-tst` and `demo-ops-app-prd`, with an env var pinned inline
- clones the repo to the folder you give it

In KubeUI, select `kind-kubeui-dev`, go to **Argo CD → Applications**, and link the clone. Link the
clone, not `scripts/kind-gitops-demo/repo`, which is only the template.

### Git access

The clone's `origin` is the same in-cluster URL Argo CD uses
(`git://gitserver.gitops.svc.cluster.local/gitops.git`), so linking matches without warnings. A git
`insteadOf` rule sends fetch and push through `kubectl port-forward` on port 9418.

- The script starts the port-forward if it isn't already running. Keep it running while you push.
- Re-running the script is safe: it reuses the existing repo and clone, and never re-seeds.
