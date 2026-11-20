# Getting Started

This page walks through installing the `garage` CLI, then configuring and checking a project. It describes the CLI as it exists today. The [README](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#the-garage-cli) is the authoritative reference for its behavior.

## What you need

- Choose an installation method below. Installing with npm needs **Node.js 20 or later**. The verified release installer on macOS and Linux needs `curl`, `tar`, and **cosign v3 or later**. Building from source needs Git and **Go 1.27.4**, the version declared in [`go.mod`](https://github.com/bdonaldharris/builder-garage/blob/main/go.mod).
- The installed `garage` executable runs without Go or Node.js.

## 1. Install the CLI

### Install a published release

**On macOS and Linux**, npm is one way to install the release:

```sh
npm install -g @buildergarage/garage
garage version
```

Use the full package name, `@buildergarage/garage`; the unscoped npm package `garage` is unrelated. On Linux, you can also use the `.deb` or `.rpm` packages, or the Homebrew cask. The README's [release installation instructions](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#install-a-release) cover these options and the verified installer for macOS and Linux.

**On Windows**, download and verify a release as described in [Verifying a release](https://github.com/bdonaldharris/builder-garage/blob/main/docs/release-verification.md#windows-powershell). Windows executables are not yet Authenticode-signed, and there is no native installer or npm package yet.

### Build from source

On macOS and Linux, clone the repository and run the installer:

```sh
git clone https://github.com/bdonaldharris/builder-garage.git
cd builder-garage
./install.sh
garage version
```

This builds with Go and installs `garage` in `~/.local/bin`; use `--install-dir PATH` to choose another location. It never edits shell startup files or `PATH`, and reports how to add the install directory if needed. Re-run `./install.sh` after `git pull` to upgrade. It doesn't install the engineering skills; install those per project, later.

On Windows, or to build by hand, run `go build ./cmd/garage` in the clone. This produces `garage.exe` in the repository root; put it somewhere on your `PATH`.

The README's [install from source](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#install-from-source) and [build by hand](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#build-by-hand) sections are the authoritative instructions.

## 2. Check that it works

```sh
garage --help
garage version
```

`garage --help` describes Builder Garage and lists the available commands, including `config`, `history`, `init`, `record`, `skills`, `status`, `update`, and `version`. An installed release reports its release version. A plain `go build` without version information reports:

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
