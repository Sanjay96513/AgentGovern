# Evidence schema — V07-02

Status: PROPOSED. GOV-004/010. Runtime acceptance NOT_RUN.

## L · W
Envelope: tenant/project, evidence ID, task ID, producer, observation type, source reference/version, acquired_at, observed_at, digest, freshness bound, confidentiality, inference reference, limitations and validation state. Source payload stored only if permitted. Distinguish claimed and verified provenance.

## P · S · SM · D
Evidence service owns scoped observation and validation records; producers submit through authenticated API; validator records immutable revision and disposition; aggregation consumes qualified references, not raw peer authority. State SUBMITTED → VALIDATING → QUALIFIED/REJECTED/DEFERRED/ESCALATED; qualification may expire or be superseded. Gateway checks applicable evidence obligations alongside permit. Sensitive source data remains domain-owned; retention and access policy apply. Canonical architecture: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); policy obligations: [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
Malformed or unauthorized evidence quarantined; preserve audit without exposing payload.

## Acceptance
Missing source, wrong scope, malformed digest and expired evidence fail validation. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
