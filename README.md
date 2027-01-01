# Open World

An offline-first, open-world 3D game for PC first, with Android planned as a later target.

This repository is the durable source of truth for project direction, architecture, implementation status, agent instructions, decisions, tasks, and handoffs.

## One reusable instruction for every agent

> Continue the Open World project from the latest verified GitHub state. Discover the active task, branch, and last checkpoint yourself; inspect the actual changes and resume safely. Do not ask me to fill in branch, task, commit, or checkpoint details unless a genuine conflict or missing permission blocks progress.

The owner does not need to provide task, branch, commit, or checkpoint fields. See [docs/START_HERE.md](docs/START_HERE.md) and [docs/COORDINATION.md](docs/COORDINATION.md).

## Start here

1. Read **AGENTS.md** before making changes.
2. Read **docs/PROJECT_BIBLE.md** for the current product vision.
3. Read **docs/CURRENT_STATE.md** and the latest applicable checkpoint under **docs/checkpoints/**.
4. Read the active task under **docs/tasks/** before coding.
5. Follow **docs/WORKFLOW.md** for branches, commits, integration, and handoffs.

## Current project status

The repository is in its documentation and technical-validation bootstrap phase. No game engine or rendering pipeline has been approved yet. Godot is the leading candidate because development has begun from an Android tablet, but the engine decision remains provisional until a small cross-platform prototype is benchmarked.

## Non-negotiable direction

- PC is the first release target. Android is a planned later platform.
- The initial game experience is offline-first and single-player.
- Minimum PC memory target: 4 GB RAM. This is a target to validate, not a complete hardware specification.
- Visual direction: balanced stylized realism; do not sacrifice the story, missions, or playability for expensive visual effects, and do not make the game look unintentionally crude.
- Build a scalable world in manageable regions and content packs.
- Prefer properly licensed, game-ready assets that can be integrated and optimized over building every model from scratch.
- Keep all important project knowledge in this repository. No critical decision may live only in an agent conversation.
- Do not change main, change repository visibility, or merge work without explicit owner approval.

## Repository contents

- **AGENTS.md**: mandatory shared instructions for every coding agent.
- **CLAUDE.md**: Claude-specific entry point and handoff guidance.
- **docs/**: project bible, architecture, decisions, performance budgets, asset pipeline, tasks, tests, and checkpoints.
- **game/**: reserved for the selected engine project after the engine gate is passed.
- **tools/**: reserved for project utilities and automation.
- **tests/**: reserved for automated and manual test assets.

The project is intentionally not pretending to be a playable game yet. The next technical milestone is to validate the engine and platform pipeline with a deliberately small vertical prototype.
