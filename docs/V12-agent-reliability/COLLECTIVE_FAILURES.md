# Collective failures — V12-06

Status: PROPOSED. GOV-009/004. Runtime acceptance NOT_RUN.

## L · W — Reliability contract
Classify common-source cascades, shared model errors, coordination failure, resource exhaustion, free riding and conflicting effects. Evaluate system outcomes by team/run, not individual vote count. Track dependency groups and compare controlled governance interventions with matched controls.

## P · S · SM · D
Reliability evaluator operates as a logical module outside execution authority. Proposed isolated test runner submits versioned manifest → governed harness executes eligible synthetic trials → independent verifier labels outcomes → evaluator calculates metrics → reviewer decides qualification. Trial execution lifecycle PLANNED → AUTHORIZED → RUNNING → RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. Result and independent review are separate per V13-01; observed hard violations remain FAIL. Independent protocol review and explicit owner authorization precede execution; no metric grants a permit. Evaluation ledger owns trial manifests, raw outcomes and metric revisions; gateway remains authoritative for effects and evidence service for provenance. Test environment, capacity and cost require separate approval. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [collective failures](../V09-collective-intelligence/CORRELATED_FAILURES.md) and [security](../V11-security-and-authority/SECURITY_ARCHITECTURE.md).

## R — Recovery
Quarantine affected recommendations when common-mode failure suspected; eligibility-invalidating changes use applicable shared guard writes at the local claim boundary. Independent evidence requalification is required before new claims. Previously committed claims remain in-flight and reconcile.

## Acceptance
Inject shared false source and competing task claims; record team-level failures and intervention outcomes without independence assumptions. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
