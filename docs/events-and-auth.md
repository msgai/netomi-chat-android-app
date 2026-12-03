---
title: Events and authentication
summary: JWT authentication, SDK events, and sending events back to the chat SDK.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Events & Authentication

[← Back to documentation index](../README.md)

> **What this guide covers:** identifying users, authenticating them with JWT, receiving events **from** the SDK, and sending events **to** the SDK.
>
> **Read this when:** your bot uses authenticated sessions, or your app needs to react to chat events or send events back to the SDK.

---

## 👤 Guest vs. Authenticated Users

The SDK supports two user models. Which one applies depends on how your **bot** is configured in the Netomi Dashboard.

| | Guest (anonymous) user | Authenticated user |
| --- | --- | --- |
| **When to use** | Default. Your bot does not require sign-in. | Your bot is configured for authenticated sessions. |
| **JWT** | Not required — pass `null` (or omit it). | A valid JWT is required at launch and on reauthorization. |
| **Identity** | The SDK manages an anonymous session. | The JWT identifies the user to the Netomi backend. |
| **Typical call** | `NCWChatSdk.launch(context = this)` | `NCWChatSdk.launch(context = this, jwtToken = "your-jwt-token")` |

> ℹ️ There is no separate "login" API. A user is treated as **authenticated** when you launch the chat with a valid JWT for a bot configured to require one; otherwise the session is a **guest** session.

### Identifying the user (both models)

You can attach your own user attributes to either a guest or an authenticated session using custom parameters. This personalizes the experience and forwards metadata to the AI backend — it does **not** authenticate the user on its own.

```kotlin
NCWChatSdk.setCustomParameter(
    mutableMapOf(
        "user_id" to "12345",
        "membership_level" to "gold"
    )
)
```

