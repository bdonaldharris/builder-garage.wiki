# Getting Started

This page walks through building the `garage` CLI, then configuring and checking a project. It describes the CLI as it exists today. The [README](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#the-garage-cli) is the authoritative reference for its behavior.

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

`garage --help` describes Builder Garage and lists the available commands: `config`, `help`, `init`, `record`, `skills`, `status`, and `version`. A source build reports:

```text
garage version dev
```

`dev` is expected. A different version is reported only when one is supplied at build time; see the README.

## 3. Initialize a project

Run `garage init` from the root of the project you want to initialize. Replace `/path/to/builder-garage/garage` with the path to the executable you built in step 1. The commands in the rest of this page use the same path.

`garage init` writes one file, `.garage/config.yaml`, which records the project's choices. Some choices have no default and are required: when discovery is needed before implementation, and the people who hold three responsibilities, the Workflow Owner, the change acceptor, and the product-intent acceptor. [Project configuration](https://github.com/bdonaldharris/builder-garage/blob/main/docs/configuration.md) describes every setting.

**In a terminal**, `garage init` asks about each choice in plain language, shows each default, and writes nothing until you confirm a summary:

```sh
cd /path/to/your/project
/path/to/builder-garage/garage init
```

```text
This sets up Builder Garage for this project. Each question shows its
default in brackets; press Enter to accept it. Nothing is written until you
confirm the summary at the end.
```

**In a script, or without a terminal**, give the required choices as flags. For example:

```sh
cd /path/to/your/project
/path/to/builder-garage/garage init --discovery implementer-judgment \
  --workflow-owner "lead maintainer" --change-acceptor maintainer \
  --product-intent-acceptor "Workflow Owner"
```

```text
Initialized Builder Garage in /path/to/your/project
  created .garage/config.yaml (schema version 2)
Check it with "garage config validate".
```

Without a terminal, a missing required flag stops `init` before it writes anything; see [Troubleshooting](Troubleshooting#required-configuration-values-are-missing). `garage init --help` lists every flag and its format. `garage init` doesn't modify any other file in your project.

## 4. Check the configuration

```sh
/path/to/builder-garage/garage config validate
/path/to/builder-garage/garage config show
```

`garage config validate` checks the file and reports every problem it finds. On success, it starts with:

```text
.garage/config.yaml is valid (schema version 2).
```

`garage config show` lists every setting in plain language, with its name and the default that applies where you made no choice.

### Running init again, and changing settings

Running `garage init` again keeps every value you configured. It adds only settings that are missing, and upgrades an older configuration file in place. On a complete configuration it changes nothing:

```text
Builder Garage configuration in /path/to/your/project is up to date
  .garage/config.yaml was not changed
Check it with "garage config validate".
```

`garage init` never changes a value you already configured. To change one, use `garage config set`, `unset`, `add`, or `remove`, or edit the file, through your project's normal review process. For example:

```sh
/path/to/builder-garage/garage config set integration-branch main
```

A change is shown for confirmation before it is written; outside a terminal, add `--yes`. See the README's [Project configuration](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#project-configuration) section.

## What's next

Builder Garage's engineering workflows are used through its [skills](https://github.com/bdonaldharris/builder-garage/tree/main/skills), and the [operating model](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#operating-model) explains how they fit together. `garage skills install` installs them for the agent tools your configuration names; see [Skill installation](https://github.com/bdonaldharris/builder-garage/blob/main/docs/skill-installation.md). The skills read your configuration through `garage config validate`, so an agent needs a `garage` executable on its `PATH`.

To contribute to Builder Garage itself, start with [CONTRIBUTING.md](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md).
