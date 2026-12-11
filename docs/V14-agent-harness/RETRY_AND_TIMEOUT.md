# Retry and timeout — V14-07

Status: PROPOSED. GOV-002/008. Runtime acceptance NOT_RUN.

## L · W — Harness contract
Set separate connect, operation and overall deadlines; cap attempts, elapsed time and resource consumption. Classify failure as pre-dispatch safe, known terminal, transient eligible or uncertain external outcome. Only eligible retry uses fresh scoped admission, including all applicable guards and resource limits. Unknown local commit must resolve by operation ID; unknown provider outcome requires reconciliation, not automatic retry. A previously committed claim is not replay authority. Backoff is bounded. Timeout does not prove no effect. Never retry denied or malformed request without material correction.

## P · S · SM · D
Harness is a bounded runtime adapter outside authority boundary; governance API owns admission and isolated gateway owns credentials, conditional dispatch claim and outcome. Harness submits scoped manifest → coordination verifies lease → admission evaluates policy and capacity → gateway revalidates permit → verifier checks outcome → checkpoint recorded. Manifest and checkpoint owned by harness; task/lease, budget, policy, evidence and effect records remain authoritative in their respective services. No new infrastructure assumed. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [execution permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [failure injection](../V13-evaluation-and-simulation/FAILURE_INJECTION.md).

## R — Recovery
On deadline block new claims through the applicable guard and classify previously committed claims as in-flight, preserve intent, hold uncertain exposure and escalate or reconcile. Provider retry hints never grant authority. Under Q07-D, effectful replacement requires resolved original local/remote/settlement disposition, terminal no-effect and delayed-send exclusion, reconciled exposure and fresh scoped admission. Terminal partial effects require distinct residual intent; no retry of completed effect. Definitely aborted local transactions follow V15-04, not provider retry.

## Acceptance
Lost response after dispatch does not trigger blind retry; exhausted attempts and revoked authority terminate bounded run. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
