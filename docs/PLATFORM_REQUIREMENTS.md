# Platform Requirements

**Status:** PC target is first; Android target is planned and must be validated later.

## 1. PC

Confirmed:
- PC is the first release target.
- Minimum system memory target is 4 GB RAM.
- The game is intended to be offline and single-player initially.
- The game should expose meaningful quality controls for a range of hardware.
- Initial core package target is 2–4 GB where practical, with 6 GB as the preferred ceiling.

Open:
- Windows versions and possible Linux support.
- CPU model/class and instruction-set requirements.
- GPU model/class and minimum VRAM.
- Graphics API and driver requirements.
- Storage and free-space requirements.
- Resolution and frame-rate target.
- Input devices and controller support.
- Install/update/distribution channel.

The 4 GB RAM target is not sufficient to define a complete minimum PC specification. Do not publish a final requirements list until tests are completed.

## 2. Android

Confirmed:
- Android is a planned later target.
- It should share gameplay and content logic where practical.
- It needs touch input and mobile-specific rendering settings.
- The game should remain playable offline after required content is installed.
- Optional region/content downloads are desirable but must be user-controlled.

Open:
- Minimum RAM, chipset/GPU, Android OS, storage, resolution, and target frame-rate.
- Supported screen aspect ratios and input adaptations.
- Store distribution channel and asset delivery mechanism.
- Thermal and battery constraints.
- Device test matrix.

Do not infer a 4 GB Android minimum from the 4 GB PC requirement.

## 3. Device matrix

Create a tested device matrix in docs/TEST_STRATEGY.md. For each device, record exact CPU, GPU, RAM, OS, storage, build SHA, settings, test duration, frame-time data, memory, and outcome.

## 4. Platform parity

Shared gameplay logic does not require identical graphics settings or controls. Maintain a consistent game identity while adapting:
- Input.
- Resolution/render scale.
- Texture and shadow quality.
- View distance and object density.
- UI scale and safe areas.
- Audio and background behavior.
- Packaging, storage, and optional content delivery.
