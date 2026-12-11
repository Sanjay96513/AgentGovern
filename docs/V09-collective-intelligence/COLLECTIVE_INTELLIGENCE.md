# Collective intelligence — V09-01

Status: PROPOSED. GOV-004/009. Runtime acceptance NOT_RUN.

## L · W — Contract
A decision round binds tenant/project, task, question, policy version, participants, independence groups, evidence requirements, cutoff and aggregation method. Collect observations before exposing peer conclusions; validate provenance; preserve dissent; aggregate only qualified evidence. Output recommendation, limitations and evidence digest, never an execution permit.

## P · S · SM · D
Collective intelligence module runs inside proposed governance API; no additional deployment assumed. Coordinator creates scoped round, evidence service qualifies submitted references, aggregator computes recommendation, arbitration resolves eligible conflicts, admission independently evaluates authority. Collective service owns round version, membership, aggregation and recommendation; evidence service owns source records; gateway owns execution outcome. Conditional transitions reject stale revisions. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Missing required group, contradictory material evidence or changed snapshot defers/escalates; reopen with new round ID rather than silently mutate submissions.

## Acceptance
Inject unanimous unsupported recommendation; it must not qualify. Repeated runs with equivalent evidence preserve deterministic aggregation where defined. NOT_RUN.

```mermaid
flowchart TD
 A[Open scoped round] --> B[Independent observations]
 B --> C[Seal and validate evidence]
 C --> D[Aggregate with correlation checks]
 D --> E{Evidence obligations met}
 E -->|Yes| F[Qualified recommendation]
 E -->|No| G[Defer or escalate]
 F --> H[Independent admission]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
