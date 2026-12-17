# Frequently Asked Questions

These answers summarize the repository's documentation, and each one links to its source. Where a summary and its source differ, the source is correct.

### What is Builder Garage?

It is an open-source, project-embedded, extensible engineering framework for building software responsibly with AI agents. Its central question is how builders can keep engineering judgment, accountability, and control while working with agents. See the [README](https://github.com/bdonaldharris/builder-garage/blob/main/README.md).

### What can I do with it today?

You can use its engineering [skills](https://github.com/bdonaldharris/builder-garage/tree/main/skills) and follow its [operating model](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#operating-model). You can also install the `garage` CLI to configure a project, install the skills for your agent tools, check local workflow history, see the workflow status of an issue or pull request, open a local view of the project, and check for a newer release. See [Getting Started](Getting-Started).

### Does the CLI run agents, workflows, or connect to an AI provider?

No. Today the CLI creates, validates, shows, and changes a project's `.garage/config.yaml`, installs and verifies the skills and adopted manuals, records and reads private local workflow events, shows read-only workflow status from GitHub, serves a local view of the project when you start it, which can also change that configuration, and checks for a newer release when asked. It doesn't execute workflows, configure agents, connect to AI providers, load plugins, or provide remote services. See the README's [project status](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#project-status).

### Is there a release I can download?

Yes. Published releases include archives with signed checksum manifests for macOS, Linux, and Windows. On macOS and Linux, you can install with the verified release installer, npm, or a Homebrew cask. Linux also has `.deb` and `.rpm` packages, and macOS has a signed, notarized `.pkg` installer from `v0.5.1`. Windows releases must be downloaded and verified manually: there is no Windows installer, npm does not offer Windows yet, and the executables are not yet Authenticode-signed. See [Getting Started](Getting-Started#1-install-the-cli), the README's [release installation instructions](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#install-a-release), and [Verifying a release](https://github.com/bdonaldharris/builder-garage/blob/main/docs/release-verification.md).

### Which agent tools can the skills be installed for?

Claude Code, Codex, GitHub Copilot CLI, Cursor, Warp desktop, and the GitHub Copilot app. `garage skills install` installs the skills only for the tools your project's configuration names, and several can be installed side by side. For the GitHub Copilot app, the skills go in the project's `.github/skills` directory; for the others, in the tool's own directory for your user account. Warp desktop and the GitHub Copilot app are reported as `Unverified`, because Garage can't determine their installed version; installation still proceeds. See [Getting Started](Getting-Started#install-the-skills-for-your-agent-tools) and [Skill installation](https://github.com/bdonaldharris/builder-garage/blob/main/docs/skill-installation.md).

### Which manuals are there?

ASP.NET Core, .NET, FastAPI, Go, JavaScript, Next.js, Python, React, and TypeScript. A manual is guidance for building with one technology. A project adopts the ones it wants, and `garage skills install` delivers them to its agent tools. See [Manuals](https://github.com/bdonaldharris/builder-garage/blob/main/manuals/README.md) for each manual's version and status, and [Getting Started](Getting-Started#install-the-skills-for-your-agent-tools).

### Does it work with GitLab, Bitbucket, or a project that isn't on GitHub?

Only partly. Builder Garage is built for Git projects hosted on GitHub, and doesn't integrate with any other forge. Configuration, skill and manual installation, and `garage update check` work anywhere. `garage status`, and every workflow that writes a record, such as discovery, implementation, and independent review, need a GitHub issue or pull request. See [Operating environments](https://github.com/bdonaldharris/builder-garage/blob/main/docs/operating-environments.md).

### Does `garage web` put my project on the network?

No. It runs only when you start it, and listens only on your own machine (`127.0.0.1`). The page needs an access code that `garage web` prints separately from the URL. It stops when you stop the command.

### Can `garage web` change my project?

Only its configuration, and only when you confirm. Its Configuration view makes the changes `garage config` can, with the same checks. It shows a preview first, writes only `.garage/config.yaml`, and refuses to save if the file changed since the preview. It never commits, pushes, opens a pull request, installs skills, or runs a workflow. See the README's [Capabilities](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#capabilities).

### Is Builder Garage a hosted service?

No. It is meant to operate from inside the project it serves, alongside that project's repository, issues, and pull requests. See the [architectural direction](https://github.com/bdonaldharris/builder-garage/blob/main/docs/architecture.md).

### What are Workbench, Crew, Inspection, Shipping, and Manuals?

They are the five shop areas, the framework's conceptual components: skills and procedures, agent roles, review and quality gates, integration and promotion, and maintained technical guidance. They are a conceptual map, not implemented components. The one exception is that the `garage` executable carries the manuals and delivers the ones a project adopts to its agent tools. See [Inside the Garage](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#inside-the-garage).

Several areas now have a guide that explains how to apply their rules. Each guide adds no requirements of its own:

- **Crew:** [Filling Crew roles](https://github.com/bdonaldharris/builder-garage/blob/main/crew/filling-roles.md), for how people and agents fill each role.
- **Inspection:** the [Gate map](https://github.com/bdonaldharris/builder-garage/blob/main/inspection/gate-map.md), every gate between an issue and a merge, in order.
- **Shipping:** [Deployment requirements and promotion](https://github.com/bdonaldharris/builder-garage/blob/main/shipping/deployment-requirements.md).
- **Workbench:** an optional [readiness report template](https://github.com/bdonaldharris/builder-garage/blob/main/skills/implementation-readiness-workflow/templates/readiness-report.md) for planning a change.

### What are Agent #1 and Agent #2?

They are two positions in the workflow. Agent #1 implements a change, and Agent #2 independently reviews it. Whoever implements a change never reviews it. A person can fill either position, not only an agent. See [Agent identity and role boundaries](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#agent-identity-and-role-boundaries) and [Filling Crew roles](https://github.com/bdonaldharris/builder-garage/blob/main/crew/filling-roles.md).

### How does my own change get independently reviewed?

Before you open a pull request, someone independent of the implementation reviews the change and records the result on the issue. There are two ways to do that:

- **Hold the separation yourself.** Run the implementation and the review in separate sessions in your own workspace, and post both records on the issue.
- **Ask for commit-stage review.** If you can't run separate sessions, ask on the issue before you start. Someone outside your workspace can then review a commit you push.

[CONTRIBUTING.md](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md#4-obtain-independent-review) defines both paths, and [Your first contribution](https://github.com/bdonaldharris/builder-garage/blob/main/docs/first-contribution.md#4-implement-and-review-in-separate-execution-contexts) walks through them.

### Where are the engineering standards?

In the canonical [skills](https://github.com/bdonaldharris/builder-garage/tree/main/skills). [docs/principles.md](https://github.com/bdonaldharris/builder-garage/blob/main/docs/principles.md) shows which principles are required and which are candidates that are not yet required. This wiki doesn't define standards.

### How do I contribute a change to Builder Garage?

Start with [Your first contribution](https://github.com/bdonaldharris/builder-garage/blob/main/docs/first-contribution.md), a walkthrough of one change from finding an issue to an open pull request. Issues labelled [`good first issue`](https://github.com/bdonaldharris/builder-garage/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) and [`help wanted`](https://github.com/bdonaldharris/builder-garage/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22) are open for contributors. Ask on the issue before starting work. [CONTRIBUTING.md](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md) is the authoritative process, and substantive changes start from an [issue](https://github.com/bdonaldharris/builder-garage/issues/new/choose).

### Where do I ask a question, suggest an idea, or report a possible bug?

In [GitHub Discussions](https://github.com/bdonaldharris/builder-garage/discussions). Anyone can start a discussion:

- **[Questions](https://github.com/bdonaldharris/builder-garage/discussions/categories/questions):** using, configuring, adopting, or troubleshooting Builder Garage.
- **[Suggestions](https://github.com/bdonaldharris/builder-garage/discussions/categories/suggestions):** a feature idea, an improvement, or usability feedback.
- **[Explorations](https://github.com/bdonaldharris/builder-garage/discussions/categories/explorations):** a research observation, an emerging practice, or an experimental concept.
- **[Bugs](https://github.com/bdonaldharris/builder-garage/discussions/categories/bugs):** a suspected defect or unexpected behavior.

Search the existing discussions and issues first. A discussion is an observation, not a decision: it doesn't authorize a change. A change starts from an issue, and the Workflow Owner decides whether a discussion becomes one. A discussion's label, or its being closed, reflects the decision recorded in it. To ask for a closed discussion to be reconsidered, start a new one that links it and says what changed. Never report a security vulnerability in a discussion. See [CONTRIBUTING.md](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md#suggestions-explorations-defects-and-questions).

### How do I suggest something for this wiki?

See [Contributing to the Wiki](Contributing-to-the-Wiki).

### How do I report a security problem?

Privately, as described in [SECURITY.md](https://github.com/bdonaldharris/builder-garage/blob/main/SECURITY.md). Don't report vulnerabilities in a public issue, in a discussion, or on this wiki.

### What license is Builder Garage under?

The [MIT License](https://github.com/bdonaldharris/builder-garage/blob/main/LICENSE).
