# Security architecture and trust boundaries

## Status

Proposed for [issue #21](https://github.com/PubuduC/aeromind-ai/issues/21); pending security and architecture review. This defines target controls, not implemented authentication, authorization or audit infrastructure.

## Security principals

| Principal | Trust and intended access | Identity detail still needed |
| --- | --- | --- |
| Customer | Accesses only their own conversations and customer-facing functions. | Identity provider, enrollment and account recovery TBD. |
| Support agent | Accesses assigned customer conversations and approved support functions. | Role names, assignment checks and step-up requirements TBD. |
| Operations specialist | Reviews disruption evidence and may approve only assigned operational actions. | Workforce identity provider, role mapping and approval policy TBD. |
| Service workload | Calls a named service API and receives only the permissions needed for its function. | Workload identity and token/mTLS implementation TBD. |
| Human approver | Approves or rejects a bounded sensitive operation as a named person. | Separation-of-duties and approver policy TBD. |
| External provider | Receives only the minimum information required for its integration. | Provider, data location and contractual controls TBD. |
| Maintainer or administrator | Changes configuration and operates services. | Privileged access, approval and break-glass process TBD. |

The identity provider, role catalog, token format and exact customer/operator flows are decisions for security and product owners. Do not infer them from the personas or planned UI.

## Target identity flow

```mermaid
sequenceDiagram
    actor User as Customer or employee
    participant IdP as Identity provider (TBD)
    participant Gateway as Channel Gateway
    participant Conversation as Conversation Service
    participant Orchestrator as Agent Orchestrator
    participant Owner as Resource-owning service

    User->>IdP: Authenticate when the operation requires identity
    IdP-->>User: Return an identity credential (format and lifetime TBD)
    User->>Gateway: Request with credential over TLS
    Gateway->>Gateway: Validate credential and apply edge controls
    Gateway->>Conversation: Forward verified principal context with integrity protection
    Conversation->>Orchestrator: Call with workload identity and user context when needed
    Orchestrator->>Owner: Request with workload identity and scoped user context
    Owner->>Owner: Check function, object and business authorization
```

This is a proposed flow, not an implemented protocol. A service must not trust user identity fields supplied in an unsigned header or by model output. The resource owner makes the final authorization decision.

## Trust boundaries and enforcement

| Boundary | Main risks | Required controls |
| --- | --- | --- |
| Browser or channel → gateway | Spoofed identity, replay, abuse and resource exhaustion | Authenticate before protected operations; rate-limit by principal and source; validate input; use TLS; return generic errors. |
| Gateway → service | Confused deputy, forged identity context and over-broad service credentials | Authenticate the calling workload; bind credentials to audience and expiry; propagate verified principal context with integrity protection; each receiving service rechecks authorization. |
| Service → service-owned data | Cross-service reads/writes, injection and credential leakage | Owner-only credentials and migrations; least privilege; parameterized access; enforce tenant/object authorization at the owning service. |
| Model or retrieved content → tool execution | Prompt injection, ungrounded recommendation or unauthorized action | Treat model output and retrieved text as untrusted; validate tool schema and arguments; use allowlists; authorize against the verified principal and resource in the tool/service boundary. The model cannot grant permission. |
| Human approval → sensitive action | Approval replay, scope substitution or action after expiry | Bind approval to principal, operation, resource and request digest; enforce expiry and one-time use; reauthorize at execution. Exact approval policy is TBD. |
| Event producer → broker → consumer | Forged/replayed events, over-broad subscriptions and sensitive data exposure | Authenticate producers/consumers; least-privilege topic ACLs; schema validation; idempotent processing; correlate and audit. Broker and binding controls are TBD. |
| Service → LLM, email or messaging provider | Excess data disclosure, unsafe output and provider compromise | Provider allowlist, data minimization, output validation, timeouts and scoped credentials. Provider and permitted data classes are TBD. |
| CI, deployment and operations | Secret exposure, unreviewed configuration and supply-chain compromise | Protected review, secret scanning, pinned/verified build inputs, least-privilege deployment identity and auditable changes. Pipeline controls are not implemented. |

Authentication establishes a principal; authorization is a separate decision. The gateway can enforce edge controls but cannot replace object-level or business authorization in the service that owns the resource. Deny by default when identity, policy or approval evidence is missing.

## Sensitive data and secrets

Use this proposed data classification until product/privacy owners approve a production policy:

| Class | Examples | Minimum handling |
| --- | --- | --- |
| Public | Approved public airline schedules or published policy content | Validate source and license; do not assume public availability makes content trustworthy. |
| Internal | Service configuration without credentials, operational metrics and non-sensitive correlation metadata | Limit to engineering and operations roles; avoid exposing internal topology in customer responses. |
| Customer-sensitive | Customer identity, conversations, travel itineraries, reservation references and support notes | Minimize collection; enforce object-level authorization; encrypt in transit and at rest; redact from logs/traces; do not include in synthetic examples. Provider/model transfer requires explicit approval. |
| Secret | Passwords, API keys, access tokens, private keys and certificates | Keep in managed secret storage or workload identity; never log, return, embed in source or send to model context. Restrict and rotate access. |

- Use synthetic airline and customer data in development, tests and examples. Production data classes, retention and residency need explicit owner decisions.
- Collect and return only fields required for the operation. Do not place credentials, access tokens, raw prompts, full customer records or sensitive tool arguments in logs, traces, event metadata or model context by default.
- Protect data in transit and at rest. Select TLS, database encryption, key management and rotation settings per deployment; this document does not claim infrastructure is configured.
- Keep secrets in an approved secret manager or workload identity system, not source, contract examples, container images, prompts, client applications or logs. Secret-manager choice and rotation interval are TBD.
- Send data to an LLM or messaging provider only after its data handling, region, retention and permitted-field policy is approved. No provider is selected.
- Use redaction and access-controlled retention for audit records. The proposed MCP audit store in [ADR-0003](../03-adr/0003-service-data-ownership.md) should record minimum metadata, not raw customer content. Retention and tamper-evidence mechanism remain TBD.

## Authorization and audit requirements

The service owning a resource makes the final authorization decision for every request. Check both function permission and access to the specific object; never rely only on a caller-supplied user ID, role, object identifier or model-produced claim. Service-to-service calls use a distinct service principal and preserve the verified end-user context where the decision is user-specific.

Record authorization denials, sensitive action requests, approvals/rejections, tool invocations, privileged configuration changes and service identity failures. An audit record should include timestamp, actor/service principal, action, resource reference, decision/outcome, reason code and correlation ID. Exclude secrets and unnecessary personal or prompt data. Protect audit access from the service being audited where practical; define retention and export ownership before sensitive capabilities ship.

## Denied request and approval walkthrough

1. A request with no valid principal receives an authentication failure. A valid principal without permission for the requested function or object receives an authorization denial.
2. The owning service denies before a write, downstream sensitive call or success event. The API returns a safe [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) problem response with a correlation reference.
3. The denial is audited with the minimum metadata above. Logs and traces contain no secret or raw sensitive payload.
4. For a sensitive operation, the owner verifies a current approval bound to the exact principal, operation, resource and request. Missing, expired, replayed or mismatched approval is denied with no side effect.
5. The model may summarize evidence or propose the request. It cannot create approval, change the bound request or call the execution path around the owning service.

## Verification expectations

Before a service is considered ready, use synthetic cases to verify unauthenticated and unauthorized requests fail with no side effects; users cannot access another user's object by changing IDs; model or retrieved prompt injection cannot bypass tool authorization; sensitive operations fail without valid approval; secrets and protected fields do not appear in responses, logs or traces; service identities cannot access unrelated stores; and event consumers reject invalid/unauthorized input safely.

Use [OWASP ASVS 5.0.0](https://asvs.owasp.org/) as the application security verification baseline and [OWASP API Security Top 10 (2023)](https://owasp.org/www-project-api-security/) to review API risks, including object-level authorization, broken authentication, unrestricted resource consumption and unsafe API consumption. Map applicable checks to service-specific acceptance criteria; do not treat these references as a substitute for the threat review.

## Multi-provider identity federation

The proposed provider-neutral design for Google Identity Platform and Microsoft Entra External ID is recorded in [ADR-0004](../03-adr/0004-multi-provider-identity-federation.md) and tracked by [issue #220](https://github.com/PubuduC/aeromind-ai/issues/220). It is a design proposal, not implemented authentication. The gateway is the first-party federation boundary; customer-facing sign-in uses OIDC Authorization Code with PKCE. Provider-specific token profiles must be validated against configured issuer, audience, signature, expiry and tenant before producing an internal principal context. Resource-owning services retain final object and business authorization. Direct SAML at the gateway is not in the baseline; SAML federation may terminate at a supported upstream provider and must be revisited if a customer requires direct support.

## Open decisions

- Customer and workforce identity providers, authentication flows, roles, scopes and account recovery.
- Workload identity mechanism, credential lifetime, key/certificate rotation and delegation format.
- Data classification, provider allowlist, residency, retention and encryption/key-management controls.
- Human approval policy, separation of duties and emergency access.
- Central audit aggregation, tamper evidence, retention and incident alert owners.
- Broker authentication, authorization, topic ACLs and event data classification.
- Identity-federation decisions still requiring named owners: customer versus workforce journeys and workforce provider, tenant-to-issuer configuration ownership, account lifecycle and linking, MFA assurance/step-up mapping, and audit retention. See ADR-0004.

## References

- [Issue #21](https://github.com/PubuduC/aeromind-ai/issues/21)
- [Service catalog](service-catalog.md)
- [System context](system-context.md)
- [Data ownership ADR](../03-adr/0003-service-data-ownership.md)
- [OWASP Application Security Verification Standard](https://asvs.owasp.org/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