> ⚠️ Custom parameters are metadata, not credentials. For authenticated bots, identity is still established by the JWT. Do not put secrets in custom parameters. See **[Configuration](configuration.md#custom-parameters)** for the custom-parameter API.

### Switching users / logging out

When the signed-in user changes or logs out, call `clearChatSession(context)` so the next launch starts clean. This ends any active conversation, dismisses the chat UI if it is visible, and clears the stored session state:

```kotlin
NCWChatSdk.clearChatSession(context)
```

Then launch again with the new user's JWT (authenticated) or with no JWT (guest).

---

## 🔐 JWT Authentication (Optional)

Pass a JWT when launching the chat if your bot is configured for authenticated sessions:

```kotlin
NCWChatSdk.launch(context = this, jwtToken = "your-jwt-token")
```

- A JWT is required **only** if your bot is configured for authenticated sessions.
- Passing a JWT when not required is safely ignored.

### When is a JWT required?

| Use case | JWT required | Notes |
| --- | --- | --- |
| `launch(jwtToken)` | ❌ Optional | Use when your bot requires authentication; otherwise pass `null`. |
| `launchWithQuery(jwtToken)` | ❌ Optional | Same as above. |
| `NetomiEventType.REAUTHORIZATION_SUCCESS` | ✅ Required | Must provide a valid JWT if the session started with JWT. Without one, the SDK reports reauthorization as failed. See [Reauthorization Success](#reauthorization-success). |
| `NetomiEventType.REAUTHORIZATION_FAILURE` | ❌ Optional | You can omit the JWT. |
| Other events | ❌ Optional | The JWT is ignored if not applicable. |

---

## 🔔 Event Handling

The SDK communicates with your app in **two directions**:

- **SDK → app:** the SDK notifies you about chat activity, including initialized,
  opened, reauthorization requested, and errors.
- **App → SDK:** you send the SDK a response or a custom event, such as the
  result of a reauthorization.

### Receive Events from SDK

Assign a handler to be called whenever the SDK emits an event. Set this up
**before** `initialize(...)` so you don't miss any events. Events are delivered
as a JSON string.

```kotlin
NCWChatSdk.getEventUpdatesFromSDK = { eventJson ->
    try {
        val event = JSONObject(eventJson)
        val eventType = event.optString("event_type")
        val eventData = event.optJSONObject("event_data")

        // For CUSTOM_EVENT, the actual bot-defined event name is nested inside
        // event_data, under the same "event_type" key — not on the outer object.
        val customEventName = eventData?.optString("event_type")

        when (eventType) {
            NCWPublicEvent.CHAT_SDK_INITIALISED.value ->
                Log.d("ChatSDK", "SDK initialized")

            NCWPublicEvent.CHAT_OPENED.value ->
                Log.d("ChatSDK", "Chat opened")
            NCWPublicEvent.CHAT_CLOSED.value ->
                Log.d("ChatSDK", "Chat closed")
          

            NCWPublicEvent.REAUTHORIZATION_REQUEST.value -> {
                // Trigger your app's reauthorization flow, then respond with
                // sendEventToSdk(...) — see below.
                Log.d("ChatSDK", "Reauthorization requested")
            }

            NCWPublicEvent.CUSTOM_EVENT.value -> {
                // Bot-driven custom events (e.g. a CALLBACK_EVENT sent from your bot flow) arrive here.
                Log.d("ChatSDK", "Custom event received: $customEventName — payload: $eventData")
            }

            NCWPublicEventKeys.ERROR.key -> {
                // Some errors carry event_sub_type, such as "initialization_error", "missing_jwt" or "invalid_payload".
                // See "Initialization error events", "Reauthorization Success" and "Parameters" below.
                Log.e("ChatSDK", "SDK error: ${eventData?.optString("error_details")}")
            }

            else -> Log.d("ChatSDK", "Event received: $eventType")
        }
    } catch (e: Exception) {
        Log.e("ChatSDK", "Error parsing event: ${e.message}")
    }
}
```

### Initialization error events

When `initialize(...)` fails, the SDK emits an `error` event even if you didn't pass an `errorHandler`. The event carries the same values the handler receives:

```kotlin
if (eventType == NCWPublicEventKeys.ERROR.key &&
    eventData?.optString("event_sub_type") == "initialization_error"
) {
    val details = eventData.optJSONObject("event_payload")
    Log.e("ChatSDK", "Initialization failed: ${details?.optString("exceptionCode")} ${details?.optString("statusMessage")}")
}
```

| Key (inside `event_data`) | Description |
| --- | --- |
| `event_sub_type` | Always `initialization_error` for these events. Other `error` events carry a different value, such as `missing_jwt` or `invalid_payload`, or don't carry this key. |
| `event_payload` | Object with `type`, `statusCode`, `statusMessage`, `error` and `exceptionCode` (plus `message` when the server sends one). Fields without a value are omitted. |
| `error_details` | One readable summary string, for example `Code: 403 \| Bot reference ID is invalid or not found. \| Access Denied \| Exception: INVALID_BOT_REFERENCE_ID`. |

Each initialization failure produces exactly one `error` event. The possible values are listed in [Usage](usage.md#optional-handle-initialization-errors).

### Send Events to SDK

Use `sendEventToSdk(type, eventName?, jwtToken?, data)` when the SDK expects a response from the host app, such as JWT reauthorization. You can also use it to send a supported custom event.

> 🔁 **Reauthorization flow:** the SDK emits `REAUTHORIZATION_REQUEST`, your app re-authenticates the user, then your app responds with `REAUTHORIZATION_SUCCESS` (with a fresh JWT) or `REAUTHORIZATION_FAILURE`.

#### Reauthorization Success

```kotlin
try {
    NCWChatSdk.sendEventToSdk(
        type = NetomiEventType.REAUTHORIZATION_SUCCESS,
        jwtToken = "eyJhbGciOi...",   // Required for reauthorization success
        data = mapOf("userId" to "1234")
    )
} catch (e: Exception) {
    Log.e("ChatSDK", "Failed: ${e.message}", e)
}
```

If `jwtToken` is `null`, empty or only whitespace, `sendEventToSdk` doesn't throw. Instead the SDK:

- emits an `error` event on the main thread. Its `event_data` has `event_sub_type` `missing_jwt`, and `error_details` explains the problem.
- tells the chat that reauthorization failed, as if you had sent `REAUTHORIZATION_FAILURE`. The `data` you passed is sent along, with an added `auth_failure_reason`.

If the chat session has already timed out from inactivity, the SDK only emits the `error` event and tells the chat nothing, as for any event sent after the timeout. No reauthorization takes place. To retry, call `sendEventToSdk` again with a valid JWT. To spot a missing JWT in your event handler:

**Kotlin**

```kotlin
if (eventType == NCWPublicEventKeys.ERROR.key &&
    eventData?.optString("event_sub_type") == "missing_jwt"
) {
    Log.w("ChatSDK", "Reauthorization sent without a JWT: ${eventData.optString("error_details")}")
}
```

**Java**

```java
NCWChatSdk.setGetEventUpdatesFromSDK(eventJson -> {
    try {
        JSONObject event = new JSONObject(eventJson);
        JSONObject eventData = event.optJSONObject("event_data");
        if ("error".equals(event.optString("event_type"))
                && eventData != null
                && "missing_jwt".equals(eventData.optString("event_sub_type"))) {
            Log.w("ChatSDK", "Reauthorization sent without a JWT: " + eventData.optString("error_details"));
        }
    } catch (JSONException e) {
        Log.e("ChatSDK", "Error parsing event: " + e.getMessage());
    }
    return Unit.INSTANCE;
});
```

#### Reauthorization Failure

```kotlin
try {
    NCWChatSdk.sendEventToSdk(
        type = NetomiEventType.REAUTHORIZATION_FAILURE,
        data = mapOf("reason" to "User cancelled")
    )
} catch (e: Exception) {
    Log.e("ChatSDK", "Failed: ${e.message}", e)
}
```

#### Custom Event

```kotlin
try {
    NCWChatSdk.sendEventToSdk(
        type = NetomiEventType.CUSTOM,
        eventName = "html_state_update",
        data = mapOf(
            "status" to "submitted",
            "custom_attributes" to mapOf("formId" to "feedback_form")
        )
    )
} catch (e: Exception) {
    Log.e("ChatSDK", "Failed: ${e.message}", e)
}
```

#### Parameters

- `type`: Event category sent to the SDK.
- `eventName`: Required only when `type` is `NetomiEventType.CUSTOM`.
  - Must not be empty once leading and trailing spaces are removed.
  - Must not use reserved SDK event names: `reauthorization_success`, `reauthorization_failure`, `custom` or `none`. The check ignores case and leading and trailing spaces, so `Custom` is reserved too.
- `jwtToken`: An **optional JSON Web Token**.
  - Required for `REAUTHORIZATION_SUCCESS`. A missing JWT doesn't throw; see [Reauthorization Success](#reauthorization-success).
  - Ignored if not applicable.
- `data`: A JSON-serializable map for additional payload. Required; pass `emptyMap()` if you have none.
  - Use only strings, booleans, finite numbers, `null`, and maps with `String` keys, lists or arrays of these.
  - A `NaN` or `Infinity` number doesn't throw. The SDK emits an `error` event with `event_sub_type` `invalid_payload` and still sends the event, but the bot may not receive it.
  - A `data` map that contains itself, directly or through nested maps or lists, throws `InvalidPayload`.

#### Errors thrown by `sendEventToSdk`

If its input is invalid, `sendEventToSdk` throws an `NCWEventError` and sends nothing. Always call it inside a `try`/`catch`, as in the examples above. An uncaught `NCWEventError` crashes your app.

| Error | Thrown when |
| --- | --- |
| `NCWEventError.InvalidPayload` | `data` can't be converted to a JSON object, because a key isn't a `String` or `data` contains itself. |
| `NCWEventError.MissingCustomEventName` | `type` is `CUSTOM` and `eventName` is `null` or blank. |
| `NCWEventError.ReservedCustomEventName` | `type` is `CUSTOM` and `eventName` is a reserved name. The error's `eventName` holds the trimmed name. |

`data` is checked first, so if both `data` and `eventName` are invalid you get `InvalidPayload`. Check the error type, not its message. `NCWEventError.MissingJWT` is never thrown. From Java, catch `Exception` and use `instanceof`, because `sendEventToSdk` doesn't declare these exceptions.

### 📚 Supported Event Types

#### Events received from SDK

| Event Type | Description |
| --- | --- |
| `CHAT_SDK_INITIALISED` | SDK initialization completed successfully. |
| `CHAT_OPENED` | The chat interface was opened. |
| `REAUTHORIZATION_REQUEST` | SDK requesting reauthorization. |
| `END_CHAT_CONFIRMED` | User confirmed ending the chat. |
| `TRANSCRIPT_DOWNLOADED` | Chat transcript downloaded. |
| `CUSTOM_EVENT` | Vendor/bot-defined callback event. The bot-defined name is nested under `event_data.event_type`, not the outer `event_type`. |
| `error` | An SDK error. Details are in `event_data.error_details`. Initialization failures also carry `event_sub_type` and `event_payload`; see [Initialization error events](#initialization-error-events). `REAUTHORIZATION_SUCCESS` sent without a JWT carries `event_sub_type` `missing_jwt`; see [Reauthorization Success](#reauthorization-success). Event data with a `NaN` or `Infinity` number carries `invalid_payload`; see [Parameters](#parameters). |

#### Event types you can send

| Event Type | Description |
| --- | --- |
| `REAUTHORIZATION_SUCCESS` | Reauthorization completed successfully. |
| `REAUTHORIZATION_FAILURE` | Reauthorization failed. |
| `CUSTOM` | Vendor/app-specific event. Requires `eventName`. |
| `NONE` | Placeholder, no event. |

---

### ➡️ Related

- Launch the chat (with or without a JWT) → **[Usage](usage.md)**
- Pass extra metadata or custom headers → **[Configuration](configuration.md)**
- JWT handling, consent, and PII → **[Security and access](security.md)**
- Auth or event issues? → **[Operations and troubleshooting](runbook.md)**
