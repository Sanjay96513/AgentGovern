# Consensus protocol — V09-02

Status: PROPOSED. GOV-004/009. Runtime acceptance NOT_RUN.

## L · W — Contract
Versioned round states OPEN, SEALED, VALIDATING, AGGREGATING, QUALIFIED, DEFERRED, ESCALATED. Specify quorum in eligible independence groups, decision threshold, required evidence and cutoff before collection. Abstentions and missing submissions are separate from negative votes. No threshold can override policy or authorization.

## P · S · SM · D
Collective intelligence module runs inside proposed governance API; no additional deployment assumed. Coordinator creates scoped round, evidence service qualifies submitted references, aggregator computes recommendation, arbitration resolves eligible conflicts, admission independently evaluates authority. Collective service owns round version, membership, aggregation and recommendation; evidence service owns source records; gateway owns execution outcome. Conditional transitions reject stale revisions. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Late submission is excluded with recorded reason; changed evidence requires requalification under a new revision. No quorum means no qualified consensus.

## Acceptance
Duplicate votes, missing group, invalid source and late evidence cannot inflate quorum. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
