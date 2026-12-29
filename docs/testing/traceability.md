# Build and verification traceability

**All verification pending.** The [requirements](../product/requirements.md) define priority and scope. The [acceptance baseline](../product/acceptance-criteria.md) owns the exact outcomes and links to [user stories](../product/user-stories.md). B-numbers refer to [DG-B tasks](../plan/build-roadmap.md). These are planned coverage assignments. Use [verification procedures](verification.md) to collect evidence per variant, including negative controls. Record the IDs alongside actual findings and reruns.

## Functional coverage

| Requirement and subject | Build | Criteria | Scenario controls |
|---|---|---|---|
| FR-001 · Select one file | B03, B07–B08 | AC-01, AC-04 | S01, S27, S29 |
| FR-002 · Target and project identity | B02, B04, B07–B09, B11 | AC-01, AC-02, AC-03, AC-04 | S01, S25, S27 |
| FR-003 · Confirm intent | B08, B13–B14 | AC-05, AC-28, AC-29 | S10, S11 |
| FR-004 · Engine-independent dashboard | B01, B05, B09, B11 | AC-07, AC-09, AC-16, AC-62 | S02, S24 |
| FR-005 · Connectivity and denial | B02, B11 | AC-06, AC-07, AC-08, AC-09, AC-10 | S01, S02, S03, S24 |
| FR-006 · Effective model | B03–B04, B09 | AC-11, AC-12, AC-14, AC-16 | S01, S02, S04, S07 |
| FR-007 · Required variables and privacy | B04, B09 | AC-17, AC-18, AC-19, AC-20, AC-21 | S05, S26 |
| FR-008 · Unsupported conditions | B07, B09–B11, B16 | AC-03, AC-14, AC-15, AC-25, AC-26, AC-58 | S07, S16, S25 |
| FR-009 · Intended overlaps | B04, B10 | AC-22, AC-23, AC-24, AC-25, AC-26 | S08, S14, S15, S16, S25 |
| FR-010 · Docker-visible overlaps | B12–B14 | AC-27, AC-28, AC-29, AC-30, AC-31 | S01, S09, S10, S11, S13, S14, S15 |
| FR-011 · Explicit names | B10, B12–B14 | AC-32, AC-33, AC-34, AC-35, AC-36 | S04, S10, S12, S13 |
| FR-012 · Ownership and intent | B13–B14 | AC-27, AC-28, AC-29, AC-30, AC-34, AC-35 | S09, S10, S11, S12, S13 |
| FR-013 · Service association | B12–B13, B15 | AC-37, AC-41, AC-42, AC-54, AC-65 | S01, S07, S22, S23 |
| FR-014 · Instance state and exits | B12, B15 | AC-37, AC-38, AC-39, AC-40 | S01, S19, S20, S22 |
| FR-015 · Docker health | B04, B12, B15 | AC-43, AC-44, AC-45, AC-46, AC-47, AC-48 | S21, S26 |
| FR-016 · Runtime mappings | B12–B13, B16 | AC-49, AC-50, AC-51, AC-52, AC-53, AC-54, AC-55 | S01, S16, S17, S18, S23 |
| FR-017 · Evidence limitations | B06, B12–B16 | AC-41, AC-42, AC-47, AC-54, AC-58 | S13, S21, S22, S23 |
| FR-018 · Result and impact | B06, B09–B16 | AC-56, AC-58 | All MVP findings, especially S02, S11, S17, S18 |
| FR-019 · Evidence and guidance | B06, B09–B17 | AC-48, AC-55, AC-57, AC-58, AC-61 | S09, S17, S18, S21, S23, S28 |
| FR-020 · Both workflows | B05, B08, B14–B17 | AC-62, AC-63, AC-68 | S01, S02, S28, S29, S30 |
| FR-021 · Refresh and currency | B08, B11–B13, B17–B18 | AC-04, AC-10, AC-64, AC-65, AC-66, AC-67 | S22, S24, S27, S28 |
| FR-022 · Summary and coverage | B06, B08, B17 | AC-56, AC-59, AC-60 | S01, S02, S13, S23, S27 |

Apply FR-018, FR-019 and FR-022 across both workflows. Extend S08 with same-service conflicts and equivalent normalized declarations. Apply S17 and S18 only with sufficient evidence for WARN/ADVISORY. Pair them with S23 and partial observation controls. See the [rule tables and test families](../architecture/diagnostics.md).

**Deferred P2** covers FR-023 direct dependency context, FR-024 report export, FR-025 log excerpts, FR-026 non-Docker listeners, FR-027 history and FR-028 one explicit ordered override. **AC-13 and S06** belong only to FR-028. No MVP task or gate depends on them.

## Non-functional coverage

