---
title: Security and access
summary: Play Store data safety, JWT sessions, and keeping secrets and PII out of the chat SDK.
owner: Netomi
status: active
type: library
lastReviewed: 2026-12-07
---

# Security and access

[← Back to documentation index](../README.md)

> **What this guide covers:** how the SDK handles privacy, what it declares for the Play Store, and best practices for keeping sensitive data out of the SDK.
>
> **Read this when:** you are preparing a Play Store submission, completing a privacy review, or hardening your integration.

---

## 📄 Play Store Data safety

When you publish your app, Google Play requires a **Data safety** declaration. You are responsible for declaring any data **your app** collects, including any user attributes you pass to the SDK.

- The SDK communicates with Netomi services to deliver chat and (when enabled) diagnostics/analytics.
- Any **custom parameters** or **custom API headers** you pass may be transmitted off-device (see below) — account for them in your declaration.
- Keep your own privacy policy accurate for the data you forward to the SDK.

---

## 🔐 Authentication & sessions

- For bots configured for authenticated sessions, identity is established with a **JWT** you provide at launch and on reauthorization. See **[Events & Authentication](events-and-auth.md)**.
- Treat JWTs as short-lived credentials: generate them server-side, scope them to the user, and refresh them with `refreshToken` or the reauthorization flow rather than embedding long-lived tokens in the app.
- Use `clearChatSession(context)` when a user logs out or switches accounts so the next session starts clean. It ends any active conversation, dismisses the chat UI if visible, and clears the stored session state.

---

## 🧾 Keep secrets out of the SDK

Some APIs forward data to the AI backend or attach it to network requests. Send only what you need, and never send secrets.

- **Custom parameters** (`setCustomParameter(...)` / `sendCustomParameter(name, value)`) are metadata used to personalize the conversation. They are **not** credentials and do not authenticate the user. Do not put passwords, tokens, or secrets in them.
- **Custom API headers** (`updateApiHeaderConfiguration(...)`) are sent with each SDK API call. Avoid placing long-lived secrets here; prefer short-lived, scoped values.
- Avoid sending personally identifiable information (PII) unless your privacy policy and bot configuration call for it.

> ⚠️ Anything you pass through custom parameters or headers may be transmitted off-device. Apply the same data-minimization rules you use for your own APIs.

---

## Sample app specifics

- `app/google-services.json` carries Firebase project config and is committed; do not paste its values into docs or tickets.
- `AndroidManifest.xml` sets `allowBackup="false"` and declares only `POST_NOTIFICATIONS`.
- Release builds have `isMinifyEnabled = false`; `app/proguard-rules.pro` holds only template comments.

---

## ✅ Pre-submission checklist

- [ ] Confirm your Play **Data safety** form declares any data **your app** collects, including attributes you pass to the SDK.
- [ ] Generate JWTs server-side. Refresh them before they expire with `refreshToken` (see **[Refresh a JWT](events-and-auth.md#refresh-a-jwt)**), and answer `REAUTHORIZATION_REQUEST` through the reauthorization flow.
- [ ] Verify no secrets are passed via custom parameters or custom headers.
- [ ] Keep SDK logging at `NetomiSDKLogLevel.NONE` in production (see **[Configuration](configuration.md)**).

---

### ➡️ Related

- Runtime controls (headers, logging) → **[Configuration](configuration.md)**
- JWT auth and reauthorization → **[Events & Authentication](events-and-auth.md)**
- Something not working? → **[Operations and troubleshooting](runbook.md)**
