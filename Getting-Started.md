# Getting Started

This page walks through building the `garage` CLI and initializing a project. It describes the CLI as it exists today. The [README](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#the-garage-cli) is the authoritative reference for its behavior.

## What you need

- **Git**, to clone the repository.
- **Go 1.27.4**, the version declared in [`go.mod`](https://github.com/bdonaldharris/builder-garage/blob/main/go.mod). You only need Go to build. The compiled `garage` executable runs without Go installed.

There are no published releases or installation packages yet, so building from source is currently the only way to get `garage`.

## 1. Build the CLI

```sh
git clone https://github.com/bdonaldharris/builder-garage.git
cd builder-garage
go build ./cmd/garage
```

This produces a `garage` executable in the repository root (`garage.exe` on Windows). The README also describes [`make` targets and cross-compilation](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#build-from-source).

## 2. Check that it works

```sh
./garage --help
./garage version
```

`garage --help` describes Builder Garage and lists the available commands: `help`, `init`, and `version`. A source build reports:

```text
garage version dev
```

`dev` is expected. A different version is reported only when one is supplied at build time; see the README.

## 3. Initialize a project

Run `garage init` from the root of the project you want to initialize. Replace `/path/to/builder-garage/garage` with the path to the executable you built in step 1. The commands in the rest of this page use the same path.

```sh
cd /path/to/your/project
/path/to/builder-garage/garage init
```

```text
Initialized Builder Garage in /path/to/your/project
  created .garage/config.yaml (schema version 1)
```

This creates one file, `.garage/config.yaml`:

```yaml
# Builder Garage project configuration.
# Created by "garage init". schema_version identifies the layout of this file.
schema_version: 1
```

`schema_version` is the only setting today. `garage init` doesn't modify any other file in your project.

### Running it again

`garage init` won't replace an existing configuration. If you run it a second time, it stops with an error and leaves the file unchanged. See [Troubleshooting](Troubleshooting#configuration-already-exists).

To overwrite the configuration deliberately, use `--force`:

```sh
/path/to/builder-garage/garage init --force
```

```text
Initialized Builder Garage in /path/to/your/project
  overwrote .garage/config.yaml (schema version 1)
```

`--force` replaces only `.garage/config.yaml`. Other files in `.garage/` and in your project are left alone.

## What's next

Initialization is as far as the CLI goes today. Builder Garage's engineering workflows are used through its [skills](https://github.com/bdonaldharris/builder-garage/tree/main/skills), and the [operating model](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#operating-model) explains how they fit together.

To contribute to Builder Garage itself, start with [CONTRIBUTING.md](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md).
