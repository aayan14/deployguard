# 001 · Product direction

**Status** — Approved by the product owner for a constrained MVP. Architecture selection remains a Plan-stage decision.

DeployGuard began as a broad proposal to catch preventable deployment problems, including port and name conflicts, invalid configurations, environment issues, image freshness and dependency failures. DG-U02 narrowed the users to software developers, the environment to local Docker and the interface to a web dashboard serving both preflight and diagnostics.

DG-U03 found substantial overlap. Dockhand documents context-aware Compose checks and runtime inspection. DockUp already spans pre-start port warnings and runtime monitoring. The container-preflight CLI offers host-aware checks and guidance. Docker and Compose provide the underlying inspection and configuration tools. [Research findings and sources](../product/competitor-analysis.md)

| Alternative | Rationale |
|---|---|
| General-purpose Docker dashboard | Competes on broad lifecycle and monitoring features with high solo delivery cost. |
| Docker Desktop extension | Fits Desktop users, with platform and distribution dependencies. DG-U03 documented a Marketplace submissions pause during its research. |
| CLI plugin | Fits terminal automation and lowers interface work. The owner retained a web dashboard for inspecting and comparing evidence. |
| Project-local script | Low-cost baseline for a single project, with manual comparison or project-specific maintenance. |
| Custom deployment definition | Can express application-specific expectations, with extra onboarding and configuration drift. |
| Focused local Compose dashboard | Retains the selected interface and tests the value of ownership-aware findings and expected-versus-observed comparison. |

The approved pivot is a local inspection-only assistant for one explicitly selected Compose file, with a dashboard that opens when Engine is unavailable. The developer controls all corrective actions. Effective Compose configuration and Docker observations are scoped to the selected inputs and target. A passing check is time-bound, and Docker-visible bindings cover only part of the host environment. Competitive advantage and productivity gains await measurement. [Approved requirements](../product/requirements.md)
