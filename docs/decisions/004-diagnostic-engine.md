# 004 · Diagnostic engine

**Status** — Accepted in principle in DG-P03 with DG-P03-R1 corrections. Rule verification is pending.

## Context and decision

One publication can be an unrelated conflict or legitimate update ownership. A runtime discrepancy establishes a difference without proving application failure. Evaluate typed, isolated snapshots using deterministic Go functions. Keep association, evidence completeness, actual occupancy and ownership relationship separate. The backend owns [classifications and summaries](../architecture/diagnostics.md).

## Alternatives and rationale

A generic rules framework complicates a fixed catalog. Browser-side classification would create two sources of truth. Label-only matching and zero-value defaults risk false blockers and misleading passes. Explicit prerequisites let independent facts survive partial inspection.

## Consequences and verification

Copy mutable data at ownership boundaries. Compare distinct effective bindings within and across services. Report verified runtime differences and missing expected publications as WARN/ADVISORY. Determinism requires stable ordering, scoped evidence and deliberate deduplication.

FR-003, FR-008 through FR-019, FR-021, FR-022 and NFR-REL-03 through NFR-REL-06 apply. Verify S01, S08 through S23 and S27–S28 with clean, update, incomplete and repeated controls. Real instance metadata, omitted-address semantics and observation races remain to be characterized.
