# Agent authorization — V11-03

Status: PROPOSED. GOV-001/011. Runtime acceptance NOT_RUN.

## L · W
Evaluate authenticated principal, authority chain, constitution/policy versions, capability, target, task intent, context and evidence digests, lease/fence, budget and approval obligations. Return DENY/DEFER/ESCALATE or eligible decision; eligibility is not a permit. Default deny and least privilege. Delegation intersects scope, validity and limits; cannot expand authority.

## P · S · SM · D
Permit authority owns issuance and authorized revocation; authority and policy services own grants, approval and authority guards; coordination owns lease/fence; resource service owns reservations; gateway owns conditional claim transition, intent and outcome; V15 coordinator executes scoped atomic commands without independent authority; identity provider owns authentication assertions. Agent runtime has no raw external-effect credentials. Request → authenticate → evaluate → atomic admission → scoped permit → gateway revalidation/conditional claim → provider effect → reconciliation. Lifecycle boundaries are distinct; a grant, approval, decision or recommendation alone never permits dispatch. Reference topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority order in [hierarchy](../V02-agent-constitution/AUTHORITY_HIERARCHY.md); [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [fencing](../V05-task-ownership/FENCING_TOKENS.md), [orchestration](../V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md). Exact trust boundaries and persistence semantics require V14–V16 qualification.

## R
Changed policy, fence, revocation, required evidence or context invalidates stale decision; re-evaluate or block. Eligibility-invalidating mutations and admission/claim must conflict on the applicable shared guards per V15-04; earlier committed claims remain in-flight. Never accept model claims as authorization.

## Acceptance
Privilege escalation, lower-level override, stale evidence, missing budget or fence and unauthorized delegation denied. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
