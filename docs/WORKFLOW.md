# Team and Agent Workflow

## 1. Task ownership

Every agent receives one bounded task file under docs/tasks/. The task file defines purpose, owner, branch/base commit, dependencies, interfaces, allowed/protected files, asset readiness, acceptance criteria, tests, and checkpoint path.

Do not assign overlapping file/subsystem ownership without coordination.

## 1A. Automatic continuation

Agents discover the active task, branch, remote SHA, PR, and checkpoint from GitHub. The owner does not supply tracking fields. Correct stale/mistyped hints using remote evidence and inspect actual changes after the checkpoint.

## 1B. Parallel agents

Read docs/COORDINATION.md. Agents work on separate tasks, workspaces, canonical branches, and non-overlapping file scopes. A canonical branch claims a task; if it exists, do not hijack it. Communicate through pushes, PRs, and checkpoints. Shared docs have one coordinator owner. Integrate sequentially after review and tests.

## 2. Branch model

- main: owner-approved stable baseline; no direct agent commits.
- dev: optional integration branch, created only with owner approval.
- foundation/*: foundational project/governance work.
- feature/<task-id>-<short-name>: isolated implementation task.
- fix/<task-id>-<short-name>: isolated bug fix.

Start from the task's exact base commit. If unavailable, report rather than guessing.

## 3. Proactive preflight and forward planning

Before implementation, each agent must:
- Inspect the actual code, branch, assets, and task dependencies.
- Give a concise preflight report.
- Identify what can be reused and what is missing.
- Look one to three likely milestones ahead.
- Raise material architecture, integration, performance, licensing, storage, and asset needs early.
- Create task-specific asset requests for missing assets using docs/ASSET_REQUEST_TEMPLATE.md.
- Continue asset-independent work where safe.

Agents are collaborators, not passive instruction executors. They should challenge risky choices with evidence and recommend better options, without silently changing approved scope.

## 4. Asset coordination

- docs/ASSET_CATALOG.md tracks availability.
- docs/ASSET_REGISTRY.md tracks rights and distributable asset records.
- docs/asset-requests/ contains one request per missing asset dependency.
- docs/ASSET_REQUEST_TEMPLATE.md is mandatory.
- Every task and checkpoint has an asset-readiness assessment.
- Owner-held source assets must be delivered through an owner-approved safe route. The Public repository is not a default storage location for private model sources.
- Avoid two agents changing the shared asset catalog simultaneously. Task agents create their own request and checkpoint; the integration owner updates the shared catalog after review.

## 5. Persistence and commit cadence

AI agents must not assume their workspace automatically syncs with GitHub.

Required flow:
1. Verify repository, branch, and starting commit.
2. Sync the target branch.
3. Make a small coherent change.
4. Run relevant validation.
5. Commit and push.
6. Verify the remote branch head.
7. Update task/checkpoint with the saved SHA.
8. Continue to the next coherent change.

Do not allow more than 10–15 minutes of active work between verified pushes while remote access is available. Push sooner after a logical milestone. This is a safety ceiling, not a quota for meaningless commits.

At the first warning of usage/context limit or interruption, execute the emergency checkpoint protocol in AGENTS.md immediately.

## 6. Integration

A pushed task branch is not integrated until the diff, contracts, tests, imports/build, asset rights, and checkpoint are reviewed. Do not merge without owner approval.

## 7. Conflict avoidance

- One primary owner per subsystem.
- Separate task files and branches.
- Avoid multiple agents editing docs/CURRENT_STATE.md and docs/ASSET_CATALOG.md concurrently.
- Each agent writes its own checkpoint and asset requests.
- Integration owner updates shared status/catalog after review.

## 8. Replacing an agent/model

A replacement agent needs only repository access, task file, assigned branch, AGENTS.md, docs/AGENT_PROMPT.md, current state, latest checkpoint, relevant architecture docs, and referenced asset IDs/storage access.

The outgoing agent must not require the next agent to read its private conversation.
