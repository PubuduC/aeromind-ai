# Service catalog and boundaries

## Status

Proposed service map for [issue #16](https://github.com/PubuduC/aeromind-ai/issues/16). Responsibilities describe the target design. Phase 1 work should not be read as evidence of implementation. Resolve TBD ownership before dependent services become Ready.

## Candidate services

| Service | Planned phase | Responsibility and authority | Owned state | Allowed interactions |
| --- | --- | --- | --- | --- |
| Web Portal | 1 | Customer flight-search experience. Later customer and operator views. It does not own airline decisions. | Browser session state only; durable ownership TBD. | Calls the gateway through a versioned client contract. |
| Channel Gateway | 1 | Routes channel requests, applies request limits and propagates correlation. | No durable business state planned. | Forwards to configured service APIs. Does not query service databases. |
| Conversation Service | 1 | Owns conversation APIs and conversation lifecycle. | Conversation and message records planned from Phase 2. | Calls the orchestrator through a versioned API. |
| Agent Orchestrator | 1 | Interprets requests and coordinates response generation. It does not own airline policy or inventory decisions. | Run state and checkpoints are TBD. | Calls Airline Core APIs, later Knowledge Service and MCP tools. Validates model output before tool use. |
| Airline Core | 1 | Authoritative owner of flight search, inventory and later reservation rules. | Airline domain records and migrations. | Exposes versioned APIs and later publishes approved domain events. |
| Knowledge Service | 2 | Ingests approved policy content and retrieves evidence for answers. | Documents, provenance, chunks and vectors. | Exposes retrieval APIs. Does not authorize operational actions. |
| MCP Tool Server | 3 | Exposes validated, authorized tools to agents. | Proposed service-owned PostgreSQL audit metadata; minimum fields and retention TBD in [ADR-0003](../03-adr/0003-service-data-ownership.md). Tool configuration is versioned; secrets are external. | Calls service APIs. It does not access their databases directly. |
| Notification Service | 4 | Consumes notification requests and sends messages through approved channels. | Service-owned PostgreSQL delivery and deduplication state; retention and delivery semantics TBD in [ADR-0003](../03-adr/0003-service-data-ownership.md). | Consumes versioned events and calls provider adapters. |

## Ownership rules

1. Each business fact has one authoritative service owner.
2. A service accesses another service's capability through a versioned API or an approved event contract.
3. Service-owned stores use separate logical ownership, credentials and migrations. Deployment may share a local PostgreSQL process, but service code must not share mutable database access.
4. The model can propose intent or actions. The owning service validates business rules and permissions.
5. Sensitive actions require explicit authorization and, where specified, human approval outside the model.
6. Events communicate committed facts or requests with explicit semantics. Broker selection, ordering and delivery guarantees are TBD pending #20 and #85.
7. Services remain independently buildable. Shared contracts may be versioned and distributed without sharing service implementation.

## Initial interaction map

| Interaction | Direction | Phase | Contract and boundary |
| --- | --- | --- | --- |
| Portal to gateway | Web Portal → Channel Gateway | 1 | Versioned customer-facing API; exact protocol TBD. |
| Gateway to conversation | Channel Gateway → Conversation Service | 1 | Versioned conversation API; correlation and timeout behavior required. |
| Conversation to orchestration | Conversation Service → Agent Orchestrator | 1 | Versioned intent and response contract; exact schema TBD in #20/#74. |
| Orchestration to airline core | Agent Orchestrator → Airline Core | 1 | Flight-search contract. Airline Core remains authority for returned flight data. |
| Orchestration to knowledge | Agent Orchestrator → Knowledge Service | 2 | Retrieval contract returns attributable evidence. |
| Orchestration to tools | Agent Orchestrator → MCP Tool Server | 3 | Validated tool schemas, per-tool authorization and audit requirements. |
| Domain events to notifications | Airline Core or workflow owner → broker → Notification Service | 4 | Producer ownership and event contracts TBD. |

## Reservation change trace

A customer request is interpreted by the Agent Orchestrator, but Airline Core validates the reservation state and airline rules and owns any resulting reservation update. A sensitive operation requires the authorization and human approval defined for that operation. The response returns through the service contracts to the customer. The precise operation, workflow owner, approval policy and API contract remain TBD; this catalog does not claim that reservation changes are implemented.

## Cross-cutting components

- **PostgreSQL:** Planned for service-owned data. Physical database isolation and migration tooling are TBD under #19.
- **pgvector:** Planned inside the Knowledge Service's data ownership boundary.
- **Redis:** Planned for caching or session support. Data owner and authoritative-state role are TBD. It must not become an undocumented shared source of truth.
- **Kafka or Redpanda:** Event broker choice remains TBD. Do not assume one is selected.
- **LLM provider:** Provider and hosting are TBD. Provider adapters must not grant data access or operational authority.
- **OpenTelemetry and monitoring:** Planned for later quality and reliability work. Instrumentation ownership and privacy controls require #23 and #90 decisions.

## Open ownership decisions

- Define durable conversation state versus ephemeral cache ownership.
- Define agent checkpoint ownership and retention.
- Define MCP audit-record owner and retention.
- Confirm whether a separate disruption workflow service is needed or whether Airline Core owns orchestration for reservation actions.
- Identify external airline systems and integration owners. Phase 1 remains synthetic-data only.
- Resolve protocol, broker, deployment and security choices in the linked architecture work.
