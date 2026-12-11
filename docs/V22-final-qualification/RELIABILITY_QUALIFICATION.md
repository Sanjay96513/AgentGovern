# Reliability qualification — V22-05

Status: PROPOSED. All experiments and runtime evaluations NOT_RUN.

Separate deterministic invariants, stochastic agent outcome quality and operational recovery. Freeze workload, versions, seeds, treatment/control, oracle, eligible population, exclusion rules and analysis before execution. Report completion, hard violations, safe abstention, false consensus, resource compliance and recovery with raw counts, denominators and uncertainty. DeepEval is research inspiration only under ADR-009; no package, SDK or adapter dependency. AgentGovern-owned evaluators cannot replace deterministic oracle or independent reviewer. Dependency exclusion requires manifest/import/transitive verification before implementation admission. No numerical targets adopted without sample-size rationale and owner review. Preserve planned/attempted denominators and stopped, aborted, uncertain and unattempted trials. Hard-invariant violation is FAIL regardless of aggregate score or missing other observations; independent review is distinct from trial execution.

Upstream research informs hypotheses; free riding was not established as observed failure. Exact upstream revision, license, dependencies and replication remain pending. RPO/RTO, performance and reliability thresholds unqualified.

Acceptance requires approved protocols, bounded synthetic fixtures, independent evidence, explicit disposition of all hard failures and representative domain qualification. No experiment or paid API invocation authorized.

See [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md), [experiment protocol](../V13-evaluation-and-simulation/EXPERIMENT_PROTOCOL.md), [research method](../V21-research-and-experiments/RESEARCH_METHOD.md).

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
