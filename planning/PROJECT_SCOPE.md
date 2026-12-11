# Project scope

Status: proposed.

## Included
Constitution and policy lifecycle; resource quotas and reservations; atomic task ownership; responsibility assignment; independent evidence; conflict arbitration; collective intelligence; orchestration adapters; security and authority; reliability and evaluations; execution harness; persistence; APIs and dashboard; audit and recovery; deployment design; research reproduction and qualification.

## Excluded
Application-specific business logic, model training, infrastructure procurement, live external effects during documentation, and guarantees of compliance across arbitrary domains.

## Integration boundary
Application supplies authenticated tenant/project identity, task intent, capability descriptors, policies and evidence. Governance returns deny/defer/escalate or a scoped permit, enforced at the tool boundary. Orchestration remains external or adapter-based. Domain owners remain responsible for specialized legal, safety and risk rules. Trust boundaries, version compatibility, tenant isolation and data ownership must be qualified before integration.

## Reference implementation
Python/FastAPI, MongoDB without Redis, optional Angular, Strands/LangGraph, Ollama/provider adapters, MCP, custom AgentGovern evaluation engine, Pytest/Playwright, Docker. Replaceable choices; no dependencies installed or versions selected. DeepEval is research inspiration only, explicitly excluded as a runtime, development, test, optional or transitive dependency and SDK integration.

## Phase boundary
Markdown planning and design only until explicit owner authorization. See [gates](IMPLEMENTATION_GATES.md).
