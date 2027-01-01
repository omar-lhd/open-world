# Architecture and Product Decisions

This log records decisions that should survive changes of team, model, account, and conversation.

## Status meanings

- **APPROVED:** Explicitly accepted by the project owner.
- **PROVISIONAL:** Current working direction; validate before irreversible implementation.
- **PROPOSED:** Suggested but not approved.
- **REJECTED:** Considered and not selected.
- **SUPERSEDED:** Replaced by a newer decision; preserve the history.

## Active decisions

### D-001 — PC first, Android later
- Status: APPROVED
- Decision: Target PC first and plan Android as a later platform.
- Reason: Owner's stated release direction.
- Consequence: Architecture must consider both platforms, but PC is the first acceptance target.

### D-002 — Offline single-player initial scope
- Status: APPROVED
- Decision: Initial game is offline and single-player. Multiplayer is not in the initial scope.
- Reason: Owner's stated initial direction.
- Consequence: Core gameplay and saves must not require network access.

### D-003 — Minimum PC RAM target
- Status: APPROVED AS A TARGET; VALIDATION PENDING
- Decision: Aim for a 4 GB RAM minimum PC target.
- Reason: Owner prefers broad PC accessibility without sacrificing too much visual quality.
- Consequence: CPU/GPU/VRAM requirements and performance targets remain open; validate on real hardware.

### D-004 — Balanced stylized realism
- Status: PROVISIONAL
- Decision: Aim for balanced stylized realism rather than crude low-detail output or an expensive one-to-one GTA V rendering imitation.
- Reason: Preserve detail and stability while respecting target hardware.
- Consequence: Validate via owner-reviewed vertical slice.

### D-005 — Ready-made and reusable assets
- Status: APPROVED DIRECTION
- Decision: Prefer properly licensed game-ready assets and modular reuse; adapt and optimize them rather than modeling the entire world from scratch.
- Reason: Team size, budget, production time.
- Consequence: Asset license/permission registry is mandatory.

### D-006 — Public repository remains public
- Status: APPROVED
- Decision: Keep GitHub repository visibility Public for now.
- Reason: Explicit owner instruction.
- Consequence: Never commit secrets, private source models, private permission evidence, or assets not cleared for public redistribution.

### D-007 — Initial core package ceiling
- Status: PROVISIONAL TARGET
- Decision: Aim for 2–4 GB and prefer not to exceed 6 GB for the initial core release.
- Reason: Limited internet packages and connection speeds.
- Consequence: Measure real packaged builds; optional content packs may be separate.

### D-008 — Engine selection
- Status: OPEN
- Decision: No engine is final. Godot is the leading candidate; compare with alternatives using a small prototype.
- Reason: Must validate PC/Android performance, workflow, visuals, asset pipeline, and hardware requirements.
- Consequence: Avoid irreversible engine-specific architecture until the owner approves prototype results.

## Decision template

### D-XXX — Short title
- Status:
- Date:
- Owner approval/reference:
- Context:
- Decision:
- Alternatives considered:
- Reason:
- Consequences / trade-offs:
- Validation required:
- Supersedes:
