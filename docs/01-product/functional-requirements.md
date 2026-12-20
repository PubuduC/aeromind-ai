# Functional requirements

## Purpose and status

This is the initial functional requirements baseline for AeroMind AI, supporting [issue #7](https://github.com/PubuduC/aeromind-ai/issues/7). Requirement IDs are stable within this document. Priorities use the roadmap's existing P0–P3 scale, but the product owner has not approved the scale or these assignments. Treat priority as proposed until signed off.

Phase statements describe planned scope. They do not mean the behavior exists.

## Requirements

| ID | Priority | Phase | Requirement | Source scenario | Acceptance and validation |
| --- | --- | --- | --- | --- | --- |
| FR-01 | P1 — proposed | 1 | The customer can submit a flight-search request and receive only flight options returned by the airline core. | UC-01 | With a synthetic fixture containing matching and nonmatching flights, the displayed options match returned IDs. Verify the response against the versioned contract. |
| FR-02 | P1 — proposed | 1 | When required search details are missing or ambiguous, the customer is asked to clarify before a search is made. | UC-01 | Submit incomplete and ambiguous requests. Verify the clarification identifies missing details and no unsupported search is issued. |
| FR-03 | P1 — proposed | 1 | The customer receives a clear empty state when no flight options match. | UC-01 | Search a route/date with no fixture matches. Verify an empty result is shown without fabricated options. |
| FR-04 | P1 — proposed | 1 | The portal reports loading and service failure states and permits an appropriate retry. | UC-01 | Delay and fail a synthetic dependency. Verify loading resolves to a visible error and retry does not display stale results. |
| FR-05 | P2 — proposed | 2 | The customer can ask an airline policy question and receive an answer traceable to approved source content. | UC-02 | Ask about a known synthetic policy. Verify each cited claim maps to retrieved source text. Unsupported answers must be identified as unavailable. |
| FR-06 | P1 — proposed | 4 | A disruption case can present potentially affected reservations and proposed alternatives to an authorized operations specialist. | UC-03 | Use synthetic reservations and disruption data. Verify only eligible records and alternatives meeting the approved constraints appear. Constraints TBD. |
| FR-07 | P0 — proposed | 4 | A consequential disruption action is executed only after an authorized operator approves the exact action. | UC-03 | Attempt execution without permission, after rejection, after approval expiry and after changing action details. Verify each denied path produces no business change. |
| FR-08 | P2 — proposed | 4 | A customer can be handed to support when requested or when automated assistance cannot resolve the request. | UC-04 | Trigger explicit and unresolved handoffs. Verify the customer sees handoff state and the support agent receives only necessary context. |
| FR-09 | P2 — proposed | 0 and ongoing | Each product requirement links to its source scenario, work item and verification evidence. | UC-05 | Select a requirement and follow its links to the scenario, issue and check. Identify any missing or stale link. |

## Priority guide

The project roadmap defines P0 as critical, P1 as high, P2 as medium and P3 as low. These proposed priorities need product-owner confirmation. P0 is reserved for work whose absence blocks a critical safety or delivery outcome. Reassess priorities when scope or dependencies change.

## Open decisions

- Confirm the priority scale and assignments.
- Confirm whether FR-02 is required in Phase 1 or depends on a later conversational capability.
- Define supported flight-search fields and matching rules.
- Define the policy-answer scope and source approval process.
- Define operator roles, approval expiry and disruption eligibility rules.
- Define support handoff channels and context retention.
- Confirm requirement wording, owners and baseline sign-off.

Until confirmed, priorities and proposed later-phase behaviors are not approved commitments.
