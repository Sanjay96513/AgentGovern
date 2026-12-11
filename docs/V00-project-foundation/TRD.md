# Technical requirements — V00-03

Status: PROPOSED; architecture requirements only, not implementation design.

L: governance decision service, policy and authority, ownership and budgets, evidence, audit and tool gateway. P: replaceable Python/FastAPI and MongoDB reference stack, no Redis; topology and capacity TBD. W: request, validate, reserve, permit, execute, reconcile. S: adapter requests decision; governance binds task, identity, capability, target, limits and expiry; gateway revalidates before effect. SM: proposed request states RECEIVED, DENIED, DEFERRED, PERMITTED, EXECUTING, VERIFIED, UNCERTAIN; exact transitions in V05/V11/V14/V19. D: governance owns policy, permit, lease, resource ledger and audit; domain owns business state; tenant isolation mandatory. R: bounded retries, stale-fence rejection, uncertain-effect reconciliation, escalation and no blind replay.

```mermaid
flowchart LR
 A[Project adapter] --> B[Governance decision]
 B --> C[Durable state]
 B --> D[Tool gateway]
 D --> E[Domain system]
 D --> F[Audit and recovery]
```

Requirements: deterministic authorization, atomic reservation/ownership, durable correlation IDs, versioned contracts, scoped credentials and fail-closed behavior. MongoDB transaction topology, indexes, external-effect idempotency and provider capabilities require qualification. No runtime evidence. [Traceability](../../planning/REQUIREMENT_TRACEABILITY.md).
