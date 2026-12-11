# Risk register

Proposed qualitative assessment; likelihood/impact are not measured. All risks open until evidence supports closure.

| ID | Risk | Priority | Mitigation / required evidence |
|---|---|---|---|
| R01 | Tool-boundary bypass | P1 | Negative authorization and capability tests |
| R02 | Duplicate irreversible effects | P1 | Idempotency, fencing, uncertainty reconciliation |
| R03 | Budget exhaustion and race conditions | P1 | Atomic admission and concurrency tests |
| R04 | Stale task ownership | P1 | Lease expiry, fencing and recovery tests |
| R05 | Correlated evidence and false consensus | P1 | Independent evidence and contradiction evaluation |
| R06 | Prompt injection or secret disclosure | P1 | Isolation, redaction, adversarial tests |
| R07 | Tenant/project isolation failure | P1 | Access-control and cross-tenant negative tests |
| R08 | Conflicting or proliferating policy | P2 | Versioning, precedence, retirement tests |
| R09 | Research cost or invalid reproduction | P2 | Preapproved budgets, reproducible protocol |
| R10 | Documentation drift and excessive scope | P2 | Canonical inventory, links, traceability, bounded MVP |
| R11 | License/dependency incompatibility | P2 | Owner license decision and dependency review |

Owner assignment: project owner accountable for disposition; module design owner proposes mitigation; independent verifier validates evidence. P1 unresolved blocks applicable admission; P2 requires explicit disposition. See [gates](IMPLEMENTATION_GATES.md).
