# Collective decision model — V09-04

Status: PROPOSED. GOV-004/005/009. Runtime acceptance NOT_RUN.

## L · W — Contract
Decision record contains alternatives, evidence references, observations, inferences, calibrated probability only where qualified, dissent, aggregation version, constraints and proposed disposition. Deterministic hard constraints filter alternatives before ranking. Recommendation is separate from subsequent admission and human approval.

## P · S · SM · D
Collective intelligence module runs inside proposed governance API; no additional deployment assumed. Coordinator creates scoped round, evidence service qualifies submitted references, aggregator computes recommendation, arbitration resolves eligible conflicts, admission independently evaluates authority. Collective service owns round version, membership, aggregation and recommendation; evidence service owns source records; gateway owns execution outcome. Conditional transitions reject stale revisions. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Tie or unresolved material conflict follows approved arbitration/defer route. Changed policy, context or evidence invalidates affected recommendation.

## Acceptance
High-scoring prohibited alternative never advances; absent calibration cannot produce a qualified numerical probability. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
