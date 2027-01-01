# Team and Agent Workflow

## 1. Task ownership

Every agent receives one bounded task file under docs/tasks/. The task file defines:
- Task ID and purpose.
- Assigned subsystem/agent.
- Starting branch and base commit.
- Dependencies and interface contracts.
- Allowed files and protected files.
- Acceptance criteria.
- Required tests.
- Expected output and checkpoint path.

Do not assign two agents overlapping ownership of the same files or subsystem at the same time unless an integration lead explicitly coordinates it.

## 2. Branch model

- main: owner-approved stable baseline; no direct agent commits.
- dev: optional integration branch, created only when the owner approves the integration workflow.
- foundation/*: foundational project and governance work.
- feature/<task-id>-<short-name>: isolated implementation task.
- fix/<task-id>-<short-name>: isolated bug fix.

Start from the commit specified by the task. If it is unavailable, stop and report rather than guessing.

## 3. Suggested parallel workstreams

Only activate a workstream after its dependencies and interfaces exist:
- Core / application foundation.
- Player / camera / input.
- World / regions / streaming.
- Assets / characters / animation.
- Vehicles / physics (only after approved design).
- NPC / navigation (only after approved behavior scope).
- Missions / dialogue / save state.
- Presentation / UI / audio.
- Performance / packaging / platform validation.

This list is not permission to create all systems in advance. The owner chooses active tasks based on the roadmap and dependency graph.

## 4. Persistence and commit cadence

AI agents must not assume their workspace automatically syncs with GitHub.

Required flow:
1. Verify repository, branch, and starting commit.
2. Sync the target branch.
3. Make a small coherent change.
4. Run the relevant validation.
5. Commit and push the change.
6. Verify the remote branch head.
7. Update the task/checkpoint with the saved SHA.
8. Continue to the next coherent change.

For longer tasks, repeat this sequence several times. Do not accumulate a large uncommitted diff.

At a warning of approaching limits or possible interruption, execute the emergency checkpoint protocol in AGENTS.md immediately. Do not try to squeeze in one more feature.

## 5. Integration

A task branch is not integrated merely because it was pushed. Integration requires:
- Review of changed files and diff.
- Interface/architecture compatibility.
- Tests and import/build validation.
- No secrets or uncleared assets.
- Updated docs and checkpoint.
- Owner approval before merge.

Use pull requests for review. Do not merge without explicit approval.

## 6. Conflict avoidance

- Assign one primary owner to each subsystem.
- Use separate task files and branch names.
- Avoid multiple agents editing shared state files such as docs/CURRENT_STATE.md.
- Agents should write their own checkpoint; the integration lead updates CURRENT_STATE.md after review.
- Communicate shared contract changes before coding them.

## 7. Replacing an agent or model

A replacement agent should need only:
- Repository URL and access.
- Assigned branch and task file.
- AGENTS.md / CLAUDE.md.
- Current state and latest checkpoint.
- Relevant subsystem/architecture docs.

The outgoing agent must not require the new agent to read its private conversation. All essential state belongs in GitHub.
