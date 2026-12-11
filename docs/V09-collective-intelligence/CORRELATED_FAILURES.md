# Correlated failures — V09-05

Status: PROPOSED. GOV-009. Runtime acceptance NOT_RUN.

## L · W — Contract
Track dependency groups by model/version, prompt, data source, tool/provider, shared memory and execution infrastructure. Evaluate common-mode failures with controlled scenarios; compare individual versus team failure rates with denominators and uncertainty. Diversity is a hypothesis, not evidence of independence.

## P · S · SM · D
Collective intelligence module runs inside proposed governance API; no additional deployment assumed. Coordinator creates scoped round, evidence service qualifies submitted references, aggregator computes recommendation, arbitration resolves eligible conflicts, admission independently evaluates authority. Collective service owns round version, membership, aggregation and recommendation; evidence service owns source records; gateway owns execution outcome. Conditional transitions reject stale revisions. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md) and [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
When shared dependency degrades, suspend affected claims, requalify alternate sources and preserve failed trials; do not average away systemic failure.

## Acceptance
Inject identical faulty source across agents and verify correlation detection and qualification veto; runtime effectiveness unmeasured. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
