# MVP requirements

**Baseline** — DG-U05 as amended by the product owner in DG-U06. The MVP targets Windows 11, WSL Ubuntu and Docker Desktop with WSL integration using Linux containers.

P0 protects core operation and product identity. P1 is required for the approved MVP. Any fallback requires a reviewed scope revision. P2 is stretch. All security, privacy and diagnostic correctness gates apply to any released scope.

## Functional requirements

| ID | Priority | Requirement |
|---|---|---|
| FR-001 | P0 | Select one explicitly chosen local Compose file per investigation. |
| FR-002 | P0 | Identify and display the selected supported local Docker target and effective Compose project identity when available. |
| FR-003 | P0 | Require confirmation of initial deployment or ordinary update for preflight and display the selected intent. |
| FR-004 | P0 | Open and operate the dashboard with Docker Engine unavailable. |
| FR-005 | P0 | Check selected Engine connectivity and distinguish observable access denial from unavailability. |
| FR-006 | P0 | Resolve and validate the effective model for supported Compose inputs. |
| FR-007 | P1 | Identify explicitly required variables that prevent resolution, including required non-empty values. Keep values private. |
| FR-008 | P0 | Identify unsupported conditions and show which checks they constrain. |
| FR-009 | P1 | Detect overlapping fixed host bindings declared by active services. |
| FR-010 | P0 | Detect supported conflicting host bindings visible to the selected Engine. |
| FR-011 | P1 | Detect explicit name conflicts, including stopped owners. |
| FR-012 | P0 | Interpret ownership using target, project, service, instance and declared intent. Qualify ambiguous associations. |
| FR-013 | P0 | Associate observable containers with intended services when the evidence supports the association. |
| FR-014 | P0 | Display current container state, instance identity and available exit details. |
| FR-015 | P1 | Display Docker health status and available recent probe exit codes and timestamps. Withhold raw probe output by default. |
| FR-016 | P0 | Compare expected fixed published mappings with observed bindings for associated running containers. |
| FR-017 | P0 | Identify missing, partial or ambiguous service evidence and qualify the conclusion. |
| FR-018 | P0 | Use consistent results and impacts for structured findings. |
| FR-019 | P0 | Include supporting evidence, interpretation, remediation, verification and applicable limitations. |
| FR-020 | P0 | Provide preflight and diagnostics views in the local dashboard. |
| FR-021 | P0 | Provide manual refresh and show observation time and context. Discard or clearly mark stale observations. |
| FR-022 | P0 | Summarize findings, blockers and incomplete checks. |
| FR-023 | P2 | Show direct declared dependency context. |
| FR-024 | P2 | Export a diagnostic report. |
| FR-025 | P2 | Show targeted log excerpts. |
| FR-026 | P2 | Detect listeners outside Docker. |
| FR-027 | P2 | Retain investigation history. |
| FR-028 | P2 | Support one additional explicitly selected local override in declared order, using effective merged values. |

FR-028 keeps the override stretch item separate from FR-006. AC-13 and S06 retain their identifiers under the stretch requirement. FR-015 and related criteria prioritize health status, exit codes and timestamps. Raw probe output is optional and withheld by default. FR-004 remains mandatory. Performance thresholds are targets awaiting measurement.

## Supported scenarios

| Area | MVP boundary |
|---|---|
| Target | One supported local Docker Desktop Engine. Reject remote targets. Other operating environments and Windows containers are outside initial support. |
| Compose inputs | One explicitly selected local file and supported local interpolation inputs. Use the effective project name, including a supported explicit project name. Implicit override discovery, remote or externally composed definitions, and arbitrary file chains are outside scope. |
| Active services | Default active services, with inactive profiles excluded. Explicit profile activation, partial-service invocations, replicas and one-off containers are outside scope. |
| Published ports | Fixed single-port TCP or UDP on supported IPv4 bindings. Support equivalent normalized short and long declarations. Compare wildcard and supported specific addresses, including loopback. IPv6-specific overlap, ranges, host networking, Swarm and specialized network drivers are outside scope. |
| Dynamic publications | Display observed assignment where available and skip fixed-port comparison. |
| Name ownership | Explicit names across running and stopped containers. Generated name prediction is outside scope. |
| Runtime evidence | Container state, exit evidence, Docker health metadata and published ports. Application probes and dependency connectivity are outside scope. |

An omitted host address may be treated as the supported wildcard only when effective binding semantics are established. For preflight, compare host address overlap, host port and protocol. For runtime, also compare the container destination. Treat unsupported or uncertain binding comparisons as incomplete. A scoped PASS covers Docker-visible observations only.

## Intent and ownership

| Observation | Initial deployment | Ordinary update |
|---|---|---|
| No visible conflicting resource with sufficient evidence | PASS within inspection scope | PASS within inspection scope |
| Unrelated current owner with an overlapping binding or occupied explicit name | FAIL / BLOCKER for the supported operation | FAIL / BLOCKER for the supported operation |
| Verified matching project, service and ordinary instance owns the resource | WARN / ADVISORY. Ask the developer to confirm intent. | PASS / NONE for expected ownership |
| A different service in the project owns the resource | FAIL if the intended active configuration establishes a conflict. Otherwise report uncertain ownership consequences. | WARN if a transfer may be intended, or INCONCLUSIVE where available evidence cannot resolve it. |
| Owner or instance ambiguous | Report observed occupancy and return INCONCLUSIVE where identity affects the outcome. | Same evidence rule. |

