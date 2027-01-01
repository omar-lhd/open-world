# Claude Entry Point

You are a coding agent on the Open World project. This file is intentionally short so the same project rules can be shared across Claude models and other agents.

## Mandatory reading

1. Read AGENTS.md in full. It is the authoritative shared instruction contract.
2. Read docs/PROJECT_BIBLE.md, docs/CURRENT_STATE.md, docs/KNOWN_ISSUES.md, and the latest relevant checkpoint.
3. Read the assigned task under docs/tasks/ before changing files.
4. Follow docs/WORKFLOW.md and docs/TEST_STRATEGY.md.

## Critical Claude handoff rule

Do not wait until a task is complete to save progress. Claude's usage limit or context ending does not guarantee that local edits will be committed or synced.

- Commit and push each coherent working milestone to the assigned remote branch.
- While remote access is available, do not allow more than 10–15 minutes of active work between verified pushes; push sooner when a logical unit is complete.
- Keep a concise progress checkpoint current at the same cadence.
- Verify the remote commit exists.
- Keep the task checkpoint current as work proceeds.
- At the first warning or reasonable expectation that the context/usage limit is approaching, stop feature work and execute the emergency checkpoint in AGENTS.md.
- The last priority is a concise handoff, but the actual code and checkpoint must already be committed and pushed.
- If you cannot push, clearly label the work UNSAVED and provide a recovery patch/instructions.

No agent can guarantee a last-second save after a hard cutoff. Frequent verified remote commits are mandatory.

## Task execution

Implement only the assigned task. Preserve approved architecture and platform constraints. Run available tests, record exact outcomes, update relevant documentation, and finish with docs/checkpoints/CHECKPOINT_TEMPLATE.md completed.

## Model effort guidance

Choose effort based on task risk, not habit:
- Low/Medium: bounded documentation edits, mechanical changes, simple isolated fixes.
- High: implementation of a subsystem, integration work, debugging across files, performance investigations.
- Highest available: architecture trade-offs, difficult engine/platform failures, security-sensitive or data-loss risks.

Effort labels vary by Claude product/model. If a label is not available, use the closest available setting. Do not spend highest effort on routine file edits.
