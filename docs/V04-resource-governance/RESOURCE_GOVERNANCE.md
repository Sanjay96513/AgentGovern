# Resource governance — V04-01

Status: PROPOSED. GOV-002. Runtime acceptance NOT_RUN.

## L · W
Admission evaluates every applicable tenant, project, agent and shared pool limit. Invariant used + reserved + requested ≤ limit for each compatible unit and window. Atomically reserve all applicable ledgers or none; no check-then-write. Critical reserve is separately authorized, not freely borrowable.

## P · S · SM · D
Resource service owns typed ledgers and reservation state; proposed MongoDB atomic transactions require topology qualification. Admission requests reservation; ledger checks limits and writes durable state; gateway validates reservation/fence before dispatch; settlement follows known outcome. Agent cannot mutate counters. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
On unknown commit query reservation ID and authoritative ledger before retry. Unknown consumption stays held.

## Acceptance
Concurrent requests cannot oversubscribe; cross-pool partial allocation rolls back. NOT_RUN.

```mermaid
flowchart TD
 A[Admission request] --> B{Atomic capacity check}
 B -->|Insufficient| C[Defer or deny]
 B -->|Sufficient| D[Hold reservation]
 D --> Q{Fresh confirmed gateway claim}
 Q -->|Denied or unknown| J[No invocation reconcile or safely release]
 Q -->|Yes| E[Gateway dispatch]
 E --> F{Usage known}
 F -->|Yes| G[Settle once]
 F -->|No| H[Hold and reconcile]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
