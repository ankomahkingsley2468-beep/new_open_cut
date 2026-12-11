# OpenCut — Android port

This repository is the isolated Android-port and integration workspace for [OpenCut](https://github.com/OpenCut-app/OpenCut).

## Current status

The first upstream inspection found that the upstream rewrite is explicitly a work in progress. Its desktop application currently contains placeholder panels, and the repository does not yet provide an Android application module. A genuine Android editor therefore requires substantial implementation; a simple WebView wrapper is not considered completion.

## Working branch

Development is isolated on `integration/android-port`. The `main` branch has not been changed.

## Project records

- [Verified upstream audit](docs/UPSTREAM_AUDIT.md)
- [Android port plan and release gates](docs/ANDROID_PORT_PLAN.md)
- [OpenCut mobile SVG mark](brand/marks/opencut-mobile.svg)

## Completion standard

No release will be described as complete until Android build/install checks and real media import, timeline editing, project save/reopen, rendering, and playback of exported files have been verified. Tests that cannot be run will be explicitly reported.

## Android implementation research

- [Android editor candidate review](docs/REPOSITORY_CANDIDATE_REVIEW.md)
- [CI candidate evaluation workflow](.github/workflows/android-candidate-evaluation.yml)

The leading Android implementation candidate is evaluated in a separate CI checkout. It is not yet copied into this repository or represented as the official upstream OpenCut rewrite. See the review for licensing, feature, and test caveats.
