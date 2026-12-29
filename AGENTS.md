# Working on DeployGuard

DeployGuard is a local, inspection-only Docker Compose investigation assistant for software developers. The initial environment is Windows 11 with WSL Ubuntu and Docker Desktop WSL integration. Follow the lifecycle in order: Understand, Plan, Build, Test, Review, Document, Ship and Automate. Work within the active task's authorization. Record reviewed scope changes before treating them as release criteria. Keep personal schedules, internal deadlines and development-hour estimates out of repository documentation unless the product owner explicitly requests their inclusion.

## Product boundaries

- Use one explicitly selected local Compose file and one supported local Docker target per investigation. Keep both preflight and post-start diagnostics available through the web dashboard.
- Preserve dashboard access without Docker Engine. Keep deployment, corrective edits and Docker lifecycle operations under developer control.
- Use Compose as the deployment definition. Additional override support and direct dependency context are stretch goals. Exclude numerical readiness scoring and mandatory custom configuration.
- Architecture and technology choices belong to the Plan stage. Reuse existing capabilities and add dependencies only when they solve a concrete requirement.

## Engineering and evidence

- Preserve requirement, story and acceptance IDs. When scope changes, update matching criteria, scenarios and release gates together. Keep observed facts separate from interpretations and deployment predictions.
- Verify supported behavior through normal workflows and synthetic fixtures, including clean controls, legitimate update ownership, stale observations and unavailable or ambiguous evidence. Report execution and results only when observed.
- Use only synthetic examples and fixtures. Keep employer information, customer data and credentials out of the project and evidence. Record model and reasoning information only when attributable to an actual session or turn.
- Treat Docker Engine permissions as privileged according to the environment. Constrain dashboard operations to inspection, protect local browser requests and render diagnostic content as text. Keep sensitive inputs and raw inspection payloads out of user-facing results and logs. Withhold raw health probe output by default.
- Preserve existing work. Seek authorization before any destructive action outside the user's scope, including resource removal, Git history changes or overwriting user work. Keep synthetic fixture setup and cleanup bounded to explicitly identified fixtures.

Use the [requirements](docs/product/requirements.md), [acceptance criteria](docs/product/acceptance-criteria.md) and [evidence index](docs/codex-evidence/evidence-index.md) when handing work across lifecycle stages.
