---
title: Configuration
summary: Build, sample-app and SDK runtime configuration (bot ID, environment, headers, parameters, logging).
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Configuration

## Sample app settings

| Setting | Where | Notes |
| --- | --- | --- |
| `bot_ref_id` | `app/src/main/res/values/strings.xml` | Placeholder text by default; replace with your bot reference ID. Passed to `NCWChatSdk.initialize` in `HomeFragment`. |
| Environment | `HomeFragment.onViewCreated` | Hardcoded `NCWEnvironment.us`. Other values: `sg`, `eu`, `qa`, `qaint`, `dev`. |
| `app/google-services.json` | `app/` | Firebase project config for the Google Services plugin (`com.google.gms.google-services` 4.4.2). Never copy its values into docs. |
| SDK version | `app/build.gradle.kts` | `com.netomi.chat:chat-widget-android:4.0.1`. |
| Android versions | `app/build.gradle.kts` | `minSdk` 26, `targetSdk` 34, `compileSdk` 35, Java/Kotlin target 1.8, core library desugaring on (`desugar_jdk_libs` 2.1.3). |
| Version catalog | `gradle/libs.versions.toml` | AGP 8.4.1, Kotlin 1.9.23, AndroidX, Material, Firebase Messaging. |
| `gradle.properties` | repo root | `org.gradle.jvmargs=-Xmx2048m`, AndroidX enabled, non-transitive R classes. |
| Repositories | `settings.gradle.kts` | `google()` and `mavenCentral()`; `FAIL_ON_PROJECT_REPOS`. |

## SDK initialization options

`NCWChatSdk.initialize(context, newBotRefId, environment, isDynamicEnv, errorHandler)` – see
[Usage](usage.md#initialize-sdk) for parameters, error codes and `isInitialized(...)`.

## SDK runtime options

Each is optional and independent; call before `launch(...)`.

### Initial menu

Override the server-configured initial menu:

```kotlin
NCWChatSdk.setInitialMenu(
    NCWInitialMenuConfiguration(
        header = "How can we help you?",
        menuItems = listOf(
            NCWInitialMenuItem(name = "track_order", label = "Track Order"),
            NCWInitialMenuItem(name = "refund_order", label = "Refund Order")
        )
    )
)
NCWChatSdk.clearInitialMenu() // or setInitialMenu(null) – back to server configuration
```

Applied at launch; does not change an already visible chat.

### Custom parameters

```kotlin
NCWChatSdk.sendCustomParameter(name = "user_role", value = "premium_user")
NCWChatSdk.setCustomParameter(mutableMapOf("user_id" to "12345", "membership_level" to "gold"))
```

Metadata for the AI backend only; they do not authenticate the user. No secrets
([Security](security.md)).

### Custom API headers

```kotlin
NCWChatSdk.updateApiHeaderConfiguration(mapOf("X-App-Version" to "7.2.0", "X-Platform" to "android"))
```

Sent with every SDK API call. Do not include secrets.

### Logging

`NCWChatSdk.setupLogging(level = NetomiSDKLogLevel.INFO)` – only effective in debug builds. Default is
`NONE` (use in production).

| Level | Output |
| --- | --- |
| `NONE` | No logs. |
| `ERROR` | Public SDK error logs. |
| `INFO` | Public info and error logs. |

### UI theming

Dashboard styling first; code overrides are in [UI Theming](ui-theming.md).

### Push token

See [Push Notifications](push-notifications.md).
