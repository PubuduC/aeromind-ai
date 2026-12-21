# ADR-0002: Monorepo and service extraction

## Status

Proposed; pending architecture review. Repository layout is present as scaffolding; independent builds, artifact publication and extraction have not been implemented or verified.

## Context

The project needs coordinated changes across service contracts and a small team-facing development workflow. The repository currently reserves `apps/`, `services/`, `contracts/`, `infrastructure/`, `scripts/` and `tests/`; service and app directories contain only `.gitkeep` files. There are no application build manifests or CI workflows, so the layout is a target rather than evidence of build isolation.

## Proposed decision

Use one Git monorepo during initial development. Keep each service and app in its own directory, with service-owned source, dependency manifest, build/test commands, container definition and deployment metadata when implemented. Keep versioned API and event definitions under `contracts/`. Keep cross-service test suites under `tests/` and repository automation under `scripts/` and `.github/`.

Initial ownership boundaries:

| Repository area | Intended contents | Boundary rule |
| --- | --- | --- |
| `apps/web-portal/` | Portal source and frontend build | Does not import backend service implementation. |
| `services/<service-name>/` | One independently buildable service per directory | Owns its source, dependencies, tests, configuration schema and release metadata. No sibling-source imports. |
| `contracts/openapi/`, `contracts/asyncapi/`, `contracts/schemas/` | Versioned public service and event contracts | Producers own compatibility; consumers depend on released contract versions or reviewed repository artifacts. |
| `infrastructure/` | Local and deployment definitions | References built service artifacts; does not couple service source builds. |
| `tests/` | Cross-service integration, contract and end-to-end suites | Service unit tests remain beside their owning service. |

For independent builds and release boundaries, every service will define its own dependency lock, build and test entry points, and container build context. CI should select changed services by path, build and test them independently, and include contract-dependent consumers when a shared contract changes. Release artifacts should be immutable and versioned per service; infrastructure deploys those artifacts rather than building sibling source. The exact CI implementation, registry and versioning convention are tracked by #186, #188 and #189. None is implemented yet.

Extract a service into another repository only when there is a concrete ownership, compliance, access-control, scaling or independent release need. Extraction requires: a named owning team; a clean service-local build and test path; stable versioned contracts; no sibling-source or undocumented shared-data dependency; independently published immutable artifacts; service-specific configuration, observability and runbooks; and a tested data and history migration with rollback ownership. No numeric thresholds are set because workload and team-size assumptions are TBD.

## Alternatives

1. **Separate repositories now.** This gives stronger access and release separation, but adds contract publication, cross-repository coordination and duplicated setup before independent services exist.
2. **Monorepo with enforced service boundaries.** Recommended for the initial delivery because contracts and related changes are reviewed together while directory-local builds remain possible. It depends on CI and dependency-boundary checks that are not yet implemented.
3. **Monorepo without extraction criteria.** Rejected because it can allow source and release coupling to grow unnoticed and makes later extraction harder to assess.

## Consequences and verification

- The monorepo is a collaboration and source-control choice; it does not mean services share runtime, data, dependencies or release artifacts.
- Add service-local build and test commands and CI jobs before claiming independent build support. Issue #197 tracks service build independence; #198 covers contract distribution; #189 covers service-specific versioning; #201 covers an extraction rehearsal.
- Verify dependency boundaries by inspecting build inputs and imports. Record evidence per implemented service; do not infer it from empty directories.
- Extraction has real migration, history, access and operational costs. Keep it as a response to an observed need, not a scheduled goal.
- Revisit this decision if team ownership, access constraints or release cadence make repository-level separation materially useful.

## References

- [Project context](../00-context/project-context.md)
- [Service catalog](../02-architecture/service-catalog.md)
- [Issue #18](https://github.com/PubuduC/aeromind-ai/issues/18)
- [Issue #197](https://github.com/PubuduC/aeromind-ai/issues/197), [#198](https://github.com/PubuduC/aeromind-ai/issues/198), [#201](https://github.com/PubuduC/aeromind-ai/issues/201)
