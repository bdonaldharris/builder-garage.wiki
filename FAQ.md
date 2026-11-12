# Frequently Asked Questions

These answers summarize the repository's documentation, and each one links to its source. Where a summary and its source differ, the source is correct.

### What is Builder Garage?

It is an open-source, project-embedded, extensible engineering framework for building software responsibly with AI agents. Its central question is how builders can keep engineering judgment, accountability, and control while working with agents. See the [README](https://github.com/bdonaldharris/builder-garage/blob/main/README.md).

### What can I do with it today?

You can use its engineering [skills](https://github.com/bdonaldharris/builder-garage/tree/main/skills) and follow its [operating model](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#operating-model). You can also build the `garage` CLI and run `garage init` to create a minimal project configuration. See [Getting Started](Getting-Started).

### Does the CLI run agents, workflows, or connect to an AI provider?

No. Today the CLI shows help, reports its version, and initializes `.garage/config.yaml`. It doesn't execute workflows, configure agents, connect to AI providers, load plugins, or provide remote services. See the README's [project status](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#project-status).

### Is there a release I can download?

Not yet. There are no published releases or installation packages, so you [build from source](Getting-Started#1-build-the-cli). See the README's [current limitations](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#current-limitations).

### Is Builder Garage a hosted service?

No. It is meant to operate from inside the project it serves, alongside that project's repository, issues, and pull requests. See the [architectural direction](https://github.com/bdonaldharris/builder-garage/blob/main/docs/architecture.md).

### What are Workbench, Crew, Inspection, and Shipping?

They are the four shop areas, the framework's conceptual components: skills and procedures, agent roles, review and quality gates, and integration and promotion. They are a conceptual map, not implemented components. See [Inside the Garage](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#inside-the-garage).

### What are Agent #1 and Agent #2?

They are two distinct agents. Agent #1 implements a change, and Agent #2 independently reviews it. An agent never reviews its own work. See [Agent identity and role boundaries](https://github.com/bdonaldharris/builder-garage/blob/main/README.md#agent-identity-and-role-boundaries).

### Where are the engineering standards?

In the canonical [skills](https://github.com/bdonaldharris/builder-garage/tree/main/skills). [docs/principles.md](https://github.com/bdonaldharris/builder-garage/blob/main/docs/principles.md) shows which principles are required and which are candidates that are not yet required. This wiki doesn't define standards.

### How do I contribute a change to Builder Garage?

Follow [CONTRIBUTING.md](https://github.com/bdonaldharris/builder-garage/blob/main/CONTRIBUTING.md). Substantive changes start from an [issue](https://github.com/bdonaldharris/builder-garage/issues/new/choose).

### How do I suggest something for this wiki?

See [Contributing to the Wiki](Contributing-to-the-Wiki).

### How do I report a security problem?

Privately, as described in [SECURITY.md](https://github.com/bdonaldharris/builder-garage/blob/main/SECURITY.md). Don't report vulnerabilities in a public issue or on this wiki.

### What license is Builder Garage under?

The [MIT License](https://github.com/bdonaldharris/builder-garage/blob/main/LICENSE).
