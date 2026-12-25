# ADR-0004: Multi-provider identity federation

## Status

Proposed; pending product, security and architecture review. Tracked by [issue #220](https://github.com/PubuduC/aeromind-ai/issues/220). This ADR documents target design only; no provider integration is implemented.

## Context

AeroMind needs to support customer identity from Google Identity Platform (GIP) and Microsoft Entra External ID while keeping airline services independent of provider-specific claims. The channel gateway is the centralized authentication boundary in the target architecture, while resource-owning services remain responsible for object and business authorization. Customer and workforce identity have different trust and lifecycle needs and must not be conflated.

The providers expose different token and tenant models. GIP issues OIDC-compatible ID tokens that a backend can verify. Entra-protected APIs use access tokens, whose audience and tenant must be validated. A generic “JWT accepted from either provider” rule is therefore insufficient.

## Decision proposal

1. Use OIDC Authorization Code with PKCE for browser customer sign-in. Support GIP and Entra External ID through provider-specific adapters at the first-party Channel Gateway. Do not introduce a third-party identity broker in the initial design.
2. Configure an explicit allowlist of provider, issuer, audience, and AeroMind tenant bindings. Validate signature, issuer, audience, expiry and provider-specific token type before accepting a credential. Resolve the AeroMind tenant from trusted configuration and validated claims; never trust an unsigned tenant header or a model-produced identity.
3. Normalize accepted identities into a short-lived, integrity-protected internal principal context with stable `(issuer, subject)` identity and resolved AeroMind tenant. Do not forward an external token as a universal internal credential. Gateway-to-service calls use workload identity separately from end-user context.
4. Require each receiving service to validate the caller and each resource-owning service to make the final function, object and business authorization decision. Gateway authentication does not grant access to a reservation or other resource.
5. Do not link accounts by email alone. Any future account linking requires an explicit, authenticated linking flow and an auditable record owned by a designated identity component.
6. Do not make direct SAML termination at the gateway part of the baseline. A customer may federate SAML upstream to a supported GIP or Entra configuration where the provider supports that path. Reassess direct SAML if a concrete customer requirement cannot be met upstream.
7. Keep customer and workforce clients, issuer configuration and role mapping separate. Workforce provider and staff access policy remain TBD; customer-provider support does not imply workforce sign-in support.
8. Delegate authentication MFA to the configured IdP, but require Product and Security to define assurance mapping and step-up for sensitive operations. Application authorization and human approval requirements continue to apply regardless of provider MFA.

## Decisions still required

| Decision | Owner | State |
| --- | --- | --- |
| Customer and workforce journeys | Product and Security | Customer federation is in scope for the target design. Workforce sign-in and role mapping are out of the Phase 1 customer journey; workforce provider is TBD. |
| Tenant-to-issuer configuration ownership and change approval | Platform operates the configuration; Security approves trust changes | Per-tenant issuer, audience and tenant bindings must be allowlisted, reviewed and audited. Storage mechanism and exact change workflow are TBD before implementation. |
| Provisioning, deprovisioning, account recovery and explicit account-link lifecycle | Product owns customer lifecycle policy; Security reviews abuse and recovery controls | Provider identity is keyed by `(issuer, subject)`. No email-only automatic linking. Exact lifecycle and recovery behavior are TBD before implementation. |
| MFA assurance mapping and step-up triggers | Security defines assurance; Product defines sensitive customer journeys | Provider MFA is used. The owning service enforces any required step-up and authorization; no sensitive write operation is in Phase 1 flight search. Exact assurance levels are TBD before implementation. |
| Internal principal-context schema, lifetime, audience and replay controls | Security and Architecture | TBD before implementation; must be integrity-protected, audience-bound, short-lived and protected against replay. |
| Audit event policy and retention | Security owns event and retention policy; Platform implements approved storage/access controls | Minimum event content is described in the security architecture. Retention period, export and incident access are TBD before implementation. |
| Direct customer SAML need beyond upstream federation | Product | Not in baseline. Reassess only against a concrete customer requirement that cannot be met through upstream federation. |

## Consequences

- Provider-specific validation remains isolated at the gateway, while downstream services consume a normalized principal and independent workload identity.
- Tenant configuration becomes security-sensitive control-plane data and needs an explicit owner, review path and audit trail before implementation.
- The design avoids treating an ID token and an API access token as interchangeable. Each provider adapter must enforce the token profile required by its flow and API audience.
- Workforce access and account lifecycle cannot be inferred from customer federation configuration.
- Provider integration is blocked until the TBD decisions above that affect token trust, tenant isolation or account lifecycle are assigned and resolved.

## Verification plan

Use synthetic credentials and identities. For both provider adapters, cover an accepted configured token and denial for unknown issuer, invalid signature, wrong audience, expired token and mismatched tenant. Also verify a valid principal cannot access another tenant’s object, and denied requests have no business side effects or success events. Test audit output for minimum necessary metadata and absence of credentials or customer content. These are design acceptance cases; no provider credentials or integration tests exist yet.

## References

- [Issue #220: Define multi-provider identity federation](https://github.com/PubuduC/aeromind-ai/issues/220)
- [Security architecture](../02-architecture/security-architecture.md)
- [Google Identity Platform authentication](https://cloud.google.com/identity-platform/docs/concepts-authentication)
- [Google Identity Platform multi-tenancy](https://cloud.google.com/identity-platform/docs/multi-tenancy)
- [Microsoft Entra External ID authentication methods](https://learn.microsoft.com/en-us/entra/external-id/customers/concept-authentication-methods-customers)
- [Microsoft Entra claims validation](https://learn.microsoft.com/en-us/entra/identity-platform/claims-validation)
- [Microsoft Entra OAuth 2.0 authorization code flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow)
