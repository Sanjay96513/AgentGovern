# Tool access control — V11-05

Status: PROPOSED. GOV-001/010/008. Runtime acceptance NOT_RUN.

## L · W
Gateway is sole authorized external-effect boundary. Authenticate invoker; canonicalize and validate arguments/target; verify capability grant, current permit, task fence, reservation, policy/kill-switch epoch and applicable evidence. Atomically commit a fresh conditional dispatch claim and intent before sending; validate applicable evidence, approval and exclusion guards in the same transaction. Denied or unknown acknowledgements prohibit invocation. A recovered committed claim is not authorization for replay. Enforce scoped credentials, allowlisted egress, data classification, timeout and retry policy. Treat retrieved content as untrusted data, never new authority. Framework tool wrappers alone insufficient if bypass remains possible.

## P · S · SM · D
Permit authority owns issuance and authorized revocation; authority and policy services own grants, approval and authority guards; coordination owns lease/fence; resource service owns reservations; gateway owns conditional claim transition, intent and outcome; V15 coordinator executes scoped atomic commands without independent authority; identity provider owns authentication assertions. Agent runtime has no raw external-effect credentials. Request → authenticate → evaluate → atomic admission → scoped permit → gateway revalidation/conditional claim → provider effect → reconciliation. Lifecycle boundaries are distinct; a grant, approval, decision or recommendation alone never permits dispatch. Reference topology in [system design](../V01-system-architecture/SYSTEM_DESIGN.md); authority order in [hierarchy](../V02-agent-constitution/AUTHORITY_HIERARCHY.md); [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md), [fencing](../V05-task-ownership/FENCING_TOKENS.md), [orchestration](../V10-agent-orchestration/MULTI_AGENT_ORCHESTRATION.md). Exact trust boundaries and persistence semantics require V14–V16 qualification.

## R
For timeout or crash after intent, query authoritative outcome; hold reservation and idempotency key until disposition. Provider-specific retry semantics must be qualified.

## Acceptance
Direct-tool bypass, argument tampering, replay, stale fence, kill-switch race, and unknown external outcome tests. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-E — Credential and tool isolation contract
Provider secrets remain in approved secret storage and are accessed only by authorized gateway workload for bound provider namespace/capability. Prefer separately scoped effectful and read-only recovery credentials and short-lived access; no assumption that all providers support those controls. Do not expose raw secrets to agents, API, orchestration, registry, projection, prompts, errors, audit or test fixtures. Bind secret reference/version to qualified capability configuration and GF-04/GF-12; rotation or revocation changes eligibility where applicable. Use redaction before export, scoped audit access and synthetic secret canaries; never persist secret values in ordinary operation records. Gateway validates canonical target, credential scope, approved endpoint, request schema/digest, fresh claim and invocation deadlines before send. Disable hidden effectful retries and redirect paths per Q07-D. No caller-provided credentials, URLs, shell escape or unrestricted network tool is an alternative execution path. If provider lacks required isolation or recovery scope, disable affected capability pending review. Secret-store implementation, rotation timing, provider restrictions and redaction efficacy remain unqualified. AC-001.01/.02, AC-006.02, AC-010.01 NOT_RUN.
