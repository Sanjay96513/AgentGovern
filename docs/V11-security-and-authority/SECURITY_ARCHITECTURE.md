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
 C --> K[Scoped transaction coordinator]
 K --> D[(Authoritative ledger)]
 C --> E[Scoped permit]
 E --> F[Isolated gateway]
 F --> K
 F --> G[Allowlisted provider]
 F --> H[Audit and reconciliation]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-E — Proposed security trust and network boundaries
Treat agent code, model outputs, third-party plugins, orchestration adapters and browser as untrusted clients. They receive no provider credential, database credential, secret-store access or unrestricted network path. The governance API authenticates requests and invokes approved logical commands; the transaction coordinator alone holds narrowly scoped runtime write credentials for authoritative collections; the isolated gateway calls coordinator commands, not direct database mutations. Only the gateway execution workload may use effectful provider credentials and only for its fresh confirmed claim. Recovery queries use a separately authorized gateway recovery identity and read-only provider credential where the provider can enforce that distinction; an indistinguishable write-capable recovery credential does not qualify automatically. Audit projection consumes redacted scoped records; it cannot authorize or mutate authoritative history.

Proposed network policy is default-deny: agents reach approved governance ingress and separately authorized model/tool routes only through governed mediation; API reaches coordinator and required identity services; coordinator reaches database and required identity/time services; gateway reaches coordinator, approved secret access and approved provider destinations; recovery reaches only qualified read-only endpoints; database has no public or agent-facing ingress. Deny direct sockets, alternate DNS/IP routes, proxy/redirect bypass, subprocess escape, host/container management interfaces, metadata endpoints and unapproved nested MCP calls. Destination enforcement must account for DNS changes, private addresses and redirect behavior. No trust in caller-supplied endpoint or Host header. Exact topology and network enforcement require qualification; no infrastructure created.

Trusted computing base includes gateway, coordinator, authority/policy code, identity and secret services, persistence and platform administrators. Collection privileges cannot protect against a fully compromised coordinator with multi-collection write rights; compromised gateway credentials may permit effects outside local claim logic unless downstream controls prevent them. These are explicit residual risks, not claimed containment guarantees. Require least privilege, isolated workloads, approved deployment provenance, credential revocation, monitored egress and independently reviewed negative tests before admission. If compromise suspected, isolate workload, fence applicable authority guards, revoke provider access independently where supported, retain exposure and reconcile prior effects. No automatic rearm or remote cancellation guarantee.
