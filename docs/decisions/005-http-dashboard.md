# 005 · HTTP and dashboard

**Status** — DG-P04 accepted in principle with DG-P05 clarifications. Browser compatibility and timing are pending.

## Context and decision

Developers switch between preflight and diagnostics while retaining project and target. Use one desktop-first page, embedded assets and the [three same-origin JSON operations](../architecture/http-dashboard.md). Use request-bound execution, immediate progress feedback, isolated page sessions, manual refresh and server-classified findings.

## Alternatives and rationale

Separate pages add context handoff work. Polling jobs, streaming and WebSockets add lifecycle state without a monitoring requirement. A shared session lets one tab supersede another's work. A single response keeps cancellation tied to the request.

## Consequences and verification

There is no incremental server progress stream. Bound each investigation, retain trustworthy partial findings and reject stale responses at both ends. Keep HTTP processing errors distinct from completed investigations containing blockers.

FR-001 through FR-005, FR-018 through FR-022, NFR-SEC-03, NFR-USA-01 through NFR-USA-06 and NFR-PER-01 through NFR-PER-04 apply. Verify AC-01 through AC-10 and AC-56 through AC-68, including duplicated tabs, keyboard use and the 1366 × 768 walkthrough. Browser lifecycle behavior and single-response latency remain open.
