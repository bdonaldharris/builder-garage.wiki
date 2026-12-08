<p align="center">
  <img src="https://raw.githubusercontent.com/bdonaldharris/builder-garage/main/assets/branding/builder-garage-logo.png" alt="Builder Garage logo: a multitool badge" width="600">
</p>

# Welcome to the Builder Garage Wiki

Builder Garage is an open-source engineering system for building software responsibly with AI agents. It brings together the practices, standards, roles, and workflows that keep a builder in control of the software their agents help construct.

This wiki is the community's place for practical help: getting started, answers to common questions, and fixes for common problems.

> **This wiki is supplementary.** The authoritative documentation is in the [repository](https://github.com/bdonaldharris/builder-garage). This includes the engineering standards, architecture, governance, and contribution requirements. When the wiki and the repository differ, the repository is correct. Please [let us know](Contributing-to-the-Wiki) so we can fix the wiki.

## What Builder Garage is today

Builder Garage is at its **foundation stage**. Today it provides:

- **Engineering skills.** Reusable procedures for discovery, project and prompt authoring, implementation readiness, implementation, independent review, pull-request integration, issue authoring, and explaining what was built. They live in [`skills/`](https://github.com/bdonaldharris/builder-garage/tree/main/skills).
- **An operating model and review contract** that those skills implement. See the [README](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#operating-model).
- **The `garage` command-line tool.** It creates, upgrades, validates, shows, and changes a project's configuration in `.garage/config.yaml`; installs and verifies skills and adopted manuals; records and reads private, local workflow events; shows issue or pull-request status from GitHub; serves a view of the project on your own machine when you start it, where you can also change its configuration; and checks for a newer release when asked. The README's [Capabilities](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#capabilities) table lists each command.

The CLI does not yet run workflows, configure agents, connect to AI providers, load plugins, or provide remote services. Published releases include archives with signed checksum manifests for macOS, Linux, and Windows. On macOS and Linux, you can also install with the verified release installer, npm, or a Homebrew cask. Linux additionally has `.deb` and `.rpm` packages, and macOS has a signed, notarized `.pkg` installer. Windows has no installer, and npm does not offer Windows yet. See the README's [release installation instructions](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#install-a-release) and [current limitations](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#current-limitations).

Builder Garage is built for Git projects hosted on GitHub. On another forge, or without a remote, only part of it works; see [Operating environments](https://github.com/bdonaldharris/builder-garage/blob/main/docs/operating-environments.md).

## Start here

| Page | What you'll find |
| --- | --- |
| [Getting Started](Getting-Started) | Install the `garage` CLI, then configure and check a project |
| [FAQ](FAQ) | Common questions about what Builder Garage is and isn't |
| [Troubleshooting](Troubleshooting) | Messages you may see and what to do about them |
| [Contributing to the Wiki](Contributing-to-the-Wiki) | How to suggest or request wiki content |

Have a question, an idea, or a possible bug to report? Start a discussion in [GitHub Discussions](https://github.com/bdonaldharris/builder-garage/discussions). The [FAQ](FAQ#where-do-i-ask-a-question-suggest-an-idea-or-report-a-possible-bug) says which category to use.

## Authoritative documentation

| Topic | Where it lives |
| --- | --- |
| Overview, CLI behavior, operating model | [README](https://github.com/bdonaldharris/builder-garage/blob/main/README.md) |
| How a change is proposed, reviewed, and merged | [CONTRIBUTING.md](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md) |
| A walkthrough of your first change | [Your first contribution](https://github.com/bdonaldharris/builder-garage/blob/main/docs/first-contribution.md) |
| Who decides what | [GOVERNANCE.md](https://github.com/bdonaldharris/builder-garage/blob/main/GOVERNANCE.md) |
| Architectural direction and decisions | [docs/architecture.md](https://github.com/bdonaldharris/builder-garage/blob/main/docs/architecture.md) and [ADRs](https://github.com/bdonaldharris/builder-garage/tree/main/docs/adr) |
| Engineering principles and project history | [docs/principles.md](https://github.com/bdonaldharris/builder-garage/blob/main/docs/principles.md) and [docs/history.md](https://github.com/bdonaldharris/builder-garage/blob/main/docs/history.md) |
| What works on GitHub, on another forge, and without a remote | [Operating environments](https://github.com/bdonaldharris/builder-garage/blob/main/docs/operating-environments.md) |
| Engineering skills | [`skills/`](https://github.com/bdonaldharris/builder-garage/tree/main/skills) |
| Questions, suggestions, and suspected defects | [CONTRIBUTING.md: Suggestions, explorations, defects, and questions](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md#suggestions-explorations-defects-and-questions) |
| Reporting a vulnerability | [SECURITY.md](https://github.com/bdonaldharris/builder-garage/blob/main/SECURITY.md). Report privately, never in a public issue or on this wiki. |

## Future content

These sections are planned. They will be added once there is verified material to put in them:

- **Tutorials and walkthroughs:** step-by-step guides for the capabilities Builder Garage actually provides.
- **Practical examples:** real uses of Builder Garage in projects.

If you'd like to see something here, [request it](Contributing-to-the-Wiki).
