# Identity and access — V11-02

Status: PROPOSED. GOV-001/010. Runtime acceptance NOT_RUN.

## L · W
Principal registry identifies authenticated human, service or agent workload. Bind identity to tenant/project, role and delegated capability references; never accept self-asserted agent ID as authentication. Proposed short-lived credentials with audience, issuer, expiry and revocation checks. Service authentication and user authentication distinct; secrets never in model context. Exact identity provider and credential protocol pending.

## P · S · SM · D
Permit authority owns issuance and authorized revocation; authority and policy services own grants, approval and authority guards; coordination owns lease/fence; resource service owns reservations; gateway owns conditional claim transition, intent and outcome; V15 coordinator executes scoped atomic commands without independent authority; identity provider owns authentication assertions. Agent runtime has no raw external-effect credentials. Request → authenticate → evaluate → atomic admission → scoped permit → gateway revalidation/conditional claim → provider effect → reconciliation. Lifecycle boundaries are distinct; a grant, approval, decision or recommendation alone never permits dispatch. Reference topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority order in [hierarchy](../V02-agent-constitution/AUTHORITY_HIERARCHY.md); [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [fencing](../V05-task-ownership/FENCING_TOKENS.md), [orchestration](../V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md). Exact trust boundaries and persistence semantics require V14–V16 qualification.

## R
Suspend compromised identity; revoke credentials and invalidate new local claims through applicable shared authority guards; previously committed claims remain subject to scoped recovery. Unavailable identity authority denies privileged operation.

## Acceptance
Spoofed identity, wrong audience, expired credential, cross-project scope and revoked principal rejected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-E — Service identity and delegation contract
| Identity class | Allowed logical authority | Explicit denial |
|---|---|---|
| Human owner / authorized reviewer | Explicit scoped approval, stop or rearm according to grant and separation policy | Implicit approval, self-review where independence required, direct provider execution |
| Agent / orchestrator | Submit scoped intent, read authorized task projection | Permit issuance, database writes, secret access, direct provider calls |
| API / admission service | Authenticate, authorize, evaluate and request scoped commands | Raw provider credentials or arbitrary mutation |
| Transaction coordinator | Execute approved authenticated command mutation sets | Business invocation, independent grants, arbitrary caller-specified collection operations |
| Gateway execution | Claim for assigned attempt, consume qualified provider access, record outcome | Policy changes, raw database writes, recovered-claim send |
| Gateway recovery | Approved read-only outcome query and scoped reconciliation submission | New business effect or replay |
| Audit / projection | Authorized redacted read/export or projection updates | Authoritative history mutation or effect authorization |
| Operator / maintenance | Explicit bounded maintenance or incident command | Routine runtime credentials, silent rearm, unrestricted production access |

Authenticate workload identity independently of forwarded actor identity; verify issuer, audience, expiry, revocation, scope, delegation chain and command kind. Bind downstream request to authenticated workload, original actor, tenant/project, task/attempt where applicable, canonical digest and operation identity. Service identity alone cannot confer end-user authority; do not trust forwarded headers or self-asserted role/tenant. Require server-side scope resolution and guarded membership/revocation per GF-01/02. Shared scope access requires explicit membership and action grant. Distinct credentials per workload/environment; no shared administrator credential, model-context token forwarding or long-lived bearer reuse. Candidate short-lived workload identity and encrypted mutual authentication need exact protocol/version qualification. Rotation and revocation must fence future local claims and invalidate affected sessions; prior effects reconcile. AC-001.03, AC-010.01/.02 and AC-011.01 NOT_RUN.
