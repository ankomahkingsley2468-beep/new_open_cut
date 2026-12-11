# Android port execution plan

## Non-negotiable product requirements

- Preserve all upstream files and existing working features.
- Keep upstream untouched; all work belongs in this repository.
- Keep the MIT licence and upstream attribution.
- Do not disguise a website wrapper as a complete native editor.
- Do not claim features or tests that have not been verified.
- Do not merge into `main` without separate approval.

## Work stages

1. **Source acquisition:** obtain a complete checkout of OpenCut `main`; record commit SHA, licence, package map, build requirements, and all existing features.
2. **Architecture assessment:** map reusable web/Rust code and identify missing editor/media-engine functionality. Compare Classic workflows as reference only.
3. **Android design:** select native Android shell and media pipeline based on real capabilities; document tradeoffs before irreversible changes.
4. **Implementation:** add Android project, app identity, navigation, media permissions/pickers, local project persistence, timeline, playback, editing operations, and actual rendering.
5. **Branding and UX:** apply the OpenCut mobile mark, professional dark editing workspace, responsive touch controls, accessibility, and clear error/progress states.
6. **Quality:** add unit/integration/UI tests and test real media import, timeline edits, save/reopen, and playable export.
7. **Release:** configure CI, debug APK, signed release APK/AAB, and permanent signing identity via GitHub Secrets.
8. **Delivery:** publish artifacts and a test report with passed/failed/skipped/unverified items.

## Release gates

- Never call a build successful unless the build command and artifact verification succeed.
- Never call export functional unless an exported file is created and independently playable.
- Never call Android install verified unless installation and launch were tested on a device/emulator.
- Never merge the integration branch into `main` without explicit separate approval.

## Current status

Only repository-level inspection and the initial audit are complete. Implementation and builds are blocked until a complete source checkout is available in a network-enabled build environment.
