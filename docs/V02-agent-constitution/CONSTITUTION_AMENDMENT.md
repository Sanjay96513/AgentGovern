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

Proposal identifies version, rationale, affected policies, risk, migration and rollback. Independent review and owner approval required. Compare-and-swap activation rejects stale concurrent proposals. Existing permits re-evaluated or revoked according to approved change; no retroactive rights expansion. Rollback is newly authorized activation.
## L/P/S/D/R
Owner proposes, reviewer assesses, service activates and records audit, gateway checks version and revocation. Durable application-level version history and one active pointer per scope; transaction semantics in V15. Crash recovery resolves authoritative pointer and audit; unavailable state blocks dispatch.
Acceptance: concurrent activation, missing approval, stale permit and crash.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
