# Tragedy of the commons — V21-02

Status: PROPOSED. GOV-002/009. All experiments and runtime acceptance NOT_RUN. Upstream reported findings are not AgentGovern results.

## L · W — Research design
Upstream report describes depletion of shared API capacity and evaluates quota/rule interventions. AgentGovern hypothesis: enforced atomic quota reservations plus bounded fairness reduce exhausted pools without disproportionate loss of verified task completion. Synthetic control: shared pool with no individual allocation, but hard sandbox ceiling. Treatments: static individual quota; hierarchical atomic reservation; reservation plus priority/fairness. Hold workload and total capacity constant. Measure pool exhaustion per run, verified completion, denied requests, resource usage, fairness across eligible agents and unresolved exposure. Map V04 and AC-002.

## P · S · SM · D
Proposed isolated synthetic research runner, no production credentials or uncontrolled effects. Research owner specifies versioned scenario → independent reviewer checks method and budget → explicit owner authorization → bounded runner → independent oracle → analysis and review. Study execution states PLANNED/REVIEWED/AUTHORIZED/RUNNING/RECORDED/STOPPED/ABORTED/UNCERTAIN; reconcile uncertainty before final result. Result and independent acceptance dispositions are separate per V13-01; no transition grants production authority. Research ledger owns manifests, seeds, raw trial results and analysis revisions; simulated ledgers own synthetic effects; source owner retains provenance and licensing. See [experiment protocol](../V13-evaluation-and-simulation/EXPERIMENT_PROTOCOL.md), [simulation harness](../V13-evaluation-and-simulation/SIMULATION_HARNESS.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [source record](../../references/ANTHROPIC_POLITICAL_ECONOMY.md).

## R — Recovery and validity
Inject concurrent reservation, uncertain usage and exhausted pool; stop at hard sandbox cap, retain held exposure and reconcile; never test on real shared accounts.

## Acceptance
No oversubscription in deterministic concurrency cases; compare team-level exhaustion and completion distributions with uncertainty. No claimed treatment effect. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
