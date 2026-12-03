---
title: Integration guide
summary: Index of the guides for integrating the Netomi chat SDK into an Android app.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Integration guide

The SDK is `com.netomi.chat:chat-widget-android` (Maven Central; version `4.0.1` in this repo). The sample app
in `app/` shows the minimal flow (`HomeFragment`). Follow the pages in order:

1. [Installation](installation.md) – prerequisites, dependency, core library desugaring, optional analytics and voice-input artifacts.
2. [Usage](usage.md) – `initialize`, `launch`, `launchWithQuery`, hide/resume/destroy, `clearChatSession`, error codes.
3. [UI Theming](ui-theming.md) – code-level styling and light/dark overrides.
4. [Push Notifications](push-notifications.md) – hand the FCM token to the SDK with `setPushToken(...)`.
5. [Events & Authentication](events-and-auth.md) – JWT sessions, SDK events, `sendEventToSdk`.
6. [Configuration](configuration.md) – initial menu, custom parameters, API headers, logging.
7. [Security and access](security.md) – Play Store Data safety and secrets guidance.
8. [Migration Guide](migration.md) – breaking changes between major versions.

Problems: [Operations and troubleshooting](runbook.md).
