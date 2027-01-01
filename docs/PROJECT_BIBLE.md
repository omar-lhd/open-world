# Project Bible

**Status:** Living source of truth. Owner-approved facts are separated from proposals and open questions.

## 1. Product identity

- Working repository/project name: Open World.
- Genre/shape: 3D open-world game with a broad ambition comparable in feel and freedom to major open-world action games, while respecting the project's budget, team size, hardware targets, and production reality.
- Primary experience: story, missions, characters, dialogue, and enjoyable gameplay. Visuals and technical detail must support that experience rather than overwhelm it.
- Initial release target: PC.
- Later target: Android, with a shared game/content foundation where practical.
- Initial mode: offline, single-player. Multiplayer is not part of the initial approved scope.
- World: a relatively large world that can expand over time. The final geography, region count, and traversal design are not yet decided.

## 2. Creative direction

The game should feel rich and engaging without copying every expensive technical feature of a much larger commercial game. Aim for a coherent, memorable visual identity and strong art direction.

Current visual proposal: **stylized realism** — believable materials, proportions, lighting, and environments, with intentional simplification and controlled detail where this protects performance. This is a direction to validate in a prototype, not permission to make the game look low-effort or blocky.

Narrative and mission quality are first-class priorities. Avoid technical work that consumes production time without improving player experience, reliability, visual identity, or future extensibility.

## 3. Characters and rights

The owner has stated that they have personally prepared 3D models for multiple content creators and TikTok personalities and have obtained their approval to use them in the game.

This is an owner-provided project statement, not a substitute for a distributable asset register. Before publishing or distributing each model, record:
- Person represented and permitted use.
- Who created/owns the model and source files.
- Written permission/consent scope, including platforms and promotional use if relevant.
- Whether voice, likeness, name, logos, clothing, or other protected material are included.
- Whether the source model may be included in a public repository or only in private production storage.
- Any restrictions, attribution, revocation, or expiration terms.

Do not publish source models or personal information to this currently public repository merely because in-game use was approved.

## 4. Audience and hardware philosophy

The owner wants the game to be accessible to a broad PC audience, including users with modest hardware and limited internet access, particularly in Egypt.

Current target:
- Minimum PC system memory: 4 GB RAM.
- Exact CPU, GPU/VRAM, operating system, storage, and frame-rate requirements: not yet established.
- Quality controls should let users adapt render distance, resolution, effects, shadows, texture quality, and other options to their hardware.
- Region streaming and sensible asset reuse should reduce runtime memory pressure.
- Do not target 2 GB PC RAM at the cost of the project's visual quality and stability.

The 4 GB RAM target must be validated on real representative hardware. RAM alone cannot determine whether a PC can run a 3D game.

Android is planned, but its minimum memory, chipset/GPU, OS, storage, and frame-rate targets are open and must be tested separately.

## 5. Size and delivery philosophy

The owner prefers modest downloads because internet access and data packages can be limited.

Provisional targets:
- Initial PC core package: aim for 2–4 GB if content scope and quality allow.
- 6 GB is the desired upper ceiling for the initial core release, not a guarantee.
- Optional content packs should preferably be roughly 250 MB–1 GB each where practical.
- Android may use a smaller core plus optional downloads, subject to platform distribution and storage constraints.
- The game must remain playable offline after required content has been installed.
- Optional downloads must support clear size display, pause/resume where supported, integrity verification, and safe removal when no save dependency is broken.

All sizes must be measured from real packaged builds. Do not compress assets blindly if it damages visual quality, loading time, or runtime performance.

## 6. Production and team model

The owner expects several people to use separate AI accounts/models (Claude and potentially other models) to work on one shared repository.

The project must therefore be:
- Repository-first and agent-independent.
- Split into bounded tasks with explicit ownership and file boundaries.
- Documented at architecture and subsystem boundaries.
- Integrated through branches, pull requests, tests, and checkpoints.
- Recoverable when a model, account, subscription, team member, or work session changes.

No critical knowledge may exist only in an AI conversation.

## 7. Current known facts vs open questions

### Owner-provided / approved direction
- PC first, Android later.
- Offline single-player initially.
- 4 GB PC RAM minimum target.
- Story and missions should not be sacrificed to excessive rendering ambitions.
- Prefer a balanced visual style rather than crude low-detail output.
- Prefer reusable, ready-made, appropriately licensed assets over creating every asset from zero.
- Desired initial core size ceiling: 6 GB.
- Keep this GitHub repository public for now.

### Open questions
- Final engine and version.
- Exact PC CPU/GPU/VRAM and OS baseline.
- PC frame-rate and resolution targets.
- Android minimum device profile and quality targets.
- World map, region count, density, and streaming boundaries.
- Narrative canon, mission design, economy, combat, driving, NPC behavior, and other detailed gameplay systems.
- Asset storage, Git LFS, and content delivery implementation.
- Release channels and update model.

Do not fill these gaps with invented facts. Record proposals in docs/DECISIONS.md and obtain owner approval when required.
