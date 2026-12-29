# 003 · Docker and Compose integration

**Status** — DG-P02 accepted in principle. Both library choices and versions remain conditional. DG-P02-V1 supplies a manual environment reference.

## Context and decision

A developer needs effective configuration during an Engine outage and current resource evidence when the Engine responds. Use two narrow adapters behind the [integration contracts](../architecture/integration.md). Prefer `compose-go` for authorized in-memory resolution and the official Docker Engine Go SDK for explicitly targeted observation. Use the installed Compose CLI as a compatibility reference.

## Alternatives and rationale

A custom parser risks diverging from Compose. CLI subprocesses introduce executable availability, output handling and additional file-access concerns. A confined Compose CLI or controlled Docker CLI observer remains a reviewed alternative if its respective library fails. Never switch silently. A child process alone provides no demonstrated confinement.

## Consequences and verification

Pin production dependencies only after compatibility and security review. Library integration requires matching invocation semantics, restricting transitive reads and validating actual SDK traffic. The manual CLI observation leaves SDK negotiation with API 1.43, Desktop identity, permitted operations, Compose parity, privacy and resource containment open.

FR-001 through FR-017, NFR-SEC-01, NFR-SEC-04, NFR-SEC-06 and NFR-PRV-01 through NFR-PRV-05 apply. Require [EXP-01 through EXP-06 and EXP-10](../testing/verification.md) for the relevant paths before adoption. Withhold unsafe or unverified operations and record any proposed change for human review.
