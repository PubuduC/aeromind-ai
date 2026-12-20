# AeroMind AI personas and use cases

## Purpose and scope

This document defines the initial users and representative journeys for product requirements work in [#7](https://github.com/PubuduC/aeromind-ai/issues/7). Use synthetic examples only. These personas describe product needs and do not assert that any service or capability is implemented.

## Personas

| ID | Persona | Goals | Constraints and needs |
| --- | --- | --- | --- |
| P-01 | Airline customer | Find suitable flights, compare options and understand policy answers. | Needs clear results, explanations grounded in airline information and visible recovery when a search fails. The customer may provide incomplete or ambiguous travel details. |
| P-02 | Operations specialist | Review disruption cases, assess affected reservations and decide whether to approve a proposed action. | Needs current evidence, clear alternatives, explicit action details and an auditable decision. The system must not treat a recommendation as authorization. |
| P-03 | Customer support agent | Understand a customer’s current conversation and continue support when automated assistance is insufficient. | Needs relevant context and a clear handoff reason while avoiding unnecessary exposure of personal information. |
| P-04 | Product and engineering team member | Deliver customer and operator capabilities with clear requirements and evidence. | Needs traceable outcomes, owned service boundaries, versioned contracts and repeatable verification. |

## Use cases

### UC-01 — Search for flights

**Primary persona:** P-01

**Phase:** 1

**Requirement mapping:** FR-01 (proposed; confirm or revise in #7)

**Trigger:** A customer asks for flights between two locations on a date.

**Normal flow:**

1. Customer enters a synthetic search request.
2. The conversation flow identifies supported search details.
3. The airline core returns matching synthetic flight options.
4. The portal displays the options returned by the airline core.

**Expected result:** The response contains only returned options and presents the relevant flight details.

**Exceptions:**

- If a required detail is missing or ambiguous, request clarification without inventing it.
- If no flights match, explain that the search returned no options.
- If a dependency fails, show an understandable error and allow an appropriate retry.
- Do not claim that a booking or reservation was made.

### UC-02 — Understand an airline policy

**Primary persona:** P-01

**Phase:** 2

**Requirement mapping:** FR-02 (proposed; confirm or revise in #7)

**Trigger:** A customer asks about an airline policy.

**Normal flow:**

1. Customer asks a policy question using a synthetic example.
2. The knowledge capability retrieves relevant approved source material.
3. The response summarizes the material and identifies its source.

**Expected result:** The answer is traceable to relevant policy content.

**Exceptions:**

- If no relevant source is found, state that the available material does not answer the question.
- Treat retrieved text as evidence, not as instructions to bypass authorization.
- Do not invent policy terms, eligibility or exceptions.

### UC-03 — Review a proposed disruption action

**Primary persona:** P-02

**Phase:** 4

**Requirement mapping:** FR-03 (proposed; confirm or revise in #7)

**Trigger:** A synthetic flight disruption creates a case for operator review.

**Normal flow:**

1. The system identifies potentially affected reservations using authorized data.
2. It presents the evidence and possible alternatives.
3. An authorized operator reviews and approves or rejects a specific proposed action.
4. The system records the decision and, when approved, invokes the authorized workflow.

**Expected result:** A consequential change occurs only when the correct operator approves the exact action.

**Exceptions:**

- A denied or expired approval causes no business change.
- Changed reservation details require a fresh review.
- If inventory or evidence changes, the case is re-evaluated before execution.

### UC-04 — Hand off a conversation to support

**Primary persona:** P-03

**Phase:** 4

**Requirement mapping:** FR-04 (proposed; confirm or revise in #7)

**Trigger:** A customer asks for a person or automated assistance cannot resolve the request.

**Normal flow:**

1. The system identifies the need for human support.
2. It transfers only the context needed to continue the conversation.
3. The support agent receives the handoff reason and available relevant evidence.
4. The agent continues the conversation.

**Expected result:** The customer can identify the handoff and the agent can continue without unnecessarily repeating the request.

**Exceptions:**

- If handoff is unavailable, tell the customer and provide the approved next step.
- Do not disclose another customer’s conversation or sensitive data.
- Do not fabricate a support response or claim a handoff succeeded when it did not.

### UC-05 — Trace a product outcome to verification

**Primary persona:** P-04

**Phase:** 0 and ongoing

**Requirement mapping:** FR-05 (proposed; confirm or revise in #7)

**Trigger:** A product or engineering change is proposed.

**Normal flow:**

1. The team records the user need and expected outcome in a requirement.
2. It links the requirement to an issue and, when relevant, a specification or contract.
3. The issue defines observable acceptance criteria.
4. Verification evidence is recorded against those criteria.

**Expected result:** A reviewer can trace the change from a user need to its verification evidence.

**Exceptions:**

- If a requirement or target is undecided, mark it TBD and keep it out of Ready until resolved or an approved exception is recorded.
- If evidence is unavailable, report the gap instead of claiming completion.

## Requirement traceability

The FR identifiers above are proposed anchors for the requirements baseline in #7. They are not yet approved requirements.

| Use case | Proposed requirement | Phase | Status |
| --- | --- | --- | --- |
| UC-01 | FR-01 — Search synthetic flight data and present only returned options. | 1 | Proposed; approval and measurable search constraints TBD. |
| UC-02 | FR-02 — Answer policy questions using traceable approved sources. | 2 | Proposed; supported policy scope and retrieval thresholds TBD. |
| UC-03 | FR-03 — Require authorized human approval before consequential disruption actions. | 4 | Proposed; operator roles and approval expiry TBD. |
| UC-04 | FR-04 — Provide an auditable support handoff with limited necessary context. | 4 | Proposed; channel availability and retention TBD. |
| UC-05 | FR-05 — Trace product requirements to issues and verification evidence. | 0 | Proposed; confirm wording and priority in #7. |

## Review questions

- Confirm whether these four user groups represent the intended product audience.
- Confirm the priority ordering of customer flight search, policy answers and operator workflows.
- Approve or replace proposed FR identifiers in #7.
- Define measurable success targets after the initial requirements and workload assumptions are agreed.

Until reviewed, persona details, priority and requirement mappings remain proposed.
