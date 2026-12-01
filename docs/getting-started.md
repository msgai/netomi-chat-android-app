---
title: Getting started
summary: Build and run the sample app, and the three-step SDK quick start.
owner: Netomi Mobile SDK team
status: active
type: library
lastReviewed: 2026-02-01
---

# Getting started

## Run the sample app

Prerequisites: Android Studio 2022.2+, JDK 17, an emulator or device on API 26+, and your Netomi bot credentials (`botRefId`, environment).

1. Open the repo root in Android Studio (Gradle project `NetomiSampleApplication`, single module `:app`).
2. Set your bot reference ID in `app/src/main/res/values/strings.xml` (`bot_ref_id`). The environment is currently hardcoded as `NCWEnvironment.us` in `app/src/main/java/com/netomi/sampleapplication/ui/fragment/HomeFragment.kt`; change it there if your bot is elsewhere.
3. Make sure `app/google-services.json` matches your Firebase project (needed by the Google Services plugin, even if you don't use push). See [Configuration](configuration.md).
4. Run the `app` configuration, or from a terminal: `./gradlew :app:installDebug`.
5. The app shows a 2-second splash (`SplashActivity`), then `HomeActivity` / `HomeFragment`. Tap the chat button to launch the chat.

## Add the SDK to your own app

```kotlin
// build.gradle(.kts): implementation("com.netomi.chat:chat-widget-android:4.0.1")
// Application / first screen, once:
NCWChatSdk.initialize(context = this, newBotRefId = "YOUR_BOT_REF_ID", environment = NCWEnvironment.us)
// When the user taps your chat button:
NCWChatSdk.launch(context = this)
```

Core library desugaring must also be enabled; full setup is in the [Integration guide](integration.md), lifecycle details in [Usage](usage.md).

## Next

- How the sample is laid out: [Architecture](architecture.md)
- Running tests: [Testing](testing.md)
