# Planned Docker and Compose integration

[Decision 003](../decisions/003-docker-compose-integration.md) prefers the official Docker Engine Go SDK for observations and compose-go for resolution. Both choices remain conditional. Treat inputs and observations as separate evidence paths. Never silently change a target or implementation.

## DG-P02-V1 environment reference

The developer manually observed the following in the normal VS Code WSL terminal.

| Characteristic | Observation |
|---|---|
| Go | 1.26.8 linux/amd64 |
| Docker CLI and Engine | 24.0.6 for both |
| Docker API | 1.43 |
| Compose CLI | v2.23.0-desktop.1 |
| Active context | `default` |
| Unix socket | `/var/run/docker.sock`, `srw-rw----`, `root:docker` |
| Engine | Docker Desktop (containerized), OS type `linux`, architecture `amd64` |
| CLI operation | Successfully communicated with the Engine |

DG-P02's earlier Codex inspection reported unavailable Docker tooling and no visible standard socket. The discrepancy remains unresolved. The manual result establishes CLI connectivity in that terminal only. It leaves direct SDK negotiation, endpoint provenance, resolver compatibility and application behavior pending. Preserve this reference when evaluating dependencies. Record differences and seek review before changing the baseline.

## Adapter boundaries

All operations take cancellation and deadline information. Return typed failure categories, observation times and coverage by resource. Do not pass raw exceptions to the domain.

| Consumer request | Private work | Bounded output or failure |
|---|---|---|
| Authorize selected project | Resolve session reference, acquire permitted inputs and check consistency | Request-owned bytes and private interpolation inputs for resolution only, or denied, missing, changed, unsupported, too large or cancelled |
| Resolve intended project | Apply supported invocation semantics, validate and normalize | Effective identity, active services, explicit names, binding evidence and limitations, or invalid model, required variable, prohibited reference, unavailable tool or limit |
| Assess local target | Check overrides and endpoint before dial, then collect identity | Opaque verified target or denied, unavailable, unsupported, inconclusive, timed out or incompatible |
| Observe verified target | Bounded discovery, inspect by ID and reconcile | Safe container facts with per-field availability, or partial, disappeared, contradictory or unavailable evidence |

## Authorized input and resolution

1. The developer establishes a trusted local project root or explicit file at WSL launch. Pin a root handle. Offer only authorized candidates through session-bound opaque references. Confirm one local Compose file. Do not scan unrelated directories or accept browser-supplied paths.
2. Resolve project-relative references beneath the trusted handle with role-specific authorization. A canonical name helps identify the intended location. A string prefix or earlier path check cannot authorize a later open. Reject traversal, external absolute paths and unapproved mount crossings. Accept an internal absolute path or internal symlink only if safe containment can be established throughout resolution.
3. Establish type and identity without a blocking or consuming open. Reject FIFOs, sockets, devices and other special objects before consuming content. Read bounded bytes from the verified regular object, avoiding an unrestricted path reopen. Detect concurrent inconsistency and qualify it. Reauthorize every input and reference on refresh, including editor replacements. Never mix generations.
4. Inspect document structure and effective references, including aliases and interpolation, before allowing additional reads. Supply authorized content and an explicit private environment. Disable implicit discovery, uncontrolled reads and remote resolution. Preserve original declaration kinds through normalization. Reject unsafe references before access even when the enclosing file was authorized.
5. Return only trustworthy model facts. Identify which checks an unsupported feature constrains. A skipped loader feature cannot count as fully validated. Invalid YAML/model, unavailable resolution tooling and missing required variables have distinct outcomes.

| Input | Supported treatment |
|---|---|
| Project identity | Explicit investigation name matching the developer's invocation, then permitted `COMPOSE_PROJECT_NAME`, top-level `name`, then selected project directory basename. Show the source and reconfirm changed identity. |
| Interpolation | Use approved relevant shell inputs and authorized local interpolation files with tested Compose precedence. Distinguish required presence from required non-empty values, unset from empty, optional substitution and defaults. Keep values and custom error messages private. |
| Environment controls | Prevent `COMPOSE_FILE`, `COMPOSE_ENV_FILES`, `COMPOSE_DISABLE_ENV_FILE` or `COMPOSE_PROFILES` from silently changing the invocation. Report unsupported dependencies on those settings. |
| References | Authorize each necessary `.env`, `env_file` and `label_file` separately. Do not read build contexts, bind-mount contents or unrelated secret/config contents. If supported validation needs additional access, require prior role authorization or block the affected work. |
| Composition | Reject `include`, external-file `extends`, Git, OCI and URL sources before retrieval. Same-file inheritance requires proven confinement. No implicit overrides or file chains. FR-028 remains stretch. |
| Active services | Use default active services. Inactive profiles generate no missing-service findings. Preserve applicable model validation. Explicit profile activation, partial invocations, replicas and one-offs are outside ordinary association. |
| Bindings | Normalize equivalent short and long forms, preserving omitted addresses, dynamic publications and unsupported ranges before expansion. Fixed single-port TCP/UDP on supported IPv4 only. Qualify IPv6-specific overlap, ranges, host networking, Swarm and specialized drivers. See [binding decisions](diagnostics.md#binding-decisions). |

[Docker's Compose trust model](https://docs.docker.com/compose/trust-model/) identifies additional host reads during configuration processing. [Go's rooted file APIs](https://go.dev/blog/osroot) have mount-boundary limitations. Review the pinned [loader options](https://pkg.go.dev/github.com/compose-spec/compose-go/v2/loader) and all paths that can open files. **A subprocess alone does not establish confinement.** An isolated resolver must demonstrate enforced filesystem, network, inherited-resource and execution limits. Otherwise fail closed.

## Local Docker observation

- Treat the selected WSL Desktop Unix socket as a candidate. Detect conflicting context, `DOCKER_CONTEXT` and `DOCKER_HOST` first. Reject remote TCP, SSH, unapproved sockets and conflicting selections before dialing. Do not follow the ambient context or inherit TLS, certificate, Docker config, proxy or API-version overrides. Avoid reading unrelated authentication settings.
- Validate local transport and observable endpoint provenance. Corroborate Linux OS type, Desktop indicators, Engine ID and compatible version through bounded identity operations. Neither a socket, name nor one metadata string suffices. Unknown identity blocks resource observation. Report access denial separately from outage without suggesting elevated access.
- Restrict both adapter methods and outbound transport. Allow only required negotiation, ping, version and information reads, listing containers including stopped instances and inspection by validated immutable ID. Verify exact SDK method, versioned path and query combinations against a recorder before live use. Deny everything else, including redirects to other destinations. No arbitrary API or command, log retrieval, container execution, lifecycle changes, pulls, edits or permission changes.
- Discover possible owners across projects. Inspect relevant instances and project only necessary project/service/instance/one-off metadata, actual name, state, exits, health metadata and reported publications. `HostConfig.PortBindings` describes configuration. Evaluate `NetworkSettings.Ports` alongside current state for active publications. Internal exposed ports alone establish no occupancy.
- Bind results to target and generation. Reverify after reconnect or socket replacement and before publication where identity may have changed. Discard affected evidence on identity change and require confirmation. For a disappearing instance allow one bounded reconciliation, then qualify uncertainty. Partial discovery cannot establish absence.

## Adoption conditions

Use [the experiment plan](../testing/verification.md) before pinning production dependencies. Require EXP-05 and EXP-06 for confinement and termination, EXP-04 for parity with the installed Compose CLI, EXP-03 before live SDK use, EXP-01 and EXP-02 for API 1.43 and target identity, and EXP-10 for disclosure controls. Validate traceable evidence from each relevant adapter. Review dependency compatibility and security separately from functional success.

If a library fails, evaluate another reviewed version, an enforceably confined Compose CLI or a controlled Docker CLI observer under the same requirements. A CLI alternative needs a trusted executable and plugin, fixed arguments, explicit environment, no shell, bounded output and process cleanup. Preserve Engine-independent configuration checks. Require a human decision before substitution. If no candidate satisfies the contract, keep the integration blocked.
