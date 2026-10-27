Managing an Argo CD app usually means three interfaces: the cluster, Argo CD's UI, and the GitOps
repo. KubeUI layers them as one pipeline per application:

**Source** (your clone) → **Argo CD** (sync) → **Cluster** (health, pods)

Each stage lights up as a change moves from an edit to running pods.

![An application mid-rollout](images/argo-rollout.png)

## Changing a value, end to end

1. **Find the application** under **Argo CD → Applications** in the sidebar and double-click it.
   This section appears when the cluster serves Argo CD's API.
2. **Link your clone** of the GitOps repo, once per repo URL. Use the banner above Applications or
   the app's Source card. KubeUI checks that the clone's origin is the app's repo.
3. **Edit the value** under **Values**: search for the key, click its value, type the new one and
   press Return. The diff opens in the bottom panel, and you stay in Values for the next edit.
4. **Commit & Push** from **Changes**. KubeUI pushes to the branch Argo CD tracks and asks Argo CD to
   refresh, so you don't wait for its next poll.
5. **Watch the rollout:** the Argo CD card shows the sync of your commit, and the Cluster card shows
   new pods replacing old ones. **Resources** marks the new pods; right-click one for its logs,
   files or a shell, or double-click it for its YAML.

## Values

![Values merged across Helm layers, with the tenant file open in the editor](images/argo-values.png)

Values shows the app's Helm values merged the way Helm merges them, whatever the chart's structure.
Maps merge key by key; scalars and lists from later layers replace earlier ones. The layers, in
order of precedence, are:

1. The chart's own `values.yaml`.
2. Each `helm.valueFiles` entry of the live Application, in order. Argo CD has already rendered
   them, so an ApplicationSet's templated paths resolve to real files, for example
   `$values/clients/acme/prd/eu-west-1/billing-app.yaml`.
3. Inline `helm.values` from the Application, usually rendered by its ApplicationSet. These win
   over every file, so they're shown locked.

Every key shows the layer that sets it and how many layers it overrides. Search finds any key or
value. The tree keeps its expanded keys, search and selection when you switch to Changes or
Resources and back.

### Editing

- **Change a value** by typing into its Value cell: click the selected row's value, double-click
  the row, or press the pencil. Return or clicking away saves; Escape restores the old value.
- **Add a key** with **+**, under the selected map or next to the selected key.
- **Remove a key** with **−**. It's removed from the layer that sets it, so a value from an earlier
  layer takes effect again.
- **Edit in Layer…** (right-click) opens a sheet for writing the value to a different file.

### Where an edit goes

- If the key already comes from a tenant- or cluster-specific file, that file is edited in place.
- If it comes from a shared layer (the chart, or the first values file such as `defaults/`), the
  edit becomes an override in the most specific file, so other tenants aren't affected.
- **Edit in Layer…** lets you pick another file, and warns when a file is shared or when a later
  layer would shadow the edit.
- Values are written as YAML: `3` and `true` stay a number and a boolean, and a value that was
  quoted stays quoted.
- Only the changed lines are rewritten, keeping comments, ordering and indentation, so the diff is
  a single line.

For lists, multi-line values or restructuring, double-click a layer to edit the whole file in the
bottom panel, with YAML highlighting.

## Changes

![A pending change with its one-line diff](images/argo-changes.png)

- Your first edit opens the diff in the bottom panel; ⇧⌘Y shows or hides it while you keep editing,
  and the **±** button in the Values bar brings it back.
- **Changes** shows the diff and suggests a commit message from the keys you changed.
- **Commit & Push** commits the changed files and pushes the current branch. A warning appears if
  you're not on the branch Argo CD tracks, or if you're behind and should pull first.
- **Push as PR…** commits to a new branch, pushes it, opens GitHub's pull request page and switches
  back. Rollout tracking then waits until a new revision reaches Argo CD.
- **Pull** (fast-forward only), **Fetch** and **Discard** are in the bar above the file list.

## How it talks to Argo CD

Everything goes through the `Application` custom resource with your existing cluster access, so no
Argo CD login is needed.

- **Status** comes from `.status`.
- **Refresh** sets the `argocd.argoproj.io/refresh` annotation.
- **Sync** patches `.operation`, the same way the Argo CD UI's Sync button does.
- **Health:** Argo CD 3.x no longer stores per-resource health in the Application, so KubeUI watches
  workloads and pods directly.

Git commands run with your own `git`, credentials and SSH setup, in your clone.

## Limitations

- Applications must live in the cluster you're connected to. Setups where they live on a separate
  control plane (for example a hosted Argo CD) need that context selected.
- List items aren't shown individually in the values tree; edit them in the file.
- Values pinned inline by an ApplicationSet have to be changed in the ApplicationSet itself.
