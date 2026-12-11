# Code patterns — V01-05
Status PROPOSED; GOV-006/012; NOT_RUN.
SOLID, typed immutable contracts, explicit dependency injection, pure deterministic policy functions, command handlers, narrow atomic storage ports rather than generic CRUD. Composition over inheritance; no global mutable authority or hidden retries. Structured reason codes and correlation IDs distinguish denied, deferred, invalid, unavailable and uncertain. Unknown external outcome is not retryable by default.
L/P/W/S/SM/D/R apply through [system design](SYSTEM_DESIGN.md); coding conventions do not introduce another lifecycle. Acceptance: static dependency checks, deterministic unit tests and error contract tests.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
