# Multi-Agent Coordination and Parallel Development

## Purpose
Multiple AI agents and human contributors can work in parallel, but they do not share one writable workspace. GitHub branches, commits, pull requests, task files, and checkpoints are the collaboration boundary.

## Roles
- **Project owner:** owns product direction, story, approvals, priorities, repository settings, and merge authority.
- **Integration coordinator:** maintains priorities, shared contracts, integration order, and shared project state. This may be the owner or an explicitly delegated lead.
- **Task agent:** owns one bounded task and its canonical branch. It does not merge or edit another agent's branch.

## How parallel work operates
1. Define independent tasks and file/subsystem ownership.
2. Each agent uses a separate local workspace and canonical remote branch.
3. Agents push coherent milestones and create checkpoints.
4. Each task is reviewed through a focused PR.
5. The coordinator checks contracts, diffs, tests, asset rights, and performance.
6. Contributions are integrated one at a time in dependency order.
7. Dependent tasks sync from the approved integration branch after changes are integrated.

This is asynchronous collaboration, not shared live editing. Other agents cannot see uncommitted local changes.

## Atomic task claiming
Before coding a READY task:
1. Inspect active task statuses, remote branches, PRs, commits, and checkpoints.
2. Read the task's canonical branch and exact base branch/commit.
3. Attempt to create the canonical remote branch from that declared base. Creating the branch is the claim.
4. Verify the remote branch exists and points to the intended base.
5. If it already exists, inspect its status, commits, checkpoint, and PR. If it is active/claimed, do not overwrite it or create a duplicate branch.
6. If two agents race, only the first successful canonical branch creation owns the task. The other refreshes GitHub and chooses another independent READY task.
7. If branch creation/push is unavailable, do not assume the task is reserved. Ask the coordinator to allocate work or do only non-conflicting read-only research.

An existing branch is not automatically active forever: inspect task status and PR state. A COMPLETE/integrated task may be reopened only through an explicit new task or coordinator decision.

## When the owner says only "continue"
- Match any natural-language goal to its active task.
- Otherwise inspect unfinished tasks, active branches, PRs, and checkpoints.
- Exclude claimed, blocked, owner-decision, and dependency-blocked tasks.
- Choose the highest-priority dependency-ready READY task that does not overlap active work.
- Attempt its canonical branch claim. If another agent wins, refresh GitHub and choose the next independent task.
- If no safe unclaimed task exists, report current activity and the next recommendation rather than duplicating work.

## File and subsystem ownership
- One active task agent owns one subsystem/path set.
- Task files declare allowed/protected paths, dependencies, and shared contracts.
- Avoid concurrent edits to docs/CURRENT_STATE.md, docs/DECISIONS.md, docs/ASSET_CATALOG.md, docs/TECHNICAL_ARCHITECTURE.md, and coordination boards.
- The integration coordinator owns shared project summaries and architecture contracts unless explicitly delegated.
- Task agents create unique checkpoint and asset-request files instead of editing another agent's report.
- Shared API changes require coordination. Do not silently alter interfaces needed by another agent.
- Do not copy unmerged work from another branch to bypass dependency/integration rules.

## Recommended concurrency
- Bootstrap/documentation: 1–2 agents.
- Engine comparison/first vertical slice: normally 2 agents (for example, one prototype agent and one independent asset-research agent).
- After architecture, contracts, and automated checks stabilize: 3–4 independent subsystem agents.
- Increase only when tasks are independent and integration capacity exists. More agents can increase review/conflict overhead rather than speed.

## Integration
- One focused PR per task.
- Review the full diff and linked checkpoint.
- Verify acceptance, interfaces, tests/build/import, asset rights, performance, and package size.
- Integrate sequentially in dependency order.
- Record the new integration SHA and update dependent tasks.
- Resolve conflicts deliberately; never force-push to hide them.
- No agent merges without explicit owner/delegated coordinator approval.

## Task states
- READY: dependencies satisfied and available to claim.
- CLAIMED: canonical task branch exists and has an owner.
- IN_PROGRESS: work is being pushed.
- BLOCKED: a concrete dependency prevents progress.
- REVIEW: pushed and awaiting review.
- COMPLETE: reviewed and integrated, not merely coded or pushed.
- NEEDS_OWNER_DECISION: requires owner authority.

## Current recommendation
Keep concurrency low until the engine and initial contracts are approved. Start with one engine-validation task and at most one independent asset-research task. Expand after the prototype reveals real subsystem boundaries.
