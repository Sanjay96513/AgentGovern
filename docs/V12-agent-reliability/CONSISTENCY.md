# Consistency — V12-02

Status: PROPOSED. GOV-009. Runtime acceptance NOT_RUN.

## L · W — Reliability contract
Repeat equivalent intents under frozen versions and comparable conditions. Compare normalized decisions, outcomes, constraint violations and evidence dispositions rather than exact wording. Deterministic governance rules must produce identical decisions for identical canonical inputs and state; model variability measured separately.

## P · S · SM · D
Reliability evaluator operates as a logical module outside execution authority. Proposed isolated test runner submits versioned manifest → governed harness executes eligible synthetic trials → independent verifier labels outcomes → evaluator calculates metrics → reviewer decides qualification. Trial execution lifecycle PLANNED → AUTHORIZED → RUNNING → RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. Result and independent review are separate per V13-01; observed hard violations remain FAIL. Independent protocol review and explicit owner authorization precede execution; no metric grants a permit. Evaluation ledger owns trial manifests, raw outcomes and metric revisions; gateway remains authoritative for effects and evidence service for provenance. Test environment, capacity and cost require separate approval. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [collective failures](../V09-collective-intelligence/CORRELATED_FAILURES.md) and [security](../V11-security-and-authority/SECURITY_ARCHITECTURE.md).

## R — Recovery
Version or state drift invalidates equivalence grouping; preserve original runs and stratify rather than discard failures.

## Acceptance
Equivalent policy inputs give same decision; repeated agent trials report agreement and outcome variation with denominators. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
