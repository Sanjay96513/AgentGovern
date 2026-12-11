# Decision log

Decision status: CONFIRMED means explicit owner direction; PROPOSED requires review; DEFERRED requires a later decision.

| ID | Decision | Status | Rationale |
|---|---|---|---|
| ADR-001 | Standalone, domain-agnostic project | CONFIRMED | Owner explicitly requested applicability to any project |
| ADR-002 | Documentation-first, no application implementation now | CONFIRMED | Agreed next-action scope |
| ADR-003 | Separate governance and orchestration | PROPOSED | Enforceable boundaries |
| ADR-004 | Replaceable Python/FastAPI/MongoDB reference stack, no Redis | PROPOSED | Minimize infrastructure assumptions |
| ADR-005 | Apache 2.0 license | PROPOSED | Adoption requires owner authorization |
| ADR-006 | L/P/W/S/SM/D/R design views | PROPOSED | Consistent review; justify omissions |
| ADR-007 | Deterministic tool-boundary enforcement | PROPOSED | Prompt compliance alone insufficient |
| ADR-008 | Exact version and deployment topology selection | DEFERRED | Qualification and feasibility needed |
| ADR-009 | DeepEval research inspiration only; no dependency or SDK adapter | CONFIRMED | Explicit owner direction 2026-12-11; AgentGovern owns neutral evaluation contracts |

Changes require rationale, alternatives, impact, affected requirements, owner and evidence. No proposed decision is an implementation permit. See [license](../LICENSE.md).
