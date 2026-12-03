---
title: Architecture
summary: How the sample app is laid out and how it uses the Netomi chat SDK.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Architecture

This repo is a single-module Gradle project (`settings.gradle.kts` includes only `:app`, root project
`NetomiSampleApplication`). `:app` is an Android application (`com.netomi.sampleapplication`) that
consumes the closed-source SDK `com.netomi.chat:chat-widget-android:4.0.1` from Maven Central. All chat UI,
networking and session logic live in the SDK; the app only calls the public `NCWChatSdk` API.

## Components (`app/src/main/java/com/netomi/sampleapplication/`)

| Path | Role |
| --- | --- |
| `SampleApplication.kt` | `Application` class; registers `AppLifecycleObserver` on `ProcessLifecycleOwner`. |
| `ui/activity/SplashActivity.kt` | Launcher activity; opens `HomeActivity` after 2 s. |
| `ui/activity/HomeActivity.kt` | Requests `POST_NOTIFICATIONS`, fetches the FCM token, hosts `HomeFragment` in a drawer layout. |
| `ui/fragment/HomeFragment.kt` | Calls `NCWChatSdk.initialize(...)` and `NCWChatSdk.launch(...)`; also holds example helpers for `launchWithQuery`, custom parameters, API headers and UI-theming overrides (not wired to UI). |
| `NotificationService.kt` | `FirebaseMessagingService`; builds a local notification from FCM `data` (`title`, `body`, `botRefId`, `env`) only when the app is in the background, and opens `HomeActivity`. |
| `utils/AppLifecycleObserver.kt` | Tracks `isAppInForeground` via process lifecycle. |
| `utils/AppSharedPreferences.kt`, `constant/*`, `utils/customView/DialogUtils.kt` | Small helpers (SharedPreferences file `APP_SAMPLE`, regex constants, dialogs). |

Flow: `SplashActivity` → `HomeActivity` → `HomeFragment` (initialize SDK, button tap launches chat) →
SDK-owned chat UI. Push: FCM → `NotificationService` → tap → `HomeActivity`.

## SDK integration deep dives

- [Integration guide](integration.md) – index of the SDK integration docs.
- [Installation](installation.md), [Usage](usage.md), [UI Theming](ui-theming.md),
  [Push Notifications](push-notifications.md), [Events & Authentication](events-and-auth.md),
  [Migration Guide](migration.md).
