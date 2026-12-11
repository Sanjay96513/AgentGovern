# Evaluation design inspiration — V13-02

Status: PROPOSED design; ADR-009 CONFIRMED excludes DeepEval as a dependency. Canonical historical filename retained for stable paths and IDs; no integration implied. GOV-009 / AC-009. Runtime acceptance NOT_RUN.

## L · W
AgentGovern-owned evaluation contracts: case ID, versioned input/expected behavior, observed output, oracle evidence, evaluator identity/version, metric ID, score where applicable, reason and disposition. Use general research ideas, not SDK interfaces. Deterministic invariants and authoritative outcome verification are separate from optional model-assisted qualitative scoring.

## P · S · SM · D
Custom evaluator and isolated runner are proposed logical components. No DeepEval package, SDK, adapter, service or API compatibility requirement. Use approved Pytest/Playwright candidates for deterministic and interface tests; native evaluation records remain framework-neutral. Follow [evaluation lifecycle](EVALS_AI_AGENTS.md); dataset and evaluation ledger own fixtures/results, gateway and provider oracle own effect evidence.

## R
Unavailable evaluator, invalid result or uncertain outcome cannot pass. Preserve raw observations, enforce bounded evaluator resources and require approved rerun.

## Acceptance
Native case schema, deterministic hard-invariant veto, missing score and judge disagreement tests; dependency manifest and import review must confirm absence of DeepEval including transitive dependencies. NOT_RUN.

[Research reference](../../references/DEEPEVAL.md) · [Decision log](../../planning/DECISION_LOG.md) · [Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
