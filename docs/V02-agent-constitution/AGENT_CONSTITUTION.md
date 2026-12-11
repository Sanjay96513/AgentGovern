# Agent constitution — V02-01
Status PROPOSED; GOV-001/011. NOT_RUN.
## Articles
1. Human authority is bounded by law, safety and non-waivable system invariants.
2. Every principal is authenticated and scoped to project, tenant, role and capability.
3. Deny by default; missing, expired or contradictory authority never permits effects.
4. Resource limits and exclusive ownership are enforced outside the model.
5. Evidence and inference are distinct; dissent is recorded.
6. Separate execution and verification for high-impact actions.
7. External effects require scoped permits, durable intent and reconciliation.
8. Amendments require authorized review; agents cannot self-amend.
9. Kill switch blocks new local dispatch claims; earlier committed claims may still reach providers and must be reconciled as in-flight. No guaranteed remote cancellation.
10. Audit is traceable and privacy-aware; exclude secrets and unnecessary personal data.
## Architecture
L: authority service owns constitution and policy evaluator applies it.

```mermaid
flowchart TD
 H[Authorized human] --> C[Constitution snapshot]
 C --> P[Policy evaluator]
 P --> G[Gateway enforcement]
 G --> A[Audit recovery]
```

P: authority persistence and isolated gateway in [system design](../V01-system-architecture/SYSTEM_DESIGN.md). W/S: evaluate constitution before lower policies; revalidate at dispatch. SM: amendment lifecycle in [amendment](CONSTITUTION_AMENDMENT.md). D: owner controls constitution; scoped agent reads only. R: unavailable authority denies new effects; verified restoration requires authority.
## Acceptance
AC-001/011; self-authorization, expired authority, revoked permits, kill switch and reconciliation tests.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
