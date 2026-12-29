# Planned HTTP and dashboard contracts

[Decision 005](../decisions/005-http-dashboard.md) and DG-P05 define one embedded page and three application endpoints. Use same-origin JSON, asynchronous browser requests and one bounded response per operation. No jobs, polling, command forwarding or separate refresh endpoint.

## Request contract

All application endpoints require an independent page credential in a dedicated header and exact authority validation. Apply [browser admission](security-reliability.md#browser-admission) before work. Send JSON objects with exact camelCase keys, uppercase enum values and RFC 3339 UTC timestamps. Only the server issues opaque input, target and selection references. Scope them to the authorized page. Never take filesystem paths, commands, environment values or Docker endpoints from JSON.

| Endpoint | Request | Successful response (HTTP 200) |
|---|---|---|
| `GET /api/bootstrap` | No body or query. Credential required even when Origin is absent. | `application` name/status, non-secret `sessionId`, authorized `inputOptions` and `targetOptions` (ID and safe display name), current `selection` or null and workflow `capabilities`. No integration calls. |
| `POST /api/selection` | `inputId`, `targetId`, positive `requestSequence` and optional validated `explicitProjectName` | Echo sequence, new `selectionId`, `project`, `target`, `limitations` and `availableWorkflows`. |
| `POST /api/investigations` | Current `selectionId`, `workflow`, new `requestSequence`. Require `intent` for `PREFLIGHT` and omit it for `DIAGNOSTICS`. | Current investigation envelope with finalized findings and coverage, including valid partial results and blockers. |

Intent is `INITIAL_DEPLOYMENT` or `ORDINARY_UPDATE`, explicitly confirmed by the developer. The application shell (`GET /`) and known embedded assets (`GET /assets/*`) are outside the JSON API.

Selection authorizes one file and one supported target. Bound the preview to safe identity, prerequisites and connectivity. Avoid full resolution if identity is reliable without it. Otherwise resolve within budget or show identity pending. Do not enumerate containers or run diagnostic rules for preview. A selected authorized file may be invalid or unresolved. Keep both workflows accessible during an Engine outage.

## Response values

- `project` carries `inputId`, `displayName`, `effectiveName` and `nameSource` when established, plus `resolution` (resolved, invalid, unavailable or incomplete). Distinguish explicit, permitted environment, Compose name and directory sources. Never guess an identity.
- `target` carries `id`, `displayName`, `verification`, `connectivity`, applicable `observedAt` and optional safe `osType` and `engineVersion`. Keep raw endpoint and Engine identity internal.
- Investigation envelope fields are `investigationId`, `selectionId`, `requestSequence`, `generation`, `workflow`, `intent` (null for diagnostics), `executionStatus` (`COMPLETED` or `PARTIAL`), `project`, `target`, `startedAt`, `completedAt`, `coverage`, `summary`, `findings` and optional runtime `services`. Running, cancelled and failed requests have separate UI states.
- Each runtime service row carries `serviceId`, `displayName`, `association`, `associationCompleteness`, `instance`, `containerState`, `exitCode`, `health`, `publicationCoverage`, `findingIds` and `observedAt` as applicable. A null association denotes undetermined. Omit uncertain instance values with a reason. Preserve explicit availability, including observed zero. Derive rows from the same backend evidence without additional findings or counts.

Use these values consistently at every endpoint. `CHECKING` is transient UI activity. A successful response from an incompatible Engine establishes reachability only. Report the incompatibility and withhold resource inspection.

| Assessment | verification | connectivity |
|---|---|---|
| Initial | NOT_CHECKED | NOT_CHECKED |
| Supported response | VERIFIED | AVAILABLE |
| Absent endpoint | UNAVAILABLE | UNAVAILABLE |
| Access denied | UNAVAILABLE | DENIED |
| Deadline | UNAVAILABLE | TIMEOUT |
| Rejected before connection | UNSUPPORTED | NOT_CHECKED |
| Unsupported or incompatible responsive Engine | UNSUPPORTED | AVAILABLE |
| Identity uncertain despite response | INCONCLUSIVE | AVAILABLE |

## Findings and coverage

Each finding requires `id`, `ruleId`, `workflow`, context via its enclosing result, `resource`, `result`, `impact`, `impactScope`, `title`, `expected`, `observed`, `interpretation`, `limitations` and `observedAt`. Include `relatedResources` when applicable. Use safe typed facts for configuration, variable requirements, containers, ownership, ports, process exits, health and limitations. Explain unavailable evidence. Empty collections must not imply successful inspection.

| Classification | `recommendedAction` and `verification` | Limitations |
|---|---|---|
| PASS/NONE | Optional | Include scope qualifications where needed |
| FAIL/BLOCKER, FAIL/DEGRADED, WARN/ADVISORY | Both required | Include applicable limits |
| INCONCLUSIVE/UNKNOWN | Both required | Explain missing or conflicting evidence |
| SKIPPED/NONE | Optional | Explain inapplicability |
| SKIPPED/UNKNOWN | Both required directly or via an accessible prerequisite finding | Name the unsupported condition or prerequisite |

`coverage.status` is `COMPLETE`, `PARTIAL` or `UNAVAILABLE`. Its limitations identify reason, affected rules/resources and safe explanatory text. The server supplies `summary.results` and `summary.impacts` counts, `deploymentBlockers`, `investigationBlockers`, `incompleteChecks`, `unsupportedChecks`, `inapplicableChecks` and a scoped `message`. Reconcile returned records and disclose omitted totals or unknown counts when limited. Never conceal a known blocker. No incomplete investigation may imply a clean pass.

For a synthetic running API expected on 8080 and observed on 8081, show both ports under DG-RUN-005, WARN/ADVISORY. Ask the developer to check the invocation and refresh. Increment the advisory and warning counts only. Apply the [diagnostic policy](diagnostics.md) on the server.

## Errors and refresh ordering

Use a safe `error` envelope with `code`, `message`, optional `field`, `action`, `retryable` and non-secret `requestId`. Minimize unauthorized responses. Use 400 for malformed content, 403 for authorization failure, 409 for obsolete sequence/selection or required reconfirmation, 413 for oversized bodies, 415 for wrong media type, 422 for invalid fields or unsupported target selection, 500 for unexpected processing failure and 503 for temporary application capacity failure.

A prohibited top-level input reference is rejected. A forbidden dependency discovered in an authorized file stops that read and yields a safe resolution limitation. Invalid Compose, Engine denial or outage, ownership blockers and partial findings can all produce successful HTTP 200 investigation responses.

1. Start each session's accepted sequence at zero. Increment before selection and investigation actions. Mark previous results stale immediately, abort superseded requests and show progress. A view switch preserves selected context.
2. Atomically accept only a newer sequence within the page session. Assign a server generation for each admitted investigation. Reauthorize actual inputs and collect fresh evidence on manual refresh. Never rely on preview results.
3. Recheck session, selection, sequence, generation and identity before publication. Require confirmation after effective project or Engine identity changes. Discard late responses in the browser as well. Cancellation alone is insufficient.
4. On a failed or cancelled refresh hide prior success or label it stale, keeping safe context for retry. On Engine return, refresh reconnects without application restart.

## Browser workflow

Open the printed local URL, load the page and bootstrap. Show an explicit empty selection or instructions for authorized launch if no inputs exist. Confirm file, optional explicit project name and target. Show the effective project separately from the filename, target status and observation time.

After selection, choosing an intent activates preflight, then **Run preflight** initiates it. **Diagnostics** then **Run diagnostics** starts the runtime workflow. Changing intent invalidates earlier preflight results. **Refresh** repeats the current workflow after external corrections.

Keep progress, invalid input, unavailable Engine, request failure, partial coverage, cancellation and stale status distinct. Lead with scoped summary and limitations. Show service rows in diagnostics. Retain backend ordering and show result, impact, resource and next step with expandable expected versus observed evidence, interpretation, guidance, verification and time. Optional filters preserve the full summary and incomplete counts. Provide no corrective controls.

Use semantic controls, visible focus, keyboard-operable details, textual labels alongside color, live status announcements and safe wrapping. Stack long evidence when needed. Verify both views at 1366 × 768 without horizontal page scrolling.
