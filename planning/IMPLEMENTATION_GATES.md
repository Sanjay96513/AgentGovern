# Implementation admission gates

Current authorization: documentation only. No application code, infrastructure, paid API execution, deployments or license adoption.

| Gate | Admission condition | State |
|---|---|---|
| G00 | Foundation and planning reviewed | Pending |
| G01 | Architecture and requirement traceability complete | Closed |
| G02 | Security, data, execution and recovery contracts reconciled | Closed |
| G03 | Documentary links, anchors, Mermaid and independent acceptance | Closed |
| G04 | Owner explicitly approves exact implementation scope, budget, environment and rollback | Closed |
| G05 | Bounded implementation evidence and tests reviewed | Closed |
| G06 | Independent runtime and domain-specific qualification | Closed |

Closed means execution is not admitted. Documentation acceptance does not open G04 automatically. An approval must identify baseline, permitted paths and tasks, prohibited effects, resource limits, expiry, stop conditions, and accountable owner. Unknown or expired authority fails closed. Stop on unapproved scope, security breach, uncertain effects or failed invariants; reconcile before retry. No automatic transition from research to paid experiments.

```mermaid
flowchart TD
 A[Documentation] --> B[Independent review]
 B --> C{Owner approval}
 C -->|Denied or absent| D[Remain closed]
 C -->|Explicit bounded approval| E[Implementation]
 E --> F[Verification]
 F --> G{Runtime admission}
 G -->|Not qualified| H[Stop and reconcile]
 G -->|Qualified| I[Approved operation]
```

Mermaid rendering NOT_RUN. See [risk register](RISK_REGISTER.md), [traceability](REQUIREMENT_TRACEABILITY.md).
