---
title: Security and access
summary: Play Store data safety, JWT sessions, and keeping secrets and PII out of the chat SDK.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Security and access

## Play Store Data safety

You must declare the data **your app** collects, including user attributes passed to the SDK.

- The SDK talks to Netomi services to deliver chat and, when enabled, diagnostics/analytics.
- **Custom parameters** and **custom API headers** may be transmitted off-device; account for them in the declaration and your privacy policy.

## Authentication and sessions

- Authenticated bots identify users with a **JWT** supplied at launch and on reauthorization. See [Events & Authentication](events-and-auth.md).
- Generate JWTs server-side, scope them to the user, and refresh through the reauthorization flow. Do not embed long-lived tokens in the app.
- Call `clearChatSession(context)` on logout or account switch.

## Keep secrets out of the SDK

- `setCustomParameter(...)` / `sendCustomParameter(...)` are metadata, not credentials. No passwords, tokens or secrets.
- `updateApiHeaderConfiguration(...)` headers go with every SDK API call. Prefer short-lived, scoped values.
- Avoid PII unless your privacy policy and bot configuration call for it.

## Sample app specifics

- `app/google-services.json` carries Firebase project config and is committed; do not paste its values into docs or tickets.
- `AndroidManifest.xml` sets `allowBackup="false"` and declares only `POST_NOTIFICATIONS`.
- Release builds have `isMinifyEnabled = false`; `app/proguard-rules.pro` holds only template comments.

## Pre-submission checklist

- [ ] Data safety form covers data your app collects, including attributes passed to the SDK.
- [ ] JWTs are generated server-side and refreshed via reauthorization.
- [ ] No secrets in custom parameters or headers.
- [ ] SDK logging is `NetomiSDKLogLevel.NONE` in production ([Configuration](configuration.md#logging)).

Problems: [Operations and troubleshooting](runbook.md).
