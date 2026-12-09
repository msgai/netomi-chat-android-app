---
title: Netomi Mobile Chat SDK (Android)
summary: Sample Android app and integration docs for the Netomi chat SDK (com.netomi.chat:chat-widget-android).
owner: Netomi
status: active
type: library
lastReviewed: 2026-12-03
---

# NetomiSampleApplication

## Overview

The **Netomi Android Chat SDK** adds a fully managed AI chat experience to your
app. It supports:

- 💬 Rich media responses, file attachments, and forms
- 🧑‍💼 Live agent handoff
- 🔔 Push notifications (Firebase Cloud Messaging)
- 🎨 Flexible UI styling (via the Netomi Dashboard or in code)
- 🔐 Optional JWT-authenticated sessions
- 🎙️ Voice output (TTS), with optional voice input (Speech-to-Text add-on module)

This repository is a working example app (`:app`, package `com.netomi.sampleapplication`, SDK version `4.1.0`) plus the SDK integration documentation. The SDK source is not in this repo.

## Architecture

Single Gradle module `:app` (no `<module>/README.md` files) that calls the public `NCWChatSdk` API from a splash → home → chat flow, plus an FCM service for push. See [Architecture](docs/architecture.md).

### Documentation (deep dives, also indexed in the [Integration guide](docs/integration.md))

### 📦 [Installation](docs/installation.md)

Prerequisites, Gradle / Maven Central setup, and the dependencies managed by the SDK.
**Read this when** you are adding the SDK to a project for the first time.

### 🚀 [Usage](docs/usage.md)

Initialize, launch, hide, resume, and reset the chat.
**Read this when** you need the core chat lifecycle.

### 🎨 [UI Theming](docs/ui-theming.md)

Customize colors, headers, footers, message bubbles, and other visual styling in code.
**Read this when** the Netomi Dashboard styling is not enough.

### 🔔 [Push Notifications](docs/push-notifications.md)

Register a device push token and handle token refresh.
**Read this when** chat replies should arrive as push notifications.

### 🔐 [Events & Authentication](docs/events-and-auth.md)

Use JWT auth, receive SDK events, send events back, and handle reauthorization.
**Read this when** your bot uses authenticated sessions or you need event callbacks.

### ⚙️ [Configuration](docs/configuration.md)

Initial menus, custom parameters, custom API headers, and logging.
**Read this when** you need finer control beyond the basic flow.

### 🔐 [Security and access](docs/security.md)

Play Store Data safety and guidance for keeping secrets and PII out of the SDK.
**Read this when** you are preparing a Play Store submission or a privacy review.

### 🛠️ [Operations and troubleshooting](docs/runbook.md)

Common issues, debugging guidance, and frequently asked questions.
**Read this when** something isn't working or you want a quick answer.

### 🔄 [Migration Guide](docs/migration.md)

Breaking changes between major versions and how to update your code.
**Read this when** you are upgrading to a new major version, or your build fails after upgrading.

## Getting started

The three steps below get a basic chat running. See [Installation](docs/installation.md) and [Usage](docs/usage.md) for full details and options.

### 1. Install

Ensure `mavenCentral()` is in your Gradle repositories, then add the dependency
(version `4.1.0`) in your app module's `build.gradle(.kts)`:

```kotlin
dependencies {
    implementation("com.netomi.chat:chat-widget-android:4.1.0")
}
```

> ⚠️ The old coordinate `com.netomi.chat:-android` is **deprecated**. Use
> `com.netomi.chat:chat-widget-android` instead. See [Installation](docs/installation.md).

### 2. Initialize (once, at app launch)

```kotlin
NCWChatSdk.initialize(
    context = this,
    newBotRefId = "YOUR_BOT_REF_ID",
    environment = NCWEnvironment.us
)
```

### 3. Launch the chat

```kotlin
NCWChatSdk.launch(context = this)
```

For prefilled queries, custom animations, error handling, hiding/resuming, and more, continue to the [Usage](docs/usage.md) guide.

### Prerequisites (at a glance)

- Android Studio 2022.2 or newer
- `minSdkVersion` 26 or higher
- Gradle 8.6 or higher
- Kotlin (the SDK is written in Kotlin)
- Your Netomi bot credentials (`botRefId`, `environment`)

Full details, including managed dependency versions, are in [Installation](docs/installation.md).

### Example app

This repository is a working example app that demonstrates SDK integration.

1. Open the project in Android Studio.
2. Replace `YOUR_BOT_REF_ID` and `environment` with your own values.
3. Build & run on an emulator or device (API 26+).

More: [Getting started](docs/getting-started.md).

## Configuration

Bot ID, environment, Gradle/SDK versions and SDK runtime options (initial menu, custom parameters, API headers, logging): see [Configuration](docs/configuration.md).

## Security and access

Play Store Data safety, JWT handling and keeping secrets/PII out of the SDK: see [Security and access](docs/security.md).

## Operations and troubleshooting

Debugging steps, common issues and FAQ: see [Operations and troubleshooting](docs/runbook.md).

## Integration guide

See [Integration guide](docs/integration.md). The deprecated coordinate `com.netomi.chat:-android` must be replaced by `com.netomi.chat:chat-widget-android`; upgrade notes are in the [Migration Guide](docs/migration.md).

## Deployment and release

See [Deployment and release](docs/deployment.md).

## Testing

See [Testing](docs/testing.md).

## Contributing

See [Contributing](docs/contributing.md).

## Owner and getting help

- Owner: Netomi
- Status: active
- Help: [Netomi Website](https://www.netomi.com) or [support@netomi.com](mailto:support@netomi.com).

## 📄 License

```text
© 2026 Netomi. All rights reserved.
The Netomi Mobile Chat SDK may include its own license terms.
Refer to Netomi's official documentation for legal details.
```
