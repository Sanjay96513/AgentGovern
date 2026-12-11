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
