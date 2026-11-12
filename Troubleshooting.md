# Troubleshooting

This page covers messages you may see when building or running the `garage` CLI. Each entry describes behavior of the current CLI. Where an entry says to run `garage`, use the path to your executable, as in [Getting Started](Getting-Started#3-initialize-a-project).

If your problem isn't listed, [open an issue](https://github.com/bdonaldharris/builder-garage/issues/new/choose). Report security problems privately as described in [SECURITY.md](https://github.com/bdonaldharris/builder-garage/blob/main/SECURITY.md), not in an issue.

## Configuration already exists

```text
Error: configuration already exists: /path/to/your/project/.garage/config.yaml was left unchanged (use --force to overwrite it)
```

**Why:** The project already has a `.garage/config.yaml`. `garage init` never replaces an existing configuration on its own, and the command exits with a non-zero status.

**What to do:** Nothing, if the project is already initialized. The existing file is unchanged. To replace it deliberately, run `garage init --force`. That overwrites only `.garage/config.yaml`.

## Unknown command

```text
Error: unknown command "completion" for "garage"
Run 'garage --help' for usage.
```

**Why:** `garage` has only three commands: `help`, `init`, and `version`. A command that isn't listed by `garage --help` hasn't been implemented. This includes the shell-completion command that many CLIs provide. Builder Garage deliberately disables it ([ADR 0001](https://github.com/bdonaldharris/builder-garage/blob/main/docs/adr/0001-go-cobra-cli-foundation.md)).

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
