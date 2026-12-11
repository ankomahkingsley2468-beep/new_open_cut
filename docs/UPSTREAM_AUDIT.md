# Upstream audit — 2026-12-11

## Scope and access

- Upstream: https://github.com/OpenCut-app/OpenCut
- Upstream default branch: `main`
- Destination: https://github.com/ankomahkingsley2468-beep/new_open_cut
- Destination default branch: `main`
- Working branch: `integration/android-port`
- Upstream repository is public and read-only to this account; destination repository is writable.
- The upstream README identifies the project as a ground-up rewrite and explicitly says it is not ready to replace OpenCut Classic.

## Verified upstream facts

1. Root `README.md` says the rewrite is in progress, with an Editor API, plugin architecture, shared desktop/mobile/browser Rust core, MCP server, headless mode, and scripting tab listed as planned work.
2. The same README directs users to `opencut-app/opencut-classic` for a usable editor today.
3. `apps/desktop/README.md` warns: “Very early. Right now this is just a window that opens.”
4. `apps/desktop/Cargo.toml` defines a GPUI desktop binary, not an Android app.
5. Root `Cargo.toml` workspace currently lists only `apps/desktop`.
6. The checked `apps/web/package.json` describes a Vite/React web app. Its package scripts include build/test/deploy, but this does not establish a native Android media editor.
7. No Android application module was found in the inspected paths. A complete Android APK cannot honestly be claimed from the current rewrite as-is.

## Important consequence

A direct “compile upstream to APK” approach is not viable based on the inspected code. The current Rust desktop application is explicitly a window-only early prototype, and the root Rust workspace does not include an Android target/app. Packaging the web app in a WebView would not satisfy the approved requirement for a genuine Android editor with functional timeline editing and media rendering.

## Implementation decision

Preserve the upstream rewrite and licence, then build an Android application architecture that integrates with reusable upstream components only where those components actually exist and are suitable. In parallel, evaluate OpenCut Classic as a reference for mature editing workflows; do not silently replace the requested upstream source or copy code without retaining its licence notices.

## Verification limits

This audit used the GitHub repository API to inspect the README, desktop README, Cargo manifests, web package manifest, and Moon task configuration. A full source clone and local build were not possible in this execution environment because outbound DNS/network access to github.com is unavailable. Therefore no source-wide scan, Android build, emulator test, or video-export test has been performed yet.

## Next gate

Obtain a complete source checkout in a network-enabled build environment, inspect all packages and licence notices, then define the Android architecture against the real code. Do not publish a release APK until actual import/edit/render/export tests pass.
