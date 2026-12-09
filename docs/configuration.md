---
title: Configuration
summary: Build, sample-app and SDK runtime configuration (bot ID, environment, headers, parameters, logging).
owner: Netomi
status: active
type: library
lastReviewed: 2026-12-03
---

# Configuration

## Sample app settings

| Setting | Where | Notes |
| --- | --- | --- |
| `bot_ref_id` | `app/src/main/res/values/strings.xml` | Placeholder text by default; replace with your bot reference ID. Passed to `NCWChatSdk.initialize` in `HomeFragment`. |
| Environment | `HomeFragment.onViewCreated` | Hardcoded `NCWEnvironment.us`. Other values: `sg`, `eu`, `qa`, `qaint`, `dev`. |
| `app/google-services.json` | `app/` | Firebase project config for the Google Services plugin (`com.google.gms.google-services` 4.4.2). Never copy its values into docs. |
| SDK version | `app/build.gradle.kts` | `com.netomi.chat:chat-widget-android:4.1.0`. |
| Android versions | `app/build.gradle.kts` | `minSdk` 26, `targetSdk` 34, `compileSdk` 35, Java/Kotlin target 1.8, core library desugaring on (`desugar_jdk_libs` 2.1.3). |
| Version catalog | `gradle/libs.versions.toml` | AGP 8.4.1, Kotlin 1.9.23, AndroidX, Material, Firebase Messaging. |
| `gradle.properties` | repo root | `org.gradle.jvmargs=-Xmx2048m`, AndroidX enabled, non-transitive R classes. |
| Repositories | `settings.gradle.kts` | `google()` and `mavenCentral()`; `FAIL_ON_PROJECT_REPOS`. |

## SDK initialization options

`NCWChatSdk.initialize(context, newBotRefId, environment, isDynamicEnv, errorHandler)` – see
[Usage](usage.md#initialize-sdk) for parameters, error codes and `isInitialized(...)`.

## SDK runtime options

> 💡 The sections below are **independent and optional**; call each **before** launching the chat. Looking for **push notifications**? See **[Push Notifications](push-notifications.md)**.

## 🧩 Configure Initial Menu

Use `setInitialMenu(...)` when your app needs to override the server-configured initial menu at runtime. Call it **before** launching the chat.

```kotlin
val initialMenu = NCWInitialMenuConfiguration(
    header = "How can we help you?",
    menuItems = listOf(
        NCWInitialMenuItem(name = "track_order", label = "Track Order"),
        NCWInitialMenuItem(name = "refund_order", label = "Refund Order")
    )
)

NCWChatSdk.setInitialMenu(initialMenu)
NCWChatSdk.launch(context = this)
```

- `header`: Text displayed above the initial menu items.
- `menuItems`: Menu items shown in the chat. Each item requires:
  - `name`: Unique identifier or event name associated with the menu item.
  - `label`: User-visible text displayed for the menu item.
- The override is applied during chat launch. It does not update an already visible chat session.
- Pass `null` or call `clearInitialMenu()` to remove the override and fall back to the server configuration.

```kotlin
NCWChatSdk.clearInitialMenu()
// or
NCWChatSdk.setInitialMenu(null)
```

---

## 🧩 Send Custom Parameters

Use custom parameters to personalize the chat experience or pass session-specific metadata to the AI backend.

### 🔹 Send a single key-value parameter

```kotlin
// Example: Indicate that the current user is a premium member
NCWChatSdk.sendCustomParameter(name = "user_role", value = "premium_user")
```

### 🔹 Set multiple custom parameters at once

```kotlin
// Example: Pass user profile info during initialization
val userParams = mutableMapOf(
    "user_id" to "12345",            // Unique user identifier
    "user_name" to "John Doe",       // Full name of the user
    "membership_level" to "gold",    // Membership tier (e.g., gold, silver)
    "app_version" to "7.2.0"         // App version for targeting or debugging
)

NCWChatSdk.setCustomParameter(userParams)
```

---

## 🧾 Pass Custom API Headers (Optional)

Send custom HTTP headers with each SDK API request. This is useful for authentication tokens, versioning, experiment targeting, or localization context.

```kotlin
val customHeaders = mapOf(
    "X-App-Version" to "7.2.0",                   // Current app version
    "X-Device-ID" to "device-98765",              // Unique device identifier
    "X-Platform" to "android",                    // OS platform info
    "X-User-Type" to "beta_tester",               // User group/segment
    "X-Experiment-Variant" to "A",                // A/B test group
    "X-Locale" to Locale.getDefault().toString()  // e.g., "en_US"
)

NCWChatSdk.updateApiHeaderConfiguration(customHeaders)
```

> ⚠️ These headers are automatically sent with each SDK API call.
> Do not include sensitive data such as passwords or secrets.

---

## 🔍 Enable Logging

You can set the log level at any time during app runtime. Keep logging off (`NONE`) in production. `setupLogging(...)` only takes effect in debug builds.

```kotlin
if (BuildConfig.DEBUG) {
    NCWChatSdk.setupLogging(level = NetomiSDKLogLevel.INFO)
}
```

### 📚 Available Log Levels

| Level | Description |
| --- | --- |
| `NetomiSDKLogLevel.NONE` | No logs will be printed (recommended for production). |
| `NetomiSDKLogLevel.ERROR` | Prints only SDK-related public error logs. |
| `NetomiSDKLogLevel.INFO` | Prints public informational and error logs. |

> **Default:** `NetomiSDKLogLevel.NONE`

---

### ➡️ Related

- Core launch & lifecycle → **[Usage](usage.md)**
- Push notification setup → **[Push Notifications](push-notifications.md)**
- JWT auth and events → **[Events & Authentication](events-and-auth.md)**
- Consent, privacy, secrets → **[Security and access](security.md)**
- Something not working? → **[Operations and troubleshooting](runbook.md)**
