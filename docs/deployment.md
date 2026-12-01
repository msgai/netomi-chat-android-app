---
title: Deployment and release
summary: How the sample app is built and what is (and is not) defined for releasing it.
owner: Netomi Mobile SDK team
status: active
type: library
lastReviewed: 2026-02-01
---

# Deployment and release

## Build

- Debug APK: `./gradlew :app:assembleDebug` (install with `./gradlew :app:installDebug`).
- Release: `./gradlew :app:assembleRelease`. The `release` build type in `app/build.gradle.kts` has `isMinifyEnabled = false` and references `app/proguard-rules.pro`; no signing config is defined in the repo (keystores are git-ignored in `.gitignore`).
- App version is `versionCode = 1` / `versionName = "1.0"`.

## Release process

No CI/CD pipeline, store-publishing configuration or release scripts exist in this repo. The sample app is built and run locally.

## The SDK itself

The SDK is published separately to Maven Central as `com.netomi.chat:chat-widget-android` and is only consumed here (version pinned in `app/build.gradle.kts`). To move the sample to a new SDK release, change that version and review the [Migration Guide](migration.md).
