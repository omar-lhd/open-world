# AGENTS.md — Mandatory Instructions for All Agents

This file applies to every AI model, human contributor, automation agent, and future team member working in this repository. It is the shared instruction source; model-specific files must point here rather than fork these rules.

## 1. Before doing anything

1. Read this file completely.
2. Read docs/PROJECT_BIBLE.md, docs/CURRENT_STATE.md, docs/KNOWN_ISSUES.md, and the latest relevant checkpoint in docs/checkpoints/.
3. Read the task specification assigned to you under docs/tasks/. If no task is assigned, do not invent implementation work; report what information is missing.
4. Inspect the actual repository, active branch, latest commit, project files, and current implementation. Treat documentation as a map, not proof that code exists.
5. Check whether the working tree contains uncommitted work from a previous agent. Never overwrite, discard, reset, or silently reformat it.
6. Identify the task's dependencies, acceptance criteria, allowed files, protected files, and integration points before editing.

## 2. Source of truth and project direction

Use this priority order when sources disagree:
1. Explicit, most recent instruction from the project owner.
2. Current approved decisions in docs/DECISIONS.md.
3. Approved architecture and platform documents.
4. Current task specification.
5. Existing implementation and prior checkpoints.
6. Older notes and agent assumptions.

When two authoritative sources still conflict, stop only the conflicting decision, record the conflict, and ask the owner. Do not silently choose.

Never invent story canon, character biography, creator permissions, technical requirements, hardware requirements, or release promises. The owner has stated that creator-inspired/person-based 3D models have been prepared and permission has been obtained; keep this as an owner-provided statement and still record the actual asset license/permission evidence for each distributable asset.

## 3. Scope and change control

- Work only on the assigned task and its necessary dependencies.
- Do not rewrite unrelated systems, replace established technology, rename broad groups of files, or perform opportunistic cleanup.
- Do not create a competing implementation when a suitable system already exists.
- Do not change the repository visibility, repository settings, default branch, branch protection, secrets, collaborators, or billing.
- Never push directly to main.
- Never merge a pull request or change protected branch configuration without explicit owner approval.
- Use a dedicated feature/foundation branch for each independently reviewable task.
- Never force-push. Never reset away another contributor's work.
- If the assigned task requires changing a shared contract or architectural decision, document the proposed change and its impact. Obtain owner approval before changing approved contracts.
- Do not add paid services, recurring costs, proprietary dependencies, or external runtime requirements without explicit approval.

## 4. Architecture and platform constraints

Current approved direction:
- PC first; Android is a planned later platform.
- Offline-first, single-player for the initial release. Do not add multiplayer, accounts, cloud saves, telemetry, or always-online checks unless separately approved.
- Target minimum PC memory is 4 GB RAM. This is provisional until measured on representative hardware; CPU, GPU/VRAM, OS, storage, and frame-rate targets remain open.
- Visual target is balanced stylized realism. Protect visual identity and readability while using scalability and asset optimization; do not deliberately make the game crude to chase the lowest specification.
- The world should expand over time through manageable regions and optional content packs.
- Prefer shared gameplay/content logic with platform-specific input, rendering quality, and packaging where practical.
- Godot is a leading candidate, not yet an approved final engine. Do not build engine-dependent production architecture until the engine decision gate is passed.
- No renderer, language, plugin, asset store, cloud service, or version is final unless an approved decision says so.

Every technical proposal must consider PC and future Android support, offline operation, memory, CPU/GPU cost, disk footprint, download size, licensing, and maintenance effort.

## 5. Asset and licensing rules

- Prefer production-ready, properly licensed models, animations, environments, audio, and other assets where they meet quality requirements.
- Agents may integrate, retarget, optimize, edit, and create supporting assets within the approved task. Do not assume an agent must model an entire city or a large character library from scratch.
- Every third-party or user-supplied asset intended for distribution must have a registry entry in docs/ASSET_REGISTRY.md: source, creator, exact license/permission, allowed platforms, attribution obligations, modifications, and files that contain it.
- Do not download or commit assets with unclear or incompatible licensing.
- Do not commit confidential source models, personal data, private contact details, access tokens, API keys, or credentials.
- The repository is currently public by owner choice. Treat every committed file as publicly accessible. Keep private or commercially sensitive source material out of it unless the owner explicitly changes that policy.
- Use GLB/glTF as the preferred exchange format for 3D assets when suitable, but verify importer compatibility and file size. This is a preference, not an absolute rule.
- Do not place large binaries in Git history casually. Propose Git LFS or external asset storage before adding large files; explain costs, access, limits, and workflow.

## 6. Code quality and implementation

- Follow the conventions already used in the project. If no conventions exist, propose a small consistent baseline before creating a large codebase.
- Keep systems modular, data-driven where useful, testable, and clearly owned.
- Prefer small, reversible changes over broad rewrites.
- Use descriptive names and comments for non-obvious behavior; avoid comments that merely repeat code.
- Handle errors explicitly. Do not silently swallow failures.
- Do not leave placeholder implementations, fake success states, TODO-only systems, or non-functional UI while claiming the task is complete.
- Do not hardcode secrets or machine-specific paths.
- Do not claim a feature works on Android or low-end PCs without testing it on that platform or clearly labeling the result as unverified.
- Record important performance trade-offs and measured results.

