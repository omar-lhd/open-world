# Technical Architecture

**Status:** Initial architecture contract. Engine-specific implementation is blocked until the engine decision gate is passed.

## 1. Architecture principles

1. Offline-first: the installed core game must start and remain playable without an internet connection.
2. PC-first, Android-aware: avoid assumptions that only work with a keyboard, mouse, desktop GPU, writable desktop paths, or unlimited memory.
3. One source of gameplay truth: shared gameplay rules and content data should be reused across PC and Android where practical.
4. Platform adapters: input, rendering scalability, file paths, packaging, and optional content delivery may differ by platform.
5. Region-based world: load only what is needed around the active player/scene, with explicit region boundaries and safe transitions.
6. Data-driven content: missions, dialogue, item definitions, NPC profiles, and region metadata should be authorable without rewriting core systems where practical.
7. Explicit ownership: each subsystem has a clear API and maintainer; avoid shared-file conflicts between agents.
8. Measurable performance: memory, CPU/GPU time, loading time, and disk/download size must be measured, not guessed.
9. Recoverable development: code and documentation must be committed and pushed in small milestones.

## 2. Proposed logical layers

These are logical boundaries, not a mandate to create empty folders or over-engineer a prototype.

- **Application/Core:** startup, configuration, platform detection, game lifecycle, error reporting.
- **Input:** action mapping and adapters for keyboard/mouse, controller, and touch.
- **Player:** character controller, camera, interaction, animation state.
- **World:** region catalog, loading/unloading, world state, spawn points, streaming transitions.
- **Actors/NPC:** character definitions, behavior, navigation, schedules if later approved.
- **Vehicles:** vehicle definitions, control abstraction, physics tuning, entry/exit and persistence if later approved.
- **Gameplay:** interaction, mission framework, objectives, dialogue, checkpoints, player progression.
- **Save System:** versioned local save data, migration, backups, corruption handling.
- **Content:** asset catalogs, manifests, region packs, dependency metadata.
- **Presentation:** UI, accessibility, audio, graphics settings.
- **Platform:** file system, packaged resources, input device behavior, Android packaging, optional downloadable content.
- **Diagnostics:** logging, performance sampling, test hooks, build/version information.

Implement only the layers needed by a real vertical slice. Do not create speculative enterprise architecture.

## 3. Contracts between systems

Before two agents work in parallel, document the contract they share:
- Public methods/signals/events and data structures.
- Ownership and lifecycle of objects.
- Threading / asynchronous behavior, if any.
- Error and cancellation behavior.
- Save/load behavior.
- Platform-specific differences.
- Performance implications.
- Tests that prove the contract.

A subsystem owner must not silently rename or change a shared contract. Contract changes require a proposal, impact list, coordinated migration, and owner approval when they alter an approved decision.

## 4. Save data and offline behavior

- Initial saves are local to the device.
- Saves must be versioned and have a migration strategy.
- A failed save must not silently destroy the previous known-good save.
- Use atomic or staged save replacement where supported.
- Provide at least one recovery/backup strategy appropriate to the selected engine and platforms.
- No account or network dependency is permitted for core gameplay.
- Optional downloaded content must be validated locally before it is used.

## 5. Memory and resource lifecycle

- Every loaded region and heavyweight asset needs a clear owner and unload policy.
- Avoid retaining references that prevent released regions from being freed.
- Avoid duplicate runtime copies of large textures, meshes, and audio where possible.
- Reuse frequently spawned objects only after profiling demonstrates a benefit.
- Do not use pooling indiscriminately; pools also consume memory.
- Test transitions between dense and light regions, repeated travel, save/load, and returning to previously visited areas.

## 6. Rendering and quality settings

Provide user-adjustable settings only where they map to real rendering controls. Candidate controls:
- Resolution / render scale.
- Texture quality.
- Shadow quality and distance.
- View distance / object and foliage density.
- Effects and post-processing.
- Anti-aliasing.
- Frame cap / VSync where supported.
- Mobile-specific quality preset and thermal-aware behavior.

Settings must have sensible defaults, safe fallback behavior, and persistence. Do not expose controls that do nothing.

## 7. Engine-specific decision gate

Do not commit a production engine project or large engine-specific framework before docs/ENGINE_DECISION.md is approved. A small, disposable or clearly labeled prototype may be used to compare candidates. The selected engine version, renderer, scripting language, plugins, import settings, export templates, and build pipeline must be recorded in docs/DECISIONS.md and docs/CURRENT_STATE.md.

## 8. Security and public repository

This repository is public. Never commit secrets, private source models without distribution clearance, personal contact data, licensed material that cannot be redistributed, or proprietary plugins. Public project code and private asset storage must be kept separate when rights require it.
