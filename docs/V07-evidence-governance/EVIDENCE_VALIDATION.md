# Evidence validation — V07-07

Status: PROPOSED. GOV-004. Runtime acceptance NOT_RUN.

## L · W
Validate schema, producer authority, provenance, digest, freshness, scope, independence requirements and material contradictions. Decision states QUALIFIED, REJECTED, DEFERRED or ESCALATED with reason codes. Qualification is scoped to task/policy snapshot and expires with relevant evidence.

## P · S · SM · D
Evidence service owns scoped observation and validation records; producers submit through authenticated API; validator records immutable revision and disposition; aggregation consumes qualified references, not raw peer authority. State SUBMITTED → VALIDATING → QUALIFIED/REJECTED/DEFERRED/ESCALATED; qualification may expire or be superseded. Gateway checks applicable evidence obligations alongside permit. Sensitive source data remains domain-owned; retention and access policy apply. Canonical architecture: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); policy obligations: [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
Revalidate on source/version or policy change; unknown validator state blocks dependent high-impact execution.

## Acceptance
Stale, tampered, cross-tenant and contradictory evidence cannot satisfy required gate. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
