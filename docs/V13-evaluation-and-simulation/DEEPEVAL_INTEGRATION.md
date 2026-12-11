# DeepEval integration — V13-02

Status: PROPOSED. GOV-009. Runtime acceptance NOT_RUN.

## L · W — Evaluation contract
Candidate adapter for model and agent-output evaluation. Map framework case and metric results to neutral case ID, input/expected output, observed output, evidence, score, evaluator identity/version and rationale. Deterministic policy, concurrency and recovery invariants require separate tests. Exact SDK APIs, versions, judge calibration, privacy and license require qualification; no dependency installed.

## P · S · SM · D
Evaluation service and isolated runner are proposed logical boundaries, not provisioned infrastructure. Reviewer approves versioned manifest → runner executes bounded fixture → oracle records authoritative observations → evaluator emits case result → independent review. Case states PLANNED, AUTHORIZED, RUNNING, PASS/FAIL/INCONCLUSIVE, REVIEWED; results do not authorize production. Dataset owner controls fixture versions; evaluation ledger owns immutable result revisions; gateway/ledger oracle owns effect observations. See [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Timeout, malformed judge result or unavailable external judge marks case inconclusive; enforce separate approved evaluation token budget.

## Acceptance
Synthetic adapter contract, missing score, judge disagreement and hard-invariant veto tests. No actual DeepEval execution. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
