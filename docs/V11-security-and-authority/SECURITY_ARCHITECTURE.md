# Security architecture — V11-01

Status: PROPOSED. GOV-001/010/011. Runtime acceptance NOT_RUN.

## L · W
Threat model covers untrusted model output, prompt injection, confused deputies, cross-tenant access, credential theft, replay, race conditions, tool bypass and compromised adapters. Trust zones: agent runtime without provider secrets, governance API, isolated credential-bearing gateway, authoritative persistence, external provider. Authenticate every boundary, enforce deny by default, minimize scope and egress, redact sensitive logs. Owner authority cannot waive non-waivable invariants.

## P · S · SM · D
Permit authority owns issuance and authorized revocation; authority and policy services own grants, approval and authority guards; coordination owns lease/fence; resource service owns reservations; gateway owns conditional claim transition, intent and outcome; V15 coordinator executes scoped atomic commands without independent authority; identity provider owns authentication assertions. Agent runtime has no raw external-effect credentials. Request → authenticate → evaluate → atomic admission → scoped permit → gateway revalidation/conditional claim → provider effect → reconciliation. Lifecycle boundaries are distinct; a grant, approval, decision or recommendation alone never permits dispatch. Reference topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority order in [hierarchy](../V02-agent-constitution/AUTHORITY_HIERARCHY.md); [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [fencing](../V05-task-ownership/FENCING_TOKENS.md), [orchestration](../V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md). Exact trust boundaries and persistence semantics require V14–V16 qualification.

## R
Fail closed on lost authority or uncertain state; isolate compromised principal, invalidate new local claims through applicable shared guards and reconcile outstanding committed claims. No assumption of automatic provider cancellation.

## Acceptance
Negative authorization, tenant isolation, secret exposure, direct egress/bypass and failure injection tests. NOT_RUN.

```mermaid
flowchart LR
 A[Untrusted agent runtime] --> B[Authenticated API]
 B --> C[Authority and admission]
 C --> D[(Authoritative ledger)]
 C --> E[Scoped permit]
 E --> F[Isolated gateway]
 F --> D
 F --> G[Allowlisted provider]
 F --> H[Audit and reconciliation]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
