# Glossary — V00-05

Status: proposed shared vocabulary; exact contract semantics require later module review.

| Term | Meaning |
|---|---|
| Governance | Enforceable authority and constraints |
| Orchestration | Task routing and dependency coordination |
| Principal | Authenticated human, service or agent identity |
| Capability | Scoped operation available through a governed gateway |
| Permit | Bounded authorization tied to identity, task, target and expiry |
| Lease | Time-bounded task ownership |
| Fencing token | Monotonic ownership generation used to reject stale actors |
| Reservation | Capacity held against a budget before consumption |
| Idempotency | Repeated request does not cause duplicate intended effect under stated contract |
| Evidence | Provenance-bearing observation distinct from inference |
| Consensus | Collective conclusion, not proof |
| Reconciliation | Resolve authoritative outcome after uncertainty |
| Admission | Explicit transition allowing bounded activity |
| NOT_RUN | No verified execution of the stated check |

Architecture views not applicable to glossary. No term confers authority independently of policies.

## P01 reconciliation
Permit expiry blocks new local dispatch claims, not outcome reconciliation. A previously committed claim may still reach the provider. DISPATCH_CLAIMED means a durable local claim, not a confirmed external effect. Fence is effective only where enforced; external provider behavior requires qualification. Constitution snapshot is a versioned authority artifact. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [constitution](../V02-agent-constitution/AGENT_CONSTITUTION.md). Status remains PROPOSED; independent review and runtime acceptance NOT_RUN.
