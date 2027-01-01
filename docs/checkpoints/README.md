# Checkpoint Index

Every task must create a checkpoint using CHECKPOINT_TEMPLATE.md.

Naming convention:
- YYYY-MM-DD-TASK-ID-agent-short-status.md
- Example: 2027-01-01-BOOT-001-bootstrap-in-progress.md

Keep one checkpoint per meaningful handoff. Do not rewrite historical checkpoints; create a new one when the state changes.

A checkpoint is valid only when its commit is pushed and visible on the task branch. If it is only in an agent workspace, mark it UNSAVED in the handoff and explain the recovery path.
