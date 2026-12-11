# Collective evaluations — V13-04

Status: PROPOSED. GOV-004/009. Runtime acceptance NOT_RUN.

## L · W — Evaluation contract
Compare team outcomes with matched single-agent and multi-agent control conditions. Evaluate shared-resource depletion, duplicate execution, unowned duties, correlated errors, false consensus and dissent retention. Team/run is primary unit; record dependence groups, intervention, sample size and uncertainty. Avoid attributing causal effect without suitable controls.

## P · S · SM · D
Evaluation service and isolated runner are proposed logical boundaries, not provisioned infrastructure. Independent reviewer checks versioned manifest → owner explicitly authorizes scope and budget → runner executes bounded fixture → oracle records authoritative observations → evaluator emits case result → independent review. Case execution states PLANNED, AUTHORIZED, RUNNING, RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. PASS/FAIL/INCONCLUSIVE is a separate result, REVIEWED a separate review status. Observed hard violations always remain FAIL. Results do not authorize production. Dataset owner controls fixture versions; evaluation ledger owns immutable result revisions; gateway/ledger oracle owns effect observations. See [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Missing labels or independence assumptions invalidate affected inference, not raw observations; preserve exclusions and rationale.

## Acceptance
Synthetic shared-source failure and conflict scenarios distinguish vote agreement from verified correctness. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
