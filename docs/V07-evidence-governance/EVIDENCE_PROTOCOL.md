# Evidence protocol — V07-01

Status: PROPOSED. GOV-004. Runtime acceptance NOT_RUN.

## L · W
Collect independent observations before exposing peer conclusions. Separate observation, inference, confidence, contradiction and decision; bind evidence to task, source, acquisition time and digest. Evidence qualification is not authorization. High-impact policies must specify minimum evidence and unresolved contradiction handling.

## P · S · SM · D
Evidence service owns scoped observation and validation records; producers submit through authenticated API; validator records immutable revision and disposition; aggregation consumes qualified references, not raw peer authority. State SUBMITTED → VALIDATING → QUALIFIED/REJECTED/DEFERRED/ESCALATED; qualification may expire or be superseded. Gateway checks applicable evidence obligations alongside permit. Sensitive source data remains domain-owned; retention and access policy apply. Canonical architecture: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); policy obligations: [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
Missing or stale evidence defers or denies as policy requires; do not substitute agreement.

## Acceptance
Unsupported unanimous conclusion cannot qualify when required evidence absent. NOT_RUN.

```mermaid
flowchart TD
 A[Independent submissions] --> B[Provenance and freshness]
 B --> C[Correlation and contradiction checks]
 C --> D{Policy evidence satisfied}
 D -->|Yes| E[Qualified reference]
 D -->|No| F[Defer reject or escalate]
 E --> G[Admission evaluates authority]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
