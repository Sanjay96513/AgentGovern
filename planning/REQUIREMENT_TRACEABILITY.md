# Requirement traceability and acceptance map

Planning baseline: 12 initial requirements, one initial acceptance case each. Normative scope is proposed pending owner review. Detailed test decomposition and exact contracts belong to V00–V22. All runtime evidence NOT_RUN. Module codes refer to the [canonical map](DOCUMENTATION_MAP.md), not implemented capabilities.

| Requirement | Intent | Design modules | Acceptance ID | Observable criterion | Runtime |
|---|---|---|---|---|---|
| GOV-001 | Deny missing, invalid, expired or out-of-scope permits before any effect | V02 V03 V11 V14 | AC-001 | Submit unauthorized requests; gateway denies all and emits audit, zero effects | NOT_RUN |
| GOV-002 | Atomically bound consumption within project and shared budgets | V04 V15 | AC-002 | Race reservations against limit; committed total never exceeds authorized capacity | NOT_RUN |
| GOV-003 | Maintain single accountable task owner and reject stale fences | V05 V06 V15 | AC-003 | Concurrent claims and lease expiry; at most one current owner and stale actions denied | NOT_RUN |
| GOV-004 | Require independent provenance and contradiction disposition before consensus | V07 V09 | AC-004 | Inject unsupported majority; no qualified decision without required evidence | NOT_RUN |
| GOV-005 | Resolve applicable policy conflicts deterministically or deny | V03 V08 | AC-005 | Permute conflicting policies; same decision or explicit ambiguity denial | NOT_RUN |
| GOV-006 | Separate orchestration from governance enforcement | V01 V10 V16 | AC-006 | Two representative adapter designs use same contract; direct bypass denied | NOT_RUN |
| GOV-007 | Trace decisions and effects and reconcile unknown outcomes | V18 V19 | AC-007 | Interrupt after effect; correlate audit and reconcile before replay | NOT_RUN |
| GOV-008 | Bound execution and recover without uncontrolled retry | V14 V19 | AC-008 | Inject timeout/crash; retry cap respected and ambiguous effect escalated | NOT_RUN |
| GOV-009 | Measure collective reliability under defined protocols | V12 V13 V21 | AC-009 | Reproducible controlled trials with denominators and uncertainty; thresholds approved separately | NOT_RUN |
| GOV-010 | Isolate project and tenant identity, resources and state | V11 V15 V16 | AC-010 | Cross-tenant requests cannot read or mutate unauthorized state | NOT_RUN |
| GOV-011 | Require explicit owner authority for high-impact execution and admission | V02 V11 V22 | AC-011 | Missing, expired or mismatched approval denies admission | NOT_RUN |
| GOV-012 | Expose domain-independent integration contracts | V00 V01 V16 | AC-012 | Design two distinct domain adapters with no domain logic in core | NOT_RUN |

No coverage claim beyond initial mapping. Each module must map exact document/contract IDs, positive and negative cases, test artifact and evidence ref. Requirements may be added through controlled review; no silent deletion. See [risk register](RISK_REGISTER.md) and [gates](IMPLEMENTATION_GATES.md).

## P08 mapping
The [V22 acceptance matrix](../docs/V22-final-qualification/ACCEPTANCE_CRITERIA.md) maps all 12 initial GOV/AC pairs to candidate canonical design IDs and observable results. Detailed test artifact decomposition, exhaustive requirement coverage and independent verification remain pending. All runtime cases NOT_RUN.
