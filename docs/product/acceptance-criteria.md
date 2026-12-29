# MVP acceptance criteria

**Execution status** — Every criterion, scenario and release gate below is pending. These are synthetic test specifications. Use the [supported scope and result definitions](requirements.md) when evaluating outcomes.

## Functional criteria

| Capability | IDs and expected observations |
|---|---|
| Selection and intent | **AC-01** Select one local file and show inputs, project identity and target. **AC-02** Use a supported explicit project name for association. **AC-03** Reject remote or unsupported targets with a reason. **AC-04** Invalidate previous results on project change. **AC-05** Show the confirmed initial or ordinary-update intent. |
| Connectivity | **AC-06** Responsive Engine passes. **AC-07** With Engine stopped before startup, the dashboard opens and reports unavailability. **AC-08** Observable permission denial is distinct from unavailability. **AC-09** Dependent checks skip with the failed prerequisite named. **AC-10** Refresh recovers after the Engine returns without app restart. |
| Configuration | **AC-11** Resolve valid supported inputs to required service data. **AC-12** Invalid YAML or model produces an actionable failure. **AC-13** Stretch under FR-028. An explicitly ordered override changes the effective binding used by checks. **AC-14** Inactive-profile services produce no missing-service finding. **AC-15** Unsupported inputs show a coverage limitation without a definitive unsupported finding. **AC-16** Independent resolution checks run during Engine outage where prerequisites exist. Unavailable tooling is reported as a prerequisite failure. |
| Required variables | **AC-17** Name the missing required variable. **AC-18** An empty value fails a declared non-empty requirement. **AC-19** Providing a valid value allows resolution without disclosure. **AC-20** An unresolved optional variable alone produces no confirmed application failure. **AC-21** Synthetic secret values stay absent from findings, responses and logs. |
| Duplicate bindings | **AC-22** Two active services requesting overlapping fixed bindings produce a blocker naming both. **AC-23** The same numeric TCP/UDP port produces no conflict. **AC-24** Supported wildcard and specific IPv4 overlap is recognized in either direction. **AC-25** Dynamic allocations skip the fixed check with a reason. **AC-26** Unsupported address or range comparisons stay incomplete. |
| Docker-visible port conflicts | **AC-27** An unrelated container's overlapping binding is a blocker with owner evidence. **AC-28** A verified same-service owner in an ordinary update passes the ownership check. **AC-29** The matching owner in initial mode prompts intent review. **AC-30** Ambiguous ownership is inconclusive when it affects the decision. **AC-31** A clean inspection passes only within Docker-visible scope. |
| Explicit names | **AC-32** An unrelated running name owner is a blocker. **AC-33** The same holds for a stopped owner. **AC-34** Verified expected ownership passes in an ordinary update. **AC-35** Report both occupancy and any ownership uncertainty. **AC-36** Duplicate active explicit names produce a configuration blocker or equivalent Compose resolution failure. |
| Runtime container state | **AC-37** Show the current associated running instance and state. **AC-38** A nonzero exit shows the code and failed process outcome. **AC-39** A successful initialization exit alone produces no failure. **AC-40** Show restart state and available evidence. **AC-41** A missing container is reported without an assumed cause. **AC-42** Multiple plausible instances prevent definitive association. |
| Health | **AC-43** Display Docker-reported healthy. **AC-44** Display unhealthy and available recent probe exit code and timestamp. **AC-45** Display starting distinctly from unhealthy. **AC-46** No configured probe yields SKIPPED / NONE. **AC-47** Withhold raw probe output by default and identify unavailable probe metadata. **AC-48** A probe failure alone supports neither application unavailability nor definitive root cause. |
| Published ports | **AC-49** Equivalent normalized fixed mapping sets pass. **AC-50** Expected 8080 versus observed 8081 shows both. **AC-51** A differing container port, protocol or supported address is identified. **AC-52** Identify an expected fixed binding absent from an associated running container with complete evidence. **AC-53** Display observed dynamic assignment without a fixed mismatch. **AC-54** Missing or ambiguous identity prevents definitive comparison. **AC-55** Describe possible causes conditionally and give a verification step. |
| Findings | **AC-56** Every check has an approved result and impact. **AC-57** Failures and warnings show resource, evidence, interpretation, next action and verification. **AC-58** Inconclusive and skipped outcomes show reasons and limits. **AC-59** Summary counts match findings and show incomplete coverage. **AC-60** Results contain no readiness score or deployment guarantee. **AC-61** The developer controls corrective operations. |
| Dashboard | **AC-62** Both views are accessible locally. **AC-63** Switching views preserves context. **AC-64** Refresh collects new observations with a new observation time. **AC-65** External recreation followed by refresh shows the current associated instance. **AC-66** Failed refresh never presents previous success as current. **AC-67** Out-of-order completion cannot replace newer results. **AC-68** Dashboard actions leave Docker resources and deployment files unchanged. |

## Synthetic scenarios

Record the fixture, starting conditions, expected outcome, Docker and Compose versions, environment, actual result and evidence when executed. Use variants where a row covers multiple conditions.

