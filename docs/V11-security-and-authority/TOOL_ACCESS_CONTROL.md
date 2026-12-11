# Tool access control — V11-05

Status: PROPOSED. GOV-001/010/008. Runtime acceptance NOT_RUN.

## L · W
Gateway is sole authorized external-effect boundary. Authenticate invoker; canonicalize and validate arguments/target; verify capability grant, current permit, task fence, reservation, policy/kill-switch epoch and applicable evidence. Persist conditional dispatch intent before sending. Enforce scoped credentials, allowlisted egress, data classification, timeout and retry policy. Treat retrieved content as untrusted data, never new authority. Framework tool wrappers alone insufficient if bypass remains possible.

## P · S · SM · D
Authority and policy services own versioned grants, approval and revocation records; coordination owns lease/fence; resource service owns reservations; gateway owns dispatch intent and outcome; identity provider owns authentication assertions. Agent runtime has no raw external-effect credentials. Request → authenticate → evaluate → atomic admission → scoped permit → gateway revalidation/conditional claim → provider effect → reconciliation. Lifecycle boundaries are distinct; a grant, approval, decision or recommendation alone never permits dispatch. Reference topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority order in [hierarchy](../V02-agent-constitution/AUTHORITY_HIERARCHY.md); [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [fencing](../V05-task-ownership/FENCING_TOKENS.md), [orchestration](../V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md). Exact trust boundaries and persistence semantics require V14–V16 qualification.

## R
For timeout or crash after intent, query authoritative outcome; hold reservation and idempotency key until disposition. Provider-specific retry semantics must be qualified.

## Acceptance
Direct-tool bypass, argument tampering, replay, stale fence, kill-switch race, and unknown external outcome tests. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
