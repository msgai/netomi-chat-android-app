---
title: Configuration
summary: Where the sample app and the Netomi Chat SDK are configured - bot ID, environment, Firebase and Gradle settings.
owner: Netomi Mobile SDK team
status: active
type: library
lastReviewed: 2026-02-01
---

# Configuration

## Sample app

| Setting | Where | Notes |
| --- | --- | --- |
| Bot reference ID | `bot_ref_id` in `app/src/main/res/values/strings.xml` | Ships with placeholder text; replace with your own `botRefId`. Read in `HomeFragment`. |
| Environment | `NCWEnvironment.us` in `HomeFragment.onViewCreated` | Hardcoded. The `app_environment` string exists in `strings.xml` but is not read by the code. |
| Firebase / FCM | `app/google-services.json` + Google Services plugin | Must match `applicationId` `com.netomi.sampleapplication`. Do not paste its contents into docs. |
| Notification permission | `POST_NOTIFICATIONS` in `app/src/main/AndroidManifest.xml` | Requested at runtime in `HomeActivity`. |
| Push channel | `PUSH_NOTIFICATION_CHANNEL` in `NotificationService` | Push payload keys read: `title`, `body`, `botRefId`, `env`. |
| SDK version | `implementation("com.netomi.chat:chat-widget-android:4.0.1")` in `app/build.gradle.kts` | |
| Android/Gradle | `app/build.gradle.kts`, `gradle/libs.versions.toml`, `gradle.properties` | `minSdk` 26, `compileSdk` 35, `targetSdk` 34, JVM 1.8 target, `org.gradle.jvmargs=-Xmx2048m`, AndroidX enabled. |

No environment variables or runtime config files are used.

## SDK options

SDK initialization parameters (`newBotRefId`, `environment`, `isDynamicEnv`, `errorHandler`), launch options, theming, custom parameters/headers and logging are documented in the SDK guides:

- [Usage](usage.md) — `initialize`, `launch`, environments (`us`, `sg`, `eu`, `qa`, `qaint`, `dev`)
- [UI Theming](ui-theming.md)
- [Advanced](advanced.md) — initial menu, custom parameters, API headers, logging
- [Push Notifications](push-notifications.md)
