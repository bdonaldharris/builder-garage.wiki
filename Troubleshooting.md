# Troubleshooting

This page covers messages you may see when installing, building, or running the `garage` CLI. Each entry describes behavior of the current CLI. Entries run `garage` by name. If it isn't on your `PATH`, use the path to your executable; see [Getting Started](Getting-Started#2-check-that-it-works).

If your problem isn't listed, [open an issue](https://github.com/bdonaldharris/builder-garage/issues/new/choose). Report security problems privately as described in [SECURITY.md](https://github.com/bdonaldharris/builder-garage/blob/main/SECURITY.md), not in an issue.

## `install.sh` says the install directory is not on your PATH

```text
/home/you/.local/bin is not on your PATH. To run garage by name, add it to PATH in
your shell startup file, for example:
```

**Why:** The installer put `garage` in its install directory, by default `~/.local/bin`, but your shell doesn't search that directory. The installer never edits `PATH` or your shell startup files itself.

**What to do:** Add the line the installer prints to your shell startup file, then open a new terminal. Or run `garage` by its full path. The installation itself succeeded.

## `install.sh` says Go is required

```text
install.sh: Go 1.27.4 or later is required, and no go command is on PATH. Install Go 1.27.4, then run install.sh again.
```

**Why:** You ran `install.sh` in source-build mode. It builds `garage` with the Go version declared in [`go.mod`](https://github.com/bdonaldharris/builder-garage/blob/main/go.mod). It found no `go` command, or one with an older version. It never downloads a Go toolchain, and it installed nothing.

**What to do:** Install the Go version it names, make sure `go` is on your `PATH`, then run `./install.sh` again. If you want a published release instead, use the README's [verified release installation instructions](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#install-a-release); release mode does not need Go.

## `install.sh` says cosign is required

```text
install.sh: cosign v3 or later is required to verify the release's signature, and it is not on PATH. Install it (https://docs.sigstore.dev/cosign/system_config/installation/), or build from source with ./install.sh from a checkout. Nothing was installed.
```

**Why:** You ran `install.sh` to install a published release. Before it installs anything, it verifies the release's signature with [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) v3 or later, and it found no `cosign` command. An older cosign is reported in a similar message that names the version it found.

**What to do:** Install cosign v3 or later, then run the installer again. Or install another way: npm and Homebrew don't need cosign; see [Getting Started](Getting-Started#1-install-the-cli).

## Required configuration values are missing

```text
Error: required configuration values are missing: supply --discovery, --workflow-owner, --change-acceptor, --product-intent-acceptor, or run "garage init" in an interactive terminal; nothing was written
```

**Why:** `garage init` ran without a terminal and without every required choice. It needs to know when discovery is needed and who holds three responsibilities, and those have no default. The message lists only the flags that are still missing. Nothing was written.

**What to do:** Run `garage init` in a terminal, which asks for each choice, or supply the listed flags. See [Getting Started](Getting-Started#3-initialize-a-project).

## Settings are already configured with different values

```text
Error: /path/to/your/project/.garage/config.yaml was not changed: these settings are already configured with different values: project.discovery; change configured values through the project's normal review process, not with init
```

**Why:** A flag given to `garage init` conflicts with a value the configuration already holds. `garage init` adds missing settings, but never changes a configured one.

**What to do:** To change a configured value, use `garage config set` (or `unset`, `add`, or `remove`), or edit the file, through your project's normal review process. See [Getting Started](Getting-Started#running-init-again-and-changing-settings).

## No configuration

```text
Error: no configuration at /path/to/your/project/.garage/config.yaml: run "garage init" to create one
```

**Why:** The command needs the project's configuration, and the current directory has no `.garage/config.yaml`. `garage web` reports the same problem after `cannot start local interface:`.

**What to do:** Run the command from the project's root directory, or run `garage init` there to create the configuration.

## The configuration is invalid

```text
Error: /path/to/your/project/.garage/config.yaml: invalid configuration:
  - project.integration_branch (E1): "a..b" is not a valid branch name
```

**Why:** `garage config validate` found problems in `.garage/config.yaml`. It lists every problem it finds; the one above is an example. An invalid configuration is never changed by `garage init` or by the `garage config` commands, which stop with a message such as `was not changed: invalid configuration` or `was not changed: it is not a valid configuration`.

**What to do:** Correct each listed problem in the file, then run `garage config validate` again. [Project configuration](https://github.com/bdonaldharris/builder-garage/blob/main/docs/configuration.md) describes each setting and its allowed values.

## The configuration changed while `garage init` was running

```text
Error: the configuration changed while garage init was running; /path/to/your/project/.garage/config.yaml was not changed by init: run "garage init" again to upgrade its current content
```

**Why:** The file changed after `garage init` read it, for example while it waited for your answer. To avoid overwriting that change, `garage init` stopped without writing.

**What to do:** Run `garage init` again. It reads the file's current content.

## A configuration change needs confirmation

```text
Error: the change was not confirmed: .garage/config.yaml was not changed; this change needs confirmation:

  integration-branch: staging (default) -> main

Run the command in an interactive terminal to confirm it, or add --yes
```

**Why:** `garage config set`, `unset`, `add`, and `remove` write a change only after it is confirmed. Without a terminal, there is no one to ask, so nothing was written.

**What to do:** Run the command in a terminal and confirm the change shown, or add `--yes` if you have already checked it.

## `garage status`: GitHub was not consulted

```text
GITHUB WAS NOT CONSULTED: the gh command is not installed.
```

or:

```text
GITHUB WAS NOT CONSULTED: gh is not authenticated; run "gh auth login".
```

or:

```text
GITHUB WAS NOT CONSULTED: the repository has no origin remote.
```

or:

```text
GITHUB WAS NOT CONSULTED: not a supported integrated forge: the origin host gitlab.com is not github.com or the GitHub Enterprise Server host named by GH_HOST.
```

Any of these is followed, at the end of the report, by:

```text
Error: GitHub was not consulted
```

**Why:** `garage status` reads workflow state from GitHub through the [`gh`](https://cli.github.com/) command, which must be installed and authenticated. It finds the GitHub repository from the checkout's `origin` remote, which must be on `github.com`, or on the GitHub Enterprise Server host that `gh`'s `GH_HOST` environment variable names. Any other host is refused before `gh` runs. Without all of these, `garage status` reports no workflow state at all, because GitHub records are the only authority for it.

**What to do:** Install `gh`, run `gh auth login`, or run the command in a clone whose `origin` is the GitHub repository. For GitHub Enterprise Server, set `GH_HOST` to its host. Then run `garage status` again. A project on another forge can't use `garage status`; see [Operating environments](https://github.com/bdonaldharris/builder-garage/blob/main/docs/operating-environments.md).

## The project configuration declares no skill targets

```text
Error: the project configuration declares no skill targets; add them with "garage init --skill-target HARNESS@VERSION@YYYY-MM-DD"
```

**Why:** `garage skills install` and `garage skills verify` act only on the agent tools the configuration names, and it names none. A new configuration starts that way.

**What to do:** Add one, for example `garage config add skill-target claude-code`, then run the command again. See [Getting Started](Getting-Started#install-the-skills-for-your-agent-tools).

## Installed skills are not all current

```text
Error: installed skills are not all current: 8 problem(s) found
```

**Why:** `garage skills verify` found skills that are not installed, or that differ from the ones this `garage` carries. The report above the error lists each skill and its state, such as `Stale` or `Not installed`. The number varies. Nothing was changed; `verify` is read-only.

**What to do:** Run `garage skills install`. It refuses, without writing anything, to replace a copy you modified or one it didn't install; its report says which. [Skill installation](https://github.com/bdonaldharris/builder-garage/blob/main/docs/skill-installation.md#status) explains each state.

## `garage web` cannot bind its port

```text
Error: cannot bind 127.0.0.1:8080: listen tcp4 127.0.0.1:8080: bind: address already in use
```

**Why:** The port given with `--port` is already in use, perhaps by another `garage web`. Each instance serves one project on one port. The wording after the port comes from your operating system and may differ.

**What to do:** Choose another port, or leave out `--port` to let the operating system pick a free one.

## Unknown command

```text
Error: unknown command "completion" for "garage"
Run 'garage --help' for usage.
```

**Why:** A command that isn't listed by `garage --help` hasn't been implemented. This includes the shell-completion command that many CLIs provide. Builder Garage deliberately disables it ([ADR 0001](https://github.com/bdonaldharris/builder-garage/blob/main/docs/adr/0001-go-cobra-cli-foundation.md)).

**What to do:** Run `garage --help` to see the available commands.

## The version shows `dev`

```text
garage version dev
```

**Why:** This is expected for a plain `go build` with no version information. `install.sh` and `make build` derive the version from Git tags when built from a checkout.

**What to do:** Nothing. To supply a version, set `VERSION` when you run `install.sh` or `make build`; see the README's [build instructions](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#build-from-source).

## `go` is not found, or the build reports a Go version problem

**Why:** Building from source requires a Go toolchain at the version declared in [`go.mod`](https://github.com/bdonaldharris/builder-garage/blob/main/go.mod), currently Go 1.27.4.

**What to do:** Install that version of Go and build again. Published releases are also available: on macOS and Linux, use the [verified release installer](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#install-a-release), npm, or Homebrew; on Windows, [download and verify a release](https://github.com/bdonaldharris/builder-garage/blob/main/docs/release-verification.md#windows-powershell). If the message came from `install.sh`, see [`install.sh` says Go is required](#installsh-says-go-is-required).
