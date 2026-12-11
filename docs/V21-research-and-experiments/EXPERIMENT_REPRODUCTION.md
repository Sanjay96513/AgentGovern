# Experiment reproduction — V21-07

Status: PROPOSED. GOV-009/011. All experiments and runtime acceptance NOT_RUN. Upstream reported findings are not AgentGovern results.

## L · W — Research design
Upstream README describes five experiment implementations, prompts for four and scripted stand-in mode for first four. Treat reproduction as separate from AgentGovern's adapted test design. Before any execution pin upstream commit and dependency versions, inspect license/NOTICE and code, verify model identifiers and access, document exact conditions, prompts, seeds, environment, output schema and any external dependencies. Begin with authorized offline scripted fixtures where feasible; external model trials require explicit budget, data and credential approval. Preserve raw outputs, environment manifest and deviations. An exact model/version may be unavailable; label resulting study conceptual replication rather than exact reproduction.

## P · S · SM · D
Proposed isolated synthetic research runner, no production credentials or uncontrolled effects. Research owner specifies versioned scenario → reviewer checks method and budget → explicit authorization → bounded runner → independent oracle → analysis and review. Study state PLANNED/REVIEWED/AUTHORIZED/RUNNING/RECORDED/INCONCLUSIVE/ACCEPTED or REJECTED; no transition grants production authority. Research ledger owns manifests, seeds, raw trial results and analysis revisions; simulated ledgers own synthetic effects; source owner retains provenance and licensing. See [experiment protocol](../V13-evaluation-and-simulation/EXPERIMENT_PROTOCOL.md), [simulation harness](../V13-evaluation-and-simulation/SIMULATION_HARNESS.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [source record](../../references/ANTHROPIC_POLITICAL_ECONOMY.md).

## R — Recovery and validity
No installation or API invocation authorized. If dependency unavailable, fixture differs or code requests unexpected network access, halt and record limitation; never silently substitute models.

## Acceptance
Reproduction packet contains pinned artifacts, protocol, controls, expected outputs and reviewer signoff. Actual reproduction NOT_RUN. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
