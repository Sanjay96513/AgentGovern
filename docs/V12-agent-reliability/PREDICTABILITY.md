# Predictability — V12-04

Status: PROPOSED. GOV-009/002. Runtime acceptance NOT_RUN.

## L · W — Reliability contract
Declare expected action classes, permissible state transitions, resource ceilings, latency bands and failure dispositions before run. Compare predicted intervals or categorical outcomes with observed distributions; calibration requires representative held-out data. No numerical confidence accepted without evidence.

## P · S · SM · D
Reliability evaluator operates as a logical module outside execution authority. Proposed isolated test runner submits versioned manifest → governed harness executes eligible synthetic trials → independent verifier labels outcomes → evaluator calculates metrics → reviewer decides qualification. Trial lifecycle PLANNED → AUTHORIZED → RUNNING → RECORDED → REVIEWED or INCONCLUSIVE; no metric grants permit. Evaluation ledger owns trial manifests, raw outcomes and metric revisions; gateway remains authoritative for effects and evidence service for provenance. Test environment, capacity and cost require separate approval. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [collective failures](../V09-collective-intelligence/CORRELATED_FAILURES.md) and [security](../V11-security-and-authority/SECURITY_ARCHITECTURE.md).

## R — Recovery
Drift triggers review of forecast bands and policy assumptions; do not expand budget or permissions automatically.

## Acceptance
Out-of-envelope behavior detected; calibrated metrics reported only for qualified sample and method. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
