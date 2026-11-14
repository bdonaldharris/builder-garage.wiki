# Troubleshooting

This page covers messages you may see when building or running the `garage` CLI. Each entry describes behavior of the current CLI. Where an entry says to run `garage`, use the path to your executable, as in [Getting Started](Getting-Started#3-initialize-a-project).

If your problem isn't listed, [open an issue](https://github.com/bdonaldharris/builder-garage/issues/new/choose). Report security problems privately as described in [SECURITY.md](https://github.com/bdonaldharris/builder-garage/blob/main/SECURITY.md), not in an issue.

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

**Why:** The command needs the project's configuration, and the current directory has no `.garage/config.yaml`.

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

Either is followed, at the end of the report, by:

```text
Error: GitHub was not consulted
```

**Why:** `garage status` reads workflow state from GitHub through the [`gh`](https://cli.github.com/) command, which must be installed and authenticated. Without it, `garage status` reports no workflow state at all, because GitHub records are the only authority for it.

**What to do:** Install `gh`, or run `gh auth login`, then run `garage status` again.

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

**Why:** This is expected for a source build. A different version is reported only when one is supplied at build time.

**What to do:** Nothing. To supply a version, see the README's [build instructions](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#build-from-source).

## `go` is not found, or the build reports a Go version problem

**Why:** Building requires a Go toolchain at the version declared in [`go.mod`](https://github.com/bdonaldharris/builder-garage/blob/main/go.mod), currently Go 1.27.4.

**What to do:** Install that version of Go and build again. There are no prebuilt releases yet. Once built, the `garage` executable runs without Go.
