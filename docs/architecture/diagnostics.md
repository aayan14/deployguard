# Planned diagnostic engine

[Decision 004](../decisions/004-diagnostic-engine.md) incorporates DG-P03-R1. Evaluate pure Go functions over one investigation snapshot. The [approved result definitions](../product/requirements.md#results-and-missing-evidence) govern every finding. Keep observed facts, interpretations and developer actions separate.

## Evidence model

| Value | Required information and constraints |
|---|---|
| Investigation context | Opaque investigation, input and selected target IDs, generation, workflow and start time. Effective project identity when established. Preflight requires confirmed initial deployment or ordinary update. Never infer intent from existing resources. |
| Environment assessment | Input authorization, resolution and connectivity categories, identity evidence, observed versions and times. Create a verified target only with sufficiently corroborated local Engine ID, Desktop evidence and Linux OS type. |
| Intended project and service | Effective name and source, active unique services, each explicit name if declared, network and instance support, normalized bindings and coverage. Invalid resolution never becomes an empty successful project. |
| Intended binding | Service and distinct effective declaration identity, original address kind, effective address when known, fixed/dynamic/range classification, host port when fixed, destination and protocol. |
| Observed container | Target, immutable ID, actual name, bounded project/service, instance number and one-off facts, state, exit evidence, health, publications, completeness and time. |
| State and health | Lifecycle status, applicable exit code, restart count, start/finish times, configured probe presence, Docker health status and recent probe exit codes and timestamps. Exclude raw output. |
| Observed publication | Owning ID, activity (active, inactive or uncertain), host address and port, protocol, destination, support and time. |
| Association and ownership | Intended service and resource, association, occupancy, owner ID where known, relationship if established, supporting facts, contradictions and completeness. |
| Investigation result | Context, target assessment, execution status, currentness, scoped coverage, ordered findings, reconciled summary and start/completion times. |

Use named identifiers and enums, `time.Time`, parsed `netip.Addr` values and validated `uint16` fixed ports (1–65535). A present exit code 0 differs from an unknown exit code. Empty, absent after sufficient inspection, unknown, unsupported, inapplicable and stale values carry distinct meanings. An empty slice proves absence only with sufficient coverage.

Track completeness per scope and resource as complete, partial, unavailable, unsupported, contradictory or stale, with reasons and time. Keep raw integrations and sensitive inputs outside the rule model. Where identity is needed, use private comparison keys and separate approved display representations.

**Snapshot ownership.** Copying a Go struct can retain shared slices, maps and pointers. Transfer exclusive ownership or copy mutable data, including nested collections, at adapter and snapshot boundaries. Treat finalized inputs as read-only. Sort private working copies, return independent findings and allocate a fresh snapshot on refresh. No shared mutable result buffers. IMM-01–07 cover non-mutation, nested isolation, sorting, refresh and concurrency.

## Result policy

| Result | Permitted impacts | Evidence rule |
|---|---|---|
| PASS | NONE | Verify this supported condition within the stated scope and time. |
| FAIL | BLOCKER, DEGRADED | Establish a failed condition. Name the blocked operation or observed adverse runtime condition. |
| WARN | ADVISORY | Observed condition warrants review and may be intentional. |
| INCONCLUSIVE | UNKNOWN | Check applies but evidence is insufficient or contradictory. Give the reason. |
| SKIPPED | NONE, UNKNOWN | Inapplicable without adverse impact, or unsupported/blocked with uncertain impact. Name the reason or prerequisite. |

A failed Engine connection is FAIL/BLOCKER for Engine-dependent investigation. Skip dependent checks and run available configuration checks. Invalid configuration blocks resolution separately from unavailable tooling. Preserve independent runtime facts only with reliable project association. A missing prerequisite never becomes a deployment prediction.

## Rule catalog

| Stable ID | Workflow | Decision and evidence |
|---|---|---|
| DG-ENV-001 | Both | Guard one authorized input. Reject unauthorized selection before work. |
| DG-ENV-002 | Both | Reject unsupported targets. Withhold inspection on inconclusive identity. |
| DG-ENV-003 | Both | Distinguish responsive, denied, unavailable, timed out and incompatible Engine access. |
| DG-ENV-004 | Preflight | Require confirmed intent before submission. |
| DG-CFG-001 | Both | Resolve and validate effective identity and supported model. Distinguish invalid input and missing tool. |
| DG-CFG-002 | Both | Identify a missing required variable or an empty value where non-empty is required. Show the name only when safe. Optional substitution alone establishes no application failure. |
| DG-CFG-003 | Both | Identify unsupported features and constrained checks without unsupported conclusions. |
| DG-CFG-004 | Preflight | Detect distinct overlapping effective fixed requests, including within a service. |
| DG-CFG-005 | Preflight | Duplicate active explicit names block configuration unless already reported by resolution. |
| DG-PRE-001 | Preflight | Compare active Docker-visible publications and identify actual owners. |
| DG-PRE-002 | Preflight | Compare actual occupied explicit names, including stopped owners. No generated-name prediction. |
| DG-PRE-003 | Preflight | Apply the shared intent/ownership table inside port and name findings. |
| DG-RUN-001 | Diagnostics | Associate current ordinary instances with active services. |
| DG-RUN-002 | Diagnostics | Report current lifecycle state, instance and applicable times. |
| DG-RUN-003 | Diagnostics | Evaluate process completion with the observed exit code. |
| DG-RUN-004 | Diagnostics | Report Docker health and bounded available probe metadata. |
| DG-RUN-005 | Diagnostics | Compare supported intended and observed binding sets for associated running instances. |
| DG-RUN-006 | Diagnostics | Qualify missing, partial, disappearing or contradictory evidence at the affected check. |

### Prerequisites and guidance

Reject malformed and unauthorized requests at [HTTP admission](http-dashboard.md#errors-and-refresh-ordering). Do not generate a second diagnostic finding for a rejected request. For admitted investigations use the following guidance with the decision tables below.

| Rules | Verified condition or limitation | Developer action and verification | Coverage examples |
|---|---|---|---|
| DG-ENV-001, DG-ENV-004 | Confirm input and required intent. A changed input that cannot be reauthorized blocks the affected investigation path. | Confirm the authorized selection and intent again. Check the displayed context on retry. | FR-001, FR-003, AC-01, AC-05, S11, S29 |
| DG-ENV-002, DG-ENV-003 | Verified local target and responsive connection pass separately. An established unsupported destination or failed connection blocks dependent inspection. Uncertain identity is inconclusive. | Check the selected Desktop integration and existing authorization externally. Refresh and verify the target before relying on observations. | FR-002, FR-005, AC-03, AC-06 through AC-10, S02, S03, S24, S25 |
| DG-CFG-001, DG-CFG-002 | Successful supported resolution passes. Invalid model or unsatisfied required interpolation is FAIL/BLOCKER for the intended configuration. Missing tooling blocks resolution only. | Check declared inputs and deployment invocation privately. Correct externally and refresh to verify the effective project and active services. | FR-006, FR-007, AC-11, AC-12, AC-16 through AC-21, S04, S05 |
| DG-CFG-003, DG-RUN-006 | Unsupported or blocked checks use SKIPPED/UNKNOWN. Insufficient applicable evidence is INCONCLUSIVE/UNKNOWN. | Identify the unsupported feature or missing facts. Check the actual invocation and current instance, then refresh where evidence can change. | FR-008, FR-017, AC-15, AC-54, AC-58, S22, S23, S25 |
| DG-CFG-004, DG-CFG-005 | A verified active overlap or duplicate explicit name is FAIL/BLOCKER for the configuration. Complete disjoint requests pass. | Compare both declarations, resolve the overlap externally and recheck the effective model. | FR-009, FR-011, AC-22 through AC-26, AC-36, S04, S08, S14, S15 |
| DG-PRE-001 through DG-PRE-003 | Apply the ownership table to the intended binding or explicit name and its observed holder. | Check holder identity and intent before any external change. Refresh to reassess occupancy and ownership. | FR-010 through FR-012, AC-27 through AC-35, S09 through S13 |
| DG-RUN-001 through DG-RUN-004 | Evaluate association before attributing state, exit or probe evidence. | Check project identity and process expectations. Compare refreshed state, available exit code and probe timing with the developer's own inspection. | FR-013 through FR-015, AC-37 through AC-48, S19 through S23 |
| DG-RUN-005 | Apply the mapping table only to supported, comparable evidence. | Check effective declarations and current publications. Verify again after any external correction. | FR-016, AC-49 through AC-55, S16 through S18, S23 |

## Association and ownership

Restrict candidates to the verified target and effective project. Examine service metadata, ordinary instance number, one-off evidence, immutable ID and current inspection consistency. Exclude inactive services and one-offs from ordinary expectations. Never choose an arbitrary candidate. Matching labels alone establish neither definitive association nor resource ownership.

| Candidate evidence | Association | Relevant completeness |
|---|---|---|
| One corroborated ordinary instance, no relevant contradictions | Verified | Complete |
| No plausible instance after sufficient discovery | Missing | Complete |
| Multiple plausible instances | Ambiguous | Complete or partial |
| Contradictory identity | Ambiguous | Contradictory |
| Incomplete discovery with zero or one plausible instance and insufficient evidence of uniqueness | Undetermined | Partial |
| Unsupported arrangement, failed inspection or obsolete generation | Undetermined | Unsupported, unavailable or stale respectively |

`AssociationStatus` has three values, verified, missing and ambiguous. Undetermined means no association value. Evaluate completeness specifically for identity. Missing health metadata does not invalidate an established identity. Occupancy independently takes occupied, unoccupied or unknown. Assign a relationship only when established as expected instance, different service or unrelated. Otherwise leave it unset. Preserve confirmed occupancy when ownership cannot be resolved. Missing labels alone cannot prove unrelated ownership. A one-off can occupy a resource without being an expected instance.

| Actual resource evidence | Initial deployment | Ordinary update |
|---|---|---|
| No visible conflict with sufficient coverage | PASS/NONE | PASS/NONE |
| Verified unrelated current owner | FAIL/BLOCKER | FAIL/BLOCKER |
| Verified intended ordinary instance owns the resource | WARN/ADVISORY, confirm intent | PASS/NONE |
| Different service in same project | FAIL/BLOCKER if active declarations prove a conflict, otherwise INCONCLUSIVE/UNKNOWN | WARN/ADVISORY if transfer is plausible, otherwise INCONCLUSIVE/UNKNOWN |
| Uncertain owner or instance affects judgment | INCONCLUSIVE/UNKNOWN | INCONCLUSIVE/UNKNOWN |

Always retain an independent confirmed configuration blocker. Apply ownership to the specific publication or name. A stopped owner still holds its actual name. Configured bindings alone do not establish current port occupancy. Qualify transitions and re-evaluate recreated IDs.

## Binding decisions

1. **Intended duplicates.** Normalize equivalent short and long forms with TCP as the default. Respect effective Compose deduplication. Group fixed requests by host port and protocol. Compare every distinct effective pair, including same-service requests with different destinations. Emit one blocker per confirmed overlap, keyed by both declarations in canonical order.
2. **Docker preflight.** Compare each intended fixed request with current active publications, then apply ownership. A different destination does not avoid host overlap. A clean pass covers only Docker-visible resources on this target at observation time.
3. **Runtime agreement.** Require a uniquely associated running instance. Compare address, host port, protocol **and** container destination. Remove exact set matches independent of order. Describe individual differences only for reliable pairings. Keep dynamic assignments separate. Never infer absence from an incomplete listing.

| Address pair, with matching host port and protocol | Preflight overlap | Runtime equality |
|---|---|---|
| Explicit IPv4 wildcard on both sides or identical supported specific addresses | Yes | Yes |
| Wildcard and specific IPv4, including loopback, either direction | Yes | No |
| Different supported specific IPv4 addresses | No | No |
| Omitted address | Use established effective semantics only | Same condition |
| Unsupported range or IPv6-specific comparison | Unsupported | Unsupported |

TCP and UDP do not conflict. Preserve uncertain default semantics even after normalization. Do not allow an unsupported comparison to contribute to a clean conclusion.

| DG-RUN-005 condition | Result |
|---|---|
| Verified equivalent mapping set | PASS/NONE |
| Verified difference in host port, destination, protocol or address | WARN/ADVISORY |
| Verified missing expected publication with sufficient applicable evidence | WARN/ADVISORY |
| Insufficient evidence, ambiguous correspondence or identity | INCONCLUSIVE/UNKNOWN |
| Dynamic assignment, shown when available | SKIPPED/NONE for fixed comparison |
| Unsupported comparison | SKIPPED/UNKNOWN |

For example, expected 8080 and observed 8081 warrant checking the effective deployment invocation and refreshing after an external correction. The discrepancy alone establishes no application or deployment failure.

## Runtime interpretation

| Observation | Classification and limit |
|---|---|
| Running | PASS/NONE for state only. No application readiness inference. |
| Created, restarting or paused | WARN/ADVISORY. Report the transition without inferring a loop or cause. |
| Exited, observed zero | PASS/NONE for process completion, including successful initialization. |
| Exited nonzero or dead | FAIL/DEGRADED for the observed process or container condition. |
| Removing, unknown exit outcome, missing or ambiguous instance | INCONCLUSIVE/UNKNOWN where applicable. Never invent a cause. |
| Healthy / unhealthy / starting | PASS/NONE, FAIL/DEGRADED, WARN/ADVISORY respectively. A probe describes its own outcome. |
| No configured probe | SKIPPED/NONE |
| Unknown configuration or unavailable applicable status | INCONCLUSIVE/UNKNOWN. Preserve established status if only probe details are missing. |

Skip running-instance comparisons for stopped containers and explain the prerequisite. Label any available historical evidence by time. Preserve independent findings during partial failures.

## Finalization and test families

Use the [finding contract](http-dashboard.md#findings-and-coverage). Group a specific variable failure with its resolution consequence, state with exit evidence, ownership with the affected occupancy and related skips with the primary prerequisite. Keep distinct proven conflicts. Deduplicate by workflow, rule, semantic resource and ordered related identities, independent of generation. Reconcile contradictory facts before deduplication.

Sort investigation blockers, configuration/deployment blockers, degraded conditions, advisories, inconclusive checks, skips and passes. Break ties by rule, project, service, resource kind and normalized identities. Reconcile all counts after deduplication. Distinguish incomplete coverage from legitimate inapplicability. No score or deployment guarantee.

Use these synthetic families in [verification](../testing/verification.md). Apply variants within a case where needed.

| Family | Planned controls and assertions |
|---|---|
| OWN-01–07 | Clean, unrelated, expected update, matching initial, different service, ambiguous and stopped owner. Check occupancy separately for names and ports. |
| ASC-01–06 | Exercise each association row above. Include stale and conflicting labels, one-offs and disappearing IDs. |
| PORT-01–09 | Wildcard, loopback, disjoint specific addresses, TCP/UDP, verified runtime address difference (PORT-05, advisory), omitted address, dynamic, range and IPv6-specific variants. |
| DUP-01–07 | Across services, same service with different destinations, same-service wildcard overlap, deduplicated short/long equivalents, separate protocols, inactive service and reordered declarations. Check exact conflict counts. |
| MAP-01–08 | Equivalent sets, host change, destination change, protocol or address change, confirmed missing, insufficient evidence, skipped dynamic or unsupported comparisons, then summary reconciliation. Verified differences and missing publications increment warnings and advisories. MAP-08 must leave blocker and degraded counts unchanged. |
| RUN-01–05 | Running, initialization exit zero, adverse exit, transitions and all probe variants. Verify absence of speculative conclusions. |
| IMM-01–07 | Compare inputs before and after evaluation, nested slices, nested maps, private sorting, mutated result isolation, refreshed snapshots and concurrent readers. |
| REF-01–03 | Context change, failed refresh and late completion. Reject stale publication in server and browser. |
