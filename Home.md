KubeUI is a native macOS app for working with Kubernetes clusters.

- It browses resources k9s-style.
- It has a Finder-style file browser for pods, with drag & drop.
- It layers Argo CD and your GitOps repo on top, so a config change goes from edit to running
  pods in one window.

![An Argo CD application mid-rollout: pushed commit, synced by Argo CD, new pods replacing old ones](images/argo-rollout.png)

## Pages

- **[[Features]]:** the cluster browser, inspector, and the bottom panel with files, logs, shells
  and YAML.
- **[[Argo CD and GitOps|Argo-CD-and-GitOps]]:** editing an application's Helm values in your clone,
  committing, and following the rollout.
- **[[Local Playground|Local-Playground]]:** a kind cluster with Argo CD and a GitOps repo to try
  everything safely.
- **[[Development]]:** building, testing, project layout and debug hooks.
- **[[Design]]:** how KubeUI talks to the cluster, and why.

## Quick start

1. Install `kubectl`, macOS 15+ and Xcode 26+.
2. Open `KubeUI.xcodeproj` and press ⌘R.

KubeUI uses your kubeconfig as-is and never changes its current context. Each window picks its own
context in the toolbar.
