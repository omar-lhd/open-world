# GOV-002 — Proactive Agent and Asset Readiness Workflow

- Status: REVIEW
- Priority: HIGH
- Assigned agent/model: Project bootstrap
- Branch: foundation/project-bootstrap
- Base commit SHA: a308f56af6e77aa84899a46b322e2c561d803607
- Implementation commit: d1e249c94dd8135f01f71114779114ef0eeacc8b
- Checkpoint: docs/checkpoints/2027-01-01-GOV-002-proactive-agent-asset-handoff.md
- Owner approval required: YES for review and any subsequent engine/architecture decision

## Objective

Make the reusable agent operating prompt proactive and asset-aware so every model can understand the game, assess real asset availability, anticipate upcoming dependencies, request models with exact specifications, research licensed options, and hand work to a replacement agent safely.

## Implemented

- Expanded docs/AGENT_PROMPT.md into the model-independent master prompt.
- Updated AGENTS.md and CLAUDE.md to require proactive engineering and asset readiness.
- Added docs/ASSET_CATALOG.md to distinguish actual availability from verbal claims.
- Added docs/ASSET_REQUEST_TEMPLATE.md for specific missing asset requests.
- Updated docs/ASSET_PIPELINE.md, docs/WORKFLOW.md, task template, checkpoint template, pull request template, and current state.
- Added docs/asset-requests/README.md.
- Added an explicit 10–15 minute maximum active-work interval between verified pushes while remote access is available.
- Added asset-readiness reporting to every task and checkpoint.

## Acceptance criteria

- [x] Master prompt reusable across models and repeated sessions.
- [x] Agent must inspect actual assets rather than assuming they exist.
- [x] Agent must think ahead one to three milestones.
- [x] Agent must specify exact model requirements and timing.
- [x] Agent must research individual listings and verify license details when tools allow.
- [x] Agent must not publish private source models or permission evidence to the Public repository.
- [x] Every checkpoint includes asset readiness and owner action.
- [x] Emergency commit/push/checkpoint process is explicit.
- [ ] Owner reviews and accepts the workflow.

## Tests

- GitHub remote files fetched and inspected after push.
- Prompt sections and asset templates structurally verified.
- No Godot project/runtime code was changed; game runtime tests are NOT APPLICABLE.

## Next step

Owner reviews docs/AGENT_PROMPT.md and decides whether the behavior and wording reflect the desired collaboration style. After approval, use the master prompt to create the engine-comparison prototype task.
