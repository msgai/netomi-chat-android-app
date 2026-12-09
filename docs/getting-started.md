---
title: Getting started
summary: Build and run the Netomi sample app, or add the chat SDK to your own app in three steps.
owner: Netomi
status: active
type: library
lastReviewed: 2026-12-03
---

# Getting started

## Prerequisites

| Requirement | Value (from the build files) |
| --- | --- |
| Android Studio | 2022.2 (Flamingo) or newer |
| Gradle | 8.6 (`gradle/wrapper/gradle-wrapper.properties`) |
| JDK | 17 |
| `minSdk` / `targetSdk` / `compileSdk` | 26 / 34 / 35 (`app/build.gradle.kts`) |
| Netomi bot credentials | `botRefId` and an environment (`NCWEnvironment`) |
| Firebase config | `app/google-services.json` (used by the Google Services plugin) |

## Run the sample app

1. Open the repository root in Android Studio and let Gradle sync (module `:app`).
2. Set your bot reference ID in `app/src/main/res/values/strings.xml` (`bot_ref_id`).
3. If your bot is not in the US environment, change `NCWEnvironment.us` in `HomeFragment.onViewCreated`
   (`app/src/main/java/com/netomi/sampleapplication/ui/fragment/HomeFragment.kt`).
4. Run the `app` configuration on an emulator or device (API 26+), or `./gradlew :app:installDebug`.
5. Wait for the splash screen, then tap the chat button to call `NCWChatSdk.launch(...)`.

Details on each setting: [Configuration](configuration.md).

## Add the SDK to your own app

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.netomi.chat:chat-widget-android:4.1.0")
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.3")
}
// also: compileOptions { isCoreLibraryDesugaringEnabled = true }

// once, at app start
NCWChatSdk.initialize(context = this, newBotRefId = "YOUR_BOT_REF_ID", environment = NCWEnvironment.us)
// when the user taps your chat button
NCWChatSdk.launch(context = this)
```

Full steps: [Installation](installation.md), then [Usage](usage.md).

> ⚠️ The old coordinate `com.netomi.chat:-android` is **deprecated**. Use `com.netomi.chat:chat-widget-android` instead. See [Installation](installation.md).

For prefilled queries, custom animations, error handling, hiding/resuming, and more, continue to the [Usage](usage.md) guide. Managed dependency versions and the full prerequisites are in [Installation](installation.md). Kotlin is required (the SDK is written in Kotlin).
