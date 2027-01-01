# Current Project State

**Last updated:** 2027-01-01
**Status:** Initial documentation and agent-workflow bootstrap committed to foundation/project-bootstrap; awaiting owner review. Not merged.
**Current foundation branch:** foundation/project-bootstrap
**Base branch:** main
**Base commit:** e2c26b22b7f2736062b27938ae606cc3d0322d14
**Latest verified commit:** See the newest checkpoint in docs/checkpoints/.

## Repository

- URL: https://github.com/omar-lhd/open-world
- Visibility: Public (owner explicitly requested that it remain public).
- Default branch: main.
- main was not modified.
- Foundation work is isolated in foundation/project-bootstrap.
- Initial repository contained only README.md.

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

## Documentation now present

- Shared agent policy: AGENTS.md.
- Claude entry instructions: CLAUDE.md.
- Reusable model-independent prompt: docs/AGENT_PROMPT.md.
- Project, architecture, game design, visual direction, performance, asset, streaming, platform, and content-delivery docs.
- Decision log, roadmap, current state, known issues, workflow, and test strategy.
- Task and checkpoint templates.
- Pull request template and Git ignore/attributes baseline.

## Current implementation

- No playable game project yet.
- No engine selected.
- No gameplay code or runtime test pipeline.
- This branch contains documentation and repository workflow setup only.

## Immediate next actions

1. Owner reviews the bootstrap docs and confirms/corrects project facts.
2. Once accepted, create a bounded engine-comparison prototype task.
3. Compare Godot with any alternative the owner wants to evaluate using a compact equivalent scope.
4. Do not start full game production before the engine decision gate.
