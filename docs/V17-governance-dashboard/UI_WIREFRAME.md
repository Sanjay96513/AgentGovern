# Governance dashboard wireframe — V17-01

Status: PROPOSED. GOV-011. Runtime acceptance NOT_RUN.

## L · W — UI contract
Proposed shell: project selector, authority status, overview, resources, policy, agents, approvals, audit and recovery. Every panel displays source revision and freshness. Persistent stop status and unresolved effects prominent; no controls enabled based solely on cached role. Approval detail shows exact scope, request digest, expiry, risk, resource ceiling and evidence. Accessible keyboard navigation, textual state labels and confirmation for high-impact commands.

## P · S · SM · D
Optional browser dashboard outside governance trust boundary; typed API client communicates with authenticated API. Load scoped projection → display revision/freshness → user submits authorized command → server checks scope and version → operation pending/confirmed/denied/uncertain → refresh authoritative state. Browser owns presentation only, backend owns policy, authority, budgets, task state and audit. UI state LOADING/FRESH/STALE/ERROR and command state PENDING/CONFIRMED/DENIED/UNCERTAIN are not execution states. See [API contract](../V16-api-and-integration/API_CONTRACT.md), [data ownership](../V15-data-and-persistence/DATA_OWNERSHIP.md), [human approval](../V11-security-and-authority/HUMAN_APPROVAL.md).

## R — Recovery
On disconnect show stale banner and disable ordinary mutations; do not imply stop succeeded. Provide separately authenticated scoped emergency-stop access when API reachable, independent of stale projections; otherwise show unavailable and escalation instructions. Refresh authoritative state before effect-authorizing requests.

## Acceptance
Usability and accessibility scenarios; no UI implementation or screenshot evidence. NOT_RUN.

```mermaid
flowchart TD
 A[Project shell] --> B[Overview and stop status]
 A --> C[Resources and policies]
 A --> D[Agent monitor]
 A --> E[Approval center]
 A --> F[Audit and recovery]
 B --> G[Scoped read projections]
 C --> G
 D --> G
 E --> H[Authorized API commands]
 F --> G
```

```text
+ AgentGovern | Project selector | Authority status +
| Overview | Resources | Policies | Agents         |
| Approvals | Audit | Recovery                     |
| Budget and task summary | Pending approvals       |
| Uncertain effects      | Evidence freshness       |
| Source revision / last refresh / stale warning   |
+--------------------------------------------------+
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
