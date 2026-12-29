# Working on DeployGuard

DeployGuard is a local, inspection-only Docker Compose investigation assistant for software developers. The initial environment is Windows 11 with WSL Ubuntu and Docker Desktop WSL integration. Follow the lifecycle in order: Understand, Plan, Build, Test, Review, Document, Ship and Automate. Work within the active task's authorization. Record reviewed scope changes before treating them as release criteria. Keep personal schedules, internal deadlines and development-hour estimates out of repository documentation unless the product owner explicitly requests their inclusion.

## Product boundaries

- Use one explicitly selected local Compose file and one supported local Docker target per investigation. Keep both preflight and post-start diagnostics available through the web dashboard.
- Preserve dashboard access without Docker Engine. Keep deployment, corrective edits and Docker lifecycle operations under developer control.
- Use Compose as the deployment definition. Additional override support and direct dependency context are stretch goals. Exclude numerical readiness scoring and mandatory custom configuration.
- Keep all P0 and P1 capabilities. Bring any proposed reduction or changed support assumption to human review before changing scope or release criteria.

## Build boundaries

- Read the [architecture and decisions](docs/architecture/system.md) and the assigned [Build task](docs/plan/build-roadmap.md). Wait for human handoff and task authorization. Limit edits and execution to that task's areas and permissions. Review adoption and milestone evidence with the owner.
- Keep the native WSL Go executable modular. Wire adapters in `cmd/deployguard`. Keep rules pure in `diagnostic`, authorized reads in `project`, integrations in `compose` and `docker`, orchestration in `investigation` and embedded UI and HTTP admission in `web`.
- Docker SDK and compose-go are [conditional choices](docs/architecture/integration.md). Isolate experiment dependencies. Review compatibility, security and evidence before production adoption. Never silently switch implementations, targets or environment versions.
- Follow the [security controls](docs/architecture/security-reliability.md). Enforce loopback, independent page authorization, file confinement before reads, verified targets and transport allowlisting. Alias uncertain identifiers. Count cancelled work until it terminates.

## Engineering and evidence

- Preserve requirement, story and acceptance IDs. When scope changes, update matching criteria, scenarios and release gates together. Keep observed facts separate from interpretations and deployment predictions.
- Use the [verification plan](docs/testing/verification.md) and [traceability matrix](docs/testing/traceability.md). Run only authorized checks. Cover each module separately, including clean controls, legitimate update ownership, stale observations and unavailable or ambiguous evidence. Keep live checks opt-in. Record executor, environment, commands, actual outcomes, failures and pending checks. Never infer verification or model metadata.
- Use only synthetic examples and fixtures. Keep employer information, customer data and credentials out of the project and evidence. Record model and reasoning information only when attributable to an actual session or turn.
- Treat Docker Engine permissions as privileged according to the environment. Constrain dashboard operations to inspection, protect local browser requests and render diagnostic content as text. Keep sensitive inputs and raw inspection payloads out of user-facing results and logs. Withhold raw health probe output by default.
- Preserve existing work. Seek authorization before any destructive action outside the user's scope, including resource removal, Git history changes or overwriting user work. Keep synthetic fixture setup and cleanup bounded to explicitly identified fixtures.
- Review Git status and diffs, including new files and dependency changes. Commit or push only when authorized. Retain sanitized task evidence and preserve the separate session-history deliverable.

Use the [requirements](docs/product/requirements.md), [acceptance criteria](docs/product/acceptance-criteria.md) and [evidence index](docs/codex-evidence/evidence-index.md) when handing work across lifecycle stages.
