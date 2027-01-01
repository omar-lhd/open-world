# BOOT-001 — Review and Validate Project Bootstrap

- Status: READY FOR OWNER REVIEW
- Priority: HIGH
- Assigned agent/model: Unassigned
- Branch: foundation/project-bootstrap
- Base commit SHA: e2c26b22b7f2736062b27938ae606cc3d0322d14
- Checkpoint: docs/checkpoints/
- Owner approval required: YES for any architecture/engine decision or merge

## Objective

Review the initial project documentation and confirm it faithfully represents the owner's requirements before engine-specific implementation begins.

## Scope

### Allowed paths
- AGENTS.md
- CLAUDE.md
- README.md
- docs/**
- .gitignore
- .gitattributes
- .github/PULL_REQUEST_TEMPLATE.md

### Protected paths
- main branch
- repository visibility/settings
- any future production assets not explicitly assigned

## Review questions

1. Are PC-first, Android-later, offline single-player initial scope, and 4 GB PC RAM target represented correctly?
2. Are all unconfirmed specifications correctly marked OPEN or PROVISIONAL?
3. Does the public repository policy adequately protect private source assets and permission records?
4. Is the model-agnostic agent workflow clear?
5. Does the emergency save/commit/push/checkpoint protocol make it clear that local unpushed work is not safe?
6. Are task and checkpoint templates usable by a replacement agent?
7. Does the proactive asset-readiness process correctly distinguish available, unverified, missing, restricted, and not-needed assets?
8. Does every agent know to request specific models early, research individual asset licenses, and avoid vague last-minute requests?
9. Is the master prompt reusable across models and repeated sessions without rewriting the core instructions?

## Acceptance criteria

- [ ] Owner reviews the documents.
- [ ] Any requested corrections are applied in a separate review commit.
- [ ] The branch has a complete checkpoint and verified remote SHA.
- [ ] No engine or production architecture is treated as final without approval.
- [ ] Asset catalog, request template, and checkpoint asset-readiness section are present.

## Next task after acceptance

Create a small engine-comparison prototype task. It must specify exact asset needs and whether owner-created assets or sourced assets are required before the work begins. Benchmark at least the leading Godot candidate and any alternative selected by the owner, using equivalent scenes and assets. Do not begin the full game until the engine gate is approved.
