# Constitution amendment — V02-05
Status PROPOSED; GOV-001/011. NOT_RUN.
## W/SM

```mermaid
stateDiagram-v2
 [*] --> DRAFT
 DRAFT --> REVIEW
 REVIEW --> REJECTED
 REVIEW --> APPROVED
 APPROVED --> ACTIVE
 ACTIVE --> RETIRED
 ACTIVE --> REVOKED
```

Proposal identifies version, rationale, affected policies, risk, migration and rollback. Independent review and owner approval required. Compare-and-swap activation rejects stale concurrent proposals. Activation and any eligibility-invalidating change must conditionally write the same applicable authority guards as dispatch claims per V15-04. Existing permits require current-version revalidation; invalidated permits cannot acquire new claims. Earlier committed claims remain in-flight. No retroactive rights expansion. Rollback is newly authorized activation.
## L/P/S/D/R
Owner proposes, reviewer assesses, service activates and records audit, gateway checks version and revocation. Durable application-level version history and one active pointer per scope; transaction semantics in V15. Crash recovery resolves authoritative pointer and audit; unavailable state blocks dispatch.
Acceptance: concurrent activation, missing approval, stale permit and crash.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
