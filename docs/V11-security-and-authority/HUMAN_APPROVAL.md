# Human approval — V11-07

Status: PROPOSED. GOV-011/001. Runtime acceptance NOT_RUN.

## L · W
Approval binds authenticated authorized human, project, task intent digest, exact capability/target, policy snapshot, permitted resources, reason, validity, conditions and decision ID. High-impact classes require independent review where policy mandates. Pending approval does not reserve indefinitely or permit execution. Revalidate all other admission predicates after approval; approval cannot waive hard constraints. Reject implicit approval from informal agent messages.

## P · S · SM · D
Authority and policy services own versioned grants, approval and revocation records; coordination owns lease/fence; resource service owns reservations; gateway owns dispatch intent and outcome; identity provider owns authentication assertions. Agent runtime has no raw external-effect credentials. Request → authenticate → evaluate → atomic admission → scoped permit → gateway revalidation/conditional claim → provider effect → reconciliation. Lifecycle boundaries are distinct; a grant, approval, decision or recommendation alone never permits dispatch. Reference topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority order in [hierarchy](../V02-agent-constitution/AUTHORITY_HIERARCHY.md); [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [fencing](../V05-task-ownership/FENCING_TOKENS.md), [orchestration](../V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md). Exact trust boundaries and persistence semantics require V14–V16 qualification.

## R
Expired, revoked or changed-scope approval returns to review. Duplicate response deduplicated; uncertain authority blocks dispatch. Already-sent effects reconcile.

## Acceptance
Self-approval by agent, stale approval, altered arguments, wrong scope and missing separation-of-duties rejected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
