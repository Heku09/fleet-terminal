<h1 align="center">fleet-terminal</h1>

<p align="center">A fast, keyboard-driven Kubernetes TUI for browsing resources, editing objects, following logs, and shelling into pods without leaving the terminal.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/Heku09/fleet-terminal?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/Heku09/fleet-terminal" alt="Last commit">
  <img src="https://img.shields.io/github/issues/Heku09/fleet-terminal" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/Heku09/fleet-terminal" alt="Top language: Go">
</p>

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Modes](#modes)
- [Impersonation](#impersonation)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

`fleet-terminal` is a Kubernetes terminal user interface written in Go. Its
name is `ku`, short for **KU**bernetes. The tool is built with Bubble Tea and
client-go, and it is designed for people who prefer working from the keyboard.

The interface is inspired by k9s, Lens, and lazygit. It lets you move between
resource types, read and edit objects, follow logs, port-forward Services, and
open a shell in a pod, all in one terminal session.

## What it does

- Browses any Kubernetes resource, including custom resources (CRDs).
- Shows server-rendered tables with the same columns as `kubectl get`.
- Displays raw YAML, config summaries, and logs for selected objects.
- Edits objects in your editor, deletes them, scales them, restarts rollouts, and triggers CronJobs.
- Opens a shell in pods or nodes and port-forwards Services.
- Starts in a read-only mode by default, so accidental changes are blocked until you opt in.

## Features

| Area | Capability |
| --- | --- |
| Launch | Cockpit overview with cluster health, CPU and memory bars (used, requested, free), pod and deployment status, and recent warnings |
| Navigation | Left resource nav, `Tab` to switch panes, status bar with the keys that currently work |
| Resources | Server-rendered tables for any resource, including CRDs |
| Inspection | Config summaries, raw YAML, logs, `kubectl` command preview (`C`) |
| Docs | `O` opens upstream Kubernetes docs for known resources |
| Operations | Edit-in-editor, delete, scale, restart, CronJob trigger, cordon, drain |
| Access | Shell into pods or nodes, Service port-forward |
| Theming | ANSI colors that follow your terminal in light or dark mode, Tokyo Night fallback |
| Sidebar | Customizable menu through an optional config file |
| Plugins | Bind keys to external commands with the selected row's context |
| Session | Remembers your last context and namespace |

## Quick start / Installation

The upstream project provides an installer script, `install.sh`, which is
tracked in this repository. Building from source requires **Go 1.26.3 or newer**.
Running `ku` requires a reachable Kubernetes cluster.

Clone the repository and install from the working tree:

```bash
git clone https://github.com/Heku09/fleet-terminal.git
cd fleet-terminal
make install   # builds and installs to ~/.local/bin, /usr/local/bin, or your last $PATH dir
```

Or build a binary in the current directory:

```bash
go build -o ku .
./ku
```

Or run the installer script from the clone:

```bash
sh install.sh
```

## Usage

Start `ku` with the current context and the namespace you last used:

```bash
ku                       # current context, remembered namespace
ku -n kube-system        # start in a namespace
ku --resource deploy     # start on a resource type
ku --theme tokyonight    # switch theme
ku --edit                # start in edit mode (default is read-only)
ku --dev                 # developer view, app resources only
ku --as system:admin     # act as another identity
ku upgrade               # replace the current binary with the latest release
```

Press `?` for help, `Ctrl+K` for the command palette, and `Shift+E` to toggle
edit mode.

## Modes

`ku` starts in **read-only** mode. In this mode the following actions are
disabled: edit, delete, rollout restart, scale, CronJob trigger, cordon, drain,
shell into pods or nodes, and Service port-forward. Reading, describing, YAML,
logs, and the `kubectl` command preview still work.

To make changes, press `Shift+E`, or open the command palette (`Ctrl+K`), choose
"Enter edit mode", and confirm the prompt. The header chip changes from a green
`● READ-ONLY` to a red `● EDIT`. Press `Shift+E` again, or choose "Return to
read-only", to switch back. Pass `--edit` to start in edit mode.

The `--dev` flag switches to a developer view. It hides cluster admin resources
(nodes, persistent volumes, storage classes, namespaces, events), disables node
operations, and turns off CRD discovery. It can be combined with edit mode.

```bash
ku                       # read-only, full nav
ku --edit                # edit mode, full nav
ku --dev                 # read-only, developer view
ku --dev --edit          # edit mode, developer view
```

Disabled keys are removed from the footer hints and the command palette, and
`?` summarizes the active mode.

## Impersonation

`--as`, `--as-group`, and `--as-uid` work like their kubectl counterparts. Every
call in the session acts as the identity you specify, which is useful for
reaching objects your own kubeconfig user cannot access.

```bash
ku --edit --as system:admin
ku --edit --as system:admin --as-group system:masters
```

`--as-group` is repeatable. Groups and a UID require a user, so `--as-group` on
its own is rejected before the session starts.

The header shows an `as` chip while impersonation is active. Impersonation is
per invocation and is never written to `state.json`. It does not relax the
read-only default, so writes still require `--edit` or `Shift+E`.

## Configuration

`ku` reads an optional config file at `~/.config/ku/config.yaml`. It is used for
sidebar customization and plugin shortcuts. Session state is stored in
`~/.config/ku/state.json`.

```bash
ku config init     # write ~/.config/ku/config.yaml with the defaults
ku config path     # print the config file location
```

### Adding CRDs to the sidebar

The sidebar lists common built-in resources by default. CRDs appear only after
you add them to the `sidebar:` list. The `resource` field accepts a plural,
singular, kind, short name, or group-qualified key. The group-qualified form
(`<plural>.<group>`) avoids ambiguity.

```yaml
sidebar:
  - section: CRDs
    items:
      - { label: ScaledObjects, resource: scaledobjects.keda.sh }
      - { label: Certificates, resource: certificates.cert-manager.io }
      - { label: HPAs, resource: horizontalpodautoscalers }
```

Restart `ku` to apply the change. Resources your cluster does not expose are
dropped, and empty sections are hidden.

### Plugins

A plugin binds a key to an external command. The selected row is available as
`$NAMESPACE`, `$NAME`, `$RESOURCE`, `$CONTEXT`, and `$CLUSTER`. These variables
are expanded in `args` and exported to the command's environment.

```yaml
plugins:
  - key: ctrl+o
    desc: open dashboard
    scopes: [pods, deployments]
    command: open
    args: ["https://dashboard.example.com/$CLUSTER/$NAMESPACE/$RESOURCE/$NAME"]
    background: true
```

Without `background: true`, the command runs in the embedded terminal. Plugins
appear in the footer, the palette, and `?` for the resources they are scoped to.

For the full reference, see [docs/configuration.md](docs/configuration.md).

## Project structure

```text
.
├── main.go                 # entry point and CLI flags
├── main_test.go
├── install.sh              # installer script
├── Makefile                # includes the install target
├── go.mod / go.sum
├── internal/
│   ├── k8s/                # Kubernetes access: clients, tables, logs, exec,
│   │                       #   port-forward, nodes, metrics, CRDs, impersonation
│   ├── ui/                 # Bubble Tea views, keys, themes, sidebar, plugins
│   └── upgrade/            # self-update and checksum verification
├── docs/
│   ├── README.md           # documentation index
│   ├── getting-started.md
│   ├── configuration.md
│   ├── keybindings.md
│   └── features.md
├── .github/workflows/
│   └── release.yml         # release workflow
├── AGENTS.md
└── CLAUDE.md
```

<details>
<summary>Documentation links</summary>

- [Documentation index](docs/README.md)
- [Getting started](docs/getting-started.md)
- [Configuration](docs/configuration.md)
- [Keybindings](docs/keybindings.md)
- [Features](docs/features.md)

</details>

## Development

Build and test from the repository root:

```bash
go build -o ku .
go test ./...
```

Install the binary with the Makefile:

```bash
make install
```

The `internal/k8s` package contains the Kubernetes access layer, and
`internal/ui` contains the terminal interface. Each has accompanying `_test.go`
files. Contributors and AI coding agents should also read `AGENTS.md` and
`CLAUDE.md` before making changes.

## Contributing

Contributions are welcome. A typical workflow looks like this:

```bash
git checkout -b my-change
go test ./...
gofmt -l .
git commit -am "Describe your change"
git push origin my-change
```

Then open a pull request against `Heku09/fleet-terminal` on GitHub. Keep changes
focused, and include tests for new behavior in the relevant `_test.go` file.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the
full text.

## Provenance and credits

This project is based on [ku](https://github.com/bjarneo/ku) by bjarneo, a
fast, keyboard-driven Kubernetes TUI written in Go. All credit for the original
design and implementation goes to its author and contributors.

This repository is maintained by Heku09. Its git history has been re-authored
to this owner, so commits here do not reflect the original authorship history
of the upstream project.
