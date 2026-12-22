# Local development architecture

## Status

Proposed for [issue #22](https://github.com/PubuduC/aeromind-ai/issues/22). No Compose file, service build, seed command or health endpoint is implemented. Runtime startup and reset instructions below are design requirements, not verified commands. [Issue #77](https://github.com/PubuduC/aeromind-ai/issues/77) owns clean-start validation.

## Proposed topology

Use Docker Compose from `infrastructure/docker/compose.yaml`. Keep one container per service and data dependency; do not build one shared application container. The local PostgreSQL process may host separate logical databases for stateful services, each with owner-only credentials and migrations, as proposed in [ADR-0003](../03-adr/0003-service-data-ownership.md).

| Profile | Planned components | Purpose |
| --- | --- | --- |
| `phase1` | PostgreSQL, Airline Core, Agent Orchestrator, Conversation Service, Channel Gateway and Web Portal | Synthetic-data flight-search path. Each app starts only after its direct dependencies report ready. |
| `knowledge` | Knowledge Service and its PostgreSQL/pgvector storage | Phase 2 policy retrieval; no policy content or ingest job is implemented. |
| `mcp` | MCP Tool Server and its audit store | Phase 3 tool contracts and audit; tool calls remain unavailable until authorization and audit controls are reviewed. |
| `events` | Kafka or Redpanda and Notification Service | Phase 4 event-driven notification path. Broker choice and provider adapters remain TBD. |
| `cache` | Redis | Optional only when a service has a documented cache use and owner. Redis is not authoritative storage. |

The exact profile names are proposed conventions. Compose dependencies should express health-based startup order, not fixed sleeps. No service should depend on another service's database container credentials.

| Flow | Planned startup dependency order |
| --- | --- |
| Phase 1 flight search | PostgreSQL → Airline Core and its synthetic store → Agent Orchestrator → Conversation Service → Channel Gateway → Web Portal. Only direct runtime dependencies should be encoded in Compose. |
| Phase 2 policy retrieval | PostgreSQL/pgvector → Knowledge Service; then make Knowledge Service available to Agent Orchestrator. |
| Phase 3 tools | MCP audit store → MCP Tool Server; then enable the Agent Orchestrator's MCP client after authorization checks are verified. |
| Phase 4 notifications | Event broker and Notification Service store → Notification Service; then start the approved event producer and provider adapter. |

This order reflects the [container architecture](container-architecture.md). Exact health dependencies must be checked against service behavior before they become Compose `depends_on` rules.

## Proposed host ports

These defaults reserve a reproducible local range. They are not runtime observations; confirm host conflicts and container port configuration during #77.

| Component | Proposed host port | Configuration owner |
| --- | ---: | --- |
| Web Portal development server | 5173 | Web Portal |
| Channel Gateway | 8080 | Channel Gateway |
| Conversation Service | 8081 | Conversation Service |
| Agent Orchestrator | 8082 | Agent Orchestrator |
| Airline Core | 8083 | Airline Core |
| Knowledge Service | 8084 | Knowledge Service |
| MCP Tool Server | 8085 | MCP Tool Server |
| Notification Service health endpoint | 8086 | Notification Service |
| PostgreSQL | 5432 | Local data platform |
| Redis | 6379 | Local data platform |
| Event broker | Host mapping TBD | Broker choice and binding TBD |

Containers should call one another by Compose service name and container port. Host ports are for local tools and browsers, and must be overrideable without changing source. Resource limits, readiness timeouts and final port assignments remain TBD.

## Configuration and synthetic data

- Keep non-secret defaults and documented variable names in a reviewed `.env.example` when Compose is implemented. Developers use a local untracked environment file. Never commit real credentials or copy production configuration.
- Use local-only synthetic credentials and data. Store seed fixtures under `data/synthetic/`; never use customer exports or real airline credentials.
- Seed only an empty local service-owned database, with versioned fixtures and a repeatable command owned by the service. Re-running a seed must either be idempotent or stop with a clear refusal; it must not silently replace developer data.
- Keep provider secrets out of the default profile. External LLM, email, WhatsApp and airline systems are not required for local Phase 1.

## Planned startup, health and reset workflow

These steps describe the future operator workflow; they cannot currently be run because the Compose manifest and service commands do not exist.

1. Check Docker Compose is available and review the local-only `.env.example` values.
2. Validate Compose configuration before creating containers. Start the selected phase profile and its data dependencies.
3. Wait for PostgreSQL health, then apply each service's own migrations. Load synthetic airline fixtures once. Start dependent services in health-checked order.
4. Confirm every selected service reports ready and the documented synthetic smoke check succeeds. A running process alone is not readiness.
5. For a normal stop, remove containers while preserving named volumes. For a full reset, stop the stack, confirm all retained data is synthetic, then explicitly delete only the project's named local volumes and reseed from fixtures. Never prune all host Docker volumes.

Required health distinction:

- **Liveness** says the process can continue running; it must not fail merely because a downstream dependency is temporarily unavailable.
- **Readiness** says the service can accept its documented work, including required schema/migration state and direct dependencies.
- Database readiness uses its native health check. Application probes and readiness thresholds must be set by each service and verified in #77.

## References

- [Container architecture](container-architecture.md)
- [Service catalog](service-catalog.md)
- [Data ownership ADR](../03-adr/0003-service-data-ownership.md)
- [Issue #22](https://github.com/PubuduC/aeromind-ai/issues/22)
- [Clean Compose startup validation #77](https://github.com/PubuduC/aeromind-ai/issues/77)
