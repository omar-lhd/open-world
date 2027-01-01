# Engine Decision Record

**Status: OPEN — no final engine approved.**

## Context

The project targets PC first and Android later. It is offline-first, has an open-world ambition, aims for a minimum PC memory target of 4 GB RAM, and needs controlled download/storage size. The owner currently has access to Godot Engine on an Android tablet and wants development to begin before a PC is available.

## Candidates to evaluate

### Godot 4.x
Potential advantages:
- Free and open-source.
- Lightweight editor and workflow compared with some larger engines.
- GDScript can be practical for a small team and AI-assisted iteration.
- Supports desktop and Android export.
- GLB/glTF asset workflow is suitable for many 3D pipelines.

Risks / questions:
- Large open-world workflows, tooling, asset ecosystem, animation pipelines, and streaming systems may require custom work.
- Rendering and Android performance must be measured on representative devices.
- Android editor limitations may affect tablet productivity and build workflows.
- Version and renderer must be selected based on actual test results.

### Unity
Potential advantages:
- Large ecosystem of commercial assets, plugins, tutorials, and established cross-platform workflows.
- Mature workflows for many PC and Android projects.

Risks / questions:
- Licensing/terms, package dependencies, build size, runtime memory, and team familiarity must be checked against current official terms.
- Large world and asset architecture still require engineering and optimization.

### Unreal Engine
Potential advantages:
- Strong 3D production tools and high-end rendering pipeline.
- Large environment and cinematic production ecosystem.

Risks / questions:
- Editor/build-machine requirements and runtime rendering costs may conflict with the team's current hardware and 4 GB PC target.
- Android and lower-end PC quality must be demonstrated, not assumed.
- Project and package size may need significant control.

## Required prototype comparison

Build equivalent tiny test scenes in the finalists where practical:
1. One game-ready character with a rig and a short animation.
2. One small street block with modular building assets.
3. Third-person movement and camera.
4. One simple vehicle or physics object if supported by the agreed prototype scope.
5. One region load/unload transition.
6. Basic local save/load.
7. Windows build and Android build/test path.
8. Measure packaged size, startup time, steady-state RAM, CPU/GPU behavior, frame time, loading stalls, editor requirements, and developer workflow.

Use the same or equivalent assets and scene complexity. Record hardware details and test methodology.

## Decision criteria

Suggested weights (owner may approve or adjust):
- Target-device performance and stability: 25%
- PC + Android workflow and shared implementation: 20%
- Visual quality per performance cost: 15%
- World/region streaming and scalability: 15%
- Asset pipeline and availability of licensed ready-made content: 10%
- Development workflow on current tablet and later PCs: 10%
- Build/download size and maintenance cost: 5%

Do not choose an engine from marketing claims or one benchmark alone.

## Decision required

The owner must approve:
- Engine and exact version.
- Renderer / rendering path.
- Scripting language.
- Required plugins/addons and their licenses.
- Build/export workflow.
- Prototype results and known trade-offs.

Until this decision is approved, Godot is a leading candidate only, not a locked commitment.
