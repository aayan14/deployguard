# Model usage

## Understand

| Visible information | What can be recorded |
|---|---|
| Model notice before DG-U04 identifies `gpt-6.3-astra` | This label was present in the conversation before DG-U04. There is no separate per-response label for DG-U05. |
| Model notice before DG-U06 identifies `gpt-6.2-sol` | This label was present for the documentation turn. |
| Model identity for DG-U01 through DG-U03 | Requires human confirmation from authoritative session metadata. |
| Per-response attribution and reasoning effort | No authoritative per-task values are available here. Requires human confirmation. |
| Execution timestamps and session-history export | Requires human confirmation where submission evidence needs them. |

The labels above record notices visible in the conversation. They do not establish a complete runtime or routing history.

## Plan

For [DG-P01 through DG-P07](02-plan.md), including DG-P02-V1 and DG-P03-R1, precise per-task model identifiers and reasoning-effort settings are **unconfirmed**. DG-P02-V1 records developer observations. Do not infer model assignments from the Understand notices, the task role or the [recommended Build settings](../plan/build-roadmap.md#engineering-discipline-and-handoff).

Session identifiers, task timestamps and PDF export details remain unconfirmed for this record. Add attribution only when direct session or turn evidence becomes available.
