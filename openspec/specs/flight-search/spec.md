# Flight search

## Purpose

Define the Phase 1 customer flight-search behavior over synthetic airline data. This is an approved target baseline, not evidence that any service or UI is implemented.

## Requirements

### Requirement: Return only airline-core flight options

The system MUST present only flight options returned by the authoritative Airline Core for the submitted search. The system MUST NOT invent, infer, or silently substitute flight options.

#### Scenario: Matching options are returned

- **WHEN** a customer submits a valid supported search and Airline Core returns matching synthetic options
- **THEN** the customer receives those options with identifiers matching the Airline Core response
- **AND** the system does not add options that were absent from that response

### Requirement: Represent an empty search result accurately

The system MUST distinguish a successful search with no matches from a service failure and MUST show an empty result state without fabricated options.

#### Scenario: No options match

- **WHEN** Airline Core successfully answers a valid search with no matching options
- **THEN** the customer sees a clear empty state
- **AND** the response is not presented as a service error

### Requirement: Surface flight-search service failures

The customer journey MUST expose loading and service failure states. A retry MUST request fresh results and MUST NOT present stale results as the response to the retried search.

#### Scenario: Search dependency fails

- **WHEN** a required service times out or returns a failure during search
- **THEN** the customer sees a clear failure state
- **AND** the journey provides an appropriate retry path
- **AND** stale results are not presented as results for the failed request

### Requirement: Keep Phase 1 flight search read-only and synthetic

Phase 1 flight search MUST use synthetic airline data and MUST NOT create, modify, or cancel reservations. Airline Core remains the authoritative owner of flight data and matching results.

#### Scenario: Customer searches the synthetic schedule

- **WHEN** a customer performs a Phase 1 flight search
- **THEN** the request is served from the synthetic local data path
- **AND** no reservation state is changed

## Scope notes and unresolved details

- Search fields, validation rules, date and time interpretation, matching rules, sorting, pagination, and result freshness are TBD and must be specified by the versioned contract before implementation.
- The clarification behavior in FR-02 is not baselined here because the product requirements document marks its Phase 1 applicability as an open decision. Until that is decided, a request that cannot be safely represented by the supported search contract must not trigger an unsupported search; the exact customer-facing clarification behavior remains TBD.
- Numeric latency, availability, concurrency, and recovery targets remain TBD under the non-functional requirements.
- This baseline covers no booking, reservation changes, policy retrieval, external airline connectivity, or production identity integration.

## Source requirements

- [FR-01: Flight search](../../../docs/01-product/functional-requirements.md#requirements)
- [FR-02: Missing or ambiguous search details](../../../docs/01-product/functional-requirements.md#requirements) — Phase 1 applicability remains open.
- [FR-03: Empty search result](../../../docs/01-product/functional-requirements.md#requirements)
- [FR-04: Loading and failure states](../../../docs/01-product/functional-requirements.md#requirements)
- [Phase 1 flight-search architecture](../../../docs/02-architecture/container-architecture.md#request-traces)
- [Synthetic flight-search contract example](../../../docs/02-architecture/interface-standards.md#synthetic-flight-search-example)
- [Issue #12: Configure OpenSpec](https://github.com/PubuduC/aeromind-ai/issues/12)
