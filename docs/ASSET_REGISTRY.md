# Asset Registry

Use one entry per asset or clearly versioned asset pack. This registry is mandatory before an asset is included in a distributable build.

## Required fields

| Field | Description |
|---|---|
| Asset ID | Stable identifier used by the project |
| Display name | Human-readable name |
| Category | Character, vehicle, environment, prop, animation, audio, UI, etc. |
| Source | Creator, marketplace, URL, or owner-supplied origin |
| Rights holder | Person or organization that owns the asset |
| License/permission | Exact license name/version or written permission record |
| Allowed use | In-game, commercial distribution, modification, promotion, etc. |
| Platforms | PC, Android, both, or restricted |
| Attribution | Required credit and placement |
| Source file location | Private storage reference or repository path; do not expose private URLs or personal data publicly |
| Runtime variants | Imported/optimized versions and paths |
| Dependencies | Textures, skeletons, plugins, fonts, audio, etc. |
| Size | Source and packaged size |
| Status | UNREVIEWED, APPROVED, RESTRICTED, or REJECTED |
| Reviewer/date | Who verified it and when |

## Entry template

Duplicate this block for each asset:

### ASSET-ID — Asset name
- Category:
- Source:
- Rights holder:
- Exact license / permission:
- Allowed modifications:
- Commercial distribution:
- Allowed platforms:
- Attribution:
- Source file location:
- Runtime file paths:
- Dependencies:
- Source / packaged size:
- Status:
- Reviewer and date:
- Notes / restrictions:

Do not publish private model files, permission documents, emails, addresses, or identity data in this public repository. Store sensitive evidence privately and reference it using a non-sensitive internal record ID.
