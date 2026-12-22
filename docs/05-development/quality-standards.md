# Engineering quality standards

## Status

Proposed for [issue #23](https://github.com/PubuduC/aeromind-ai/issues/23). The repository currently has one PR-quality workflow and no application services or runnable application tests. Proposed service gates are not yet configured. Use the [Definition of Done](../07-project-management/definition-of-done.md) to record evidence for each change.

## Change-based checks

| Change | Required evidence before merge | Failure handling |
| --- | --- | --- |
| Documentation, issues or repository policy | Markdown lint; local links resolve; YAML and issue forms validate when changed; review confirms statements match implementation or are clearly proposed | Fix the failure or document an approved exception with an owner and follow-up. |
| Service code | Formatting/lint and static checks; service-local build; relevant unit tests; dependency and secret checks | Fail the check on error. Do not hide a failed test with retries or mark it optional without an owner and expiry. |
| API or event contract | Schema validation; compatibility check against the last released contract; producer and affected consumer contract tests with synthetic fixtures | Block incompatible changes without a versioned migration path and consumer plan. |
| Cross-service behavior | Contract checks plus integration and end-to-end tests against isolated dependencies and synthetic data | Capture the failing boundary and side effects; do not mark a dependency-only smoke test as full E2E evidence. |
| Container or infrastructure | Configuration syntax/validation, image/dependency checks, startup/readiness smoke check and reset safety review | Do not deploy an invalid or unreviewed configuration. Record unavailable environment checks and their release impact. |
| Prompts, retrieval or model tools | Versioned synthetic evaluation for grounding, intent/tool selection and unauthorized-action denial; verify denied cases have no side effects | Block release on unauthorized effects or exposure. Track quality thresholds and any allowed residual failures explicitly. |

Tests should target observable behavior and include invalid input, dependency failure and recovery where the change can affect them. Unit tests stay with the service; cross-service tests live under `tests/`. Use no production customer data in test fixtures.

## Coverage, lint and CI gates

- Measure line and branch coverage per service where the language supports it. Publish the report and fail once an agreed service-specific minimum is configured and missed. Do not invent a global percentage before service code, risk profile and baseline exist; each owner must propose a measurable threshold before that service is release-ready.
- Pin formatter, linter, type-checker, schema-validator and scanner versions in the owning build configuration. Run the same checks locally and in CI. Exact application tools are TBD until service implementation.
- The existing [PR quality workflow](../../.github/workflows/pr-quality.yml) checks PR/commit subject syntax, GitHub YAML and issue forms, tracked Markdown links and Markdown lint. Its `quality` job passed on recent PRs. It does not build or test application services.
- Main branch protection is currently absent. The workflow therefore runs on PRs, but its result is not configured as a required branch check. Required status checks and review rules need a separate GitHub governance decision; no protection was changed here.
- A required CI gate must fail closed on a failed applicable check. Skipped checks must name the reason, impact and next evidence owner in the PR. Flaky tests need a tracked defect, owner and removal date; repeated reruns alone are not a pass.

## Logging, metrics and tracing

| Signal | Minimum convention | Privacy and failure rule |
| --- | --- | --- |
| Logs | Structured records with timestamp, severity, service, environment, event, outcome, duration and correlation/trace ID when available | Never log credentials, raw prompts or unnecessary customer/travel data. Preserve an actionable error code without exposing internals to clients. |
| Metrics | Request/operation count, error count, duration distribution, dependency health and resource use; add domain metrics only with an owner and decision use | Keep labels bounded; do not use user IDs, reservation IDs or raw input as labels. Thresholds and alert routing are workload-specific and TBD. |
| Traces | Propagate W3C trace context across service calls and record dependency spans and failures | Redact attributes; avoid sensitive payloads. Trace sampling and retention are deployment decisions. |

Use liveness/readiness for orchestration, metrics for alert conditions, traces for cross-service latency/failure paths and logs for event detail. A production alert must name an owner and response/runbook. Capture incident impact, timeline, mitigation and follow-up without copying sensitive payloads. The repository has no deployed telemetry or incident system yet.

## Release decision and Definition of Done

The change owner maps acceptance criteria to checks. Reviewers confirm relevant evidence exists, required checks pass, compatibility and security findings are resolved, and skipped checks have a documented impact. A green workflow is necessary only for checks that apply; it is not proof of unrun integration, deployment or AI evaluation.

The Definition of Done distinguishes local readiness for review from Done after review and integration. This quality standard does not change GitHub branch protection or authorize release/deployment.

## References

- [Definition of Done](../07-project-management/definition-of-done.md)
- [Development workflow](development-workflow.md)
- [Non-functional requirements](../01-product/non-functional-requirements.md)
- [AI content quality guide](../04-ai-engineering/ai-content-quality.md)
- [Issue #23](https://github.com/PubuduC/aeromind-ai/issues/23)
