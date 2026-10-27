## Cluster browser

- Pick a context and namespace in the toolbar and a resource kind in the sidebar.
  - Kinds: pods, deployments, stateful sets, daemon sets, replica sets, jobs, cron jobs, services,
    ingresses, config maps, secrets, volume claims, nodes, namespaces and events.
  - Lists update live through `kubectl` watches.
- Right-click a row for Browse Files, Show Logs, Open Shell, Open Shell in Terminal, Show YAML,
  Describe, Scale, Restart, Copy Name and Delete. Destructive actions confirm and name the context.
- The Resource menu has shortcuts for the selected row: Show YAML (⌘Y), Describe (⌘D), and for pods
  Browse Files (⌘B), Show Logs (⌘L), Open Shell (⌘T) and Open Shell in Terminal (⇧⌘T).
- Double-click a row to show its YAML, or an Argo CD application to open it.
- Search filters by name. ⌘R reloads, and ⌘N opens another window with its own context.

### Inspector

⌥⌘I shows the inspector, which follows the selection. For pods, each container (init containers
and native sidecars included) shows:

- **Image:** the full reference, registry (Amazon ECR account and region spelled out), repository
  and tag, with a warning on `latest`.
- **Running digest:** taken from the container status, so you know exactly which build is deployed.
- **Runtime:** pull policy, start time, restarts and last exit reason.

Right-click the image or digest to copy it, or to open the image on Docker Hub, GHCR or Quay.

## Bottom panel

Logs, files, YAML, describe output and shells open as tabs in a panel under the list, like Xcode's
debug area. ⇧⌘Y shows or hides it, and you drag its top edge to resize it. Tabs keep running in the
background, so logs keep streaming and transfers keep going while you look at something else.

To see up to three tabs side by side, right-click a tab and choose Split Right. Each split has its own
tabs; Move to Left Split and Move to Right Split move a tab between them, and closing a split's last
tab closes the split. New tabs open in the split you last clicked a tab in.

### Files

![Pod files with Finder-style expandable folders](images/files.png)

Finder's list view for a container's filesystem.

- **Navigating:** folders expand in place: click the triangle or double-click the folder.
  - ⌘↓ makes the selected folder the root; ⌘↑ goes to the enclosing folder.
  - ⌘[ / ⌘] go back and forward, and ⇧⌘G goes to a path.
- **Upload:** drag files or folders from Finder onto the list to upload into the root, or onto a
  folder row to upload into that folder. Progress shows above the path bar, and you can cancel.
- **Download:** drag items out to Finder, or double-click a file to open it locally.
- **Edit:** ⇧⌘N makes a folder, ⌘⌫ deletes, and right-click to rename or copy a path.
- **Containers:** pods with several containers, native sidecars included, have a container picker.

It works the same way `kubectl cp` does, so the container needs `sh` and `tar`. Plain files can
still be uploaded without `tar`. Distroless images aren't supported yet.

### Logs

![Spring Boot-style logs with highlighting and the console bar](images/logs.png)

- Streaming `kubectl logs`, with highlighting for timestamps, levels, threads, loggers, `key=value`
  pairs, exceptions and stack traces.
- The console-style bar at the bottom has:
  - a filter field
  - container and line-count pickers
  - Follow, Previous (the crashed instance), Wrap and Clear (⌘K)

### Shell

Open Shell runs `kubectl exec -it` in a terminal tab, using bash when the image has it and sh
otherwise.

- Sessions survive tab switches; Reconnect starts a new one.
- The terminal follows the light or dark appearance.
- Open Shell in Terminal uses Terminal.app instead.

### YAML and Describe

Syntax-highlighted and read-only, with the standard find bar (⌘F).
