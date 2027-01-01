# Current Project State

**Last updated:** 2027-01-01
**Status:** Documentation and agent-governance bootstrap committed to foundation/project-bootstrap; awaiting owner review. Not merged.
**Current foundation branch:** foundation/project-bootstrap
**Latest previously verified head:** a308f56af6e77aa84899a46b322e2c561d803607

## Repository

- URL: https://github.com/omar-lhd/open-world
- Visibility: Public (explicit owner instruction).
- Default branch: main.
- main has not been modified by bootstrap work.
- All bootstrap work is on foundation/project-bootstrap.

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

## Agent operating model

- AGENTS.md is the shared operating contract.
- docs/AGENT_PROMPT.md is the reusable model-independent master prompt for every agent, session, task, and checkpoint handoff.
- CLAUDE.md is the Claude-specific entry point.
- Agents are expected to be proactive technical teammates, not passive task executors.
- Agents must inspect assets, report readiness, think one to three milestones ahead, and create precise asset requests when needed.
- Every checkpoint must include asset readiness and exact next steps.
- Local edits are not considered safe until committed, pushed, and verified remotely.
- While remote access is available, the maximum active-work interval between verified pushes is 10–15 minutes; push sooner at logical milestones.
- Emergency checkpoint is mandatory at the first warning of approaching limits or interruption.

## Asset status

- Owner reports that multiple creator/personality character models have been prepared and permission has been obtained.
- Their files have not yet been made accessible to this repository/workspace or inspected here.
- No production vehicle, environment, or animation assets have been verified in the repo.
- Because the repo is Public, private source models and permission evidence must stay in owner-approved secure storage unless redistribution is explicitly cleared.
- See docs/ASSET_CATALOG.md and docs/ASSET_REGISTRY.md.

## Current implementation

- No playable game project yet.
- No engine selected.
- No gameplay code or runtime test pipeline.
- This branch contains documentation and governance only.

## Immediate next actions

1. Owner reviews the project and agent governance docs on foundation/project-bootstrap.
2. Once approved, prepare a compact engine-comparison prototype task.
3. At engine-prototype planning, proactively request only the character/environment/animation assets that are actually needed.
4. Compare Godot with the owner's chosen alternative using equivalent scope and real measurements.
5. Do not start full game production before the engine decision gate.
