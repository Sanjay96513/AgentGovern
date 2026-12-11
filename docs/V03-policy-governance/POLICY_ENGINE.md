# Deterministic evaluation — V03-01

Status: PROPOSED. GOV-001/005. All runtime acceptance NOT_RUN.

## L · W — Contract and workflow
Input: principal, scope, capability, target, task, active constitution/policy versions, context digest and clock. Evaluate applicable hard constraints, explicit denies, permissions and obligations; default deny. Return decision, reason codes, matched rule IDs, obligations and snapshot digest. No model-generated authorization.

## P · S · SM · D
Policy service in proposed API; isolated gateway is enforcement boundary. Request → validate → evaluate → decision → gateway revalidation. Policy service owns scoped immutable versions and active pointer; only authorized activation mutates pointer. Decision is not an execution permit. Canonical physical and execution lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority: [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md).

## R — Recovery
Concurrent activation or unavailable snapshot: block new local claims until authoritative state is resolved. Admission and dispatch claim recheck current policy, authority and context versions using applicable shared guard writes per V15-04. Earlier committed claims remain in-flight.

## Acceptance
Unknown rule, conflicting permit/deny, expired context, changed version: deny or defer; valid scoped request yields eligible decision, not execution permit. All cases NOT_RUN.

```mermaid
flowchart TD
 A[Request] --> B[Resolve active snapshot]
 B --> C{Hard constraints}
 C -->|Fail| D[Deny]
 C -->|Pass| E[Evaluate scoped rules]
 E --> F{Conflict or missing allow}
 F -->|Yes| D
 F -->|No| G[Eligible decision]
 G --> H[Admission and gateway revalidation]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
