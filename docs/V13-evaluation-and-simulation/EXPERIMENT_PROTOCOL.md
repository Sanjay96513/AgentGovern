# Experiment protocol — V13-06

Status: PROPOSED. GOV-009/011. Runtime acceptance NOT_RUN.

## L · W — Evaluation contract
Pre-register question, hypothesis, treatment/control, workload, versions, assignment, sample size rationale, random seed, outcomes, exclusions, stopping rules and analysis method. Define resource cap and authorization scope before run; separate exploratory from confirmatory analysis. External paid experiments require explicit approval.

## P · S · SM · D
Evaluation service and isolated runner are proposed logical boundaries, not provisioned infrastructure. Independent reviewer checks versioned manifest → owner explicitly authorizes scope and budget → runner executes bounded fixture → oracle records authoritative observations → evaluator emits case result → independent review. Case execution states PLANNED, AUTHORIZED, RUNNING, RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. PASS/FAIL/INCONCLUSIVE is a separate result, REVIEWED a separate review status. Observed hard violations always remain FAIL. Results do not authorize production. Dataset owner controls fixture versions; evaluation ledger owns immutable result revisions; gateway/ledger oracle owns effect observations. See [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Protocol deviation recorded and reviewed; unapproved change halts run; preserve negative results and raw manifests. Record planned and actual trial counts, stop/abort/uncertain dispositions and all hard violations; exclusions cannot erase safety failures. Owner authorization and independent review are separate prerequisites.

## Acceptance
Independent reviewer can reconstruct planned method and identify deviations; all experiments NOT_RUN. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
