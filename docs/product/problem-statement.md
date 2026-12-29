# Problem statement

Developers starting local Docker Compose projects can discover an invalid effective configuration or occupied Docker resource only when they attempt startup. After startup, a container can run with settings that differ from the intended deployment or fail a health probe. Developers must establish which project, service and container the observations refer to before deciding what to change.

| When evidence is available | Examples | Consequence |
|---|---|---|
| Configuration resolution | Invalid Compose model, explicitly required variable missing, duplicate fixed binding | Deployment stalls or starts only partially |
| Target inspection before startup | Engine unavailable, unrelated container publishes an overlapping binding, stopped container retains an explicit name | Startup or container creation can fail |
| Runtime inspection | Nonzero exit, unhealthy probe, unexpected published mapping | Investigation may focus on the wrong service or configuration |

An intended mapping can be compared with Docker's observed binding. Application reachability, credential validity, dependency connectivity and image freshness require additional evidence or a project policy. A preflight result reflects the selected inputs, target and observation time.

The failure mechanisms are established. How often the target users encounter them, whether existing tools suffice and whether a dashboard shortens diagnosis remain hypotheses. DeployGuard's proposed contribution is correlating effective Compose configuration with Docker evidence and offering a specific next action.
