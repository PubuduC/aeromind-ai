# AeroMind-AI

AeroMind AI is a planned airline customer experience and operations platform. Phase 0 establishes how contributors design, review and verify changes. No applications or local stack are runnable yet.

## Start here

- Read the [project context](docs/00-context/project-context.md) and [current state](docs/00-context/current-state.md).
- Use the [context index](docs/00-context/context-index.md) to find engineering policies.
- Check the [engineering roadmap](https://github.com/users/PubuduC/projects/2) before selecting work.
- Review [contribution guidance](CONTRIBUTING.md) and [security guidance](SECURITY.md).

## Repository map

`docs/` holds project knowledge and `openspec/` prepares the specification workflow.
Reserved directories cover backend services in `services/`, the portal in `apps/`, versioned interfaces in `contracts/`, deployment in `infrastructure/`, cross-service checks in `tests/`, synthetic fixtures in `data/synthetic/` and developer utilities in `scripts/`.

Each future service owns its build, migrations, source and tests. Add verified startup and test commands when runnable components arrive.

No repository license has been selected and no `LICENSE` file is present. See [contribution guidance](CONTRIBUTING.md) for the verified repository settings and pending decisions.
