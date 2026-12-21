# ADR-0001: Polyglot technology selection

## Status

Proposed; pending architecture review. This records the target stack already described in project context, not implemented or benchmarked services.

## Context

AeroMind AI plans a synthetic-data flight-search journey followed by policy retrieval, agent tools and event-driven operations. The service map in [the service catalog](../02-architecture/service-catalog.md) assigns different workloads to independently owned services. The design must support deterministic airline rules, AI orchestration, customer interfaces and later event processing without implying that one language is best for every workload.

## Proposed decision

Retain the project’s target language and framework mapping. Select exact versions, libraries and deployment settings when each service becomes implementation-ready.

| Workload | Proposed runtime | Alternatives considered | Fit and engineering implications |
| --- | --- | --- | --- |
| Customer portal | React and TypeScript | Vue; server-rendered UI | Matches the planned interactive portal and typed browser contracts. Browser tests and component tooling are available, but exact choices remain TBD. Separate frontend build and release are required. |
| Channel gateway and notifications | Go | Java/Spring Boot; Node.js | Small network-facing and worker services benefit from a compiled, low-overhead runtime and straightforward static builds. Go’s test tooling supports isolated packages. The team must support a distinct toolchain and libraries. |
| Conversation API and MCP tool server | Node.js, TypeScript and Fastify | Go; Java/Spring Boot | TypeScript provides shared language skills across API and tool-schema work; Fastify supports focused HTTP services. Node test, package and build choices remain TBD. Conversation and MCP remain separate service boundaries and builds. |
| Agent orchestration and knowledge retrieval | Python and FastAPI | TypeScript; Java/Spring Boot | Python fits the planned model orchestration and retrieval ecosystem; FastAPI provides typed HTTP interfaces. Dependency isolation and reproducible environment management must be established per service. |
| Airline Core | Java 21 and Spring Boot | Go; Python | Java 21 is the agreed baseline in project context. Spring Boot is proposed for the deterministic domain API and mature transaction and test support. Its runtime and build footprint is higher than a small Go service and must be measured against the workload. |

Testing and build isolation are service-local requirements, not benefits assumed from a framework. Each implementation must have its own build and test commands and must not require compiling sibling service source. Contracts are shared through versioned artifacts or repository contracts, not by sharing service implementation.

The main trade-off is polyglot operational cost: more toolchains, dependency updates, CI images and hiring or support needs. Keep the stack limited to the workloads already identified, standardize repository conventions and CI evidence, and review the cost before adding another language.

Operating cost is qualitative at this stage. Go generally keeps small gateway and worker processes lean but adds a separate toolchain. Java/Spring Boot has a larger runtime and build footprint, so Airline Core needs measured resource sizing. Node.js and Python require maintained runtimes and isolated dependencies per service. The React portal can be delivered as static assets, but its build and browser-test pipeline still needs ownership. No monthly cost comparison is credible until deployment environment, traffic, scaling and support assumptions are agreed.

## Alternatives

1. **Use one language for every service.** This simplifies toolchains but weakens the intended fit for the Python AI ecosystem and Go gateway/worker workloads. Reconsider if the team cannot support the proposed stack or independent build evidence is poor.
2. **Use the listed polyglot stack.** Recommended because it follows the current project context and gives each workload an owner and runtime boundary. It adds ongoing toolchain and support cost.
3. **Choose a runtime per service only when implementation begins.** This postpones cost, but leaves Phase 0 architecture and repository boundaries without a stable target. The current mapping remains proposed and may be revised with evidence.

## Consequences and verification

- Runtime versions beyond Java 21, framework versions, package managers and build tools are TBD; this ADR does not invent version commitments.
- Measure build time, memory and request behavior using agreed workloads before making performance or cost claims. Current numerical NFR targets are TBD.
- Verify each service can build and test independently from a clean checkout. No service build manifests or runnable tests currently exist.
- Keep deterministic airline business rules in Airline Core. Model or framework choice does not grant access or operational authority.
- Review the stack if independent build evidence, workload tests or team support costs contradict the proposed fit.

## References

- [Project context](../00-context/project-context.md)
- [Service catalog](../02-architecture/service-catalog.md)
- [Non-functional requirements](../01-product/non-functional-requirements.md)
- [Issue #17](https://github.com/PubuduC/aeromind-ai/issues/17)
