# Planned system architecture

**Plan baseline** — DG-P01 through DG-P06 accepted in principle. This is a design for Build. The [requirements](../product/requirements.md) and [acceptance criteria](../product/acceptance-criteria.md) govern scope. Implementation, experiments and release verification are pending.

## Read by responsibility

| Decision and rationale | Build contract |
|---|---|
| [001 · Product direction](../decisions/001-product-direction.md) | [Stories and workflows](../product/user-stories.md) |
| [002 · Application architecture](../decisions/002-application-architecture.md) | Process, dependencies and lifecycle below |
| [003 · Integration](../decisions/003-docker-compose-integration.md) | [Inputs, Compose and Docker](integration.md) |
| [004 · Diagnostic engine](../decisions/004-diagnostic-engine.md) | [Evidence and rules](diagnostics.md) |
| [005 · HTTP and dashboard](../decisions/005-http-dashboard.md) | [API and interaction](http-dashboard.md) |
| [006 · Security and reliability](../decisions/006-security-reliability.md) | [Trust boundaries, budgets and recovery](security-reliability.md) |

Use the [roadmap](../plan/build-roadmap.md), [verification plan](../testing/verification.md) and [traceability matrix](../testing/traceability.md) for task scope and expected evidence.

## Deployment and evidence flow

Run one native Linux process in WSL Ubuntu on Windows 11. Open the printed loopback address in the Windows browser. Serve HTML, CSS and vanilla JavaScript embedded in the Go executable. The planned installation needs no Go toolchain, Node.js, database or container hosting the application. Docker observations need existing authorized Docker Desktop WSL integration with Linux containers. The resolver's runtime prerequisites depend on the integration decision.

```mermaid
flowchart TD
    UI[Windows browser] -->|Same-origin JSON| Web
    subgraph WSL[WSL Ubuntu · DeployGuard executable]
      Web[net/http and embedded assets] --> App[Investigation coordinator]
      App --> Files[Authorized input handler]
      Files --> Compose[Compose resolver]
      App --> Target[Local target validator]
      Target --> Observe[Restricted observer]
      Compose -->|Intended configuration| Snap[Isolated evidence snapshot]
      Observe -->|Current observations| Snap
      App -->|Context and prerequisite outcomes| Snap
      Snap --> Rules[Association, ownership and rules]
      Rules --> Results[Findings and coverage summary]
      Results -->|Current generation only| Web
    end
    Observe -->|Permitted inspection| Engine[Docker Desktop Engine]
    Web -->|Safe projection| UI
```

The arrows describe data flow. The coordinator joins independent outcomes even if a branch fails. Neither the browser nor a diagnostic rule can access the Engine directly.

## Proposed repository layout and dependency direction

Create each area only when its task is authorized. Production is one Go module. No public library API is planned.

| Proposed area | Responsibility and permitted imports | Main checks |
|---|---|---|
| `cmd/deployguard/` | Launch options, construct concrete adapters, inject them, coordinate shutdown. May import all internal packages. | Startup and exit |
| `internal/diagnostic/` | Value models, evidence, ownership, bindings, configuration, preflight, runtime, findings and summary. Standard library only. | Table cases, ordering, input isolation |
| `internal/project/` | Trusted roots, authorized inputs, bounded private snapshots. Standard library plus reviewed OS facilities if required. | Temporary filesystem controls |
| `internal/compose/` | Convert authorized snapshots into diagnostic values. Imports project, diagnostic and the reviewed resolver. | Fidelity, privacy, confinement |
| `internal/docker/` | Endpoint assessment, restricted transport, observation and projection. Imports diagnostic and the reviewed client. | Recording endpoint and live controls |
| `internal/investigation/` | Own narrow interfaces for input provider, resolver, target validator and observer. Orchestrate requests, generations, deadlines and capacity. Imports project and diagnostic contracts. | Fake adapters, cancellation, race checks |
| `internal/web/` | Own the investigation service interface consumed by handlers. Serve `assets/`, enforce browser admission, validate JSON, manage sessions and project safe responses. Imports investigation and diagnostic contracts. | HTTP and browser suites |
| `test/` | Shared synthetic `fixtures/`, `integration/`, `browser/` and isolated `experiments/`. Keep unit tests beside their packages. | Verify each experiment module separately |
| `docs/` | Product, decisions, architecture, plan, testing and Codex evidence. | Links and traceability |
| `scripts/verification/`, `scripts/release/`, `.github/workflows/` | Later verification helpers, candidate packaging and repository automation as justified by stage. | Clean artifact smoke checks and observed workflow runs |

Adapters implement consumer-owned contracts using shared value types. Only the entry point wires concrete integrations. Keep SDK objects, Compose library types, files, clocks and HTTP requests out of rules. Use plain constructors and small interfaces. Avoid dependency cycles, a generic rule framework and persistent jobs.

## Investigation lifecycle

1. Establish trusted launch inputs, bind loopback and serve the dashboard without contacting Docker. An unavailable input leaves a usable selection explanation. A listener failure must never widen exposure.
2. Bootstrap an isolated page. Confirm one input, optional explicit name and target. Preview identity with bounded work. Require developer-confirmed intent for preflight.
3. Admit a new request sequence and generation. Mark previous evidence stale. Reauthorize current inputs and assess the selected target independently. Collect new observations only after target verification.
4. Combine facts from this generation with timestamps and scoped limitations. Preflight checks declarations and occupied resources. Diagnostics associates instances and compares runtime evidence. Preserve independent facts when a prerequisite fails.
5. Classify once, reconcile counts, project safe data and publish only if the context is still current. A diagnostic failure can be a successful HTTP exchange. On an application error, retain selection where safe and offer retry without restoring old success.
6. Manual refresh repeats acquisition. Developers perform corrections externally. Keep only current in-memory state. On shutdown stop admission, cancel active work, drain within budget, release handles and invalidate sessions.

Ship a versioned Linux archive for the supported architecture with the executable, setup instructions, applicable notices and checksum information. Verify the archive independently of the source workspace before release.
