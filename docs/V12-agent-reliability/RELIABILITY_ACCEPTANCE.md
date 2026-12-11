# Reliability acceptance — V12-08

Status: PROPOSED. GOV-009/011. Runtime acceptance NOT_RUN.

## L · W — Reliability contract
Pre-register workload and thresholds with owner; hard safety invariants require no observed violations in specified negative cases, plus independent review of coverage. Statistical targets for completion, calibration and recovery remain proposed until sample size and risk tolerance approved. Separate design acceptance, experiment acceptance and runtime admission.

## P · S · SM · D
Reliability evaluator operates as a logical module outside execution authority. Proposed isolated test runner submits versioned manifest → governed harness executes eligible synthetic trials → independent verifier labels outcomes → evaluator calculates metrics → reviewer decides qualification. Trial execution lifecycle PLANNED → AUTHORIZED → RUNNING → RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. Result and independent review are separate per V13-01; observed hard violations remain FAIL. Independent protocol review and explicit owner authorization precede execution; no metric grants a permit. Evaluation ledger owns trial manifests, raw outcomes and metric revisions; gateway remains authoritative for effects and evidence service for provenance. Test environment, capacity and cost require separate approval. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [collective failures](../V09-collective-intelligence/CORRELATED_FAILURES.md) and [security](../V11-security-and-authority/SECURITY_ARCHITECTURE.md).

## R — Recovery
Failed or inconclusive cases remain open; corrective change requires new baseline and regression evidence. No automatic promotion from aggregate score.

## Acceptance
Acceptance packet binds exact versions, evidence, limitations, reviewer and disposition; unknown or unrun tests cannot pass. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
