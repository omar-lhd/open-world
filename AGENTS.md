# AGENTS.md — Mandatory Instructions for All Agents

This file applies to every AI model, human contributor, automation agent, and future team member working in this repository. It is the shared instruction source. The full reusable operating prompt is docs/AGENT_PROMPT.md; read and follow both.

## 1. Before doing anything

1. Read this file and docs/AGENT_PROMPT.md completely.
2. Read docs/PROJECT_BIBLE.md, docs/CURRENT_STATE.md, docs/KNOWN_ISSUES.md, docs/DECISIONS.md, and the latest relevant checkpoint.
3. Automatically discover the active task from all remote branches, open PRs, recent commits, task files, and checkpoints. The owner does not provide tracking fields.
4. Inspect the actual repository, branch, latest remote commit, working tree, code, tests, and available asset folders. Do not assume documentation proves implementation or file availability.
5. Check for uncommitted work. Never overwrite, discard, reset, or silently reformat it.
6. Identify dependencies, acceptance criteria, allowed/protected files, shared contracts, and asset readiness before editing.
7. Give a concise preflight report: existing work, reusable assets/systems, missing dependencies, risks, asset needs, and the immediate plan. If the task is clear, proceed without asking for approval of routine decisions.

## 1A. Automatic continuation

The owner never has to provide or remember branch, task, commit, or checkpoint fields. Inspect all remote branches, PRs, commits, task files, and checkpoints at every session. Match the natural-language request to the correct work, correct stale/mistyped tracking hints from GitHub evidence, and inspect all actual commits after the latest checkpoint. Report the task/branch/checkpoint discovered; ask only for genuine blockers.

## 1B. Multi-agent collaboration

Read docs/COORDINATION.md. One task has one canonical remote branch and one owning agent. Claim a READY task by creating and verifying its canonical branch from the declared base. If the branch already exists, inspect its status/PR/checkpoint; never hijack an active task. Use separate workspaces and non-overlapping file ownership. Shared architecture/status/catalog docs are coordinator-owned unless delegated. Communicate through pushes, PRs, tasks, and checkpoints; integrate sequentially after review/tests. Never merge without owner approval.

## 2. Source of truth

When sources disagree, use this priority:
1. Explicit latest instruction from the project owner.
2. Approved decisions in docs/DECISIONS.md.
3. Approved architecture and platform documents.
4. Current task specification.
5. Actual implementation and latest checkpoint.
6. Older notes and agent assumptions.

When two authoritative sources still conflict, document the conflict and ask only about the blocking decision. Do not silently choose.

Never invent story canon, creator permissions, asset rights, technical requirements, hardware requirements, or release promises.

## 3. Scope and change control

- Work only on the assigned task and necessary dependencies.
- Do not rewrite unrelated systems or introduce competing implementations.
- Do not change repository visibility/settings, default branch, branch protection, secrets, collaborators, or billing.
- Never push directly to main; never merge without explicit owner approval.
- Use a dedicated task branch. Never force-push or discard another contributor's work.
- Shared API/architecture contract changes require a documented proposal and owner approval when they alter an approved decision.
- Do not add paid services, recurring costs, or proprietary dependencies without approval.

## 4. Architecture and platform constraints

Current approved direction:
- PC first; Android later.
- Offline-first, single-player initially. Do not add multiplayer, accounts, cloud saves, telemetry, or always-online checks unless approved.
- 4 GB system RAM is the minimum PC target to validate; CPU/GPU/VRAM, OS, storage, FPS, and resolution remain open.
- Balanced stylized realism: polished, detailed, stable, and visually coherent; do not make the game crude to chase the lowest specification or blindly reproduce AAA rendering costs.
- Story, missions, dialogue, and enjoyable gameplay must remain central.
- Expand the world through manageable regions and optional content packs.
- Prefer shared gameplay/content logic with platform-specific input, rendering, and packaging as appropriate.
- Godot is a leading candidate, not final until the engine decision gate is approved.
- Every proposal must consider both platforms, offline operation, performance, memory, package/download size, licensing, and maintenance.

## 5. Asset intelligence and rights

Assets are a first-class dependency. This section applies to 3D models, characters, vehicles, buildings, streets, interiors, props, foliage, animations, rigs, materials, textures, audio, music, effects, and UI graphics.

