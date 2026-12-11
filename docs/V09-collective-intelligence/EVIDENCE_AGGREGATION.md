# Evidence aggregation — V09-03

Status: PROPOSED. GOV-004. Runtime acceptance NOT_RUN.

## L · W — Contract
Normalize evidence by proposition, subject, time, scope and units. Cluster common sources and shared model lineage; deduplicate identical artifacts. Apply approved evidence quality and freshness rules; separate source count from agent count. Report coverage and material contradictory observations. Do not infer statistical independence from isolation.

## P · S · SM · D
Collective intelligence module runs inside proposed governance API; no additional deployment assumed. Coordinator creates scoped round, evidence service qualifies submitted references, aggregator computes recommendation, arbitration resolves eligible conflicts, admission independently evaluates authority. Collective service owns round version, membership, aggregation and recommendation; evidence service owns source records; gateway owns execution outcome. Conditional transitions reject stale revisions. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
If provenance cannot be resolved mark dependence unknown; exclude from independence-sensitive criteria or escalate. Never overwrite raw evidence.

## Acceptance
Ten agents citing one source do not count as ten independent observations; expired evidence cannot satisfy freshness. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
