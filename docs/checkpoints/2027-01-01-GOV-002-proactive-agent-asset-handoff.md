# Checkpoint — GOV-002 — Proactive agent and asset readiness workflow

- Status: NEEDS_OWNER_DECISION
- Agent/model: OpenAI assistant using connected GitHub integration
- Date/time (UTC): 2027-01-01
- Repository: omar-lhd/open-world
- Branch: foundation/project-bootstrap
- Starting commit SHA: a308f56af6e77aa84899a46b322e2c561d803607
- Implementation commit SHA: d1e249c94dd8135f01f71114779114ef0eeacc8b
- Latest verified remote commit SHA: to be recorded in final handoff after this checkpoint is pushed and re-read
- Task file: docs/tasks/GOV-002-PROACTIVE-AGENT-ASSET-WORKFLOW.md
- Previous checkpoint: docs/checkpoints/2027-01-01-BOOT-001-bootstrap-needs-owner-review.md

## 1. Outcome summary

Expanded the repository's reusable agent prompt into a proactive, model-independent operating contract. Added a real asset readiness process so agents must inspect existing files, anticipate upcoming model needs, request missing assets with exact specifications, research specific source listings and licensing when tools allow, and include asset status in every checkpoint.

## 2. Completed work

- Added comprehensive master prompt with proactive engineering teammate role.
- Added task preflight, project discovery, future dependency review, and respectful technical challenge expectations.
- Added asset intake states and asset-readiness report for every task.
- Added precise asset-request workflow and request template.
- Added specific asset sourcing research requirements, including verification of each listing's license, price, formats, included rig/animations, and compatibility.
- Added owner-supplied asset inspection/import workflow.
- Added public repository asset-protection rules.
- Updated shared agent instructions and Claude entry point.
- Updated asset pipeline, workflow, task template, checkpoint template, PR template, catalog, and current state.
- Added task-specific asset request folder README.
- Reiterated that local work is not synchronized until pushed and verified.

## 3. Partial / incomplete work

- Owner review of the exact wording and workflow is pending.
- The physical character models mentioned by the owner have not been provided to this repository/workspace, so no model was technically inspected.
- No asset-source research was performed for a real task because the engine and next prototype scope are not approved yet.

## 4. Not started

- Engine comparison prototype.
- Godot project or engine-specific code.
- Production asset storage decision.
- Bulk asset import, retargeting, optimization, and platform variants.

## 5. Changed files

- AGENTS.md
- CLAUDE.md
- docs/AGENT_PROMPT.md
- docs/ASSET_PIPELINE.md
- docs/ASSET_CATALOG.md
- docs/ASSET_REQUEST_TEMPLATE.md
- docs/checkpoints/CHECKPOINT_TEMPLATE.md
- docs/tasks/TASK_TEMPLATE.md
- docs/WORKFLOW.md
- docs/CURRENT_STATE.md
- docs/tasks/BOOTSTRAP_VALIDATION.md
- docs/tasks/GOV-002-PROACTIVE-AGENT-ASSET-WORKFLOW.md
- docs/asset-requests/README.md
- docs/checkpoints/2027-01-01-GOV-002-proactive-agent-asset-handoff.md
- .github/PULL_REQUEST_TEMPLATE.md

## 6. Asset readiness

- Catalog and registry inspected: YES.
- Actual project asset folders inspected: YES; no game project or production assets are present in this repository.
- Owner-created character models: owner reports they exist and permission has been obtained; actual files remain owner-held and unverified here.
- Vehicle test model: not present/verified.
- Modular environment kit: not present/verified.
- Animation pack: not present/verified.
- Assets needed in next one to three milestones: depends on final engine-comparison prototype scope. Likely one rigged character and a compact modular environment for a representative visual/workflow test; a vehicle model should be requested only if driving/vehicle handling is included in that test.
- Blocking now: NO. Documentation work is complete without production assets.
- Exact owner action now: none. Do not upload source models to this Public repository. The next prototype task should request the specific sample assets and a safe delivery route after its test scope is defined.

## 7. Commits and persistence

- Prior branch head: a308f56af6e77aa84899a46b322e2c561d803607.
- Main implementation commit: d1e249c94dd8135f01f71114779114ef0eeacc8b.
- Checkpoint commit: to be recorded after it is created.
- Push and remote verification: implementation commit was pushed and key files were fetched successfully. This checkpoint will be pushed separately and re-verified.
- No game source code or binary assets were changed.

## 8. Tests and validation

| Test/command | Environment | Result | Evidence/notes |
|---|---|---|---|
| Read current branch and base tree | GitHub API | PASS | Verified foundation/project-bootstrap head |
| Update 13 documentation/templates | GitHub Git tree/commit APIs | PASS | Commit d1e249c94dd8135f01f71114779114ef0eeacc8b |
| Fetch master prompt | GitHub API | PASS | Verified long master prompt and asset intelligence sections |
| Fetch asset catalog/request template | GitHub API | PASS | Verified files exist and owner-provided character pack is marked unverified |
| Fetch updated AGENTS/checkpoint template | GitHub API | PASS | Verified asset-readiness rules are present |
| Godot runtime/import/export tests | Not applicable | NOT RUN | No game project or assets exist yet |

## 9. Decisions and deviations

- Repository visibility remains Public, as instructed.
- main remains unchanged; work is isolated in foundation/project-bootstrap.
- The model workflow distinguishes asset availability, technical compatibility, and legal permission as separate checks.
- No asset marketplaces are declared universally approved; every listing license must be verified individually.
- The engine remains unselected.

## 10. Known issues and risks

- The owner-created character models are not yet accessible for technical inspection.
- Public repository exposure prevents storing many private source assets and permission records.
- Storage for large/private assets (Git LFS or another approved delivery method) remains undecided.
- Some AI tools may not have GitHub push or web-search capability; those agents must clearly disclose the limitation and cannot claim remote persistence or verified asset licenses.

## 11. Integration contract

Every new agent must read AGENTS.md and docs/AGENT_PROMPT.md. Every task must include an asset-readiness report. Missing assets require a request under docs/asset-requests/ based on docs/ASSET_REQUEST_TEMPLATE.md. Agents continue independent work where possible and do not claim absent assets exist. Every checkpoint must record asset status and exact next steps.

## 12. Exact next action

Owner reviews docs/AGENT_PROMPT.md, docs/ASSET_CATALOG.md, and docs/ASSET_REQUEST_TEMPLATE.md. Once accepted, create the engine-comparison prototype task and specify only the assets required for that prototype.

## 13. Owner decisions required

- Accept or request edits to the proactive agent behavior and asset-request process.
- Approve the engine-comparison prototype scope and alternatives when ready.
