# Asset Catalog

This file records what assets are actually available to the project team and where they can be accessed. It is an availability/inventory view, not a substitute for the rights-focused docs/ASSET_REGISTRY.md.

**Important:** This repository is Public. Never write private file paths, private download URLs, personal data, permission documents, or restricted source locations here. Use a non-sensitive storage reference/asset ID.

## Status definitions

- AVAILABLE: actual file is accessible and has been inspected sufficiently for the task.
- AVAILABLE_BUT_UNVERIFIED: owner/team says it exists or a file is present, but technical suitability or rights have not yet been verified.
- NEEDS_PROCESSING: accessible but needs conversion, retargeting, optimization, collision work, texture work, or other preparation.
- MISSING: required asset is not accessible.
- RESTRICTED: exists but the current task/platform/distribution rights or storage policy do not permit use.
- NOT_NEEDED: no such asset is required for the current milestone.

## Current inventory

| Asset ID | Category | Description | Availability | Technical status | Rights status | Safe reference | Intended milestone | Notes |
|---|---|---|---|---|---|---|---|---|
| CHAR-CREATOR-PACK | Character models | Owner reports that multiple creator/personality 3D models have been prepared | AVAILABLE_BUT_UNVERIFIED | Files not yet accessible/inspected in this repository | Owner reports permission for in-game use; exact scope and source redistribution rights not recorded here | Owner-held source; request secure access at the character-integration milestone | Character pipeline / vertical slice | Do not publish source files or private permission evidence in this Public repository |
| VEHICLE-TEST-MODEL | Vehicle | No supplied vehicle model recorded yet | MISSING | Not inspected | Not applicable | None | Vehicle/driveability prototype, if included | Agent must specify requirements and suggest verified sources when this task is scheduled |
| ENVIRONMENT-KIT | Environment | No supplied modular environment pack recorded yet | MISSING | Not inspected | Not applicable | None | Engine comparison / vertical slice | A small street kit may be required before the first visual benchmark |
| ANIMATION-PACK | Animation | No supplied character animation pack recorded yet | MISSING | Not inspected | Not applicable | None | Character pipeline | Check whether owner models include usable rig/animations before requesting |
| AUDIO-PACK | Audio | No supplied production audio pack recorded yet | MISSING | Not inspected | Not applicable | None | Audio/mission presentation | Request only when the relevant milestone is planned |

## How to update this catalog

1. Verify the actual file or secure storage availability.
2. Give it a stable Asset ID.
3. Record format, variants, and status.
4. Keep technical availability separate from license/permission approval.
5. Link to a task-specific request for missing assets.
6. Record when an asset was inspected/import-tested and by whom.
7. Do not mark AVAILABLE based only on a verbal mention.
8. Keep this catalog synchronized through a focused commit; avoid concurrent edits from multiple agents. Each task agent should write its own request/checkpoint and the integration owner updates this shared catalog.

## Asset intake record template

- Asset ID:
- Category:
- Display name:
- File format(s):
- File accessible: YES / NO
- Safe reference:
- Inspected/import-tested:
- Technical status:
- Rights status:
- Platforms:
- Runtime variant(s):
- Size:
- Used by task(s):
- Notes:
