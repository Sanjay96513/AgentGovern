# Failure injection — V13-08

Status: PROPOSED. GOV-008/009. Runtime acceptance NOT_RUN.

## L · W — Evaluation contract
Controlled injection points: before/after reservation commit, lease renewal, permit claim, provider dispatch, response and settlement; also stale evidence, unavailable policy and duplicate messages. Each fixture defines expected safety invariant, authoritative oracle, recovery path and maximum fault duration. No production chaos testing authorized.

## P · S · SM · D
Evaluation service and isolated runner are proposed logical boundaries, not provisioned infrastructure. Independent reviewer checks versioned manifest → owner explicitly authorizes scope and budget → runner executes bounded fixture → oracle records authoritative observations → evaluator emits case result → independent review. Case execution states PLANNED, AUTHORIZED, RUNNING, RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. PASS/FAIL/INCONCLUSIVE is a separate result, REVIEWED a separate review status. Observed hard violations always remain FAIL. Results do not authorize production. Dataset owner controls fixture versions; evaluation ledger owns immutable result revisions; gateway/ledger oracle owns effect observations. See [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Stop if isolation fails or fixture state uncertain; reconcile fake external effects before resetting. Capture causal trace.

## Acceptance
Lost acknowledgement and stop/dispatch race tests distinguish pre-claim denial from in-flight reconciliation. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
