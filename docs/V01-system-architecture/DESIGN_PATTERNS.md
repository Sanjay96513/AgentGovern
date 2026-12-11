# Design patterns — V01-06
Status PROPOSED; GOV-002/003/006/008; NOT_RUN.
| Pattern | Application | Constraint |
|---|---|---|
| Ports and adapters | Provider and domain boundary | No gateway bypass |
| Decision/enforcement split | Admission and dispatch | Revalidate |
| Lease and fencing | Ownership | Reject stale actor or reconcile |
| Atomic reservation | Shared resources | Transaction or single-document invariant |
| Durable intent | External effects | No exactly-once claim across systems |
| Circuit breaker | Provider degradation | Never waive authority |
| Versioned snapshots | Policy evidence | Explicit invalidation |

```mermaid
flowchart TD
 A[Intent] --> B[Dispatch]
 B --> C{Outcome}
 C -->|Known| D[Settle]
 C -->|Unknown| E[Reconcile or escalate]
```

L/P/W/S/SM/D/R canonical in [system design](SYSTEM_DESIGN.md). Acceptance: concurrency and fault injection.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
