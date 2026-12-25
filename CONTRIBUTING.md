# Contributing

Start with the [context index](docs/00-context/context-index.md). Search [existing issues](https://github.com/PubuduC/aeromind-ai/issues) including closed work. Use the [issue policy](docs/07-project-management/issue-governance.md) to select a form or refine an existing item.

Follow the [development workflow](docs/05-development/development-workflow.md) and [branch strategy](docs/05-development/git-workflow.md). Follow the [commit message convention](docs/05-development/git-workflow.md#commit-messages) when drafting commit or squash merge messages. Keep changes focused. Record what you verified, including skipped checks and their impact, in the [PR template](.github/PULL_REQUEST_TEMPLATE.md).

For sensitive findings use the [security process](SECURITY.md).

## Repository baseline

As checked on 2026-12-23, `PubuduC/aeromind-ai` is public and `main` is the default branch. Issues, Projects and Wiki are enabled; Discussions are disabled. Merge commit, rebase and squash are enabled; auto-merge and delete-branch-on-merge are disabled. Recheck these settings when relying on them.

This repository is licensed under [Apache-2.0](LICENSE). Contributions are submitted under that license unless a separate written agreement says otherwise. Contributors must have the right to submit their contributions.

The `main` branch currently has no protection or ruleset. Recommended settings, pending owner approval, are to require pull requests, the `quality` check and resolved review conversations, and to block force pushes and branch deletion. The required approval count remains **TBD** until the reviewer model is confirmed. These are recommendations, not active controls.
