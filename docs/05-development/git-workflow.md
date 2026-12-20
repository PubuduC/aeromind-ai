# Git workflow

## Branching strategy

Follow GitHub Flow. Create a short-lived branch from up-to-date `main` for each coherent PR. Check `git status --short --branch` first. Preserve local edits and coordinate before switching branches.

Use `<kind>/<issue>-<short-description>` with the GitHub issue number (omit `#`) and a lowercase, hyphen-separated description.

| Kind | Purpose | Example |
| --- | --- | --- |
| feature | New capability | `feature/41-flight-search-api` |
| fix | Defect correction | `fix/42-input-validation` |
| docs | Documentation | `docs/5-product-vision` |
| chore | Repository maintenance | `chore/3-repository-bootstrap` |
| refactor | Internal restructuring | `refactor/39-flight-domain-model` |
| test | Verification | `test/75-flight-search-e2e` |
| spike | Technical investigation | `spike/142-kafka-vs-redpanda` |
| hotfix | Urgent release correction | `hotfix/<issue>-reservation-failure` |

### Synchronization and conflicts

Fetch the latest changes before branching and before final review. Update local `main` by fast-forward only. If it has diverged, inspect the commits before proceeding.

On a shared work branch, merge `origin/main` to preserve collaborators’ history. On a private unpublished branch, rebasing onto `origin/main` is also appropriate. Review both sides of each conflict and consult the owners if intent is unclear. Resolve conflicts on the work branch, inspect the resulting diff and rerun affected checks. Avoid force pushes.

### Releases and hotfixes

Release from reviewed, verified commits on `main` using version tags. By default, keep `main` as the only long-lived branch. If a supported release needs separate maintenance, document its owner and support window before creating a branch from the released tag.

For urgent fixes, use the same PR and verification process. Target the affected maintenance branch when one exists and carry the fix forward to `main` through a separate PR if needed.

### Cleanup after merge

Confirm the PR was merged into the intended target and check for unpublished work or dependent branches. Switch to the updated target branch before removing the local work branch. Coordinate remote cleanup with collaborators. After a squash merge, Git may report unmerged commits. Verify the integrated changes before considering deletion.

Agents must obtain explicit approval before deleting branches or publishing tags.

## Commit messages

Use Conventional Commits for individual commits and squash merges. Keep each commit focused on one logical change.

```text
<type>(<scope>): <short description>

[optional body]

[optional footers]
```

Write the description as an imperative phrase without a trailing period. Aim for 72 characters or fewer across the entire subject. Separate the subject, body and footer block with blank lines. Use the body to explain significant decisions.

Choose a lowercase type by purpose. A branch such as `feature/41-flight-search-api` uses `feat` for a new capability.

| Type | Purpose |
| --- | --- |
| `feat` | Add functionality |
| `fix` | Correct a defect |
| `chore` | Maintain repository tooling or configuration |
| `docs` | Update documentation |
| `refactor` | Restructure code while preserving behavior |
| `test` | Add or improve tests |
| `perf` | Improve performance |
| `style` | Adjust formatting only |
| `build` | Change builds or dependencies |
| `ci` | Update automation pipelines |
| `revert` | Reverse a previous change |

Use the lowercase service or app directory name as the scope, such as `airline-core`, `channel-gateway` or `web-portal`. For shared work, use `repo`, `governance`, `architecture`, `contracts`, `infra` or `openspec` as appropriate.

Reference applicable issues in a `Refs` footer. This preserves traceability without requesting closure.

```text
chore(repo): bootstrap AeroMind AI engineering foundation

Establish contributor guidance and issue forms before service development.

Refs: #3, #10, #11, #12, #13
```

For an approved breaking change, add `!` after the scope and explain the incompatibility and migration in a `BREAKING CHANGE` footer. The following example is illustrative.

```text
feat(contracts)!: rename the flight number field

BREAKING CHANGE: Clients must read flightIdentifier instead of flightNumber.
Refs: #<issue>
```

## Pull requests

Link the issue and relevant specifications in the [PR template](../../.github/PULL_REQUEST_TEMPLATE.md). Use closing keywords only when the PR completes the entire issue. Include tests, security implications, rollback considerations and screenshots for visible changes.

Request review and resolve feedback. Require applicable checks before merging. Prefer squash merges and avoid direct pushes to main. Branch protection and required checks are recommended settings pending configuration.

Agents need explicit authorization to commit, push, open a PR or merge it. Implementation approval alone covers none of these actions.

## Automated PR review

The [PR quality workflow](../../.github/workflows/pr-quality.yml) checks PRs targeting main when opened, reopened, updated, edited or marked ready. Use a Conventional Commit subject for the PR title and each non-merge commit. The workflow checks subject syntax, tracked Markdown, local inline file links, GitHub YAML and issue form structure. It does not verify external URLs or GitHub rendering.

To reproduce the Markdown check with Node.js 22 or newer, run the following in Bash from the repository root.

```bash
git ls-files -z -- '*.md' | xargs -0 npx --yes --ignore-scripts markdownlint-cli2@0.18.1
```

Codex review runs separately from Actions. Enable the repository in [Codex review settings](https://chatgpt.com/settings/code-review) and select automatic reviews for the intended PRs. Check the trigger for subsequent pushes. If the current revision has no review underway, comment `@codex review` once on the PR. Check for a reaction or review before assuming the integration is active.

Use the [review rules](../../AGENTS.md#code-review-rules) to assess findings. Resolve confirmed blockers and rerun affected checks. A maintainer reviews the evidence and decides whether to merge. This workflow does not change branch protections or grant approval.
