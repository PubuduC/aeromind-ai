# OpenSpec workflow

## Project status

OpenSpec is initialized with project-scoped skills for Codex, Claude Code, and GitHub Copilot. The skills share `.agents/skills/`; Claude Code has links under `.claude/skills/`. GitHub Copilot cloud-agent files were not generated. Restart the relevant IDE or reload skills after checkout.

The selected CLI baseline is **OpenSpec v2.4.1**. The pinned CLI reported `2.4.1` and initialized this repository with the default `spec-driven` schema. The initial base-spec scope is the Phase 1 synthetic-data flight-search journey, recorded in [`specs/flight-search/spec.md`](specs/flight-search/spec.md). It describes an approved target requirement; it does not claim the behavior is implemented. Other service capabilities remain outside the initial baseline.

The project skills require the `openspec` CLI on `PATH`. Install the pinned package version for local skill use:

```bash
npm install --global @fission-ai/openspec@2.4.1
```

The setup and validation commands below use a pinned `npx` invocation and do not require a global install.

## Repository ownership

- `openspec/specs/` contains approved and current behavior requirements. It is not a copy of the target architecture or roadmap.
- `openspec/changes/<change-id>/` contains a proposed change, its specification deltas, design and implementation/verification tasks.
- `openspec/changes/archive/` contains accepted and completed changes after their deltas are reconciled into current specs.
- Versioned HTTP and event contract documents remain under `contracts/`; link them from applicable specs rather than duplicating them.
- ADRs record architectural decisions. A proposal must link relevant ADRs, not silently turn a proposed ADR into approved behavior.

## Initialization and validation

Initialization used this command from the repository root:

```bash
npx --yes @fission-ai/openspec@2.4.1 init --scope project --tools codex,claude,github-copilot --no-copilot-cloud
```

OpenSpec added seven standard skills. Invoke `openspec-explore` to refine a problem, `openspec-propose` to prepare a complete plan, `openspec-apply-change` to implement approved tasks, `openspec-sync-specs` to reconcile specs, and `openspec-archive-change` after implementation and review. `openspec-update-change` revises a plan. Codex uses `$openspec-<skill>`; Claude Code and Copilot use `/openspec-<skill>`. The proposal skill follows AeroMind's approval rule: an existing request may authorize implementation if the plan stays within its approved scope. This is a local adjustment to the generated skill; preserve it when refreshing OpenSpec skills. The installed workflow remains `spec-driven`. Do not add empty placeholder specifications merely to make validation appear complete.

Markdown lint excludes OpenSpec's generated skill files because their upstream format does not match the repository's Markdown style rules. Project-owned instructions and documentation remain linted.

Validate all current specs and changes with the pinned CLI:

```bash
npx --yes @fission-ai/openspec@2.4.1 validate --all --strict
```

The pinned CLI was reproduced in a clean checkout created from the committed repository tree before the initial flight-search spec was added. `npx --yes @fission-ai/openspec@2.4.1 --version` reported `2.4.1`; strict validation exited successfully and printed `No items found to validate.` The current checkout validates the new flight-search spec successfully with `npx --yes @fission-ai/openspec@2.4.1 validate --all --strict`. The existing PR workflow does not run OpenSpec validation; adding CI validation remains separate work.

Optional generated workflows (`verify`, `continue`, `new`, `ff`, `bulk-archive`, `onboard`) are not configured. The installed project skills cover exploration, proposal, approved implementation, updates, spec synchronization and archival. Reconsider the optional workflows when a concrete contributor need justifies them.

## Change lifecycle

1. Link an existing GitHub issue and create `openspec/changes/<change-id>/` for a significant behavioral, service-boundary, contract or AI safety change.
2. Write the problem, scope, affected capabilities and observable scenarios in the proposal and specification deltas. Link requirements, contracts and ADRs.
3. Add a design where interfaces, data ownership, security, migration or recovery decisions need review. List implementation and verification work in `tasks.md`.
4. Run `openspec validate <change-id> --strict`. Obtain human review and approval before implementation. A valid proposal is not implementation authorization.
5. Implement approved tasks, test observable behavior with synthetic data, update current specs and run the applicable service and contract checks.
6. Run `openspec validate --all --strict`. After acceptance, archive the completed change with the pinned CLI and confirm the archive and updated main specs preserve the approved behavior.

Routine documentation edits and formatting changes do not need a proposal unless they change approved behavior or architecture.

## References

- [OpenSpec CLI documentation](https://openspec.dev/docs/cli)
- [OpenSpec v2.4.1 release](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.1)
- [Development workflow](../docs/05-development/development-workflow.md)
- [Issue #12](https://github.com/PubuduC/aeromind-ai/issues/12)