Use the selected target, effective project and service metadata, supported instance identity and actual resource ownership together. A known stopped owner still occupies its explicit name. Where identity evidence is missing, report that fact separately from the observed binding or name.

## Results and missing evidence

| Result | Meaning |
|---|---|
| PASS | The specific supported condition was verified within the stated scope and observation time. |
| FAIL | Evidence establishes a failed condition. |
| WARN | Evidence establishes a condition that warrants review and may be intentional. |
| INCONCLUSIVE | The applicable check lacks enough evidence for a reliable judgment. |
| SKIPPED | The check is inapplicable, unsupported or blocked by a failed prerequisite. Give the reason. |

Impact is independent of result. **BLOCKER** names a supported deployment or investigation operation that is blocked. **DEGRADED** marks an observed runtime condition such as a failing configured probe. **ADVISORY** calls for review. **UNKNOWN** means impact is uncertain. **NONE** applies to scoped passes or inapplicable checks without an adverse finding.

Report Engine connectivity failure as **FAIL / BLOCKER for Engine-dependent investigation** and skip its dependent checks. Run independent configuration checks when resolution prerequisites are available. Report invalid configuration separately from unavailable resolution tooling. If configuration cannot be resolved, skip comparisons requiring intended values. Show independently established runtime evidence only when project association is reliable. During partial inspection or disappearing containers, preserve valid independent findings and qualify affected ones. On project or target change, invalidate prior current results. A failed refresh must never present older evidence as current.

Show workflow, target/project context, affected resource, result, impact and observation time. For findings include applicable expected and observed evidence, supported interpretation, remediation, verification and limits. A probe failure establishes the probe outcome. An exit code of zero describes the process outcome. Missing containers and mismatched bindings require qualified interpretation.

## Non-functional requirements

| ID | Release verification or proposed measurement |
|---|---|
| NFR-SEC-01 | Supported dashboard operations leave Docker resources and deployment files unchanged. |
| NFR-SEC-02 | Default dashboard access succeeds locally and fails from another network client in the supported environment. |
| NFR-SEC-03 | An unauthorized browser origin cannot obtain investigation data or initiate inspection. |
| NFR-SEC-04 | Reject remote targets, arbitrary command requests and filesystem access outside authorized trusted inputs. |
| NFR-SEC-05 | Untrusted synthetic diagnostic text and labels render as inert text. |
| NFR-SEC-06 | Access denial is reported with safe guidance that preserves Docker permissions. |
| NFR-PRV-01 | Synthetic secret values are absent from findings, responses, logs and errors. |
| NFR-PRV-02 | Normal responses omit raw inspection payloads and environment dumps. |
| NFR-PRV-03 | Investigation data stays local. |
| NFR-PRV-04 | No automatic persistent investigation history or report. |
| NFR-PRV-05 | Default health evidence uses bounded metadata. Raw output is optional, withheld by default and withheld when its disclosure is uncertain. |
| NFR-REL-01 | Dashboard opens with Engine stopped. |
| NFR-REL-02 | Available independent configuration checks complete during Engine outages. |
| NFR-REL-03 | Zero false blockers in approved clean and legitimate-ownership controls. |
| NFR-REL-04 | Zero unsupported definitive root-cause claims in inconclusive controls. |
| NFR-REL-05 | After recreation, refresh displays the current instance or an explicit evidence limitation. |
| NFR-REL-06 | Three unchanged synthetic runs yield equivalent classifications. |
| NFR-REL-07 | Refresh recovers after Engine returns without restarting DeployGuard. |
| NFR-USA-01 | After selection, initiate either workflow within two dashboard actions. |
| NFR-USA-02 | Every failure and warning identifies resource, evidence and next action. |
| NFR-USA-03 | Results have accessible text labels alongside any color. |
| NFR-USA-04 | Results show project, target and observation time. |
| NFR-USA-05 | Both views work at 1366 × 768 without horizontal page scrolling. |
| NFR-USA-06 | Documented setup suffices for a first investigation on the supported environment. |
| NFR-PER-01 | Proposed target. Usable dashboard within five seconds of normal startup after installation. |
| NFR-PER-02 | Proposed target. At least nine of ten investigations within five seconds for up to ten services and 50 observable containers on a responsive local Engine. |
| NFR-PER-03 | Proposed target. Visible unreachable-Engine outcome within ten seconds. |
| NFR-PER-04 | Proposed target. In-progress feedback within one second. |

Inspection-only describes DeployGuard's operations. The process's underlying Docker Engine access may grant broader privileges. The local browser and project input boundaries need verification on Windows and WSL, including referenced files and sensitive Compose output.

## Exclusions and fallback

Lifecycle controls, deployment execution, config editing, automated fixes, general log viewing, continuous monitoring, remote management, product-level CI/CD integrations, custom deployment definitions and numerical readiness scores are outside the MVP. Repository-level automation using GitHub Actions or equivalent tools is permitted for testing, validation and release workflows.

Review scope before removing P1 capabilities. Preserve both workflows, Engine-independent startup, one-file resolution, scoped ownership-aware port preflight, container state and exits, intended/observed port comparison, structured findings and manual refresh. If necessary, simplify dedicated variable reporting, binding address coverage, probe detail, explicit-name checks and duplicate-binding coverage in that order. Record affected criteria and supported scenarios. Keep security, privacy and diagnostic correctness intact.
