## Requirements

- macOS 15 or later, Xcode 26 or later, and `kubectl`.
- The only third-party dependency is [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) (MIT)
  for the shell panel. It's pinned to 1.11.x because later releases need Xcode's separately
  downloaded Metal Toolchain.

## Build and run

Open `KubeUI.xcodeproj` and press ⌘R, or:

```bash
xcodebuild -project KubeUI.xcodeproj -scheme KubeUI -derivedDataPath build/DerivedData build
```

```bash
open build/DerivedData/Build/Products/Debug/KubeUI.app
```

The app isn't sandboxed, because it runs `kubectl` and reads `~/.kube`. It runs `kubectl` with your
login shell's environment, so exec auth plugins such as `aws` work as they do in Terminal.

## Tests

```bash
cd KubeKit && swift test
```

Unit tests cover:

- JSON streaming, resource columns and pod status
- tar writing, checked against the system `tar`
- the YAML editor and Helm value merging
- git operations, against a temporary repo
- image references and kubectl argument building

Integration tests run only when you point them at a cluster and a pod with `sh` and `tar`:

```bash
cd KubeKit && KUBEUI_TEST_CONTEXT=kind-kubeui-dev KUBEUI_TEST_POD=demo/alpine swift test
```

They cover pod file upload, list and download, and watches. See [[Local Playground|Local-Playground]]
for the cluster.

## Project layout

| Path | What |
|---|---|
| `KubeKit/` | Swift package, no UI. Holds the kubectl runner and watches, resource columns, pod file operations and tar writer, Argo CD models, Helm value layers, the YAML editor and git. Tests are here too. |
| `KubeUI/` | The app: SwiftUI, with AppKit for the file outline and text views. Sub-folders: `Cluster`, `Files`, `Logs`, `Shell`, `Argo`, `Panels`, `Support`. |
| `KubeUI.xcodeproj` | Xcode project. The `KubeUI/` folder is synchronized, so new files are picked up automatically. |
| `scripts/kind-gitops-demo/` | The Argo CD + GitOps playground. |
| `scripts/make-icon.swift` | Draws the app icon into `KubeUI/Assets.xcassets`. |

## Debug hooks

Debug builds read these environment variables. They're used for scripted UI checks and for taking
this wiki's screenshots, since a window can snapshot itself without screen-recording permission.

- `KUBEUI_SNAPSHOT_DIR=<dir>` writes a PNG and a view-tree dump of every window every 2 seconds.
  Glass areas (sidebar, inspector) come out blank.
- `KUBEUI_OPEN=<kind>:<namespace>/<name>,…` opens panel tabs at launch. The kinds are `files`, `logs`
  and `shell` (for a pod) and `app` (for an Argo CD application).
- `KUBEUI_EXPAND=/etc,/usr` expands those folders in the last opened Files tab.
- `KUBEUI_SHELL_INPUT=<text>` is typed into an opened shell (`\n` for Return).
- For an opened application:
  - `KUBEUI_VALUE_SET=a.b.KEY=VALUE` edits its values, and `KUBEUI_PUSH=1` then commits and pushes.
  - `KUBEUI_APP_SECTION=Values|Changes|Resources` picks the section shown first.
  - `KUBEUI_OPEN_LAYER=<n>` opens value layer n in the editor.
  - `KUBEUI_VALUES_SEARCH=<text>` pre-fills the Values search.
- `KUBEUI_INSPECT=<namespace>/<pod>` selects that pod with the inspector open.

To point a run at the playground only, launch the binary with a kind-only kubeconfig, for example
`KUBECONFIG=<(kind get kubeconfig --name kubeui-dev)`, plus
`-ApplePersistenceIgnoreState YES` so no earlier windows are restored.
