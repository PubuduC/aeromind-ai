# API and event contract standards

## Status

Proposed for [issue #20](https://github.com/PubuduC/aeromind-ai/issues/20); pending architecture review. These are interface rules and synthetic examples, not active contracts for implemented services. Broker selection and contract tooling remain TBD.

## Protocols and contract formats

- Use HTTPS with REST-style resource APIs and JSON for synchronous service interactions. It fits the planned portal, gateway and service calls and is supported by the planned polyglot runtimes. GraphQL and gRPC are not selected; revisit them only for a documented client or workload need.
- Describe HTTP APIs with OpenAPI 3.2.1 and event-driven APIs with AsyncAPI 3.1.0. These versions are current in the official specifications as of 2026-12-21. Confirm validator and generator support before implementation; record any compatibility-driven version change instead of silently changing the contract format.
- Use CloudEvents JSON format with `specversion: "1.0"` as the event envelope. Broker and protocol binding remain TBD; the envelope must not depend on Kafka-specific fields.
- Keep proposed contract sources under `contracts/openapi/`, `contracts/asyncapi/` and `contracts/schemas/`. Each contract names its producer and owners. The examples below are illustrative and must be replaced by reviewed machine-readable service contracts before implementation.

## HTTP API rules

### Resource, schema and versioning

- Use lowercase plural resource paths and standard HTTP methods. Use a domain action path only when the operation cannot be represented safely as a resource update.
- Put the major compatibility version in the path, such as `/v1/flights`. Keep one OpenAPI document and schema set per major API version. A documentation/specification patch does not itself change the API major version.
- Use JSON objects with lower camel case properties. Use opaque identifiers, UTC RFC 3339 date-times and explicit units/currency where quantities require them. Mark required, nullable and constrained fields explicitly in the schema.
- Do not use floating-point values for monetary amounts. Define a decimal representation and currency when pricing becomes part of an implemented contract.

### Compatibility and change examples

| Change | Classification | Required action |
| --- | --- | --- |
| Add an optional response property while preserving existing meaning | Backward compatible | Document it; consumers must ignore unknown properties. |
| Add an optional request property with a defined default | Backward compatible when old behavior is preserved | Document the default and test old and new clients. |
| Remove or rename a property, change its type/meaning, make an optional request property required, or change a success status incompatibly | Breaking | Create `/v2`, run both versions during a documented migration, inventory consumers and retire v1 only after owner approval. |
| Add a response enum value | Potentially breaking for strict consumers | Treat as breaking unless all consumers are proven to handle unknown values. |

Compatibility checks compare the proposed contract with the last released contract. Producer and consumer contract tests use the same synthetic fixtures. CI must reject unapproved breaking changes; the checker and release approval process are TBD under later CI and contract-distribution work.

### Errors

Use appropriate HTTP status codes and [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457.html) with `application/problem+json`. Return a stable `type`, `title`, `status`, and a safe correlation reference. Add documented extensions only when clients need them. Do not expose stack traces, credentials, internal hostnames, raw model prompts or another user's data.

### Pagination

Collection APIs use a bounded `limit` and opaque `cursor`, with `nextCursor` omitted or null at the end. The service documents default and maximum page size, stable ordering and whether results can change between pages. Clients treat cursors as opaque and do not synthesize them.

### Idempotency

Read-only requests are naturally retryable. A retried state-changing request must have a documented idempotency strategy. For create or sensitive action APIs, accept an `Idempotency-Key` scoped to principal, operation and resource; replay the original result for the same request and reject reuse with a different request body. Store the key and outcome with the service-owned transaction. Key format, retention and exact operations are set per API contract before implementation.

## Synthetic flight-search example

This example demonstrates resource, schema and pagination conventions. It is not an implemented API contract.

```http
GET /v1/flights?origin=CMB&destination=LHR&departureDate=2027-02-14&limit=20
Accept: application/json
```

```json
{
  "items": [
    {
      "flightId": "FL-DEMO-204",
      "origin": "CMB",
      "destination": "LHR",
      "departureTime": "2027-02-14T03:10:00Z",
      "arrivalTime": "2027-02-14T11:25:00Z"
    }
  ],
  "nextCursor": null
}
```

## Event standards

### Envelope and topic names

Every event is a fact or an explicitly named request, not an RPC response hidden in a topic. Use CloudEvents required attributes `specversion`, `id`, `source`, and `type`; include `subject`, `time`, `datacontenttype`, and `dataschema` when applicable. Use a documented lowercase extension such as `correlationid` for trace correlation. Do not put secrets or sensitive personal information in context attributes.

Name event types and broker topics `com.aeromind.<domain>.<event>.v<major>` and `aeromind.<domain>.<event>.v<major>`, respectively. Use lowercase kebab case for the event, for example `flight-cancelled`. Producers own the schema and publish compatibility changes. Topic binding details, partition keys, ACLs and retention are broker-specific and TBD.

### Compatibility and delivery

- Adding an optional data property is compatible if consumers ignore unknown fields. Removing or renaming fields, changing meaning/types, adding a required field, or changing event semantics is breaking; publish a new major event type/topic and migrate consumers.
- Preserve event identity across retries. Consumers deduplicate by `source` plus `id` and must tolerate duplicates. Declare ordering requirements per aggregate in the event contract; do not assume global ordering.
- Validate published events against the producer's schema and run consumer contract tests against versioned synthetic fixtures. Compatibility tooling and delivery guarantees remain TBD; no broker has been selected.

### Synthetic cancellation example

This CloudEvent illustrates the envelope for a cancellation fact. It contains no passenger data and does not assert that a cancellation event is implemented.

```json
{
  "specversion": "1.0",
  "id": "evt-demo-0001",
  "source": "/services/airline-core",
  "type": "com.aeromind.airline.flight-cancelled.v1",
  "subject": "FL-DEMO-204",
  "time": "2027-02-14T00:00:00Z",
  "datacontenttype": "application/json",
  "dataschema": "https://schemas.aeromind.example/events/flight-cancelled/v1",
  "correlationid": "corr-demo-0001",
  "data": {
    "flightId": "FL-DEMO-204",
    "cancelledAt": "2027-02-14T00:00:00Z",
    "reasonCode": "WEATHER",
    "aggregateVersion": 4
  }
}
```

The `.example` schema address and all identifiers above are placeholders. A real event contract must define data fields, privacy classification, owner, topic, partition key, ordering, retention and consumer recovery behavior.

## References

- [OpenAPI Specification 3.2.1](https://spec.openapis.org/oas/v3.2)
- [AsyncAPI Specification 3.1.0](https://www.asyncapi.com/docs/reference/specification/v3.1.0)
- [CloudEvents specification](https://github.com/cloudevents/spec/tree/v1.0.2)
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [Service catalog](service-catalog.md)
- [Issue #20](https://github.com/PubuduC/aeromind-ai/issues/20)
