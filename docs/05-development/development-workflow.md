# Development workflow

1. Locate the existing issue and inspect its parent, dependencies and project fields. Read the [context index](../00-context/context-index.md).
2. Inspect the checkout and relevant tests. Preserve unrelated edits. Compare requirements with actual behavior.
3. Check the [Definition of Ready](../07-project-management/definition-of-ready.md). Resolve missing inputs or document an approved exception.
4. Prepare an [OpenSpec proposal](../../openspec/README.md) for significant changes. Identify affected services, versioned contracts, migration risks and tests. Document architecture decisions in ADRs.
5. Present the plan and obtain human approval. Pause for renewed approval if scope expands.
6. Implement the approved slice. Keep tests alongside their service. Put cross-service checks under `tests/`. Update affected documentation.
7. Run the change-specific checks in the [engineering quality standards](quality-standards.md) and compare evidence with each acceptance criterion. For documentation, verify relative links, headings, code fences and configuration syntax. For behavior, include regressions and applicable contract, integration and AI evaluations.
8. Review the [Definition of Done](../07-project-management/definition-of-done.md). Report changes, results, skipped checks, assumptions and remaining work. Follow the [Git workflow](git-workflow.md) for authorized publication.
