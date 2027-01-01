# Asset Pipeline

**Status:** Initial workflow contract. Final import settings depend on the selected engine.

## 1. Goal

Use a combination of owner-created models and appropriately licensed ready-made assets. AI agents should integrate, adapt, optimize, and organize assets; they are not expected to create every building, vehicle, animation, or character from scratch.

## 2. Preferred interchange

- Preferred 3D interchange: GLB/glTF 2.0 where suitable.
- Other formats may be accepted when required by the source tool or engine, but include a documented conversion/import path.
- Preserve original source files outside the public repo when their license, size, or confidentiality requires it.
- Keep source assets separate from optimized runtime assets.

## 3. Required intake checks

For every asset:
1. Verify source and license/permission.
2. Check scale, orientation, transforms, naming, and unit conventions.
3. Inspect topology and unnecessary geometry.
4. Check normals, UVs, materials, texture dimensions, and texture count.
5. Validate skeleton, bone naming, skin weights, and animation compatibility for rigged assets.
6. Generate or validate collision meshes separately from visual meshes.
7. Create LODs where needed.
8. Test import and runtime rendering in the selected engine.
9. Record file size and estimated runtime memory.
10. Add the entry to docs/ASSET_REGISTRY.md.

## 4. Character workflow

- Use a consistent character scale and orientation.
- Agree on a skeleton/retargeting standard before large-scale animation work.
- Keep source skeleton and source animations where licensing permits.
- Validate skin deformation, facial features, materials, and animation retargeting.
- Provide LODs appropriate to viewing distance.
- Verify likeness/voice/name/logo permissions for each person represented.
- Do not assume a model is game-ready because it opens in a 3D viewer.

## 5. Environment workflow

- Prefer modular environment kits and reusable props.
- Set a common scale/grid standard after the first environment test.
- Build optimized collision separate from visual geometry.
- Reuse materials and textures when practical.
- Define region ownership so assets can be unloaded safely.
- Document dependencies between a region and its assets.

## 6. Runtime variants

Where justified, maintain platform-specific texture/mesh/audio variants while keeping a common source asset identity. Do not duplicate every asset without measuring the benefit and storage cost.

## 7. Public repository restrictions

The repository is public. Do not commit private source models, confidential assets, paid marketplace packages, or creator likeness assets unless their license explicitly permits public redistribution. A permission to feature an asset in the game does not automatically grant permission to redistribute the source file.

## 8. Large asset storage

Before adopting Git LFS or external storage, compare:
- Cost and free-tier limits.
- Storage and bandwidth quotas.
- Access for all collaborators and AI agents.
- Versioning and retention.
- Download reliability in low-bandwidth environments.
- Backup and restore.
- Whether build automation can access the assets.

Do not upload a large asset library until the storage approach is approved.
