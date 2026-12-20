# Non-functional requirements

## Purpose and status

This document establishes quality attributes and verification methods for [issue #8](https://github.com/PubuduC/aeromind-ai/issues/8). Numerical targets and workload assumptions are TBD. Do not treat placeholders as approved service-level objectives or release gates.

Record a target only after its workload, measurement window, environment and owner are agreed. Link relevant decisions in the architecture decision records.

## Requirements baseline

| ID | Attribute | Measurement and conditions | Target | Verification evidence |
| --- | --- | --- | --- | --- |
| NFR-01 | Performance | Measure customer flight-search latency at the portal and each service boundary under an agreed request mix and concurrency. | TBD — workload, percentile and time budget. | Repeatable load test and correlated service measurements in a documented environment. |
| NFR-02 | Reliability | Measure successful completion, dependency failures, timeouts and recovery for the local flight-search journey. | TBD — availability window and recovery objective. | End-to-end failure-injection results with expected user-visible errors and recovery behavior. |
| NFR-03 | Security | Test authentication, authorization, input validation, service identity and denial of unauthorized sensitive actions. | No unauthorized sensitive action may execute. Additional thresholds TBD. | Negative tests verify denied requests have no business side effects. Review trust boundaries and audit evidence. |
| NFR-04 | Privacy | Inspect storage, responses, logs and telemetry for personal data exposure and retention behavior. | Use synthetic data in development. Retention periods and production requirements TBD. | Data-flow review and tests for cross-user access and sensitive-value leakage. |
| NFR-05 | Scalability | Measure throughput, resource use and tail latency as request concurrency and data volume increase. | TBD — growth profile and capacity target. | Load tests identify bottlenecks and compare equivalent baseline and candidate workloads. |
| NFR-06 | Maintainability | Verify each service can be built and tested independently and contracts can evolve compatibly. | Each implemented service has documented build and test commands. Further thresholds TBD. | Clean-checkout service builds, contract checks and dependency-boundary review. |
| NFR-07 | AI quality | Evaluate grounding, intent interpretation, tool selection and unauthorized-action prevention with versioned synthetic cases. | TBD — dataset coverage, metric thresholds and release gates. | Reproducible evaluation report identifies dataset version, failed cases and results. |

## Workload assumptions

The following inputs must be agreed before quantitative targets can be set:

- Expected user journeys and request mix.
- Concurrent users and peak request rates.
- Flight and policy dataset size and growth.
- Service and model-provider latency contribution.
- Regional and network assumptions.
- Failure conditions and recovery expectations.
- Cost and resource limits.

These values are currently TBD. Do not infer them from the technology choices or roadmap.

## Verification and ownership

The service owner proposes a measurable target and test method. Product and architecture reviewers approve workload assumptions and trade-offs. QA confirms the check can distinguish the target from a failing result. Record decisions in the relevant ADR and link release gates to the agreed target.

Review these requirements when service boundaries, data classes, workloads or provider choices change.
