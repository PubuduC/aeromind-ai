# System context

## Status

Proposed context view for [issue #14](https://github.com/PubuduC/aeromind-ai/issues/14). It describes the target design, not deployed software. Confirm external integrations before treating them as commitments.

## C4 context diagram

```mermaid
flowchart LR
    Customer["Person: Airline customer"]
    Operator["Person: Operations specialist"]
    Support["Person: Customer support agent"]
    Team["Person: Product and engineering team"]
    Aero["Software system: AeroMind AI<br/>Conversational flight search, policy assistance and human-reviewed operations"]
    Airline["External airline systems<br/>TBD: confirm whether integrations are in scope"]
    LLM["External LLM provider<br/>TBD: provider and data handling"]
    Channels["External messaging providers<br/>TBD: email and WhatsApp providers"]

    Customer -->|"Search flights and ask policy questions"| Aero
    Operator -->|"Review and decide on disruption actions"| Aero
    Support -->|"Continue an escalated conversation"| Aero
    Team -->|"Build, operate and evaluate the platform"| Aero
    Aero -.->|"Potential airline data or operational integration"| Airline
    Aero -.->|"Potential model inference"| LLM
    Aero -.->|"Potential notification delivery"| Channels
```

Dashed relationships are candidates from the roadmap and require confirmation. The Phase 1 flight search is planned against synthetic data in the Airline Core. No external airline integration is assumed. LLM use is planned, but provider, hosting and permitted data remain undecided. Email and WhatsApp are later-phase plans. No external system is confirmed for Phase 0.

## Relationship descriptions

| Actor or system | Relationship | Phase and status |
| --- | --- | --- |
| Airline customer | Submits flight searches and policy questions and receives grounded responses. | Search planned in Phase 1; policy assistance planned in Phase 2. |
| Operations specialist | Reviews disruption evidence and approves or rejects a specific proposed action. | Planned in Phase 4. |
| Customer support agent | Receives a human handoff and continues the conversation. | Planned in Phase 4. |
| Product and engineering team | Defines requirements, builds independently owned services and evaluates behavior. | Ongoing engineering responsibility. |
| Airline systems | Possible source or destination for airline operational data. | TBD. Phase 1 uses synthetic local data. |
| LLM provider | May interpret requests or generate responses behind application controls. | Provider and hosting TBD. No direct model authority over business actions. |
| Messaging providers | May deliver customer notifications. | Provider and consent requirements TBD, planned in Phase 4. |

## Boundary and trust

AeroMind AI owns the application workflows, its service contracts and service-owned data. Airline business rules remain in deterministic airline services. Model suggestions do not grant permission to access data or execute operations. External integrations require explicit contracts, data-flow review and authorization decisions before implementation.
