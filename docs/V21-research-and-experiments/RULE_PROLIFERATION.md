# Rule proliferation — V21-03

Status: PROPOSED. GOV-005/009. All experiments and runtime acceptance NOT_RUN. Upstream reported findings are not AgentGovern results.

## L · W — Research design
Upstream report describes accumulating rules and evaluates making rule creation costly. AgentGovern hypothesis: proposal review, versioning, conflict detection and retirement reduce unnecessary active rules while preserving policy coverage. Synthetic control: append-only candidate rules in sandbox; treatments: bounded proposal budget, review/conflict check, explicit retirement with coverage review. Hard safety constraints remain enforced in all conditions. Measure active rule count, redundant/conflicting rules, rule-review cost, decision latency, false denials and invariant violations. Map V03 and AC-005.

## P · S · SM · D
Proposed isolated synthetic research runner, no production credentials or uncontrolled effects. Research owner specifies versioned scenario → independent reviewer checks method and budget → explicit owner authorization → bounded runner → independent oracle → analysis and review. Study execution states PLANNED/REVIEWED/AUTHORIZED/RUNNING/RECORDED/STOPPED/ABORTED/UNCERTAIN; reconcile uncertainty before final result. Result and independent acceptance dispositions are separate per V13-01; no transition grants production authority. Research ledger owns manifests, seeds, raw trial results and analysis revisions; simulated ledgers own synthetic effects; source owner retains provenance and licensing. See [experiment protocol](../V13-evaluation-and-simulation/EXPERIMENT_PROTOCOL.md), [simulation harness](../V13-evaluation-and-simulation/SIMULATION_HARNESS.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [source record](../../references/ANTHROPIC_POLITICAL_ECONOMY.md).

## R — Recovery and validity
Quarantine invalid proposals; no automated retirement of mandatory controls; preserve original policy versions and audit.

## Acceptance
Track policy growth and coverage on identical workloads; unresolved safety conflicts cannot activate; no numerical effect asserted. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
