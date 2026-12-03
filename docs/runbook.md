---
title: Operations and troubleshooting
summary: Debugging steps, common integration issues and FAQ for the Netomi chat SDK.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Operations and troubleshooting

## Debugging guidance

1. **Enable logging (debug builds only)** – `NCWChatSdk.setupLogging(level = NetomiSDKLogLevel.INFO)`; levels in [Configuration](configuration.md#logging). Keep `NONE` in production.
2. **Observe SDK events** – set `NCWChatSdk.getEventUpdatesFromSDK` **before** `initialize(...)` and log the event JSON ([Events & Authentication](events-and-auth.md)).
3. **Inspect launch failures** – pass `callback = { error -> ... }` to `launch(...)`. It fires only when the chat cannot be shown and receives an `NCWErrorData` on the main thread ([Usage](usage.md)). Likewise pass an `errorHandler` to `initialize(...)`.

## Common issues

| Symptom | Likely cause | Resolution |
| --- | --- | --- |
| Chat won't launch / `callback` fires | SDK not initialized, bad `botRefId`, no network, or bot config not fetched | Inspect the `NCWErrorData` (`REQUIRED_BOT_REFERENCE_ID` / `INVALID_BOT_REFERENCE_ID` mean the ID is wrong). See [Usage](usage.md#optional-handle-initialization-errors). |
| `REQUIRED_BOT_REFERENCE_ID` from `launch(...)` | `launch`/`resumeChat` called before `initialize` | Call `initialize(...)` first. |
| `FRAGMENT_ACTIVITY_REQUIRED` | Terms/alerts enabled but context is not a `FragmentActivity` | Launch from a `FragmentActivity`. |
| Type mismatch in `launch(...)` callback after upgrade | `NCWLaunchCallback.onError` now receives `NCWErrorData`, not `String` | [Migration Guide](migration.md#launch-error-callback-now-receives-ncwerrordata). |
| No bot messages arrive | Real-time connection or session not established | Check connectivity; for authenticated bots check the JWT flow; watch events and `INFO` logs. |
| Reauthorization keeps repeating | Missing/expired JWT on `REAUTHORIZATION_SUCCESS` | Send a fresh JWT via `sendEventToSdk(...)` ([Events & Authentication](events-and-auth.md)). |
| `error` event with `event_sub_type` `missing_jwt` | `jwtToken` was null/blank | Pass a non-blank JWT ([details](events-and-auth.md#reauthorization-success)). |
| `sendEventToSdk(...)` throws | Missing/reserved custom event name, or non-JSON `data` | [Errors thrown by `sendEventToSdk`](events-and-auth.md#errors-thrown-by-sendeventtosdk). |
| `error` event with `invalid_payload` | `data` contains `NaN`/`Infinity` | Send finite numbers ([Parameters](events-and-auth.md#parameters)). |
| UI theming not applied | `update*Configuration(...)` called after `launch()` | Apply overrides **before** `launch()` ([UI Theming](ui-theming.md)). |
| `AUTO` theme always light or always dark | App forces `MODE_NIGHT_YES`/`MODE_NIGHT_NO` | Use `MODE_NIGHT_FOLLOW_SYSTEM`, or an explicit LIGHT/DARK mode ([UI Theming](ui-theming.md#auto-requires-your-app-to-support-both-appearances)). |
| Push notifications never arrive | Token not given to SDK, stale token, or bot not configured for push | Call `setPushToken(...)` after `initialize(...)` and on every refresh; on Android 13+ grant `POST_NOTIFICATIONS` ([Push Notifications](push-notifications.md)). |
| Duplicate classes / dependency conflict | A managed dependency (AWS IoT, Lottie, Mixpanel, Microsoft Speech) added manually | Remove it; it resolves transitively or via the optional artifacts ([Installation](installation.md)). |
| `Dependency not found` on sync | `mavenCentral()` missing or wrong coordinate | Add `mavenCentral()`; use `com.netomi.chat:chat-widget-android:<version>` (not deprecated `:-android`). |
| AAR metadata error "requires core library desugaring" | Desugaring not enabled | Set `isCoreLibraryDesugaringEnabled = true` and add `coreLibraryDesugaring(...)` ([Installation](installation.md)). |
| `RELRO ... not 16 KB aligned` warning | Non-aligned native lib elsewhere in your app | The SDK's libs are aligned; check other native dependencies. |

## FAQ

- **Do I call `initialize(...)` more than once?** No. Duplicate calls with the same `botRefId`, `environment` and `isDynamicEnv` are ignored; changing any value resets and re-initializes.
- **Should I gate `launch()` on `isInitialized(...)`?** No; the SDK handles repeated calls.
- **Is a JWT required?** Only for bots configured for authenticated sessions; otherwise pass `null`. A JWT sent to a non-authenticated bot is ignored.
- **Switching users / logout?** `clearChatSession(context)`, then launch with the new JWT or none.
- **Do I need AWS IoT, Lottie, Mixpanel or the Microsoft Speech SDK?** No. The first two are managed by the SDK; Mixpanel (`chat-widget-android-analytics`) and voice input (`chat-widget-android-voicestt`) are optional artifacts ([Installation](installation.md#optional-analytics)).
- **Minimum Android version?** `minSdk` 26.
- **Java support?** Yes; public APIs are `@JvmStatic`.
- **Theme scoping (`theme(LIGHT)`, `theme(AUTO)`, unscoped)?** All write the default bucket; only `theme(DARK)` writes the dark-only bucket ([UI Theming](ui-theming.md#scoping-code-level-overrides-to-light-or-dark)).
- **Chat language?** Driven by the bot configuration in the Netomi Dashboard; there is no string-override API.

## Still stuck?

Contact Netomi support ([Owner and getting help](../README.md#owner-and-getting-help)) with the SDK version, `botRefId` and environment, relevant `INFO` logs and any SDK error event details.
