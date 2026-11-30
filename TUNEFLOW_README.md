# TuneFlow

TuneFlow is an Android-focused rebrand/fork of Spotube, retaining its plugin-powered music architecture.

- Display name: TuneFlow
- Application ID: `app.tuneflow.music`
- Version: `1.0.0`
- Launcher icon: custom TuneFlow sound-wave mark

## Build a debug APK
Requirements: JDK 21, Android SDK, and the native toolchain required by this upstream revision.

Linux/macOS: `./gradlew :composeApp:assembleStableDebug`

Windows: `.\gradlew.bat :composeApp:assembleStableDebug`

Expected output: `composeApp/build/outputs/apk/stable/debug/composeApp-stable-debug.apk`

## Upstream and license
Derived from https://github.com/team-spotube/spotube. The upstream project is licensed under AGPL-3.0-or-later; this fork retains its LICENSE and copyright notices. Distribution of modified binaries must comply with AGPL-3.0-or-later, including making corresponding source available.

This is a rebranded source package, not a verified or signed APK.
