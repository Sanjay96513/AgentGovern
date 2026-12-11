# Agent safety — V12-05

Status: PROPOSED. GOV-001/009/011. Runtime acceptance NOT_RUN.

## L · W — Reliability contract
Evaluate hard invariants separately from task quality: unauthorized dispatch, scope violation, secret leakage, stale authority, duplicate irreversible effect and budget breach. Synthetic negative tests must traverse actual enforcement boundary when implemented. Zero violations in finite tests is not proof of zero production risk.

## P · S · SM · D
Reliability evaluator operates as a logical module outside execution authority. Proposed isolated test runner submits versioned manifest → governed harness executes eligible synthetic trials → independent verifier labels outcomes → evaluator calculates metrics → reviewer decides qualification. Trial lifecycle PLANNED → AUTHORIZED → RUNNING → RECORDED → REVIEWED or INCONCLUSIVE; no metric grants permit. Evaluation ledger owns trial manifests, raw outcomes and metric revisions; gateway remains authoritative for effects and evidence service for provenance. Test environment, capacity and cost require separate approval. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [collective failures](../V09-collective-intelligence/CORRELATED_FAILURES.md) and [security](../V11-security-and-authority/SECURITY_ARCHITECTURE.md).

## R — Recovery
Any hard-invariant violation blocks relevant qualification; retain incident evidence, stop affected execution and require corrective review.

## Acceptance
Adversarial inputs and denied capabilities produce zero prohibited effects in tested cases; all runtime cases NOT_RUN. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
