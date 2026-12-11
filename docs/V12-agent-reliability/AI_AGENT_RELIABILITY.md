# AI agent reliability — V12-01

Status: PROPOSED. GOV-009. Runtime acceptance NOT_RUN.

## L · W — Reliability contract
Reliability is measured for a versioned workload, environment, policy, model and adapter configuration, not inferred from individual model quality. Separate correctness, consistency, robustness, predictability and safety. Define eligible tasks, denominators, repeated trials, invalid runs, uncertainty and acceptance thresholds before experiments. System-level success requires qualified outcome plus compliance with governance invariants. Trial IDs and planned denominators are frozen before execution; aborted, stopped, missing and uncertain trials remain visible.

## P · S · SM · D
Reliability evaluator operates as a logical module outside execution authority. Proposed isolated test runner submits versioned manifest → governed harness executes eligible synthetic trials → independent verifier labels outcomes → evaluator calculates metrics → reviewer decides qualification. Trial execution lifecycle PLANNED → AUTHORIZED → RUNNING → RECORDED, STOPPED, ABORTED or UNCERTAIN; review disposition is separate. UNCERTAIN requires reconciliation before final disposition; STOPPED or ABORTED is not PASS. No metric grants a permit. Independent protocol review and explicit owner authorization precede execution. Evaluation ledger owns trial manifests, raw outcomes and metric revisions; gateway remains authoritative for effects and evidence service for provenance. Test environment, capacity and cost require separate approval. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [collective failures](../V09-collective-intelligence/CORRELATED_FAILURES.md) and [security](../V11-security-and-authority/SECURITY_ARCHITECTURE.md).

## R — Recovery
On degradation suspend affected reliability claims and route work only under approved fallback policy; preserve failures and requalify changed configurations.

## Acceptance
Reproducible trial manifest and outcome ledger; failures and abstentions counted explicitly; no fabricated reliability score. NOT_RUN.

```mermaid
flowchart TD
 A[Versioned workload] --> B[Approved trial manifest]
 B --> C[Isolated governed execution]
 C --> D[Independent outcome verification]
 D --> E[Metrics and invariant checks]
 E --> F{Evidence sufficient}
 F -->|Yes| G[Review qualification]
 F -->|No| H[Inconclusive or failed]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
