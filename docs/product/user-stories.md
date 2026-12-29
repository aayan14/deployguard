# Target users and stories

The primary audience is software developers running local multi-service Compose projects. These synthetic personas describe expected users for a pilot.

| Persona | Need |
|---|---|
| Maya, a junior full-stack developer | Find why a project will not start or which service exited during onboarding. |
| Leo, a backend developer switching between projects | Identify the existing owner of a port or container name before starting a stack. |
| Priya, a solo maintainer | Confirm that a recreated container reflects the intended configuration and inspect failed health probes. |

| ID | As a developer, I want to… |
|---|---|
| US-01 | Identify Docker Engine connectivity problems before deployment. |
| US-02 | Identify conflicting published ports and their owners. |
| US-03 | Identify containers holding explicitly requested names. |
| US-04 | Locate invalid Compose configuration and missing required variables. |
| US-05 | Identify exited, restarting or missing service containers. |
| US-06 | Investigate Docker health failures using available probe evidence. |
| US-07 | Inspect the ports my services actually publish. |
| US-08 | Refresh after an external correction and see the current observation. |
| US-09 | See legitimate ownership recognized during an ordinary update. |
| US-10 | Identify differences between intended configuration and observed runtime state. |

For preflight, the developer selects the file and target, confirms the effective project and selects initial deployment or ordinary update. They review the findings, correct the issue in their normal workflow and rerun preflight. For diagnostics, they return after a deployment attempt, inspect relevant containers and refresh after applying a fix. The [acceptance traceability matrix](acceptance-criteria.md#traceability) links these stories to requirements and fixtures.
