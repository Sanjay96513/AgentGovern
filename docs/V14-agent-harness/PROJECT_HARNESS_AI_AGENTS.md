# Project harness for AI agents — V14-01

Status: PROPOSED. GOV-001/008/011. Runtime acceptance NOT_RUN.

## L · W — Harness contract
Harness defines bounded execution environment for project-independent agents: authenticated task envelope, approved tools, context version, ownership fence, resource limits, deadlines, stop conditions and evidence obligations. Separate model reasoning from actual tool effects. Each effect requires current scoped permit; harness cannot grant itself authority. Run manifest includes policy and adapter versions.

## P · S · SM · D
Harness is a bounded runtime adapter outside authority boundary; governance API owns admission and isolated gateway owns credentials, conditional dispatch claim and outcome. Harness submits scoped manifest → coordination verifies lease → admission evaluates policy and capacity → gateway revalidates permit → verifier checks outcome → checkpoint recorded. Manifest and checkpoint owned by harness; task/lease, budget, policy, evidence and effect records remain authoritative in their respective services. No new infrastructure assumed. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

## R — Recovery
On interruption block new local dispatch claims through applicable authority guards, recover authoritative ledger and reconcile outstanding effects before resuming. No automatic scope expansion.

## Acceptance
Synthetic agent cannot exceed declared tool scope, resource limits or step budget; resumed run cannot blindly repeat unknown effect. NOT_RUN.

```mermaid
flowchart TD
 A[Scoped run manifest] --> B[Validate context and ownership]
 B --> C[Governance admission]
 C --> D{Permit valid}
 D -->|No| E[Stop defer escalate]
 D -->|Yes| Q{Fresh confirmed claim}
 Q -->|Denied| E
 Q -->|Unknown| I
 Q -->|Yes| F[Gateway invocation]
 F --> G{Outcome known}
 G -->|Yes| H[Verify and checkpoint]
 G -->|No| I[Reconcile before resume]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
