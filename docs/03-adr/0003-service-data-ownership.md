# ADR-0003: Service data ownership

## Status

Proposed; pending architecture review. Logical ownership is recommended here; production physical isolation and exact stateless-service persistence are not yet approved.

## Context

Each business fact needs one authoritative owner. Direct cross-service database access would couple schemas, credentials and migrations and make service extraction unsafe. The container architecture proposes PostgreSQL, pgvector and Redis but leaves physical database isolation and some state ownership unresolved. No application stores or migrations exist yet.

## Proposed decision

Assign every durable business record to one service. That service alone owns its schema, credentials, migrations and writes. Other services use versioned APIs or approved events; they do not read or write the owner’s database directly.

| Service | Proposed authoritative state or primary store | State model |
| --- | --- | --- |
| Web Portal | No durable business store. Browser state is ephemeral. | Client only; customer and identity records are outside this service unless a later decision assigns them. |
| Channel Gateway | None. | Stateless request routing and correlation. |
| Conversation Service | Service-owned PostgreSQL database for conversations and messages when persistence is introduced. | Stateful; exact retention and migration policy TBD. |
| Agent Orchestrator | None for the initial request flow. | Stateless coordination is the default. If durable checkpoints are required, assign them to an explicit owner and store before implementation. |
| Airline Core | Service-owned PostgreSQL database for airline domain records, flight data and later reservation state. | Authoritative for airline rules and owned domain writes. Phase 1 uses synthetic data. |
| Knowledge Service | Service-owned PostgreSQL database with pgvector for approved documents, provenance, chunks and embeddings. | Owns the searchable knowledge corpus and its ingestion state. |
| MCP Tool Server | Proposed service-owned PostgreSQL store for tool-execution audit metadata. Tool definitions and non-secret configuration are versioned; secrets remain external. | Stateful only for audit evidence; no business records. Record the minimum redacted metadata required by security policy. Fields and retention remain TBD under #21/#125. |
| Notification Service | Service-owned PostgreSQL database for delivery attempts and deduplication state. | Stateful worker. Exact retention and delivery semantics TBD. |

For local development, permit one PostgreSQL process only if each stateful service has a separate logical database or schema, separate credentials and service-owned migrations. No shared application credential or cross-service schema access. Production deployment may use separate database instances or managed services based on security, recovery, workload and cost evidence; that physical topology remains TBD.

Redis, if adopted, is an ephemeral cache or coordination aid with a named owning service and expiry behavior. It must not become an undocumented authoritative store. The event broker is transport, not a substitute system of record; topic ownership and retention follow the event contract and producer responsibility.

Where a service publishes an event about a database transaction, the service must not claim the event is committed independently of its source-of-truth write. Use an outbox or an equivalent reliability mechanism when required by the selected delivery design. Consumers must tolerate duplicate delivery and maintain their own projections. Those projections are eventually consistent and never override the authoritative owner. Broker choice and delivery guarantees remain TBD.

## Alternatives

1. **One shared database and credentials.** Rejected because any service could silently depend on or mutate another service’s records, coupling migrations and permissions.
2. **Separate logical ownership within a shared local PostgreSQL process.** Recommended for local development; it supports service-owned schemas and credentials without requiring a database instance per service.
3. **A separate physical database instance for every service in all environments.** This provides stronger isolation but adds operational and cost burden before workload and security needs are known. Evaluate for production rather than assuming it now.

## Consequences and verification

- Service-owned migration tooling, database credentials and access checks are required before stateful services are implemented.
- Verify with negative tests that one service identity cannot read or mutate another service’s store. Verify migrations affect only the owning store.
- Verify event consumers handle duplicate and delayed messages when asynchronous flows are introduced; measure and document projection freshness against agreed workload requirements.
- Retention for MCP security audit evidence and notification records, ownership of agent checkpoints and any server-side browser identity state remain TBD and block those capabilities from being treated as implementation-ready.
- Issue #19 resolves the ownership baseline. Production isolation, retention and event delivery details require workload, privacy and security decisions before release.

## References

- [Service catalog](../02-architecture/service-catalog.md)
- [Container architecture](../02-architecture/container-architecture.md)
- [Non-functional requirements](../01-product/non-functional-requirements.md)
- [Issue #19](https://github.com/PubuduC/aeromind-ai/issues/19)
