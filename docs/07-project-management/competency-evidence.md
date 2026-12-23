# Competency evidence inventory

**Status:** Provisional project-defined reference profile; mapped to the current target architecture, not to an external employer JD.

This inventory supports [issue #9](https://github.com/PubuduC/aeromind-ai/issues/9). It describes capabilities needed to design and deliver AeroMind AI. The architecture and technology mapping remain proposals: [ADR-0001](../03-adr/0001-polyglot-technology-selection.md) is pending architecture review, and the [service catalog](../02-architecture/service-catalog.md) describes planned services. This is a working reference that can be revised as those decisions change.

The profile describes project and team capability needs. Artifact existence does not establish an individual's skill, authorship or proficiency. Do not present planned designs as implemented capabilities or use this matrix as an individual assessment without attributable evidence.

The repository is public. Do not copy a confidential job description into it. If an external JD is later supplied, record a safe source reference and version, and include only permitted summaries.

## Project-defined target profile

**Reference role:** AeroMind AI Platform Engineer.

The role designs and delivers independently buildable services for an airline customer experience and operations platform. It works across service boundaries and contributes to the service runtime owned by a team. It protects airline rules, authorization and customer data from bypass through model output. No years-of-experience, degree, certification or per-language proficiency threshold is defined here.

| Competency area | Target capability from project design | Verification evidence expected | Current evidence and gap |
| --- | --- | --- | --- |
| Product and system design | Translate airline user needs into requirements, use cases, service boundaries and observable outcomes. | Trace one use case to requirements, acceptance criteria and a verification result. | [Requirements and use cases](../01-product/), [system context](../02-architecture/system-context.md) and [service catalog](../02-architecture/service-catalog.md) document the design. No running product evidence. |
| Distributed service design | Keep services independently buildable, give each business fact one owner, and use versioned APIs or events across boundaries. | Build a service without sibling source and verify data access stays within its owner boundary. | [Service catalog](../02-architecture/service-catalog.md), [container architecture](../02-architecture/container-architecture.md) and [data ownership ADR](../03-adr/0003-service-data-ownership.md) document the design. No service builds or migrations exist. |
| Polyglot service delivery | Work within the proposed mapping: Java 21/Spring Boot for Airline Core; Go for Channel Gateway and Notification Service; Node.js/TypeScript/Fastify for Conversation Service and MCP Tool Server; Python/FastAPI for Agent Orchestrator and Knowledge Service; React/TypeScript for Web Portal. | Each implemented service has an independent build and passing service tests in its assigned runtime. | [Technology selection ADR](../03-adr/0001-polyglot-technology-selection.md) and [service catalog](../02-architecture/service-catalog.md). Runtime mapping is proposed; versions and builds are TBD. No application implementation exists. |
| API and event contracts | Define versioned HTTP and event contracts, compatibility rules, ownership and consumer verification. | Validate schemas and show producer and affected consumer checks for a compatible change. | [Interface standards](../02-architecture/interface-standards.md) and reserved `contracts/` directories. Standards are proposed; machine-readable service contracts and broker implementation are absent. Kafka versus Redpanda remains TBD. |
| Data and persistence | Keep data and migrations under the owning service; use PostgreSQL and pgvector where planned, and Redis only for an owned, documented cache role. | Verify owner-only access and migrations; a cross-service data access attempt is denied. | [Data ownership ADR](../03-adr/0003-service-data-ownership.md) and [service catalog](../02-architecture/service-catalog.md). Stores, migrations and credentials are absent; Redis ownership and physical isolation remain TBD. |
| Security and AI safety | Authenticate at the gateway, propagate verified identity, and keep final resource and business authorization with the owning service. Validate model/tool output and require approval for sensitive actions. | Unauthenticated, unauthorized and injected requests fail with no protected data exposure or business side effects. | [Security architecture](../02-architecture/security-architecture.md) and [AI content quality guide](../04-ai-engineering/ai-content-quality.md). Controls are proposed; no application enforcement or AI evaluations exist. |
| Quality and delivery | Verify behavior with service, contract, integration and relevant AI safety checks; use synthetic data and repeatable delivery automation. | CI runs applicable checks and preserves the failure signal for a known invalid or denied case. | [Quality standards](../05-development/quality-standards.md), [PR quality workflow](../../.github/workflows/pr-quality.yml) and [Definition of Done](definition-of-done.md). Current workflow checks PR metadata, issue forms and Markdown; no application tests exist. |
| Local operations | Develop and verify the polyglot services through an owned local Compose setup and documented health/reset behavior. | Start the documented profile from a clean checkout, pass a synthetic smoke check, and reset only project data. | [Local development architecture](../02-architecture/local-development.md) and reserved `infrastructure/docker/`. No Compose manifest, service build, seed command or health endpoint exists. |

Repository state checked on 2026-12-23 at `main` revision `cd35205`. Service, application, contract, infrastructure and test directories contain only `.gitkeep` files; there are no application build manifests or runnable application tests.

## Evidence classes

- **Implemented:** behavior or output exists and can be verified in the repository or a linked demonstration.
- **Partly implemented:** some supporting workflow or artifact exists, with a named implementation or verification gap.
- **Documented:** a product, architecture or engineering artifact exists, but implementation is not claimed.
- **Planned:** an issue or design describes future work; no delivered result is claimed.
- **Gap:** the target capability has no supporting artifact or verifiable result.

For individual competency claims, add the person's specific contribution and link the relevant PR, issue or demonstration. Keep team and project artifacts separate from personal evidence. Each claim must identify an observable result and how it was verified.

## Revisit and complete

1. Review this project-defined profile against the architecture decisions when ADR-0001 and service ownership are approved or revised.
2. Add issue and PR links as work produces attributable evidence; mark unsupported capabilities as gaps.
3. If an external JD becomes available, record its safe source and version, then map its requirements separately rather than treating this profile as the employer's wording.
4. Recheck evidence links and claims against the current repository and GitHub records before portfolio review.

[Issue #206](https://github.com/PubuduC/aeromind-ai/issues/206) is a later portfolio task that can use this source matrix.
