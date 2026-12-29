# 006 · Security and reliability

**Status** — DG-P05 accepted in principle with the review clarifications carried into DG-P06. Numerical settings are proposals. All gates are pending.

## Context and decision

Docker access can be privileged, Compose may read additional files and the browser receives untrusted text. Enforce the [security and reliability boundaries](../architecture/security-reliability.md) at HTTP admission, input acquisition, Docker transport, evidence projection and publication. Bound concurrency and retain capacity charges until work actually terminates.

## Alternatives and rationale

Loopback and CORS alone cannot authorize inspections. Checking one path or launching a subprocess cannot prove containment. Use restricted reads and observed access evidence. Prefer per-page credentials to shared tab state and allowlisted projections to generic redaction alone. No account service or persistent session store is needed.

## Consequences and verification

Fail closed on unsafe inputs and targets. Reject special objects before a consuming open, preserve the original tab on duplication and alias identifiers of uncertain sensitivity. Limits may reduce coverage and must be visible. Local privileged compromise is outside the browser security guarantee.

NFR-SEC-01 through NFR-SEC-06, NFR-PRV-01 through NFR-PRV-05 and NFR-REL-01 through NFR-REL-07 apply. Verify [G-01 through G-14](../testing/traceability.md) against the approved release criteria. Open questions include filesystem isolation, credential lifecycle, WSL network exposure and enforceable parser budgets.
