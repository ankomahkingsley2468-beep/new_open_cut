# Android editor repository evaluation — 2026-12-11

## Executive decision

The most promising Android implementation found so far is **zaitxcode/opencut**, pinned for evaluation at commit `89af7e7edeeebe432769064957f3d1a9deadcbb4`. It is MIT-licensed and describes itself as an independent Android video editor. Its inspected source includes a native Kotlin/Compose app, a multi-track project model, editor state with undo/redo, OpenGL ES preview composition, and an Android MediaCodec/MediaMuxer export engine. Its README describes project persistence, import, timeline editing, text/stickers, filters, effects, transitions, keyframes and multi-resolution export.

This is a candidate implementation to evaluate and potentially adapt; it is **not** the original OpenCut-app/OpenCut rewrite. It must not silently replace that upstream source.

## Candidate comparison

| Candidate | License / status | Useful capabilities | Decision |
|---|---|---|---|
| `zaitxcode/opencut` | MIT; Android app; release 1.0.3 is documented | Multi-track timeline, OpenGL preview, MediaCodec/MediaMuxer export, filters/effects/keyframes, offline projects | **Primary Android implementation candidate; run CI and tests before adoption** |
| `Inexra/opencut-mobile` | MIT; Android MVP | Media3 preview/trim/export, captions, aspect presets; README explicitly lists no combined multi-clip export or multitrack waveform | Useful reference for Media3 and simple export UX; not the main foundation |
| `naveenneog/ActionCut` | No repository LICENSE file found in inspected root; rights to reuse code are therefore not established | Compose, clean architecture, Media3, Room, timeline editor, background export and tests | Architecture reference only until licensing is clarified |
| `bearcraft-studios/capcraft-android` | AGPL-3.0-or-later | Rust engine, Compose UI, broad editing feature set | Do not copy/integrate code into this project without a deliberate AGPL compliance/relicensing decision; ideas may inform architecture |
| `OpenCut-app/opencut-classic` | MIT, archived | Mature original web editor; Rust/WASM migration incomplete and README flags export/preview refactoring | Preserve as upstream history/reference; mobile adaptation could be a separate web-based path, not assumed native |

## Compatibility and risks to verify

1. The candidate `zaitxcode/opencut` currently uses application ID `com.zaitxcode.opencut`; a distributable derivative needs its own application ID, display name, launcher artwork, attribution and privacy review.
2. Its version catalog pins very recent Android Gradle Plugin/Kotlin/SDK versions (AGP 9.4.1, Kotlin 2.5.0-Beta1, compile/target SDK 37). CI must establish whether these versions resolve and build reliably.
3. The inspected exporter uses Android MediaCodec, EGL/OpenGL and MediaMuxer. Real-device testing is essential across different encoder implementations, memory sizes and media formats.
4. Its README documents feature claims, but those claims are not yet independently verified by this project. Unit tests and actual exported-file playback are required.
5. Preserve the source MIT licence and NOTICE/attribution. Keep a clear third-party notices file. Do not claim the independently developed Android candidate is the official upstream rewrite.

## CI evaluation

The workflow `.github/workflows/android-candidate-evaluation.yml` checks out the pinned candidate into a temporary CI workspace, runs its unit tests, assembles a debug APK, and uploads the APK as a clearly labelled evaluation artifact. It does not copy candidate source into the destination repository and does not change the original upstream repository.

## Recommended architecture if evaluation passes

- Keep `upstream/opencut` as the official OpenCut rewrite integration target (MIT).
- Bring the independently licensed Android editor implementation into a clearly attributed `android-app/` project after source checkout and full file/license audit.
- Adapt the mobile application identity and original OpenCut-inspired branding without implying endorsement by the upstream maintainers.
- Reuse only compatible, necessary components. Avoid combining the app with ActionCut code until its licence is clarified; avoid AGPL components unless the user deliberately accepts AGPL obligations.
- Build a shared project/timeline interchange model only after comparing schemas; do not merge incompatible project formats blindly.

## Verification state

Repository inspection only. No APK has yet been built or installed by this workspace. The CI workflow is the next verification gate. Passing a CI build does not by itself prove editing/export correctness on a physical Android device.
