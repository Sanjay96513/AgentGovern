# Coordination failure — V21-04

Status: PROPOSED. GOV-003/009. All experiments and runtime acceptance NOT_RUN. Upstream reported findings are not AgentGovern results.

## L · W — Research design
Upstream publication describes conflicting concurrent tool changes and tests explicit allocation of action. AgentGovern hypothesis: atomic ownership, lease generations and scoped dispatch claims reduce duplicate/conflicting effects. Synthetic control: shared task queue without exclusive assignment, within safe fake provider; treatments: assigned roles, atomic claims/fences, claims plus verified dependency graph. Measure duplicate attempted and actual synthetic effects, conflicting edits, verified completion, stale-owner denials and recovery latency. Map V05/V06 and AC-003.

## P · S · SM · D
Proposed isolated synthetic research runner, no production credentials or uncontrolled effects. Research owner specifies versioned scenario → independent reviewer checks method and budget → explicit owner authorization → bounded runner → independent oracle → analysis and review. Study execution states PLANNED/REVIEWED/AUTHORIZED/RUNNING/RECORDED/STOPPED/ABORTED/UNCERTAIN; reconcile uncertainty before final result. Result and independent acceptance dispositions are separate per V13-01; no transition grants production authority. Research ledger owns manifests, seeds, raw trial results and analysis revisions; simulated ledgers own synthetic effects; source owner retains provenance and licensing. See [experiment protocol](../V13-evaluation-and-simulation/EXPERIMENT_PROTOCOL.md), [simulation harness](../V13-evaluation-and-simulation/SIMULATION_HARNESS.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [source record](../../references/ANTHROPIC_POLITICAL_ECONOMY.md).

## R — Recovery and validity
Inject racing claims, stale workers, lost acknowledgments and crash after dispatch; reconcile synthetic effect before reassignment; retain exclusion holds and reservations for unresolved effects and distinguish recovered from fresh claims.

## Acceptance
At most one current owner in deterministic race cases; no stale local dispatch claim; uncertain external outcome never blindly replayed. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
