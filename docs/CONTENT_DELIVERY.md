# Content Delivery and Optional Packs

**Status:** Requirements and design constraints; implementation is not yet selected.

## 1. Core requirement

The installed core game must be playable offline. Internet access may be used to obtain optional regions or updates, but the game must never require a permanent connection to validate ownership or run its core loop unless the owner explicitly changes this decision.

## 2. Content-pack model

A pack should have:
- Stable pack ID and version.
- Human-readable name and description.
- Compressed download size and installed size.
- Platform and engine compatibility.
- Dependency list and minimum core version.
- Region/mission/asset ownership.
- Integrity hash and manifest signature strategy.
- Install, pause, resume, update, uninstall, and recovery rules.
- Save compatibility and migration requirements.

## 3. Low-bandwidth experience

- Show download size before starting.
- Allow the user to pause and resume downloads where the platform supports it.
- Verify every downloaded file before activation.
- Avoid requiring a full-game redownload for a small update.
- Keep essential offline content installed.
- Avoid background downloads on mobile data without user consent.
- Support retry after interrupted connections.
- Provide clear storage-space requirements before installation.
- Never delete a working installed pack until its replacement is verified.

## 4. Platform considerations

Android may use platform-native delivery mechanisms when distributing through a compatible store, or an app-managed content system if distributing elsewhere. PC may use an app-managed patcher or store delivery. The exact method depends on the release channel and must be researched against current platform requirements before implementation.

Do not assume that one delivery API works for every Android distribution channel or for Windows.

## 5. Update strategy

Prefer manifest-based updates and changed-file delivery over replacing all content, but do not build a custom patcher before a real packaging prototype proves it is necessary. The first prototype should measure package size and update behavior.
