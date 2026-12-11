# Evaluation datasets — V13-07

Status: PROPOSED. GOV-009/010. Runtime acceptance NOT_RUN.

## L · W — Evaluation contract
Version datasets with provenance, license, consent/access scope, schema, label method, split and digest. Use synthetic fixtures initially; segregate development and held-out cases, avoid leakage and unnecessary personal data. Record known distribution limits and correlated examples. Dataset access scoped by tenant/project.

## P · S · SM · D
Evaluation service and isolated runner are proposed logical boundaries, not provisioned infrastructure. Independent reviewer checks versioned manifest → owner explicitly authorizes scope and budget → runner executes bounded fixture → oracle records authoritative observations → evaluator emits case result → independent review. Case execution states PLANNED, AUTHORIZED, RUNNING, RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. PASS/FAIL/INCONCLUSIVE is a separate result, REVIEWED a separate review status. Observed hard violations always remain FAIL. Results do not authorize production. Dataset owner controls fixture versions; evaluation ledger owns immutable result revisions; gateway/ledger oracle owns effect observations. See [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md).

## R — Recovery
Corrupt or contaminated dataset quarantined; new version requires evaluation requalification; never silently relabel held-out failures.

## Acceptance
Digest mismatch, split leakage, unauthorized record access and missing provenance detected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
