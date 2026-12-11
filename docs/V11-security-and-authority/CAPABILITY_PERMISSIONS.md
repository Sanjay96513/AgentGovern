# Capability permissions — V11-04

Status: PROPOSED. GOV-001/010. Runtime acceptance NOT_RUN.

## L · W
Capability descriptor includes namespace, version, typed input/output schemas, target constraints, effect class, allowed principal/roles, resource dimensions, data classification, approval obligations, timeout and recovery contract. Registry declaration differs from grant. Unknown capability, field, action, target or schema version fails closed. Wildcards require explicit review and bounded scope.

## P · S · SM · D
Permit authority owns issuance and authorized revocation; authority and policy services own grants, approval and authority guards; coordination owns lease/fence; resource service owns reservations; gateway owns conditional claim transition, intent and outcome; V15 coordinator executes scoped atomic commands without independent authority; identity provider owns authentication assertions. Agent runtime has no raw external-effect credentials. Request → authenticate → evaluate → atomic admission → scoped permit → gateway revalidation/conditional claim → provider effect → reconciliation. Lifecycle boundaries are distinct; a grant, approval, decision or recommendation alone never permits dispatch. Reference topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority order in [hierarchy](../V02-agent-constitution/AUTHORITY_HIERARCHY.md); [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [fencing](../V05-task-ownership/FENCING_TOKENS.md), [orchestration](../V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md). Exact trust boundaries and persistence semantics require V14–V16 qualification.

## R
Retire/revoke capability version using applicable shared authority guards; block new local claims against invalidated versions; retain historical permit references and reconcile known intents.

## Acceptance
Argument substitution, disallowed target, unknown tool and revoked capability rejected; read access never implies write access. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
