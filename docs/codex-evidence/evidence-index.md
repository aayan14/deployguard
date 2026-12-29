# Codex evidence index

## Understand stage

| Task | Activity completed in conversation or workspace | Evidence |
|---|---|---|
| DG-U01 | Defined failure modes, validation boundaries and problem statement | [Problem statement](../product/problem-statement.md) |
| DG-U02 | Evaluated owner choices, personas, use cases and security implications | [User stories](../product/user-stories.md) |
| DG-U03 | Researched native tools and competitors using public sources | [Competitor analysis](../product/competitor-analysis.md) |
| DG-U04 | Evaluated the pivot and proposed differentiation tests | [Product strategy](../product/product-strategy.md), [Direction decision](../decisions/001-product-direction.md) |
| DG-U05 | Specified MVP requirements, acceptance and fallback | [Requirements](../product/requirements.md), [Acceptance criteria](../product/acceptance-criteria.md) |
| DG-U06 | Consolidated the owner-approved baseline in workspace documentation | [Understand summary](01-understand.md), [Model usage](model-usage.md) |
| DG-U06-R1 | The product owner directed the removal of private planning information from repository documentation | [Understand summary](01-understand.md) |

## Plan stage

The [Plan evidence record](02-plan.md) covers DG-P01 through DG-P07 and the review follow-ups, including DG-P07-R1. Architecture planning and human documentation review are complete. The product owner approved DG-P07 as the technical Plan baseline. DG-B03 is the first recommended Build task and requires separate task-specific authorization. All feasibility experiments, implementation, acceptance tests and release gates remain pending.

| Record | Evidence |
|---|---|
| Decisions and conditions | [Architecture index](../architecture/system.md), [developer observation](../architecture/integration.md#dg-p02-v1-environment-reference) |
| Build and verification assignments | [Roadmap](../plan/build-roadmap.md), [experiments](../testing/verification.md), [coverage and open gates](../testing/traceability.md) |
| Attribution | [Model usage](model-usage.md) |

## Future stages

| Stage | Evidence to add when available | Status |
|---|---|---|
| Build | Implementation references, actual changes and open limitations | Pending |
| Test | Fixture setup, versions, observed results and failures | Pending |
| Review | Findings, decisions and verification of corrections | Pending |
| Document | Reviewed setup and usage material | Pending |
| Ship | Release version, artifacts and submission record | Pending |
| Automate | Repeatable validation and observed runs | Pending |

For each actual record, capture task ID, source or artifact link, performed action, observed outcome and human decision if applicable. Add session and model metadata when available. The required complete session-history PDF is a separate submission artifact. Investigate export during early Build. Its mechanism and final location remain unverified.
