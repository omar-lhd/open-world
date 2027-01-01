# Start Here — One Reusable Instruction

The owner should never need to remember or provide a task ID, branch, commit SHA, agent name, or checkpoint path.

Use this same instruction with every model and every new session:

> Continue the Open World project from the latest verified GitHub state. Discover the active task, branch, and last checkpoint yourself; inspect the actual changes and resume safely. Do not ask me to fill in branch, task, commit, or checkpoint details unless a genuine conflict or missing permission blocks progress.

The owner may add a goal in natural language. The agent must discover the correct task, branch, latest remote SHA, and checkpoint, correct outdated/mistyped tracking hints, inspect actual changes, and report what it found.

When multiple agents work simultaneously, each claims a different task through its canonical remote branch. Read docs/COORDINATION.md. Agents work in separate workspaces and communicate through pushed commits, PRs, task records, and checkpoints. Uncommitted local changes are not shared.