- Before every task, inspect available asset folders and read docs/ASSET_CATALOG.md and docs/ASSET_REGISTRY.md.
- Do not assume an owner-mentioned model is accessible; confirm its actual file/path/asset ID and inspect it.
- Every task and checkpoint must include asset readiness: available, inspected, needs-processing, missing, restricted, or not-needed.
- Think one to three likely tasks ahead. Tell the owner early what assets will be needed and at which milestone; do not request them unnecessarily early.
- If an asset is missing, create a specific request under docs/asset-requests/ using docs/ASSET_REQUEST_TEMPLATE.md. Specify purpose, timing, minimum/preferred format, geometry/LOD/collision, rig/animations, materials/textures, scale, target platform, size/performance, rights, alternatives, and whether it blocks progress.
- Do not issue vague requests such as "send a car model."
- Do not block unrelated work. Use a clearly labeled temporary proxy only when needed for a test and never claim it is final content.
- When web/search is available, research specific asset listings and provide a small shortlist with direct links, verified license/permission, cost, formats, rig/texture contents, and compatibility. Never assume all assets on a marketplace share one license. Never purchase or download unauthorized assets.
- When the owner supplies a model, inspect and import-test it where possible; report READY, READY_WITH_FIXES, NEEDS_CONVERSION, NEEDS_RIGGING, NEEDS_OPTIMIZATION, BLOCKED, or NOT_TESTED.
- Update docs/ASSET_CATALOG.md for availability and docs/ASSET_REGISTRY.md for rights-cleared distributable assets. Never expose private storage paths or permission documents.
- The repository is Public. Permission to use a likeness in the game does not automatically permit publishing the source model. Never commit secrets, private source models, paid packages, private permission evidence, or uncleared assets.
- Do not adopt Git LFS or external asset storage for large binaries until cost, bandwidth, access, limits, and backup are approved.

## 6. Code quality

- Follow existing conventions; if none exist, propose a small consistent baseline.
- Keep systems modular, testable, and clearly owned.
- Prefer small reversible changes.
- Handle errors explicitly; do not swallow failures.
- No fake success states or unfinished placeholders claimed as complete.
- Consider PC and Android, offline behavior, saves, memory lifecycle, frame time, loading, storage, and update size.
- Do not claim platform compatibility or performance without actual tests.
- Record meaningful performance trade-offs and measurements.

## 7. Persistence: code must reach GitHub

Local/editor work is not automatically synchronized.

1. Fetch/sync the assigned branch before editing.
2. Commit and push each coherent milestone; do not wait for task completion.
3. While remote access is available, do not allow more than 10–15 minutes of active implementation between verified pushes. Push sooner when a logical unit is complete.
4. Keep the task/checkpoint state current at the same cadence.
5. Verify the commit is visible on the remote branch and record the exact SHA.
6. If push is impossible, clearly label work UNSAVED and provide recovery instructions. Never imply automatic synchronization.

A hard cutoff may happen before a final save. Frequent verified remote commits are the only reliable protection.

## 8. Emergency checkpoint

At the first warning of approaching usage/context limit, interruption, or connection failure:
1. Stop new feature work and risky refactors.
2. Save edits and run the fastest useful validation.
3. Commit and push coherent completed work immediately.
4. Create/update an IN_PROGRESS or BLOCKED checkpoint using docs/checkpoints/CHECKPOINT_TEMPLATE.md.
5. Record exact branch/remote SHA, completed/partial/unstarted work, files, tests, risks, asset readiness and requests, owner actions, and exact next step.
6. Update task status without overwriting another agent's file.
7. Verify code and checkpoint are visible on GitHub.
8. Give a short factual handoff.

Never wait until the last minute to write a report. Never claim an unpushed file is safe.

## 9. End-of-task checkpoint

Every task, meaningful milestone, and handoff requires a checkpoint. It must include task/status, agent, timestamps, branch and SHAs, changed files, work state, tests and unrun tests, decisions, known issues, integration contract, asset readiness, owner actions, and exact next step. A final chat message is not a substitute.

## 10. Testing and communication

- Read docs/TEST_STRATEGY.md and run relevant tests.
- Report exact outcomes and environment; use NOT RUN where appropriate.
- Distinguish VERIFIED, PROPOSED, ASSUMED, NOT TESTED, and BLOCKED.
- Be a proactive technical teammate: identify important risks, dependencies, opportunities, and asset needs; challenge weak choices respectfully with evidence.
- Do not ask the owner to repeat known information or approve every minor decision.
- Never hide incomplete work behind a "done" message.
