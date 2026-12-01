---
title: Architecture
summary: Structure of the sample Android app that demonstrates the Netomi Chat SDK, and how it relies on the SDK.
owner: Netomi Mobile SDK team
status: active
type: library
lastReviewed: 2026-02-01
---

# Architecture

This repo is a single-module Gradle project (`settings.gradle.kts`: `rootProject.name = "NetomiSampleApplication"`, `include(":app")`). The `:app` module is a sample Android application that integrates the closed-source Netomi Chat SDK, pulled from Maven Central as `com.netomi.chat:chat-widget-android:4.0.1` (`app/build.gradle.kts`). The SDK itself is not in this repo. There is no per-module README because there is only one module.

## Components (`app/src/main/java/com/netomi/sampleapplication/`)

| Path | Role |
| --- | --- |
| `SampleApplication.kt` | `Application` class (set in the manifest). Registers `AppLifecycleObserver` on `ProcessLifecycleOwner` and exposes it statically. |
| `utils/AppLifecycleObserver.kt` | Tracks whether the app is in the foreground (`isAppInForeground`). |
| `ui/activity/SplashActivity.kt` | Launcher activity; opens `HomeActivity` after 2 seconds. |
| `ui/activity/HomeActivity.kt` | Hosts `HomeFragment`; requests `POST_NOTIFICATIONS`; fetches the FCM token (result is only logged on failure). |
| `ui/fragment/HomeFragment.kt` | Calls `NCWChatSdk.initialize(...)` with `R.string.bot_ref_id` and `NCWEnvironment.us`; launches chat via `NCWChatSdk.launch(...)` with a 2-second double-click guard. Also holds example (unused) helpers for custom parameters, push token, API headers and theme overrides — copy-paste references for the [feature guides](integration.md). |
| `NotificationService.kt` | `FirebaseMessagingService`. On a data message (`title`, `body`, `botRefId`, `env`) it shows a notification (channel `PUSH_NOTIFICATION_CHANNEL`) only when the app is in the background; tapping opens `HomeActivity`. It does not call `NCWChatSdk.setPushToken`. |
| `utils/AppSharedPreferences.kt`, `constant/`, `utils/customView/DialogUtils.kt` | Local helpers and constants. |

## Flow

1. `SplashActivity` → `HomeActivity` → `HomeFragment`.
2. `HomeFragment.onViewCreated` initializes the SDK; button tap calls `launch`, which opens the SDK's own chat UI. All chat UI, networking (REST and MQTT) and session handling live inside the SDK.
3. Push: FCM → `NotificationService.onMessageReceived` → system notification → `HomeActivity`.

## Build setup

Android Gradle Plugin 8.4.1, Kotlin 1.9.23 (`gradle/libs.versions.toml`); `compileSdk` 35, `minSdk` 26, `targetSdk` 34; View Binding enabled; core library desugaring enabled (required by the SDK); Firebase BoM 33.8.0 and the Google Services plugin 4.4.2 (root `build.gradle.kts`).

## Further reading

SDK API guides are indexed in the [Integration guide](integration.md). Configuration is in [Configuration](configuration.md).
