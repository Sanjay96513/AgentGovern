# Security governance

Design-stage policy; no deployed service is claimed.

## Threat model
Untrusted agent output, prompt injection, unauthorized tool calls, confused deputies, credential leakage, resource exhaustion, duplicate side effects, stale ownership, correlated evidence and recovery ambiguity.

## Required controls
Authenticate principals; authorize each capability and target; deny unknown policies; reserve resources atomically; validate ownership and permit freshness at execution; isolate credentials; redact sensitive logs; enforce bounded retries; reconcile uncertain external effects before retry. No direct agent bypass of governed tool access. Human approval is required for high-impact operations according to configured policies.

## Vulnerability reporting
Do not publish secrets or exploit details in public issues. Use GitHub private vulnerability reporting if enabled; otherwise request a private reporting channel from the maintainer without disclosing sensitive details. No response-time SLA is established.

## Verification
Threat modeling, authorization negative tests, concurrency tests, failure injection and independent security acceptance are required before production admission. All runtime controls remain NOT_RUN.
