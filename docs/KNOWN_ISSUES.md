# Known Issues and Open Risks

Update this file when a task discovers a material issue. Separate confirmed problems from unverified concerns.

## Confirmed project gaps

- The repository has no game project yet; only the initial README existed before the foundation branch.
- No engine has been selected.
- No representative PC hardware profile is available.
- No Android device matrix is defined.
- No measured FPS, memory, loading-time, or package-size results exist.
- The world map, story, and detailed gameplay systems have not been supplied in this repository.
- No asset storage or large-file policy has been implemented beyond the documentation rules.

## Risks to investigate

1. **4 GB PC RAM target:** May be difficult depending on GPU/VRAM, CPU, OS, background processes, and world density. Validate early.
2. **Android adaptation:** A large open world can exceed mobile memory, thermal, and storage limits without strict region and asset management.
3. **Public repository:** Third-party marketplace assets, private models, and permission documents may be exposed if committed carelessly.
4. **Large binary assets:** Git history can become unwieldy; decide on LFS or external asset storage before bulk uploads.
5. **AI parallelism:** Agents may conflict on shared files or incompatible interfaces. Use task boundaries, contracts, branches, tests, and checkpoints.
6. **Usage-limit interruption:** Uncommitted local changes can be lost. Require frequent verified remote commits and emergency checkpoints.
7. **Visual scope:** Attempting a direct high-end AAA clone may consume time and performance without improving the story or core loop.
8. **Engine lock-in:** Selecting an engine before a representative prototype may force expensive rework.

## Issue template

### ISSUE-ID — Short title
- Status: CONFIRMED / SUSPECTED / RESOLVED
- Severity:
- Affected platform/system:
- First observed:
- Build/commit:
- Reproduction:
- Expected:
- Actual:
- Evidence:
- Workaround:
- Owner:
- Next action:
