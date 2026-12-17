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

Use the full package name, `@buildergarage/garage`; the unscoped npm package `garage` is unrelated.

Other ways to install a release on macOS and Linux:

- **The verified release installer**, `install.sh`, which checks the release's signature and checksum before it installs anything. See the README's [release installation instructions](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#install-a-release).
- **Homebrew**, from Builder Garage's tap. Use the full cask name, `bdonaldharris/tap/garage`; homebrew/core has an unrelated formula also called `garage`. See [Homebrew](https://github.com/bdonaldharris/builder-garage/blob/main/docs/release-verification.md#homebrew-macos-and-linux).
- **On Linux, a `.deb` or `.rpm` package.** See [Linux packages](https://github.com/bdonaldharris/builder-garage/blob/main/docs/release-verification.md#linux-packages).
- **On macOS, a signed, notarized `.pkg` installer**, from `v0.5.1`. See [macOS installer packages](https://github.com/bdonaldharris/builder-garage/blob/main/docs/release-verification.md#macos-installer-packages).

Use one installation method at a time, so that only one `garage` is on your `PATH`. When more than one is installed, `PATH` order decides which one runs; see [Troubleshooting](Troubleshooting#garage-version-reports-an-unexpected-version).

**On Windows**, download and verify a release as described in [Verifying a release](https://github.com/bdonaldharris/builder-garage/blob/main/docs/release-verification.md#windows-powershell). Windows executables are not yet Authenticode-signed. There is no Windows installer, and npm does not offer Windows yet.

### Build from source

On macOS and Linux, clone the repository and run the installer:

```sh
git clone https://github.com/bdonaldharris/builder-garage.git
cd builder-garage
./install.sh
garage version
```

This builds with Go and installs `garage` in `~/.local/bin`; use `--install-dir PATH` to choose another location. It never edits shell startup files or `PATH`, and reports how to add the install directory if needed. Re-run `./install.sh` after `git pull` to upgrade. On a first install, if the new `garage` would run instead of one you already installed another way, such as with Homebrew or npm, it stops and installs nothing; see [Troubleshooting](Troubleshooting#installsh-says-it-would-shadow-an-existing-garage-installation). It doesn't install the engineering skills; install those per project, later.

On Windows, or to build by hand, run `go build ./cmd/garage` in the clone. This produces `garage.exe` in the repository root; put it somewhere on your `PATH`.

The README's [install from source](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#install-from-source) and [build by hand](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#build-by-hand) sections are the authoritative instructions.

## 2. Check that it works

```sh
garage --help
garage version
```

`garage --help` describes Builder Garage and lists the available commands, including `config`, `history`, `init`, `record`, `skills`, `status`, `update`, `version`, and `web`. An installed release reports its release version. A plain `go build` without version information reports:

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

### Install the skills for your agent tools

`garage skills install` installs the skills for the agent tools your configuration names. A new configuration names none, so add one first. The supported tools are `claude-code`, `codex`, `copilot-cli`, `cursor`, `warp-desktop`, and `copilot-app`. You can add more than one:

```sh
garage config add skill-target claude-code
garage skills install
garage skills verify
```

`garage skills verify` checks the installed skills without changing anything. The skills are installed in your agent tool's own skills directory, for your user account, not inside the project. The one exception is `copilot-app`, the GitHub Copilot app: it reads skills from the repository, so they are installed in the project's `.github/skills` directory. Garage writes the files there; it never commits them. See [Skill installation](https://github.com/bdonaldharris/builder-garage/blob/main/docs/skill-installation.md).

To also give your agents a technology manual, adopt it before you install. `garage` carries manuals for ASP.NET Core, .NET, FastAPI, Go, JavaScript, Next.js, Python, React, and TypeScript; see [Manuals](https://github.com/bdonaldharris/builder-garage/blob/main/manuals/README.md). For example:

```sh
garage config add manual go
garage skills install
```

The skills read your configuration through `garage config validate`, so an agent needs `garage` on its `PATH`. The installer in step 1 puts it there.

### Other commands

- `garage status 48` shows the workflow status of issue or pull request #48, read from GitHub. It needs the [`gh`](https://cli.github.com/) command, installed and authenticated, and a project whose `origin` remote is on GitHub. See [Workflow status](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#workflow-status).
- `garage record` and `garage history list` write and read a private, local note of workflow events. See [Local workflow history](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#local-workflow-history).
- `garage web` starts a view of the project in your browser, on your own machine only. It shows the project's configuration, skills, workflow status, and recorded activity. It prints a local URL and a separate access code; `garage web --open` opens the page for you. Stop it with Ctrl+C. Its Configuration view can make the same changes as `garage config`: it shows a preview, and writes only `.garage/config.yaml`, only after you confirm.
- `garage update check` reports whether a newer release exists, and how to update. It installs nothing.

Builder Garage is built for Git projects hosted on GitHub. Configuration and skill installation work anywhere, but the workflows that write a record need a GitHub issue or pull request. See [Operating environments](https://github.com/bdonaldharris/builder-garage/blob/main/docs/operating-environments.md).

### Contributing to Builder Garage itself

Work on the Builder Garage repository with `garage` `v0.8.0` or later, and reinstall the skills from it. Earlier releases can't read the repository's own configuration. See [Minimum garage version](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md#minimum-garage-version).

Start with [Your first contribution](https://github.com/bdonaldharris/builder-garage/blob/main/docs/first-contribution.md). It walks through one change, from finding a [`good first issue`](https://github.com/bdonaldharris/builder-garage/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) to opening a pull request. [CONTRIBUTING.md](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md) is the authoritative process.
