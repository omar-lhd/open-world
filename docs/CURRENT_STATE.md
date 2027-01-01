# Current Project State

**Last updated:** 2027-01-01
**Status:** Project documentation and proactive agent/asset workflow are committed to foundation/project-bootstrap; awaiting owner review. Not merged.
**Current foundation branch:** foundation/project-bootstrap
**Latest branch head:** See the newest committed checkpoint and the verified GitHub branch head.

## Repository

- URL: https://github.com/omar-lhd/open-world
- Visibility: Public (explicit owner instruction).
- Default branch: main.
- main has not been modified by bootstrap work.
- All bootstrap work is isolated on foundation/project-bootstrap.

## Project direction

- 3D open-world game.
- PC first; Android later.
- Offline single-player initial scope.
- 4 GB system RAM minimum target for PC, not yet validated.
- Balanced stylized realism.
- Story, missions, dialogue, and gameplay enjoyment take priority over expensive graphics for their own sake.
- Prefer reusable and properly licensed ready-made assets; do not model the entire content library from scratch.
- Initial core package target: 2–4 GB aim; 6 GB preferred ceiling.
- Optional content packs are desired for future regions/content.

## Technical decisions

- Engine: OPEN. Godot is the leading candidate, not final.
- Godot version / renderer / scripting: NOT SELECTED.
- PC CPU/GPU/OS baseline: OPEN.
- PC FPS/resolution: OPEN.
- Android device baseline: OPEN.
- World layout and region count: OPEN.
- Multiplayer: not in initial scope.
- Cloud saves/accounts/online dependencies: not in initial scope.

## Automatic continuation and multi-agent coordination

- Agents discover task, branch, latest verified SHA, and checkpoint from GitHub; the owner supplies no tracking fields.
- Stale/mistyped tracking hints are corrected using remote evidence.
- Multiple agents use separate workspaces, bounded tasks, canonical remote branches, and non-overlapping file scopes.
- Existing active task branches must not be hijacked. Shared architecture/status/catalog docs are coordinator-owned.
- Contributions integrate sequentially after review and tests. See docs/COORDINATION.md and docs/START_HERE.md.

## Agent operating model

- AGENTS.md is the shared policy.
- docs/AGENT_PROMPT.md is the model-independent master prompt to reuse for every agent, model, session, task, and handoff. Only active task/branch inputs change.
- CLAUDE.md is the Claude-specific entry point.
- Agents must behave as proactive engineering teammates: inspect project reality, challenge risky decisions with evidence, think ahead one to three milestones, and report missing dependencies early.
- Asset readiness is mandatory at every task kickoff and checkpoint.
- Missing assets require a specific request in docs/asset-requests/ using docs/ASSET_REQUEST_TEMPLATE.md.
- Agents research specific asset listings and verify individual license/price/format information when search tools are available.
- Local edits are not safe for handoff until committed, pushed, and remotely verified.
- While remote access is available, no more than 10–15 minutes of active work should pass between verified pushes.
- Emergency checkpoint is mandatory at the first warning of approaching limits or interruption.

## Asset status

- Owner reports multiple creator/personality character models have been prepared and that permission has been obtained.
- Their source files are not accessible in this repository/workspace and have not been technically inspected here.
- No production vehicle, environment, or animation pack has been verified in the repository.
- The Public repository must not contain private source models, paid packages, private permission evidence, or uncleared assets.
- See docs/ASSET_CATALOG.md, docs/ASSET_REGISTRY.md, and docs/ASSET_PIPELINE.md.

## Current implementation

- No playable game project yet.
- No engine selected.
- No gameplay code or runtime test pipeline.
- This branch contains documentation and agent governance only.

## Immediate next actions

1. Owner reviews the project, reusable agent prompt, and proactive asset workflow on foundation/project-bootstrap.
2. Once approved, prepare a compact engine-comparison prototype task.
3. Before engine-prototype work, the assigned agent inspects candidate assets and creates precise requests only for models actually needed at that milestone.
4. Compare Godot with the owner's selected alternative using equivalent scope and measured results.
5. Do not start full game production before the engine decision gate.
