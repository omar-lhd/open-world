# Test Strategy

**Status:** Test policy established; actual device matrix is empty until hardware is available.

## 1. Test layers

- Static review: file structure, references, imports, resource paths, formatting, and configuration.
- Unit tests: isolated logic such as mission conditions, inventory/state changes, serialization, and utility functions.
- Integration tests: communication across player, world, mission, save, and content systems.
- Runtime tests: startup, input, scene transitions, region load/unload, audio, save/load, and error recovery.
- Platform tests: Windows build first, Android build and device validation later.
- Performance tests: CPU, GPU, RAM, VRAM, loading, storage, frame time, and thermal behavior.
- Packaging tests: clean install, update, optional pack download, offline launch, and uninstall/repair behavior.

## 2. Every test report must say

- Exact build/commit SHA.
- Engine version and renderer, when selected.
- Device model and hardware.
- OS and driver/runtime versions.
- Settings and resolution.
- Steps and duration.
- Expected and actual result.
- Logs/screenshots/recordings where available.
- PASS / FAIL / NOT RUN.
- Known limitations.

## 3. Initial engine prototype test matrix

| Test | PC | Android |
|---|---|---|
| Clean import and editor launch | Required | Required if tablet editor used |
| Run small 3D scene | Required | Required |
| Character rig and animation | Required | Required |
| Input and camera | Keyboard/controller | Touch |
| Region transition | Required | Required |
| Local save/load offline | Required | Required |
| Package export | Windows build | Android build |
| RAM and frame time | Measure | Measure |
| Install size | Measure | Measure |
| Long session / thermal | Optional for first gate | Required before mobile target |

## 4. No false claims

If a test was not run, mark NOT RUN. If tested only in editor, do not claim exported build works. If tested on one device, do not generalize to all devices. Static inspection is not runtime verification.
