# Verification plan

**Pending.** These are proposed procedures and expected outcomes. Use the [roadmap](../plan/build-roadmap.md) and [traceability matrix](traceability.md) alongside the [acceptance baseline](../product/acceptance-criteria.md). Early experiments inform adoption. Repeat the relevant controls on production adapters and the candidate.

## Execution and evidence

**C** means Codex may run an authorized isolated check where the required facilities are available. **D** means developer-terminal, Windows browser or separate authorized network-client verification. **C+D** combines preliminary controls with supported-environment confirmation. The earlier Codex environment discrepancy remains unresolved. Mark missing checks pending or blocked. A simulated response cannot verify live Docker behavior.

For every variant record task and fixture ID, candidate revision, versions, execution environment and responsible executor, initial conditions, expected result, actual observed outcome, sanitized evidence, cleanup and review decision. Include actual timestamps when available. Retain failed cases, corrections and reruns. A missing observation is never a pass. Compare against the [manual reference](../architecture/integration.md#dg-p02-v1-environment-reference) before changing dependencies.

Use synthetic data only. Give live fixtures unique per-run identities and a dedicated directory. Record the resource IDs and ownership outside the application before checks. Verify port availability and avoid privileged containers, real credentials, unrelated mounts, host data or Docker socket mounts. Setup, external corrections and cleanup require separate authorization and remain outside the inspected application. Verify ownership against the run inventory before removing only identified fixtures. If uncertain, stop affected cleanup and record it. No broad prefix deletion, global pruning, context, permission or firewall changes. Keep private captures out of repository evidence.

## Module coverage

Keep candidate dependencies under isolated `test/experiments/` modules where useful. Do not initialize the production module until DG-B05 is authorized. Maintain an inventory of every module path, pinned candidates, required tools, Docker-free checks, opt-in checks and evidence status. A production-root check alone is insufficient to close coverage for nested modules.

For **each** module, from its own module root, verify the intended dependency graph and integrity, run its package tests and static checks, then run race-enabled checks for concurrent paths where supported. Record module path, toolchain, actual command, packages exercised, result, exclusions and reason for unavailable checks. A module with no runnable tests needs an explicit harness invocation and evidence. Keep live suites opt-in. Include each retained module in subsequent verification and the Automate-stage matrix. A removed experiment retains its decision evidence and applicable regression cases in production tests.

At adoption, inspect direct and transitive changes, supported Go version, security advisories, upstream provenance, maintenance, license/notice requirements and compatibility with the installed environment. Review and pin only dependencies needed in production. Changes of version, isolation model or supported environment require a recorded decision and relevant reruns.

## Experiments

Run DG-B03 first, then the independent portions of DG-B04, DG-B02 and DG-B01. Finish Docker-specific privacy verification with DG-B02 evidence. Do not run untrusted reference variants through an unrestricted CLI. Each experiment fails adoption if its pass condition is violated. Use the contingency table below.

### DG-B03 · Authorized processing

| ID and prerequisite | Minimal fixture and procedure | Pass condition and evidence | Cleanup and coverage |
|---|---|---|---|
| EXP-05 · C+D, isolated roots and access instrumentation | Put authorized Compose, interpolation, environment and label files beside a separate denied synthetic tree. Exercise traversal, absolute paths, links, replacement, aliases, interpolated references, special objects, remote sources, external inheritance and mount boundaries. Repeat after selection changes and on proposed WSL storage. | Observe actual reads and attempted egress. Authorized controls resolve. No prohibited content read or remote retrieval, no blocking or consuming open of special objects. Record safe access decisions and consistency results. For workers demonstrate enforced file, network and inherited-resource restrictions. | Stop instrumentation and dispose of the dedicated tree. FR-001, FR-006–008, FR-021, AC-01, AC-11, AC-15, AC-21, AC-64, S25–S27, S29, G-04, G-06 |
| EXP-06 · C+D, bounded experiment environment and observable workers | Compare a small valid control with bounded nesting, alias, expansion, oversize and slow variants. Cancel while executing, submit competing work and observe actual termination and recovery. | Record peak resources, elapsed times, active counts and release events. Limits hold, work never exceeds capacity, the cancelled worker retains its permit until stopped and an ordinary subsequent run succeeds. | Confirm termination and release isolated resources. FR-008, FR-017, FR-021, AC-15–16, AC-58, AC-66–67, S27–S28, S30, G-12–G-13 |

### DG-B04 · Compatibility and disclosure

| ID and prerequisite | Minimal fixture and procedure | Pass condition and evidence | Cleanup and coverage |
|---|---|---|---|
| EXP-04 · C+D, EXP-05 controls and developer's installed CLI | Vary one project across name precedence, profiles, invalid YAML/model, optional and required values, short/long ports, duplicates within/across services, names, ranges and dynamic assignments. Compare normalized candidate and CLI projections under identical authorized inputs. Repeat candidate without Engine or CLI. | Supported semantics agree, unsupported distinctions survive and independent resolution works. Record version pair, normalized differences and safe error categories only. | Release fixtures and raw output buffers. FR-001–002, FR-006–009, FR-011, AC-01–02, AC-11–12, AC-14–26, AC-36, S02, S04–S05, S07–S08, S14–S16, S25, G-04, G-09, G-11 |
| EXP-10 · C+D, safe projection harness, B02 evidence for Docker and B01 for browser confirmation | Seed distinct synthetic markers in values, names, labels, custom errors, payloads, probes and exceptions. Inspect valid, invalid and partial outputs at domain, HTTP, rendering and logging boundaries. | Record per-field outcomes. No prohibited marker or raw probe output escapes. Uncertain identities use consistent neutral aliases, text stays inert and correlation remains correct. Retest production browser in B17. | Discard private captures and fixtures. FR-007, FR-015, FR-018–019, AC-17–21, AC-43–48, AC-56–58, S05, S21, S26, G-06–G-08 |

### DG-B02 · Docker observation

| ID and prerequisite | Minimal fixture and procedure | Pass condition and evidence | Cleanup and coverage |
|---|---|---|---|
| EXP-03 · C+D, recording test transport and candidate SDK | Serve synthetic negotiation, information, listing and inspection responses. Record normalized methods, versioned paths and queries. Exercise prohibited variants only against fakes. Confirm allowed traffic on the approved target after pre-dial checks. | Exact required inventory works. No unexpected operation reaches the test destination. Record operation categories and counts without payloads. | Close recorder and discard captures. NFR-SEC-01, NFR-SEC-04, AC-61, AC-68, S28–S29, G-01, G-05 |
| EXP-02 · C+D, controlled target evidence, EXP-03 before live contact | Simulate unsupported Linux, Windows, conflicting context, remote and changed identities. Verify rejection before any remote dial. On the permitted local endpoint compare observed Desktop indicators and ID continuity with controls. | Record sanitized provenance and decisions. Only sufficiently corroborated targets reach resource inspection. Replacement invalidates associations. | Stop fake endpoints and close connections. FR-002, FR-005, FR-008, FR-021, AC-03–04, AC-06–10, AC-67, S03, S24–S25, S27, G-05, G-10 |
| EXP-01 · C+D, candidate version, EXP-03 and EXP-02 pre-dial checks | Use API 1.43 responses then the verified developer endpoint with one authorized running and one stopped fixture. Compare negotiated version and safe listing/inspection facts against the developer workflow. | Required calls and data succeed on the reference Engine, incompatible responses are safely classified. Record versions and sanitized comparisons. | Close clients and follow authorized fixture cleanup. FR-002, FR-005, FR-010–016, AC-06, AC-27–54, S01, S09, S12, S19, S21, G-01, G-05 |

### DG-B01 · Local browser

| ID and prerequisite | Minimal fixture and procedure | Pass condition and evidence | Cleanup and coverage |
|---|---|---|---|
| EXP-07 · D, normal WSL terminal and Windows browser | Start a synthetic loopback shell with protected bootstrap and no Docker dependency. Open the printed URL, check navigation, assets and bootstrap, repeat during an authorized outage. | Local access works independently of Docker. Record browser and WSL settings, safe header categories and sanitized screen evidence. | Close listener and sessions after related checks. FR-004, FR-020, AC-07, AC-62, S02, S29–S30, G-02, G-09 |
| EXP-08 · D, EXP-07 and authorized second client | Confirm local success. Check only the assigned application port on the authorized workstation from the separate client. Verify listener binding and networking mode. | Local positive control succeeds while external access fails. Record both outcomes and binding evidence. | Close listener. Leave networking unchanged. NFR-SEC-02, AC-62, S29, G-02 |
| EXP-09 · C+D, controlled second origin and fake invocation counters | Open, duplicate, reload and restore tabs. Use different projects and overlapping sequences. Try unauthorized reads and submissions, capacity and expiry. | Unauthorized callers obtain no data and trigger zero inspection calls. Each copy establishes independent authority without revoking the original. Record state transitions and invocation counts without credentials. | Close pages, sessions and test origins. FR-020–021, AC-04, AC-63–67, S27, S29, G-03, G-10 |

## Regression layers

| Layer | Planned checks |
|---|---|
| Docker-free domain tables | Synthetic context, expected/observed evidence, rule ID, allowed pair, limitations, prohibited claims and counts. OWN/ASC cover both intents, transfers and ambiguity. DUP/PORT cover distinct same-service requests, equivalent declarations, TCP/UDP and IPv4 overlap. MAP requires advisory differences and missing publications. RUN distinguishes zero exit and missing health. |
| Isolation and coordination | IMM and REF cover nested mutation, independent generations, ordering and cancellation. Use fake adapters, clocks and explicit completion barriers. Race-check sessions, permit release, expiry and shutdown under load. Repeat unchanged classifications three times and shuffle equivalent inputs. |
| HTTP contracts and privacy | Verify exact paths, request shapes, casing, duplicate keys, limits, credentials, origins and status codes. Check complete, partial and rejected responses, alias consistency, health exclusion and summaries. Exercise safe recovery from logging and serialization failures. |
| Project and Compose | Repeat authorized/denied access and bounded parser controls on production resolution. Library tests run without Docker. Installed CLI comparison and WSL storage behavior require the supported environment. |
| Docker | Controlled endpoints cover denial, wrong identity, redirects, malformed or incomplete responses, deadlines and prohibited operations. Opt-in real fixtures verify Desktop identity, stopped names, labels, default addresses, active publications, state, health and recreation. |
| Browser | Use synthetic state first, then the packaged application. Verify Host and cross-origin rejection, framing, request invocation counts, tabs, stale generations, inert text, caching, keyboard access, announcements, context and two-action journeys. |

For inspection-only evidence, record allowed outbound operations **and** compare synthetic file contents, resource identities, configuration and lifecycle state before and after investigations. Account for natural health/timestamp changes. Separate developer fixture actions from application requests.

## Measurements and release

Record versioned candidate, platform, initial state, workload, cold/warm conditions, individual measurements and misses. Proposed targets are usable startup within five seconds, at least nine of ten investigations within five seconds at up to ten services and 50 observable containers on a responsive Engine, visible unreachable-Engine outcome within ten seconds and progress within one second. Measure at the browser. Review misses before revising targets.

Smoke-test the candidate during B18. At Ship verify archive contents and checksum, extract away from the source tree, follow the documented first-run setup, confirm embedded assets, Engine-off operation, recovery, both synthetic workflows and external correction followed by refresh. Check 1366 × 768 without horizontal page scrolling. Record observed evidence for the [release gates](traceability.md#release-gates) and the entire product acceptance checklist.

## Contingencies

| Failed condition | Safe response and review |
|---|---|
| Resolver confinement, parity or parser limits | Block affected production adoption. Review restricted reads, enforceable worker controls, another compatible version or a confined CLI. Repeat fidelity, containment, cancellation and privacy checks. |
| SDK compatibility, unsupported transport or uncertain identity | Preserve independent checks. Reject the affected target. Review corroborating evidence or an alternative compatible client and rerun operation controls. |
| WSL connectivity, external isolation or browser authorization | Withhold unsafe access. Review forwarding, exact authority and page initialization. Never widen the listener or invalidate another active session to recover a duplicated tab. |
| Disclosure or resource exhaustion | Stop the affected path. Correct projections, aliases, limits or termination accounting and retain a synthetic regression. |
| Incorrect classification or stale result | Keep the failing control, correct the rule or ordering and rerun related positive, negative and incomplete cases. Review semantic changes with the owner. |

Record the failure and human decision. No silent substitutions, permission changes or P1 reductions. Follow the [approved fallback process](../product/requirements.md#exclusions-and-fallback) for any scope change.
