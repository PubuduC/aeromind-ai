# OpenSpec preparation

This directory reserves `specs/` for approved behavior and `changes/` for proposals. The CLI has not been initialized. No active specifications are claimed.

Use OpenSpec for new services, significant behavior or architecture changes, breaking interfaces, event or ownership changes and sensitive AI tool policies. Routine corrections and formatting may follow the [normal workflow](../docs/05-development/development-workflow.md). Assess refactors for observable impact.

## Initialization still required

Select an approved CLI version, review its initialization options in a clean working tree and inspect generated files for conflicts with existing assistant guidance. Record the version and verified validation commands before relying on them. Do not overwrite existing instructions.

## Change lifecycle

1. Link the GitHub issue to a proposal under `changes/<change-id>/`. Describe the problem, scope, affected services and specification deltas with observable scenarios.
2. Link design decisions to ADRs. Define implementation and verification work in `tasks.md`.
3. Validate the proposal using the initialized CLI and obtain human approval before implementation.
4. Verify each task before marking it complete. Record test evidence and validate the resulting specifications.
5. After acceptance, archive the change through the approved workflow, confirm the current requirements in `specs/` and check references from the issue and ADRs.
