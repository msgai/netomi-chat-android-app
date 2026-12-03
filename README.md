---
title: Netomi Mobile Chat SDK (Android)
summary: Sample Android app and integration docs for the Netomi chat SDK (com.netomi.chat:chat-widget-android).
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# NetomiSampleApplication

## Overview

The **Netomi Android Chat SDK** (`com.netomi.chat:chat-widget-android`) adds a managed AI chat experience to an
app: rich media, attachments and forms, live-agent handoff, FCM push notifications, dashboard or in-code UI
styling, optional JWT-authenticated sessions, voice output (TTS) and optional voice input (Speech-to-Text add-on).

This repository is a working example app (`:app`, package `com.netomi.sampleapplication`, SDK version `4.0.1`)
plus the SDK integration documentation. The SDK source is not in this repo.

## Architecture

Single Gradle module `:app` (no `<module>/README.md` files) that calls the public `NCWChatSdk` API from a
splash → home → chat flow, plus an FCM service for push. See [Architecture](docs/architecture.md).

Deep dives (also indexed in [Integration guide](docs/integration.md)):
[Installation](docs/installation.md) · [Usage](docs/usage.md) · [UI Theming](docs/ui-theming.md) ·
[Push Notifications](docs/push-notifications.md) · [Events & Authentication](docs/events-and-auth.md) ·
[Migration Guide](docs/migration.md)

## Getting started

```kotlin
implementation("com.netomi.chat:chat-widget-android:4.0.1")      // app/build.gradle.kts (+ core library desugaring)
NCWChatSdk.initialize(context = this, newBotRefId = "YOUR_BOT_REF_ID", environment = NCWEnvironment.us) // once
NCWChatSdk.launch(context = this)                                // on chat button tap
```

Requires Android Studio 2022.2+, `minSdk` 26, Gradle 8.6, JDK 17. To run the sample, set `bot_ref_id` in
`app/src/main/res/values/strings.xml`. See [Getting started](docs/getting-started.md).

## Configuration

Bot ID, environment, Gradle/SDK versions and SDK runtime options (initial menu, custom parameters, API headers,
logging): see [Configuration](docs/configuration.md).

## Security and access

Play Store Data safety, JWT handling and keeping secrets/PII out of the SDK: see [Security and access](docs/security.md).

## Operations and troubleshooting

Debugging steps, common issues and FAQ: see [Operations and troubleshooting](docs/runbook.md).

## Integration guide

See [Integration guide](docs/integration.md). The deprecated coordinate `com.netomi.chat:-android` must be
replaced by `com.netomi.chat:chat-widget-android`; upgrade notes are in the [Migration Guide](docs/migration.md).

## Deployment and release

See [Deployment and release](docs/deployment.md).

## Testing

See [Testing](docs/testing.md).

## Contributing

See [Contributing](docs/contributing.md).

## Owner and getting help

- Owner: Netomi Mobile SDK Team
- Status: active
- Help: Netomi support at [support@netomi.com](mailto:support@netomi.com) or the [Netomi website](https://www.netomi.com).

© 2026 Netomi. All rights reserved. The SDK may include its own license terms; see Netomi's official documentation.