| Requirement | Build and scenarios | Evidence to collect |
|---|---|---|
| NFR-SEC-01 | B02, B12, B18 · S28 | Operation inventory and before/after fixture comparison |
| NFR-SEC-02 | B01, B05 · S29 | Local success paired with external denial |
| NFR-SEC-03 | B01, B05, B08 · S29 | Unauthorized reads denied and zero privileged invocations |
| NFR-SEC-04 | B02–B03, B07–B11 · S25, S29 | Denied remote, command and out-of-scope file requests |
| NFR-SEC-05 | B04, B17 · S26 | Inert synthetic text in every output component |
| NFR-SEC-06 | B11, B17 · S03 | Accurate denial category and permission-preserving guidance |
| NFR-PRV-01 | B04, B06, B09, B12, B17 · S05, S26 | Secret-marker checks across success, error and logging paths |
| NFR-PRV-02 | B04, B08, B12 · S26 | Field inventory excludes raw payloads and environment dumps |
| NFR-PRV-03 | B01–B03, B05, B18 · S26, S29 | Local data flow and absent external retrieval or telemetry |
| NFR-PRV-04 | B05, B08, B17 · S28, S29 | No automatic reports, history or persistent browser state after restart |
| NFR-PRV-05 | B04, B12, B15 · S21, S26 | Bounded probe metadata, no raw output |
| NFR-REL-01 | B05 · S02 | Engine-off browser startup |
| NFR-REL-02 | B09–B10 · S02, S04 | Independent resolution and applicable checks during outage |
| NFR-REL-03 | B10, B13–B14 · S01, S10 | Zero false blockers in clean and verified update controls |
| NFR-REL-04 | B06, B13–B17 · S13, S21, S23 | Zero unsupported definitive causes |
| NFR-REL-05 | B12–B13, B17 · S22 | Current identity or explicit limitation after recreation |
| NFR-REL-06 | B06, B18 · S28 | Equivalent classifications across three unchanged runs |
| NFR-REL-07 | B11, B17 · S24 | Manual recovery without restart |
| NFR-USA-01 | B17 · S01, S30 | Each workflow starts within two actions after selection |
| NFR-USA-02 | B06, B17 · S09, S17, S21 | Resource, evidence and next action on every failure and warning |
| NFR-USA-03 | B17 · S01, S21, S30 | Accessible text labels independent of color |
| NFR-USA-04 | B08, B17 · S01, S27 | Visible project, target and observation time |
| NFR-USA-05 | B17 · S30 | Both views at 1366 × 768 without horizontal page scrolling |
| NFR-USA-06 | B18, Document, Ship · S30 | First investigation following documented setup |
| NFR-PER-01 | B05, B18 · S30 | Startup to usable dashboard |
| NFR-PER-02 | B12, B18 · S01, S30 | Ten browser timings at reference workload |
| NFR-PER-03 | B11, B18 · S02, S24, S30 | Elapsed time to visible unreachable outcome |
| NFR-PER-04 | B17–B18 · S30 | Elapsed time to in-progress feedback |

Use the [proposed performance targets](verification.md#measurements-and-release). Record individual results and review misses before any target change.

## Release gates

These checks support the [minimum release acceptance](../product/acceptance-criteria.md#minimum-release-acceptance) checklist. All remain open. Apply them to the actual candidate, repeat applicable checks on shipped artifacts and record review of failures. Experiment results alone cannot close a release gate.

| Gate | Required evidence | Coverage anchors |
|---|---|---|
| G-01 · Inspection only | Allowed traffic and unchanged Docker resources and files | NFR-SEC-01, AC-61, AC-68, EXP-03, S28 |
| G-02 · Local access | Windows success, IPv4 loopback and external denial | NFR-SEC-02, EXP-07, EXP-08, S29 |
| G-03 · Browser authorization | Authority, origin, page credential and session controls prevent unauthorized access and work | NFR-SEC-03, EXP-09, S27, S29 |
| G-04 · File authorization | Confined direct and transitive reads, safe replacement handling and special-object rejection | FR-001, NFR-SEC-04, EXP-05, S29 |
| G-05 · Target verification | Reject unsupported destinations and prevent cross-target association | FR-002, FR-005, EXP-01, EXP-02, EXP-03, S03, S25 |
| G-06 · Sensitive information | No prohibited disclosure or persistence on normal and error paths | NFR-PRV-01 through NFR-PRV-04, EXP-10, S05, S26 |
| G-07 · Safe rendering | All supplied content remains inert | NFR-SEC-05, EXP-10, S26 |
| G-08 · Probe privacy | Only permitted bounded metadata reaches results | FR-015, NFR-PRV-05, S21, S26 |
| G-09 · Engine independence | Dashboard and independent checks available during outage | FR-004, AC-07, AC-16, S02 |
| G-10 · Recovery and freshness | Refresh recovers and excludes stale, superseded or misassociated evidence | FR-021, AC-64 through AC-67, S22, S24, S27 |
| G-11 · Diagnostic correctness | All supported seeded blockers detected, zero false blockers in clean and verified update controls | FR-006 through FR-012, NFR-REL-03, S01, S04, S05, S08 through S15 |
| G-12 · Incomplete evidence | Qualified findings, consistent counts and no unsupported certainty | FR-017 through FR-019, FR-022, S13, S21 through S23, S25 |
| G-13 · Bounded execution | Verify admission, limits, cancellation, actual termination, race safety and recovery | NFR-REL-06, NFR-PER-01 through NFR-PER-04, EXP-06, S27, S28, S30 |
| G-14 · Supported installation | First-run walkthrough and both workflows from release archive | FR-020, NFR-USA-06, S01, S02, S24, S30 |
