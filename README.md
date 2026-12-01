---
title: NetomiSampleApplication
summary: Android sample app and integration docs for the Netomi Chat SDK (com.netomi.chat:chat-widget-android).
owner: Netomi Mobile SDK team
status: active
type: library
lastReviewed: 2026-02-01
---

# NetomiSampleApplication

## Overview

Example Android app (Kotlin, single `:app` module) that demonstrates integrating the **Netomi Android Chat SDK** (`com.netomi.chat:chat-widget-android:4.0.1`), plus the SDK's integration documentation. The SDK adds a managed AI chat experience to an app:

- Rich media responses, file attachments and forms
- Live agent handoff
- Push notifications (Firebase Cloud Messaging)
- UI styling via the Netomi Dashboard or in code
- Optional JWT-authenticated sessions
- Voice output (TTS), with optional voice input (Speech-to-Text add-on module)

## Architecture

Single Gradle module `:app` (no separate module README); splash → home screen → SDK chat UI, plus an FCM notification service. See [Architecture](docs/architecture.md).

## Getting started

1. Open the repo in Android Studio (JDK 17, device/emulator API 26+).
2. Set `bot_ref_id` in `app/src/main/res/values/strings.xml` (environment is `NCWEnvironment.us` in `HomeFragment`).
3. Ensure `app/google-services.json` matches your Firebase project.
4. Run `./gradlew :app:installDebug`, then tap the chat button.

More in [Getting started](docs/getting-started.md).

## Configuration

See [Configuration](docs/configuration.md).

## Security and access

See [Security and access](docs/security.md).

## Operations and troubleshooting

See the [Runbook](docs/runbook.md).

## Integration guide

To add the SDK to your own app, start with [Integration guide](docs/integration.md) (dependency, desugaring, optional modules). Per-feature guides:

- [Usage](docs/usage.md) — initialize, launch, hide, resume, reset
- [UI Theming](docs/ui-theming.md)
- [Push Notifications](docs/push-notifications.md)
- [Events & Authentication](docs/events-and-auth.md)
- [Advanced](docs/advanced.md) — initial menu, custom parameters, API headers, logging
- [Migration Guide](docs/migration.md)

## Deployment and release

See [Deployment and release](docs/deployment.md).

## Testing

See [Testing](docs/testing.md).

## Contributing

See [Contributing](docs/contributing.md).

## Owner and getting help

- Owner: Netomi Mobile SDK team
- Status: active
- Help: [support@netomi.com](mailto:support@netomi.com) · [netomi.com](https://www.netomi.com)
- License: © 2026 Netomi. All rights reserved; the SDK may include its own license terms.
