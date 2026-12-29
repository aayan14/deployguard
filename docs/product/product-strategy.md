# Product strategy

> DeployGuard is a local Docker Compose investigation assistant that helps software developers identify startup blockers and investigate runtime failures by comparing intended configuration with observable Docker state.

The dashboard connects the selected effective Compose file, resource ownership on the selected Engine, and the state of associated containers. Its value depends on whether a finding changes the next action. An ordinary update may legitimately own its requested port. A running container may use a different publication from the effective configuration. In both cases, showing the relationship is more useful than showing either observation alone.

| Hypothesis | Synthetic demonstration | Evidence of value |
|---|---|---|
| Automatic comparison speeds diagnosis | A running API publishes 8081 while the selected definition specifies 8080. | Developer identifies the discrepancy, checks the intended invocation and verifies the corrected binding. |
| Ownership context improves decisions | Repeat the same preflight with unrelated, matching and ambiguous owners. | Confirmed conflict, expected ownership and insufficient evidence receive different outcomes. |
| Evidence and verification improve corrective choices | Compare a failed Docker health probe with a successful one-time completion. | Developer identifies the observed condition and chooses an appropriate next step without guessing a cause. |

Compare the dashboard with the native Docker and Compose workflow using equivalent synthetic fixtures, recorded versions, a defined initial state and a reset procedure. Add a close dashboard competitor when the same fixtures and evaluation criteria can be applied. Use matched variants and rotate order with independent participants where available. Record setup time separately, then measure time to the correct next action, accuracy, false blockers and unsupported attributions. The proposed 25% median time improvement and four-of-five pilot success are evaluation hypotheses. Seeded correctness and safe defaults are release gates.

Prioritize diagnostic correctness and reproducible verification for the supported Compose environment. Evaluate any proposed scope revision against implementation complexity, maintainability and release readiness. Preserve the Engine-independent dashboard, one-file configuration resolution, ownership-aware fixed-port preflight, runtime state, published-port comparison and evidence-based refresh if a reviewed scope reduction becomes necessary. Keep all security, privacy and diagnostic correctness gates.
