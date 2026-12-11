# AI agent evaluations — V13-01

Status: PROPOSED. GOV-009. Runtime acceptance NOT_RUN.

## L · W — Evaluation contract
Separate deterministic invariant tests from model-output assessment and end-to-end outcome verification. Define case ID, workload version, fixture, expected behavior, evaluator version, severity, oracle and denominator. Run repeated trials for stochastic behavior; record safe refusal and uncertainty separately. Model judges advise, never waive failed hard checks. Native AgentGovern evaluator contracts only; DeepEval is research inspiration under ADR-009, not a dependency. Owner-approved scope and budget plus independent protocol review are required before execution.

## P · S · SM · D
Evaluation service and isolated runner are proposed logical boundaries, not provisioned infrastructure. Independent reviewer checks versioned manifest → owner explicitly authorizes scope and budget → runner executes bounded fixture → oracle records authoritative observations → evaluator emits case result → independent review. Case execution states PLANNED, AUTHORIZED, RUNNING, RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. PASS/FAIL/INCONCLUSIVE is a separate result, REVIEWED a separate review status. A hard violation always yields FAIL even if other evidence is missing. Results do not authorize production. Dataset owner controls fixture versions; evaluation ledger owns immutable result revisions; gateway/ledger oracle owns effect observations. See [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
If evaluator or oracle unavailable, retain FAIL for any observed hard violation; otherwise mark INCONCLUSIVE if evidence insufficient; preserve raw results and re-run only under approved bounded manifest.

## Acceptance
Identical deterministic fixture yields identical policy result; invalid judge response cannot become PASS. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
