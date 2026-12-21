# Container architecture

## Status

Proposed target view for [issue #15](https://github.com/PubuduC/aeromind-ai/issues/15). Containers below are planned, not implemented. Protocol details and some external dependencies remain TBD.

## C4 container diagram

```mermaid
flowchart LR
    Customer["Person: Customer"]
    Operator["Person: Operations specialist"]
    Support["Person: Support agent"]

    Web["Container: Web Portal<br/>React and TypeScript"]
    Gateway["Container: Channel Gateway<br/>Go"]
    Conversation["Container: Conversation Service<br/>Node.js, TypeScript and Fastify"]
    Orchestrator["Container: Agent Orchestrator<br/>Python and FastAPI"]
    Core["Container: Airline Core<br/>Java 21 and Spring Boot"]
    Knowledge["Container: Knowledge Service<br/>Python and FastAPI"]
    MCP["Container: MCP Tool Server<br/>Node.js and TypeScript"]
    Notify["Container: Notification Service<br/>Go"]

    ConversationDB[("Conversation-owned PostgreSQL<br/>Phase 2 plan")]
    CoreDB[("Airline Core-owned PostgreSQL<br/>Phase 1 plan")]
    KnowledgeDB[("Knowledge-owned PostgreSQL + pgvector<br/>Phase 2 plan")]
    MCPAuditDB[("MCP-owned PostgreSQL audit metadata<br/>Phase 3 proposal; fields and retention TBD")]
    NotificationDB[("Notification-owned PostgreSQL delivery and deduplication<br/>Phase 4 proposal; retention TBD")]
    Redis[("Redis cache<br/>Ownership and use TBD")]
    Broker[["Kafka or Redpanda<br/>Phase 4 choice TBD"]]
    LLM["External LLM provider<br/>TBD"]
    Email["Email provider<br/>TBD"]
    WhatsApp["WhatsApp provider<br/>TBD"]

    Customer -->|"HTTPS planned"| Web
    Operator -->|"Operator UI TBD"| Web
    Support -->|"Support UI TBD"| Web
    Web -->|"Versioned API; protocol TBD"| Gateway
    Gateway -->|"Versioned API; protocol TBD"| Conversation
    Conversation -->|"Versioned API; protocol TBD"| Orchestrator
    Conversation -->|"Own conversation state"| ConversationDB
    Conversation -.->|"Cache use TBD"| Redis
    Orchestrator -->|"Provider adapter; contract TBD"| LLM
    Orchestrator -->|"Flight search contract TBD"| Core
    Orchestrator -.->|"Policy retrieval contract TBD"| Knowledge
    Orchestrator -.->|"MCP client; Phase 3"| MCP
    Knowledge -->|"Own documents and vectors"| KnowledgeDB
    Core -->|"Own airline domain state"| CoreDB
    MCP -->|"Redacted tool audit metadata"| MCPAuditDB
    Notify -->|"Delivery and deduplication state"| NotificationDB
    Core -.->|"Versioned events, Phase 4"| Broker
    Broker -.->|"Notification consumer, Phase 4"| Notify
    Notify -.-> Email
    Notify -.-> WhatsApp
```

Solid arrows indicate planned synchronous request or ownership relationships. Dashed arrows indicate asynchronous events or interactions that are later-phase or still undecided; dashed potential integrations are not confirmed dependencies. Exact transport, persistence schema, Redis owner and provider choices remain TBD. Compose, cluster and cloud deployment are not shown as implemented runtimes.

## Request traces

### Phase 1 flight search

```text
Customer → Web Portal → Channel Gateway → Conversation Service
         → Agent Orchestrator → Airline Core → synthetic owned data
```

The response follows the versioned contracts back through the same path. No booking write is part of this journey.

### Later policy question

```text
Customer → Web Portal → Channel Gateway → Conversation Service
         → Agent Orchestrator → Knowledge Service → policy source evidence
```

The orchestrator should provide source-backed answers and identify when evidence is unavailable. The policy source and ingestion approval process are TBD.

### Later disruption workflow

```text
Disruption event → owned workflow → operator review
                 → authorized action → notification event
```

Exact event producers, workflow ownership and compensating actions depend on the Phase 4 design. An AI recommendation alone cannot execute a sensitive action.

### Later reservation change

```text
Customer request → Conversation Service → Agent Orchestrator
                 → Airline Core validates policy and reservation state
                 → human authorization where required → confirmed result
```

Airline Core remains the authority for reservation rules and state. The exact operation, authorization policy and API are TBD; no reservation-change capability is implemented by this architecture document.

## Data boundaries

Each data-owning service owns its schema, credentials and migrations. Other services use its versioned API or approved events. They do not read or write another service's database directly. The planned repository boundaries are `apps/web-portal/` and one directory per service under `services/`; those directories are currently scaffolding and do not demonstrate running containers or independent builds. The shared local PostgreSQL instance may host isolated service-owned databases or schemas, pending the database ownership decision in #19. Redis use and ownership remain undecided.
