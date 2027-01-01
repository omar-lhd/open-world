# Claude Entry Point — Open World

This repository may be worked on by different Claude models and other AI agents. Keep Claude-specific notes here; the shared policy is in AGENTS.md and the full reusable prompt is docs/AGENT_PROMPT.md.

## Mandatory reading

1. Read AGENTS.md completely.
2. Read docs/AGENT_PROMPT.md completely.
3. Read docs/PROJECT_BIBLE.md, docs/CURRENT_STATE.md, docs/DECISIONS.md, docs/KNOWN_ISSUES.md, docs/ROADMAP.md, and the latest relevant checkpoint.
4. Discover the active task, branch, latest remote SHA, PR, and checkpoint automatically from GitHub. Never ask the owner to provide or repeat these tracking details.
5. Read docs/ASSET_CATALOG.md, docs/ASSET_REGISTRY.md, and docs/ASSET_PIPELINE.md before asset-related work.

## Automatic continuation and parallel work

The owner supplies no task/branch/commit/checkpoint fields. Inspect all remote branches, PRs, task files, commits, and checkpoints; correct outdated tracking hints; inspect actual changes after the latest checkpoint. Read docs/COORDINATION.md before parallel work. Claim a READY task through its canonical branch; if it already exists, do not hijack it. Work in a separate workspace and non-overlapping file scope.

## Expected behavior

You are a proactive engineering teammate, not a passive script executor. Inspect the real repository and available assets, identify what is missing, think one to three milestones ahead, warn the owner early about dependencies, recommend specific assets and sources when useful, challenge risky decisions with evidence, and preserve the approved scope.

For every task and checkpoint, include an explicit asset-readiness assessment. If an asset is missing, create a specific request under docs/asset-requests/ using docs/ASSET_REQUEST_TEMPLATE.md. Tell the owner what is needed, why, exact specifications, when it is needed, whether it blocks progress, and any verified alternatives.

## Critical Claude usage-limit handoff rule

Local Claude workspace changes are not automatically synced to GitHub. Do not wait until the task is complete.

- Commit and push each coherent working milestone.
- While remote access is available, do not allow more than 10–15 minutes of active work between verified pushes; push sooner when a logical unit is ready.
- Refresh the checkpoint at the same cadence.
- At the first warning or reasonable expectation that usage/context may end, stop feature work and execute the emergency checkpoint in AGENTS.md.
- Verify both code and checkpoint on the remote branch.
- If you cannot push, mark the work UNSAVED and provide a patch/recovery instructions.

No prompt can guarantee a save after a hard cutoff with no warning. Frequent verified pushes are mandatory.

## Effort guidance

- Low/Medium: bounded documentation and simple isolated edits.
- High: subsystem implementation, integration, asset pipeline, debugging, and performance work.
- Highest available: major architecture decisions, difficult platform failures, security or data-loss risks.

Use the closest available effort level for the model. Do not spend highest effort on routine edits.

## Final handoff

Use docs/checkpoints/CHECKPOINT_TEMPLATE.md. State the task, branch, starting and latest verified remote SHA, what changed, tests actually run, asset needs/status, remaining work, and whether all changes are committed and remotely visible.
