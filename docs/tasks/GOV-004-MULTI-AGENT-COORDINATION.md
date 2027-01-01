# GOV-004 — Multi-Agent Coordination and Parallel Work Safety

- Status: REVIEW
- Priority: HIGH
- Branch: foundation/project-bootstrap
- Base commit: 9dc24f390724fc10aa97b5ea69fd34f12102645f
- Owner review required: YES

## Objective
Define safe parallel work across AI agents without duplicate tasks, branch hijacking, file conflicts, or integration confusion.

## Implemented
- Defined owner, integration coordinator, and task-agent roles.
- Separate workspaces and canonical branch claims.
- Branch collision/race behavior.
- Task selection when multiple agents are active.
- Non-overlapping file/subsystem ownership.
- Shared-state and architecture-document ownership.
- Sequential PR review and integration.
- Recommended concurrency based on project maturity.

## Acceptance
- [x] Independent agents use separate branches and workspaces.
- [x] Canonical branch creation claims one task.
- [x] Existing active task branches are never hijacked.
- [x] Shared file ownership and contract rules exist.
- [x] Integration is coordinator-controlled and sequential.
- [ ] Owner reviews and approves the workflow.

## Validation
Documentation checks only. No live multi-agent race/integration trial has been run. No game/runtime code changed.

## Next step
After owner review, run a controlled two-agent trial on independent tasks.
