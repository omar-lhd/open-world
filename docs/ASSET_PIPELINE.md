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
10. Add an entry to docs/ASSET_CATALOG.md and docs/ASSET_REGISTRY.md as appropriate.

## 4. Character workflow

- Use a consistent character scale and orientation.
- Agree on a skeleton/retargeting standard before large-scale animation work.
- Keep source skeleton and source animations where licensing permits.
- Validate skin deformation, facial features, materials, and animation retargeting.
- Provide LODs appropriate to viewing distance.
- Verify likeness/voice/name/logo permissions for each person represented.
- Do not assume a model is game-ready because it opens in a 3D viewer.
- Check whether the owner's existing character models include rigs, facial blend shapes, animations, textures, and usable source files before requesting more assets.

## 5. Environment workflow

- Prefer modular environment kits and reusable props.
- Set a common scale/grid standard after the first environment test.
- Build optimized collision separate from visual geometry.
- Reuse materials and textures when practical.
- Define region ownership so assets can be unloaded safely.
- Document dependencies between a region and its assets.

## 6. Proactive asset readiness

At the start of every task and every handoff, the agent must:
1. Inspect actual accessible asset folders and docs/ASSET_CATALOG.md.
2. Compare available assets with the task's needs.
3. Identify assets needed now and one to three milestones ahead.
4. Mark each as available, unverified, needing processing, missing, restricted, or not needed.
5. Create a specific request under docs/asset-requests/ for each material missing dependency.
6. Tell the owner the exact requirements, reason, deadline/milestone, whether it blocks work, and what can continue without it.

Do not ask for an asset too early if no upcoming milestone needs it. Do not wait until implementation is blocked if the dependency is predictable.

## 7. Asset research and sourcing

When web/search tools are available, agents should research specific candidate assets from suitable marketplaces or open libraries. For every candidate, verify the individual listing's current license and permissions, price, included files, format, rig/animations, texture content, file size if provided, and suitability for both target platforms. Provide a small curated shortlist with direct links and a recommendation. Do not assume marketplace-wide licensing or download restricted assets. Do not purchase anything without owner approval.

## 8. Runtime variants

Where justified, maintain platform-specific texture/mesh/audio variants while keeping a common source asset identity. Do not duplicate every asset without measuring the benefit and storage cost.

## 9. Public repository restrictions

The repository is public. Do not commit private source models, confidential assets, paid marketplace packages, permission evidence, or creator likeness assets unless the relevant license explicitly permits public redistribution. A permission to feature an asset in the game does not automatically grant permission to redistribute the source file.

## 10. Large asset storage

Before adopting Git LFS or external storage, compare:
- Cost and free-tier limits.
- Storage and bandwidth quotas.
- Access for all collaborators and AI agents.
- Versioning and retention.
- Download reliability in low-bandwidth environments.
- Backup and restore.
- Whether build automation can access the assets.

Do not upload a large asset library until the storage approach is approved.
