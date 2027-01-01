# Performance Budgets

**Status:** Initial targets and measurement policy. Numerical budgets beyond the 4 GB PC RAM target are not yet approved.

## 1. Confirmed target

- Minimum PC system memory target: 4 GB RAM.
- This is a product target to validate, not a claim that every 4 GB machine can run the final game.
- Android memory target is not yet decided.
- CPU, GPU, VRAM, OS, storage, resolution, and frame-rate targets are open.

## 2. Do not confuse development hardware with player hardware

The team's current PC specifications are unknown. The project must distinguish:
- Editor/development machine requirements.
- Build machine requirements.
- Minimum supported player PC.
- Recommended player PC.
- Android test devices.

Record all measured hardware in test reports.

## 3. Frame-rate and resolution targets

Do not promise 30/60/120 FPS until the owner approves targets based on prototype measurements. Test frame-time consistency, not just average FPS. Report worst-case spikes and 1% low where tooling permits.

Candidate test resolutions: 1280×720 and 1920×1080 for PC, plus representative Android output resolutions. Final targets require approval.

## 4. Required measurements

For each benchmark build, record:
- Build ID and commit SHA.
- Engine version, renderer, and relevant settings.
- CPU model and core count.
- GPU model and VRAM.
- System RAM and OS.
- Resolution and quality preset.
- Scene/region and number of visible actors.
- Startup and region load time.
- Average and peak RAM.
- GPU and CPU frame time where available.
- Average FPS and frame-time lows.
- Disk package size and download size.
- Temperature/throttling behavior for mobile.
- Test duration and reproducible steps.

## 5. Stress scenarios

At minimum, measure:
1. Startup and initial region load.
2. Standing in a dense street.
3. Moving quickly across a region boundary.
4. Entering/exiting an interior if the prototype includes one.
5. Several animated characters visible at once.
6. Vehicle movement through a populated area if implemented.
7. Repeated region transitions to detect memory leaks.
8. Save/load and return to a previously visited region.
9. Lowest quality and default quality.
10. Long session and thermal behavior on Android.

## 6. Optimization principles

- Profile before optimizing.
- Keep a CPU, GPU, memory, disk, and download-size budget separately.
- Load/unload regions explicitly.
- Use LODs and visibility/occlusion methods where validated.
- Compress textures and audio appropriately.
- Reuse assets and materials where it helps.
- Avoid high-cost real-time effects on low presets.
- Keep mission-critical characters and interactions readable.
- Avoid excessive object pooling; measure its memory cost.
- Treat hitching, long load screens, and asset pop-in as quality defects.

## 7. Acceptance

A performance task must include measured before/after data on named hardware. If the agent has no suitable hardware, it must report static analysis only and mark the runtime result NOT TESTED.
