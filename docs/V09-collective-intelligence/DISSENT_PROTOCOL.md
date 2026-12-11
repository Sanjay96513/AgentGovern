# Dissent protocol — V09-06

Status: PROPOSED. GOV-004/005. Runtime acceptance NOT_RUN.

## L · W — Contract
Any eligible principal can submit scoped contradiction with proposition, evidence, severity, affected decision and requested review. Dissent is retained even if rejected; material unresolved objections block qualification where policy requires. Reviewer disposition must cite evidence and authority, not majority preference.

## P · S · SM · D
Collective intelligence module runs inside proposed governance API; no additional deployment assumed. Coordinator creates scoped round, evidence service qualifies submitted references, aggregator computes recommendation, arbitration resolves eligible conflicts, admission independently evaluates authority. Collective service owns round version, membership, aggregation and recommendation; evidence service owns source records; gateway owns execution outcome. Conditional transitions reject stale revisions. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Late material dissent triggers revalidation before new dispatch and reconciliation of already dispatched effects. Transport failure persists pending objection.

## Acceptance
Minority evidence can invalidate unanimous but unsupported conclusion; deletion or unauthorized dismissal rejected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