| ID | Setup | Expected outcome |
|---|---|---|
| S01 | Clean supported project with a matching running service | Scoped passes, correct association and no blockers. |
| S02 | Engine stopped before dashboard startup | Dashboard opens, connectivity fails, available independent checks run and dependents skip. |
| S03 | Engine access denied | Permission-specific failure, with safe guidance. |
| S04 | Invalid YAML, invalid model, unavailable Compose tooling and duplicate explicit names as separate variants | Configuration error, prerequisite failure or duplicate-name blocker as applicable. |
| S05 | Required value missing, empty or valid, plus optional unresolved variant | Named safe failure for the first two, valid resolution for the third and qualified optional behavior. |
| S06 | Explicit override changes a fixed binding | Stretch. Merged binding drives the check. |
| S07 | Service behind an inactive profile | No false missing-service finding. |
| S08 | Two active services request an overlapping fixed binding | Blocker naming both services. |
| S09 | Unrelated container holds intended binding | Blocker naming owner and binding. |
| S10 | Matching service owns port and explicit name in update mode | Expected ownership and no false blockers. |
| S11 | Same matching owner with initial intent | Advisory prompting intent review. |
| S12 | Unrelated owner holds an explicit name, running and stopped variants | Name blocker in each variant. |
| S13 | Insufficient owner identity or conflicting metadata | Occupancy reported, interpretation inconclusive. |
| S14 | Same numeric host port with TCP and UDP | Distinct bindings without false conflicts. |
| S15 | Wildcard and specific IPv4 overlap in both directions | Overlap identified. |
| S16 | Dynamic publication | Display observed assignment when available and skip fixed rules. |
| S17 | Actual mapping differs in host port, destination, address or protocol | Specific mismatch with intended and observed evidence. |
| S18 | Fixed publication missing from verified running instance | Missing binding finding. |
| S19 | Container exits nonzero or restarts | State and available evidence shown. |
| S20 | One-time initialization exits successfully | No false failure solely from exit. |
| S21 | Healthy, starting, unhealthy, absent and unavailable metadata variants | Distinct states and evidence handling. Raw probe text withheld by default. |
| S22 | External container recreation and a disappearing-container variant | Current association or explicit incomplete observation on refresh. |
| S23 | Zero or multiple plausible matching instances | No speculative cause or definitive port comparison. |
| S24 | Engine becomes available after a failed check | Manual recovery without restarting DeployGuard. |
| S25 | Remote target, unsupported profile activation, IPv6 or range variants | Reject unsupported target and show affected unsupported coverage. |
| S26 | Synthetic secrets and untrusted diagnostic text | No sensitive disclosure, inert rendering and default probe text withholding. |
| S27 | Project/target change, failed refresh and overlapping requests | No stale or out-of-order results presented as current. |
| S28 | Repeated investigations against unchanged fixtures | Equivalent classifications and no dashboard mutations. |
| S29 | Browser-origin, network access and unauthorized input checks | External access and unauthorized requests rejected. |
| S30 | Reference-size timing and documented first-run walkthrough | Record proposed timing measurements, onboarding and viewport results. |

## Traceability

All stories appear in [user stories](user-stories.md). FR-018, FR-019 and FR-022 apply across findings. S29 and S30 add explicit verification coverage for gates that DG-U05 listed outside its scenario inventory.

| Story | Functional requirements | Criteria | Scenarios |
|---|---|---|---|
| US-01 | FR-002, FR-004, FR-005 | AC-01–03, AC-06–10 | S02–03, S24–25 |
| US-02 | FR-008–010, FR-012 | AC-15, AC-22–31 | S01, S08–09, S13–16, S25 |
| US-03 | FR-011–012 | AC-32–36 | S04, S10, S12–13 |
| US-04 | FR-001, FR-006–008 | AC-01–04, AC-11–12, AC-14–21 | S01–02, S04–05, S07, S25–26 |
| US-05 | FR-013–014, FR-017 | AC-14, AC-37–42 | S01, S07, S19–20, S23 |
| US-06 | FR-013, FR-015 | AC-43–48 | S21, S26 |
| US-07 | FR-013, FR-016 | AC-49–53 | S01, S16–18 |
| US-08 | FR-004, FR-020–022 | AC-59, AC-62–68 | S01–02, S22, S24, S27–30 |
| US-09 | FR-002–003, FR-012 | AC-05, AC-28–30, AC-34–35 | S10–11, S13 |
| US-10 | FR-006, FR-013, FR-016–019, FR-022 | AC-49–61 | S01, S17–18, S23 |
| US-04, US-10 (stretch) | FR-028 | AC-13 | S06 |

| Non-functional group | Scenarios |
|---|---|
| NFR-SEC-01–06 | S03, S25–26, S28–29 |
| NFR-PRV-01–05 | S05, S21, S26, S28–29 |
| NFR-REL-01–07 | S01–04, S10, S13, S22–24, S27–28 |
| NFR-USA-01–06 | S01, S09, S17, S21, S30 |
| NFR-PER-01–04 | S01–02, S24, S30 |

## Minimum release acceptance

- [ ] Pass all P0 and P1 criteria in the approved scope, including both dashboard workflows and startup with Engine stopped.
- [ ] Detect every supported seeded blocker, with zero false blockers in clean and verified update controls.
- [ ] Qualify incomplete or stale evidence and avoid unsupported root-cause claims. Findings provide evidence and verification.
- [ ] Verify inspection-only behavior, browser and file boundaries, safe rendering, secret handling and default withholding of raw health probe output.
- [ ] Verify the documented first-run setup and reproduce the two-workflow synthetic demonstration on the supported environment.
- [ ] Record observed synthetic test results and measure proposed performance targets. Record any misses and obtain review before revising scope or targets.
- [ ] Prepare the release artifacts and verify that the documented setup works from those artifacts in the supported environment.
