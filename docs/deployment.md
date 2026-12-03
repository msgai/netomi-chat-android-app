---
title: Deployment and release
summary: How the sample app is built and how SDK versions are consumed.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Deployment and release

- **Build:** `./gradlew :app:assembleDebug` / `:app:assembleRelease` (Gradle wrapper 8.6, AGP 8.4.1).
- **App version:** `versionCode = 1`, `versionName = "1.0"` in `app/build.gradle.kts`; `applicationId` is `com.netomi.sampleapplication`.
- **Release build type:** `isMinifyEnabled = false`; ProGuard file `app/proguard-rules.pro` contains only template comments. No signing config is defined; `*.jks`/`*.keystore` are git-ignored and `app/release/*` is ignored.
- **SDK version:** pinned in `app/build.gradle.kts` (`com.netomi.chat:chat-widget-android:4.0.1`). To upgrade, change the version, read the [Migration Guide](migration.md), then build and run.
- **Firebase:** the Google Services plugin needs `app/google-services.json` at build time.
- The repo contains no CI/CD pipeline or publishing configuration. There is no `docs/changelog/` folder.
