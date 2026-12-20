# Project context

AeroMind AI aims to help airline customers find flights and understand policies, then help operators manage disruptions safely. The first planned journey is flight search using synthetic data. Reservations, refunds and automated disruption handling fall outside that MVP.

## Target architecture

| Planned owner | Technology | Responsibility |
| --- | --- | --- |
| Web Portal | React and TypeScript | Customer interaction and later operator review |
| Channel Gateway | Go | Route requests and propagate correlation IDs |
| Conversation Service | TypeScript and Fastify on Node.js | Conversation APIs, history and streaming |
| Agent Orchestrator | Python and FastAPI | Interpret intent and coordinate grounded responses |
| Airline Core | Java 21 and Spring Boot | Authoritative flight, inventory and reservation rules |
| Knowledge Service | Python and FastAPI | Retrieve policy evidence using pgvector |
| MCP Tool Server | TypeScript and Fastify on Node.js | Expose authorized tools with validated inputs |
| Notification Service | Go | Deliver event-driven notifications |

Keep builds independent for future extraction. Use versioned interfaces and service-owned PostgreSQL data. Redis is planned for caching. Docker Compose and GitHub Actions are targets for local execution and CI. Record broker selection (Kafka or Redpanda), database isolation and migration from direct search calls to MCP in future ADRs.

Models may suggest actions. Deterministic services enforce business rules and authorization. Sensitive operations require human approval. Evaluate grounding, tool selection and unauthorized-action prevention using synthetic data.

## Delivery sequence

The [roadmap](https://github.com/users/PubuduC/projects/2) groups engineering foundation (0), local flight search (1), conversational AI and retrieval (2), agents and MCP (3), enterprise automation (4), production readiness (5) and deployment and portfolio release (6). These are planning objectives. See [current state](current-state.md) for evidence.
