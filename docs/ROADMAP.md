# Roadmap

**Status:** Initial roadmap; sequence may change based on prototype evidence.

## Phase 0 — Project bootstrap and production governance
- Create repository instruction contract.
- Establish documentation, tasks, checkpoints, branch strategy, and commit/push rules.
- Confirm public-repository asset restrictions.
- Build an asset-license registry.
- Define a repeatable agent handoff process.

Exit criteria: a new agent can understand the project, find its task, make a safe branch, persist work remotely, and hand off without conversation history.

## Phase 1 — Engine and platform validation
- Compare engine candidates on identical or equivalent test scope.
- Confirm Android-tablet workflow and later PC workflow.
- Test GLB/glTF import and a rigged character.
- Test a small modular environment.
- Test third-person movement and camera.
- Test a region transition and local save/load.
- Produce Windows and Android test builds where practical.
- Record performance and build size.

Exit criteria: owner approves the engine, version, renderer, scripting language, and first platform pipeline.

## Phase 2 — Core gameplay vertical slice
- One compact representative region.
- One playable character.
- Third-person movement, camera, and basic interactions.
- A small mission from start to finish.
- Core save/load.
- Basic audio and UI.
- Measured PC quality settings.

Exit criteria: genuinely playable, stable, and reviewed by the owner; no fake or placeholder feature claims.

## Phase 3 — Core world systems
- Region/streaming architecture.
- Asset catalog and import validation.
- NPC foundation and population rules.
- Vehicle foundation if approved in game design.
- Mission/content data framework.
- Save-state and recovery rules.

Exit criteria: systems demonstrated together in an integrated region.

## Phase 4 — Content production
- Expand the world in bounded regions.
- Integrate approved character, vehicle, environment, animation, and audio assets.
- Build missions and dialogue.
- Add quality and accessibility improvements.

Exit criteria: each region and mission passes content, performance, rights, and integration review.

## Phase 5 — Optimization and PC release preparation
- Test minimum/recommended hardware.
- Verify install size, update size, and offline behavior.
- Test save migration and recovery.
- Package and release-test.

## Phase 6 — Android adaptation
- Confirm Android minimum device matrix.
- Implement touch UI and mobile quality tiers.
- Optimize thermal, battery, memory, and storage behavior.
- Implement platform-appropriate optional content delivery.
- Test offline behavior and downloads.

Do not start large-scale content production before the engine and vertical-slice gates are passed.
