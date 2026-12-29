# Planned security, privacy and reliability controls

[Decision 006](../decisions/006-security-reliability.md) incorporates the DG-P05 review clarifications. These are intended controls. [Gate evidence](../testing/traceability.md#release-gates) is pending.

## Trust model

Protect deployment files and Docker resources from changes, privileged Engine access from misuse, local data from disclosure, the dashboard from resource exhaustion and findings from false attribution. Trust the reviewed executable and embedded assets, developer authorization, OS and supported platform. Treat HTTP inputs, Compose documents and references, integration messages and Docker metadata as untrusted. Verify candidate endpoints before observing resources.

| Boundary and threat | Required control | Residual risk to verify |
|---|---|---|
| Network to WSL, including LAN clients | IPv4 loopback only, no external forwarding or fallback | Windows forwarding and network modes, EXP-07–08 |
| Website to dashboard, including DNS rebinding, forms and framing | Exact authority, origin, request credential, Fetch Metadata and framing controls | Browser differences, EXP-09 |
| Project to resolver, including transitive reads and expensive input | Trusted handles, role authorization, restricted reads and bounded execution | Mounts, replacements and parser behavior, EXP-05–06 |
| Observer to privileged Engine | Approved endpoint, identity binding, method/path/query allowlist | SDK changes and local endpoint substitution, EXP-01–03 |
| Integration data to user, logs and browser | Minimal typed projection, aliases and inert rendering | Sensitive derived identifiers, EXP-10 |
| Concurrent investigations to shared resources | Session isolation, bounded admission, current-generation checks | Late work, timing and inconsistent external state, S22, S27–S28 |

Browser controls address unauthorized origins. They cannot authenticate against arbitrary local processes that can fetch the application themselves. Privileged local compromise, malicious extensions with page access, compromised OS, daemon or executable and privileged endpoint impersonation remain outside the guarantee. Inspection-only behavior does not restrict the underlying Docker permissions.

## Browser admission

Bind only to `127.0.0.1` on an OS-assigned port. Print the exact HTTP address for the Windows browser. A binding failure must not widen exposure. Compare Host against the startup authority including port before dispatch. Reject aliases, malformed or duplicate authority, unexpected network access, conflicting Fetch Metadata and any supplied nonmatching, duplicate or null Origin. Ignore proxy forwarding headers. Verify WSL behavior before release.

| Request | Admission conditions |
|---|---|
| `GET /` | Direct user navigation or same-origin top-level document, Origin absent or exact. Require compatible navigation metadata (site none or same-origin, mode navigate, document destination). Without it offer only non-sensitive recovery information, no credential. |
| `GET /assets/*` | Only known embedded files in a compatible same-origin asset context. Absent or exact Origin. No session data. |
| `GET /api/bootstrap` | Valid page credential, absent or exact Origin, same-origin API fetch when metadata present. No Docker or Compose work. |
| `POST /api/selection` | Valid credential, exact mandatory Origin including port, compatible same-origin API fetch, strict JSON and current authorized input references. |
| `POST /api/investigations` | Same protected POST checks, current session selection, workflow, intent and fresh sequence. |

For API fetches reject conflicting mode or destination, cross-site and different-origin same-site requests. An absent Fetch Metadata header never waives credential or Origin requirements. Reject cross-origin preflights without CORS grants. No permissive CORS. Deny unexpected methods including implicit HEAD and general OPTIONS behavior, including OPTIONS star. Return 405 or a protocol rejection, 404 for unknown paths and minimal 403 for denied requests. Reject unauthorized operations before integration invocation. See the [HTTP contract](http-dashboard.md).

Require bounded application/json POST bodies, no unsupported compression, valid UTF-8, exactly one JSON object, exact key spelling, no unknown or duplicate decoded keys, valid types, lengths, enum combinations and null handling. Limit bytes before decoding. Use a standard library token pass where ordinary struct decoding is insufficient. Validate positive browser-safe integer sequences and server-issued references. Never accept commands, endpoint URLs, shell flags or unrestricted paths.

Use `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin` and same-origin resource and opener policies. Disable unnecessary browser permissions. CSP defaults to none, permits only self for scripts, styles, connections, images and necessary fonts, and denies objects, frames, frame ancestors, base URLs, form targets and workers. No inline executable content, dynamic evaluation, third-party assets or service workers.

## Independent page sessions

1. Generate a fresh unpredictable credential with Go `crypto/rand` for each authorized document. Deliver it only through a controlled non-executable field in the no-store shell. Read it into page memory and remove the field. Require it in a dedicated custom header for every API call. A correlation ID cannot authorize requests.
2. Bind each page's input references, selection, request sequence, generation and cancellation state to that session. No shared cookie, URL secret, log entry or persistent browser storage. Do not share investigation state across tabs.
3. New, reloaded and **duplicated tabs must establish independent sessions without invalidating the original active tab**. Require fresh document initialization before using potentially copied credentials. If duplication retains state, force a fresh authorized page initialization for the copy before work. On history restoration hide stale observations and re-establish validity. Verify this lifecycle in supported browsers before enabling privileged operations.
4. Expire unused credentials and inactive sessions, clean up abandoned state and cancel outstanding work. Only authorized activity extends inactivity time. Reject new sessions at capacity after reclaiming expired ones. Do not evict another active tab. Clear protected state on expiration, require reload and invalidate all sessions on restart.

## Project and Docker boundaries

Apply the [full integration policies](integration.md) on selection and again on every refresh. Authorization of an ID alone grants no right to read changed references. Establish regular-file identity through safe handle acquisition before any potentially blocking or consuming open. Reject special objects. Demonstrate containment of all resolver reads, including inherited resources and remote loading. A subprocess alone is insufficient.

Verify the selected local target before resource inspection. Allow only the reviewed negotiation and observation traffic. Reject redirects and ambient destination changes. No arbitrary commands, mutation, permission weakening or automatic remediation. On denied access suggest checking existing authorized access and Desktop integration.

## Data minimization

| Destination | Allowed data and handling |
|---|---|
| Private adapters | Use bounded raw input only as needed. Keep environment values, credentials, path details, raw inspection payloads and full configuration out of results. Classify exceptions privately. |
| Diagnostic domain | Typed identity keys, necessary ownership facts, ports, state, exits, health status and bounded recent probe times and codes. No arbitrary labels, custom interpolation messages or raw probe output. |
| Findings and HTTP | Explicitly project approved fields, safe variable names, private comparison keys converted to safe resource references and reviewed template text. Exclude all raw health output. Session credential delivery is limited to page initialization. |
| Browser | Render untrusted content as inert text. No HTML or link interpretation, commands or data-derived styling instructions. No investigation persistence, automatic reports or telemetry. |
| Logs and errors | Safe categories, durations, aggregate counts and non-secret request references only. Control server, dependency, subprocess and panic output. No request bodies, headers, tokens, unexpected URLs, raw errors, names or stack dumps. |
| Test evidence | Synthetic fixtures and sanitized observed outcomes only. Check secret markers across primary and secondary fields, logs, errors and browser state. |

A valid-looking identifier can contain a secret. Use provenance and conservative disclosure decisions. Where safety is uncertain, replace the identifier everywhere in presentation with a neutral alias such as “Service A” or “Container 2”, stable within the investigation. Keep distinct internal identities and disclose the withholding. Pattern redaction alone cannot authorize disclosure. Release obsolete references promptly without promising memory erasure.

## Initial engineering parameters

**All values below are unverified proposals.** Measure them against supported scenarios. Revisit incompatible limits through review without dropping approved coverage.

| Budget | Initial proposal |
|---|---|
| HTTP and JSON | Body 8 KiB, headers 16 KiB, nesting 4, project name 128 ASCII characters within Compose rules, opaque reference 128 characters, positive sequence up to 9,007,199,254,740,991 |
| Sessions | 32 random bytes per credential, 8 active pages, 60 seconds unused credential, 30 minutes idle and 8 hours absolute lifetime |
| Files | 32 selection options, 2 MiB Compose input, 32 referenced files, 512 KiB each and 4 MiB referenced total |
| Model | 100 active services, 1,000 normalized bindings. Bound nesting, alias expansion and processing work as well as bytes. |
| Docker | 250 discovered containers, 150 detailed inspections, 4 simultaneous per investigation and 8 globally. Limit external data before decoding to 4 MiB for discovery, 2 MiB per inspection and 32 MiB cumulative per investigation. |
| Execution and output | 1 investigation per session, 2 globally, 500 finalized findings, 2 MiB serialized response, 128 characters per display identifier, 5 recent probe metadata records, zero raw probe output |
| Admission and preview | 3 seconds each for header and body reading, 1 second bootstrap, 3 seconds total selection preview |
| Integration branches | 3 seconds Compose, 2 seconds Engine connection, 1 second identity, 2 seconds discovery and 1.5 seconds per detailed inspection |
| Delivery | 8 seconds overall investigation, up to 1 additional second finalization/delivery, 11 seconds HTTP write allowance, 12 seconds browser timeout, 30 seconds idle connection |
| Shutdown | 5 seconds graceful drain |

## Reliability and recovery

- Start the web server independently of integrations. Run configuration and Engine branches independently. Child budgets are capped by remaining parent time. Reserve finalization time and measure the complete browser experience against the [performance targets](../testing/verification.md#measurements-and-release).
- Charge selection previews and integrations to applicable resource limits. **Cancelled or superseded work holds its capacity until execution actually terminates**, including workers and inspections. A timeout response does not release the permit. Refuse excess work safely while slots are held. Test interruption of parser work separately from HTTP cancellation.
- Preserve trustworthy independent findings under partial failures. Exceeding a request limit rejects the request. Exceeding evidence limits marks affected coverage incomplete. Bound valid serialized responses before sending, reserve space for limitations and known blockers, distinguish returned from established totals and never truncate JSON bytes or infer a clean result.
- Reconnect on manual refresh without a background loop. Reauthorize all inputs and reverify target identity. A changed project or Engine invalidates current associations. Preserve independent facts during an outage or recreation, qualify contradictions and discard superseded results. Failed refresh cannot restore prior success as current.
- On shutdown stop admission, signal cancellation, close listeners and drain handlers within budget. Close remaining connections, terminate and reap isolated workers as applicable, release handles, invalidate sessions and discard state. Verify that no work survives shutdown and deployment resources remain unchanged.

Design references include [Go HTTP request and shutdown behavior](https://pkg.go.dev/net/http), [Fetch Metadata](https://www.w3.org/TR/fetch-metadata/), [OWASP browser request protection](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) and [WSL networking](https://learn.microsoft.com/en-us/windows/wsl/networking). Their documentation does not verify this application.
