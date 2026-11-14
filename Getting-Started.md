# Getting Started

This page walks through installing the `garage` CLI, then configuring and checking a project. It describes the CLI as it exists today. The [README](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#the-garage-cli) is the authoritative reference for its behavior.

## What you need

- **Git**, to clone the repository.
- **Go 1.27.4**, the version declared in [`go.mod`](https://github.com/bdonaldharris/builder-garage/blob/main/go.mod). You only need Go to build. The installed `garage` executable runs without Go.

There are no published releases or installation packages yet, so `garage` is always built from source.

## 1. Install the CLI

**On macOS and Linux**, clone the repository and run the installer:

```sh
git clone https://github.com/bdonaldharris/builder-garage.git
cd builder-garage
./install.sh
```

```text
Building garage dev with Go 1.27.4
```

The installer builds `garage` and installs it in `~/.local/bin`. To install it somewhere else, add `--install-dir PATH`.

- It never edits your shell startup files or `PATH`. If the install directory isn't on your `PATH`, it says so and shows the line to add.
- It stops, and installs nothing, if Go 1.27.4 isn't available.
- It doesn't install the engineering skills. You install those per project, later.

To upgrade, run `git pull` and then `./install.sh` again. It replaces the installed `garage` in place.

**On Windows**, or to build by hand, run `go build ./cmd/garage` in the clone instead. That produces `garage.exe` in the repository root; put it somewhere on your `PATH`.

The README's [Install from source](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#install-from-source) and [Build by hand](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#build-by-hand) sections are the authoritative instructions.

## 2. Check that it works

```sh
garage --help
garage version
```

`garage --help` describes Builder Garage and lists the available commands: `config`, `help`, `init`, `record`, `skills`, `status`, and `version`. A source build reports:

```text
garage version dev
```

`dev` is expected. A different version is reported only when one is supplied at build time; see the README.

The rest of this page runs `garage` by name. If you didn't put it on your `PATH`, use the full path to the executable instead.

## 3. Initialize a project

Run `garage init` from the root of the project you want to initialize.

`garage init` writes one file, `.garage/config.yaml`, which records the project's choices. Some choices have no default and are required:

- when discovery is needed before implementation;
- who holds three responsibilities: the Workflow Owner, the change acceptor, and the product-intent acceptor.

[Project configuration](https://github.com/bdonaldharris/builder-garage/blob/main/docs/configuration.md) describes every setting.

**In a terminal**, `garage init` asks about each choice in plain language, shows each default, and writes nothing until you confirm a summary:

```sh
cd /path/to/your/project
garage init
```

```text
This sets up Builder Garage for this project. Each question shows its
default in brackets; press Enter to accept it. Nothing is written until you
confirm the summary at the end.
```

**In a script, or without a terminal**, give the required choices as flags. For example:

```sh
cd /path/to/your/project
garage init --discovery implementer-judgment \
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
garage config validate
garage config show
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
garage config set integration-branch main
```

A change is shown for confirmation before it is written; outside a terminal, add `--yes`. See the README's [Project configuration](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#project-configuration) section.

## What's next

Builder Garage's engineering workflows are used through its [skills](https://github.com/bdonaldharris/builder-garage/tree/main/skills), and the [operating model](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#operating-model) explains how they fit together.

`garage skills install` installs the skills for the agent tools your configuration names; see [Skill installation](https://github.com/bdonaldharris/builder-garage/blob/main/docs/skill-installation.md). The skills read your configuration through `garage config validate`, so an agent needs `garage` on its `PATH`. The installer in step 1 puts it there.

### Contributing to Builder Garage itself

Start with [Your first contribution](https://github.com/bdonaldharris/builder-garage/blob/main/docs/first-contribution.md). It walks through one change, from finding a [`good first issue`](https://github.com/bdonaldharris/builder-garage/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) to opening a pull request. [CONTRIBUTING.md](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md) is the authoritative process.
