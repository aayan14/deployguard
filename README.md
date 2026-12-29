# DeployGuard

DeployGuard is a planned local Docker Compose investigation assistant for software developers who run multi-service projects on their workstations. A Compose file can resolve successfully while a conflicting Docker resource blocks startup. After startup, a running container can publish a different port from the one the developer expects. Diagnosing either case can require comparing configuration, resource ownership and container inspection output.

DeployGuard will bring that evidence together in a local web dashboard. Developers will continue to deploy and apply corrections through their usual Docker workflow.

## Planned MVP

- **Preflight** checks the selected Docker Engine, resolves one explicitly selected local Compose file, and identifies supported fixed port and explicit container name conflicts. An ordinary update accounts for resources owned by the service being updated.
- **Diagnostics** shows container state, exit details, Docker health status and available probe exit codes and timestamps. It compares intended fixed published ports with observed bindings.
- **Findings** show the evidence, its limits, the suggested next action and how to verify it. Manual refresh rechecks the selected project. The dashboard must open with Docker Engine stopped.

The first supported environment is Windows 11 with WSL Ubuntu and Docker Desktop WSL integration. The dashboard performs inspection only. Engine access itself can carry broader privileges.

## Development status

Architecture planning and human documentation review are complete. The product owner approved DG-P07 as the technical Plan baseline in DG-P07-R1. Build requires separate task-specific authorization. The first recommended Build task is DG-B03, filesystem and parser feasibility. All feasibility experiments, implementation, acceptance tests and release gates remain pending.

The design uses one native Go executable in WSL Ubuntu. Go's standard HTTP server will serve embedded HTML, CSS and vanilla JavaScript to a Windows browser over IPv4 loopback. Investigations stay in memory. Configuration resolution runs independently of Docker observation. The preferred Docker Go SDK and compose-go integrations require compatibility, security and privacy verification before adoption.

## Project documentation

- [Problem statement](docs/product/problem-statement.md)
- [Target users and stories](docs/product/user-stories.md)
- [Competitor analysis](docs/product/competitor-analysis.md)
- [Product strategy](docs/product/product-strategy.md)
- [Requirements](docs/product/requirements.md)
- [Acceptance criteria](docs/product/acceptance-criteria.md)
- [Product direction decision](docs/decisions/001-product-direction.md)
- [System architecture and technical decisions](docs/architecture/system.md)
- [Build roadmap and review checkpoints](docs/plan/build-roadmap.md)
- [Verification plan](docs/testing/verification.md) and [requirements coverage](docs/testing/traceability.md)
- [Lifecycle evidence](docs/codex-evidence/evidence-index.md)
