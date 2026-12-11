# Technical requirements — V00-03

Status: PROPOSED; architecture requirements only, not implementation design.

L: governance decision service, policy and authority, ownership and budgets, evidence, audit and tool gateway. P: replaceable Python/FastAPI and MongoDB reference stack, no Redis; topology and capacity TBD. W: request, validate, reserve, permit, execute, reconcile. S: adapter requests decision; governance binds task, identity, capability, target, limits and expiry; gateway revalidates before effect. SM: coarse request projection follows V01-01; includes RECEIVED, DENIED, DEFERRED, PERMITTED, EXPIRED, EXECUTING, VERIFIED, UNCERTAIN and ESCALATED. EXECUTING requires confirmed local dispatch claim, not proof of provider invocation. Task, permit and operation lifecycles remain distinct. D: logical ownership follows V15-05: permit authority issues/revokes, gateway conditionally claims and owns intents/outcomes, coordination owns leases, resource module owns budgets, audit owns event history; transaction coordinator executes scoped atomic commands without independent authority; domain owns business state; tenant isolation mandatory. R: bounded retries, stale-fence rejection, uncertain-effect reconciliation, escalation and no blind replay.

```mermaid
flowchart LR
 A[Project adapter] --> B[Governance decision]
 B --> C[Durable state]
 B --> D[Tool gateway]
 D --> E[Domain system]
 D --> F[Audit and recovery]
```

Requirements: deterministic authorization, atomic reservation/ownership, durable correlation IDs, versioned contracts, scoped credentials and fail-closed behavior. MongoDB transaction topology, indexes, external-effect idempotency and provider capabilities require qualification. No runtime evidence. [Traceability](../../planning/REQUIREMENT_TRACEABILITY.md).

## P01 reconciliation
Proposed modular monolith and isolated gateway worker. MongoDB transaction topology requires qualification; external effects cannot be atomic with local transactions. Durable intent and reconciliation mandatory; no blind replay. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md). Status remains PROPOSED; independent review and runtime acceptance NOT_RUN.