## 7. Persistence: code must reach GitHub, not just the agent workspace

Important: edits in an agent's local workspace are NOT automatically saved to this GitHub repository. A context reset, session timeout, usage limit, tool failure, or account change can leave uncommitted work unavailable to the next agent.

Therefore:
1. Fetch and sync the assigned branch before editing.
2. Commit and push at each coherent, working milestone. Do not wait until the entire task is finished.
3. While remote access is available, do not allow more than 10–15 minutes of active implementation to pass without a verified push. Push sooner whenever a logical unit is complete. This is a safety ceiling, not a reason to create meaningless commits.
4. For multi-step tasks, make an initial progress commit after establishing the safe baseline, then commit after each meaningful unit (for example: one working system, one validated integration, or one documentation milestone). Refresh the task checkpoint at the same cadence so the remote branch explains what the latest commit contains.
5. Keep commits focused and descriptive. Never put unrelated work into one commit merely to reduce commit count.
6. Verify that the pushed commit is visible on the remote branch before reporting it as saved.
7. Record the latest pushed commit SHA in the task report/checkpoint.
8. If the agent cannot push because of permissions, network, missing credentials, or unavailable tools, explicitly say the work is NOT safely persisted. Provide a patch or exact recovery instructions if possible. Never imply automatic synchronization.

A file existing in the editor or agent workspace is not proof that it exists on GitHub. A successful commit is not proof of remote persistence until the push/remote state is verified.

## 8. Mandatory emergency checkpoint protocol

A task is not allowed to rely on a final report written only after all work is complete. Checkpoint continuously.

Trigger an emergency checkpoint immediately when any of these happens:
- The model or platform warns that the usage/context limit is approaching.
- The agent estimates it may be interrupted, reset, or handed over.
- A tool, environment, or connection becomes unstable.
- The agent cannot finish the assigned task in the current session.
- The owner asks the agent to stop or hand off.

Emergency sequence, in this order:
1. Stop starting new features. Do not begin another risky refactor.
2. Save all currently edited files.
3. Run the fastest relevant validation possible; if no test can be run, say so.
4. Commit and push all coherent completed work immediately.
5. Update or create a checkpoint in docs/checkpoints/ with status set to IN_PROGRESS or BLOCKED, not COMPLETE.
6. Record the latest remote commit SHA, exact branch, current task, completed work, partially completed work, unstarted work, changed files, test results, known failures, and the exact next action.
7. Update the task file with its current status and link to the checkpoint. Do not overwrite a shared project status file if another agent may be working on it.
8. Verify the checkpoint itself is committed and visible remotely.
9. Finish with a concise handoff message that tells the owner what is safely saved and what is not.

If only seconds remain, prioritize: commit/push the code already saved, then write and push the smallest useful checkpoint. If the work cannot be committed, preserve the diff/patch and clearly disclose that it may be lost.

No agent can guarantee that it will execute a final save after a hard platform cutoff. The protection is frequent remote commits plus an early emergency checkpoint, not a promise that the model can detect every interruption.

## 9. Required end-of-task handoff

Every task must end with a checkpoint, even when successful. Use docs/checkpoints/CHECKPOINT_TEMPLATE.md.

The checkpoint must state:
- Task ID and title.
- Status: COMPLETE, IN_PROGRESS, BLOCKED, or NEEDS_OWNER_DECISION.
- Agent/model name if known.
- Start branch and starting commit SHA.
- Final branch and latest verified remote commit SHA.
- Summary of completed work and remaining work.
- Exact file paths changed.
- Important decisions, assumptions, and deviations.
- Commands/tests actually executed and their exact outcomes.
- Tests not executed and why.
- Reproduction steps for unresolved problems.
- Risks, dependencies, and integration contract.
- Exact next step for the next agent.
- Whether every change is committed and remotely visible.

A final chat response is not a substitute for the checkpoint file.

## 10. Testing, review, and acceptance

- Read docs/TEST_STRATEGY.md.
- Run the narrowest relevant tests first, then broader checks when practical.
- Do not claim tests passed unless they were run successfully.
- Report platform and device details for performance tests.
- Validate import, startup, input, save/load, region loading, memory behavior, and packaged builds when relevant.
- A task is accepted only when its task-specific acceptance criteria are met and the required review/integration checks pass.
- If the engine or editor cannot run in the current environment, do static validation where useful and mark runtime validation as NOT RUN.

## 11. Communication

- Be direct and concrete. Report facts, not confidence language.
- Distinguish VERIFIED, ASSUMED, PROPOSED, and NOT TESTED.
- Do not ask the owner to repeat information already recorded here.
- Ask only for a genuinely blocking decision; otherwise make a reversible, documented proposal.
- Never hide unfinished work behind a "done" message.
