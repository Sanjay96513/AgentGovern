# AgentGovern OS

Standalone, domain-agnostic governance control plane for AI agents and multi-agent systems. Applicable to software engineering, research, business automation, finance, operations, education and other projects through domain-specific policies and adapters. No dependency on any existing application.

## Mission
Make agent execution accountable, resource-aware, evidence-driven, authorized and recoverable. Governance is separate from orchestration and model inference.

## Scope
Constitution and policy lifecycle; resource budgets; task ownership; responsibility assignment; evidence provenance; conflict arbitration; collective intelligence; scoped tool access; reliability evaluation; audit and recovery. Domain-specific business logic belongs to integrating applications. No universal safety guarantee is implied.

## Architecture (proposed)
```mermaid
flowchart TD
  H[Human authority] --> G[Governance control plane]
  A[Application and agent adapters] --> G
  G --> P[Policy and authorization]
  G --> Q[Ownership and budgets]
  G --> E[Evidence and evaluation]
  P --> T[Governed tool gateway]
  Q --> T
  E --> T
  T --> X[External systems]
  G --> D[Durable governance state]
```

Proposed reference stack: Python, FastAPI, MongoDB without Redis, optional Angular dashboard, Strands/LangGraph adapters, Ollama and external model adapters, MCP, custom AgentGovern evaluation engine, Pytest, Playwright and Docker. These are replaceable implementation choices, not requirements imposed on integrating projects.

## Architectural invariants
- Explicit human authority, least privilege and fail-closed authorization.
- Atomic task ownership, bounded resource admission, fencing and idempotency.
- Independent evidence before aggregation; agreement alone is not proof.
- External effects require scoped permits, outcome reconciliation and escalation when uncertain.
- Governance enforcement must occur at the tool boundary; bypass paths are prohibited.

## Documentation
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Roadmap](ROADMAP.md)
- [Change history](CHANGELOG.md)
- [Agent operating instructions](AGENTS.md)
- [License decision](LICENSE.md)

## Status
Documentation foundation proposed. No runtime implementation, operational guarantees or measured evaluation results. Implementation requires explicit owner authorization.

## Research
- [Anthropic multi-agent political economy](https://github.com/anthropics/multi-agent-political-economy)
- [DeepEval — research inspiration only, not a dependency](https://github.com/confident-ai/deepeval)

## Foundation documentation

- [Complete ordered documentation map](planning/DOCUMENTATION_MAP.md)
- [Planning and scope](planning/PROJECT_SCOPE.md)
- [Documentation standards](planning/DOCUMENTATION_STANDARDS.md)
- [Research index](references/RESEARCH_INDEX.md)
- [Foundation qualification](planning/FOUNDATION_QUALIFICATION.md)
- [V00 product requirements](docs/V00-project-foundation/PRD.md)
