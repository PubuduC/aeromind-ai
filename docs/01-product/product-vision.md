# AeroMind AI product vision

## Vision

Help airline customers find relevant flights and understand airline policies through clear, grounded conversations. Give airline operators a traceable way to review disruption recommendations before any consequential action is taken.

AeroMind AI combines conversational access with airline-owned business rules and data. AI can interpret requests and summarize evidence. Airline services remain authoritative for flight availability, policy sources and operational actions. Sensitive actions require authorization and human approval.

## Users and needs

| User | Need |
| --- | --- |
| Airline customer | Find flights using ordinary language, understand available options and receive answers tied to airline information. |
| Airline operations staff | Review disruption cases, affected reservations and proposed alternatives, then approve or reject actions with an audit trail. |
| Support agent | Understand the customer’s context and take over when automated assistance is insufficient. |
| Engineering and product teams | Build independently testable capabilities with clear service ownership, versioned contracts and evidence of quality. |

The initial MVP focuses on the customer flight-search journey. Operator workflows and support handoff are planned for later phases.

## MVP scope

### In scope for Phase 1

- Customer enters a flight-search request in the web portal.
- The conversation flow interprets the request and calls the airline core through the planned service interfaces.
- The airline core returns matching flight options from synthetic data.
- The portal presents returned options and clear loading, empty and error states.
- The journey can be started locally using the documented development workflow.
- Tests demonstrate a successful search and relevant failure behavior.

The intended flow is a planning description. Runtime details and contracts remain subject to the approved architecture and interface specifications.

### Out of scope for the Phase 1 MVP

- Creating or changing reservations.
- Payments, refunds or ticket issuance.
- Automated flight-disruption actions.
- Customer messaging through email or WhatsApp.
- Production airline data or real customer information.
- Production cloud deployment and live operations.
- Autonomous execution of sensitive actions.

These capabilities belong to later roadmap phases or require a separate approved scope.

## Goals and measures

| Goal | User or engineering outcome | Measure and evidence |
| --- | --- | --- |
| Return useful flight options | Customers can find matching flights and understand when no results exist. | Verify expected matches, empty results and invalid requests against deterministic synthetic fixtures. Quantitative quality targets are TBD. |
| Keep answers grounded | Flight details reflect airline-core results, and policy answers cite trusted source material when retrieval is introduced. | Compare answer claims and citations with supplied fixtures. Phase 2 evaluation targets are TBD. |
| Fail clearly and recoverably | Customers see actionable loading and error states when services fail. | Exercise timeout and dependency-failure cases and verify the observed response at each boundary. Latency and recovery targets are TBD. |
| Keep sensitive actions controlled | Recommendations cannot bypass airline rules, authorization or required human approval. | Test denied actions and inspect side effects and audit evidence as the relevant workflows are introduced. |
| Keep services independently maintainable | Teams can build and test service-owned components with versioned interfaces. | Verify independent builds, contract compatibility and service ownership as implementation work arrives. Release thresholds are TBD. |

## Roadmap boundaries

| Phase | Planned capability |
| --- | --- |
| 0 — Project governance and architecture | Product scope, requirements, engineering workflow and architecture foundation. |
| 1 — Local microservices foundation | Local synthetic-data flight-search journey. |
| 2 — Conversational AI and RAG | Provider and prompt strategy, policy retrieval, citations, conversation history and streaming. |
| 3 — Agentic AI and MCP | Controlled tools, intent routing and specialized agent collaboration. |
| 4 — Enterprise automation | Reservations, event-driven workflows, notifications and human-reviewed disruption handling. |
| 5 — Production AI engineering | Security hardening, AI evaluation, reliability and performance work. |
| 6 — Portfolio release and deployment | Delivery pipelines, deployment architecture, extraction readiness and demonstration. |

The roadmap is a plan, not evidence that a capability is implemented. Phase sequencing and technology choices remain subject to approved issues, specifications and architecture decisions.

## Constraints and open decisions

- Use synthetic airline and customer data in development and examples.
- Keep airline business rules in deterministic services rather than model output.
- Keep data owned by its service and use versioned service contracts.
- Enforce permissions and human approval outside the model.
- Provider selection, quantitative product targets, supported search filters and finalized Phase 1 contracts remain TBD.
- The relationship between direct Phase 1 service integration and later MCP tools requires an architecture decision.

## Success review

This vision is successful when product requirements trace each user goal to a planned capability, acceptance criteria and verification evidence. Review the MVP boundary whenever roadmap scope changes. Record approved quantitative targets in the relevant requirements or evaluation plan rather than inventing them here.

## Related planning

- [Engineering roadmap](https://github.com/users/PubuduC/projects/2)
- [Epic #1 — Project Governance & Documentation](https://github.com/PubuduC/aeromind-ai/issues/1)
- [Issue #5 — Define product vision and scope](https://github.com/PubuduC/aeromind-ai/issues/5)
