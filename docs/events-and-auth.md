---
title: Events and authentication
summary: JWT authentication, SDK events, and sending events back to the chat SDK.
owner: Netomi
status: active
type: library
lastReviewed: 2026-12-09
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

> ⚠️ Custom parameters are metadata, not credentials. For authenticated bots, identity is still established by the JWT. Do not put secrets in custom parameters. See **[Configuration](configuration.md)** for the full custom-parameter API.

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
| `refreshToken(jwt, callback)` | ✅ Required | Replaces the JWT of a conversation started with a JWT. See [Refresh a JWT](#refresh-a-jwt). |
| Other events | ❌ Optional | The JWT is ignored if not applicable. |

### Reauthorization requests

The SDK asks host app for a JWT only when a topic workflow reaches a step that needs authentication. You then receive a `REAUTHORIZATION_REQUEST` event. For example:

- **Signed-in customers:** the workflow may need a fresh JWT before a sensitive step, such as checking account details, viewing a balance, processing a refund or updating payment information. Host app can get a new token silently and return it.
- **Guest customers:** the workflow may need the customer to sign in first, for example when a guest asks for their account balance. Host app shows its own sign-in flow, gets a JWT and returns it.

Keep in mind:

- Reauthorization is triggered by the workflow. The SDK does not send a request when a JWT expires.
- A workflow can request reauthorization several times in one conversation.
- The SDK never shows a sign-in screen. Any sign-in UI is up to host app.
- Always answer with `REAUTHORIZATION_SUCCESS` (with the new JWT) or `REAUTHORIZATION_FAILURE`. See [Send Events to SDK](#send-events-to-sdk).

### Refresh a JWT

Because an expiring JWT does not trigger a reauthorization request, host app is responsible for keeping the token current. Use `refreshToken(jwt, callback)` to replace the JWT of an active conversation before it expires. The SDK validates the new JWT with Netomi, stores it and reports the result through the callback. The conversation continues without interruption, and nothing is shown to the customer or sent to the bot.

#### Refresh a JWT or answer a reauthorization request?

| Situation                                                                         | Who starts it            | What to call |
|-----------------------------------------------------------------------------------|--------------------------| --- |
| Host app has a new JWT, usually because the current one is about to expire        | Host app                 | `refreshToken(jwt, callback)` |
| A topic workflow needs authentication and the SDK emits `REAUTHORIZATION_REQUEST` | The SDK                  | `sendEventToSdk` with `REAUTHORIZATION_SUCCESS` or `REAUTHORIZATION_FAILURE`. See [Send Events to SDK](#send-events-to-sdk). |
| A guest customer signs in during a conversation                                   | Host app or the workflow | `sendEventToSdk` with `REAUTHORIZATION_SUCCESS`. `refreshToken` does not support guest sign-in. |

#### Scheduling refreshes

- Refresh well before the JWT expires, not at the exact expiry time, so there is time for the request and at least one retry. For a 15-minute JWT, about 2–3 minutes before expiry is a practical starting point; adjust for network latency and backend's response time.
- If a scheduled refresh cannot run while the app is in the background, check the token's expiry when the app returns to the foreground and refresh then.
- Do not refresh before the chat has been launched, or after the customer has signed out.
- When the customer signs out, call `clearChatSession(context)` and stop the refresh timer.
- Avoid overlapping refreshes, and make sure a delayed response from the backend never replaces a newer token with an older one. The SDK keeps only the latest `refreshToken` call (see `SUPERSEDED` below).

#### Parameters

- `jwt`: The new JSON Web Token. Required; a `null`, empty or whitespace-only value fails at once, without a network call.
- `callback`: An `NCWRefreshTokenCallback`. Exactly one of its methods is called, always on the main thread:
  - `onSuccess()`: the new JWT was accepted and stored.
  - `onError(error: NCWErrorData)`: the refresh failed. See [Refresh errors](#refresh-errors).

You can call `refreshToken` from any thread.

#### Behavior

- **Only for conversations started with a JWT.** A conversation launched without a JWT (a guest) fails with `CONVERSATION_NOT_AUTHENTICATED` and stays a guest.
- **On success**, the SDK stores the new JWT and uses it for the rest of the same conversation. The conversation itself does not change.
- **Same conversation only.** A refresh is for the conversation that is already open. If the conversation changes while the refresh is in flight, the call fails with `CONVERSATION_CHANGED` and nothing is stored. To use the new JWT anyway, call `clearChatSession(context)` and launch again with it.
- **On failure**, nothing changes: the previous JWT and the conversation are kept, so the chat keeps working until the old JWT expires.
- **Silent to the bot.** Unlike `sendEventToSdk`, `refreshToken` sends nothing to the bot, on success or failure, and emits no `reauthorization_response` event. The callback is the only result.
- **Latest call wins.** If you call `refreshToken` again before the previous call finishes, the previous call ends with `SUPERSEDED` and its result is discarded.
- **Logout, end chat and reauthorization are respected.** If the session is cleared while a refresh is in progress (for example by logout, end chat, `clearChatSession`, an idle-timeout reset, or `initialize` for a different bot or environment), the result is discarded and the call ends with `SESSION_CLEARED`. If the conversation is reset or a reauthorization stores a different JWT meanwhile, the call ends with `CONVERSATION_CHANGED` and the newer state is kept. The SDK never restores a conversation that has ended.
- **No token in errors.** Error messages never contain the JWT you passed or any other credential.

#### Refresh errors

Check `exceptionCode` and `statusCode`, not the message text. `statusCode` can be `null`, so check for it.

| `exceptionCode` | `type` | `statusCode` | When | What to do |
| --- | --- | --- | --- | --- |
| `MISSING_JWT` | `invalid_argument` | `-1` | `jwt` is `null`, empty or whitespace. No network call is made. | Pass a valid JWT. |
| `NO_ACTIVE_CONVERSATION` | `invalid_state` | `-1` | There is no conversation, or it timed out from inactivity. | Nothing to refresh. Pass the new JWT to the next `launch`. |
| `CONVERSATION_NOT_AUTHENTICATED` | `invalid_state` | `-1` | The conversation was started without a JWT. | To sign in a guest, use `sendEventToSdk` with `REAUTHORIZATION_SUCCESS`. |
| `SUPERSEDED` | `invalid_state` | `-1` | A newer `refreshToken` call replaced this one. | Nothing; wait for the newer call's result. |
| `SESSION_CLEARED` | `invalid_state` | `-1` | The session was cleared during the refresh: the user logged out, the chat was ended, `clearChatSession` was called, the idle timeout reset the session, or `initialize` switched to a different bot or environment. | Nothing; refresh again after the next `launch` if needed. |
| `CONVERSATION_CHANGED` | `invalid_state` | `-1` | The conversation changed while the token was being refreshed, so the new token was not applied. | Don't retry with the same JWT. To use it, call `clearChatSession(context)` and launch again with it. |
| `INVALID_RESPONSE` | `invalid_response` | `-1` | The backend answered without a usable result. | Retry later. |
| `null` | `refresh_token_failed` | HTTP status, such as `401` | The backend rejected the request. | For `401`, get a new JWT from your backend. For other statuses, retry later. |
| `null` | `refresh_token_failed` | `-1009`, `-1001`, `-1005` or `-1` | No network (`-1009`), timeout (`-1001`), connection lost (`-1005`) or another connection error (`-1`). | Retry with the same JWT once the device is back online. |

**Kotlin**

```kotlin
NCWChatSdk.refreshToken(newJwt, object : NCWRefreshTokenCallback {
    override fun onSuccess() {
        Log.i("ChatSDK", "Token refreshed")
    }

    override fun onError(error: NCWErrorData) {
        when {
            error.statusCode == 401 -> {
                // Token rejected: fetch a new JWT from your backend.
            }
            error.exceptionCode in listOf("SUPERSEDED", "SESSION_CLEARED", "CONVERSATION_CHANGED") -> {
                // Replaced by a newer call, session cleared, or conversation changed: nothing to do.
            }
            else -> {
                // Not authenticated, no conversation or a network error; retry later if needed.
            }
        }
        Log.e("ChatSDK", "Token refresh failed: ${error.errorDescription}")
    }
})
```

**Java**

```java
NCWChatSdk.refreshToken(newJwt, new NCWRefreshTokenCallback() {
    @Override
    public void onSuccess() {
        Log.i("ChatSDK", "Token refreshed");
    }

    @Override
    public void onError(@NonNull NCWErrorData error) {
        Integer statusCode = error.getStatusCode(); // may be null
        String code = error.getExceptionCode();
        if (statusCode != null && statusCode == 401) {
            // Token rejected: fetch a new JWT from your backend.
        } else if ("SUPERSEDED".equals(code) || "SESSION_CLEARED".equals(code)
                || "CONVERSATION_CHANGED".equals(code)) {
            // Replaced by a newer call, session cleared, or conversation changed: nothing to do.
        } else {
            // Not authenticated, no conversation or a network error; retry later if needed.
        }
        Log.e("ChatSDK", "Token refresh failed: " + error.getErrorDescription());
    }
});
```

Imports: `com.netomi.chat.utils.ncw_interface.NCWRefreshTokenCallback` and `com.netomi.chat.utils.events.NCWErrorData` (Java also needs `androidx.annotation.NonNull`).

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

### Sensitive values in error events

Error text can echo parts of a request or response. Before an `error` event reaches `getEventUpdatesFromSDK`, the SDK replaces sensitive values in `error_details` and in the text fields of `event_payload` with `***`. The `initialize(...)` `errorHandler` and the `launch(...)` `callback` receive the same masked `NCWErrorData`, so the handler and the event stay identical. The same rules apply to the SDK's console logs, and the iOS SDK masks the same way.

What is masked:

- **Credentials:** tokens, API keys, passwords and passphrases, authorization header values (Bearer, Basic and Digest), session identifiers, one-time and verification codes, AWS access key ids, key material, bare JWTs, and passwords inside URLs (`https://user:password@host`).
- **Signed URLs:** S3 `X-Amz-*` signing parameters, CloudFront `Signature`, `Policy` and `Key-Pair-Id`, GCS `X-Goog-Signature` and `X-Goog-Credential`, and any value under `presigned_url`, `signed_url` or `x-cdn-url`.
- **Headers and identifiers:** cookies (`cookie`, `set-cookie`), `credentials`, `x-user-id`, `x-csrf-token`, `customer_id`, `bot_ref_id`.
- **Personal and financial data:** `email`, `phone`, `phone_number`, `mobile_number`, `dob`, `date_of_birth`, `iban`, `routing_number`, `account_number`, `bank_account`, `pan`, `card_number`, `credit_card`, `creditCardNumber`, `expiry_date`, `cvv`, `cvc`, `ssn`.
- **US identifiers:** `social_security_number`, `tax_id`, `tin`, `itin`, `ein`, `driver_license`, `drivers_license`, `license_number`, `passport`, `passport_number`.
- **Health and insurance numbers:** `medical_record_number`, `mrn`, `medicare_number`, `medicaid_number`, `mbi`, `insurance_id`, `policy_number`.
- **Postal addresses:** `street_address`, `home_address`, `billing_address`, `shipping_address`, `mailing_address`, `zip_code`, `postal_code`.
- **Unlabeled numbers:** phone numbers, and Social Security numbers written as `123-45-6789`, even with no key before them.

How keys are matched:

- In any case and with `-`, `_` or camelCase spelling: `Customer-Id`, `customerId` and `CUSTOMER_ID` are the same key.
- With a prefix: `user_token`, `dbPassword` and `userEmail` are masked.
- Keys of three letters or fewer, such as `key`, `pin` and `pan`, and `phone` match only as a whole word, so fields such as `keyboard`, `span` or `microphone` are not masked.

How much of the value is masked:

- An unquoted `key=value` value is masked through any `,`, `)` or `}` in it.
- For passwords, cookies and postal addresses it is masked to the end of the line.
- For signed-URL keys the whole URL is masked.
- For card, account, phone, Social Security and tax numbers the whole number is masked, even when it contains spaces.

| Before masking | You receive |
| --- | --- |
| `rejected token=abc123` | `rejected token="***"` |
| `Authorization: Bearer eyJhbGci...` | `Authorization: "***"` |
| `rejected Bearer abc123` (any length) | `rejected Bearer ***` |
| `x-api-key: abc123` | `x-api-key: "***"` |
| `Invalid token: eyJhbGci...` | `Invalid token: ***` |
| `https://admin:s3cret@db.example.com/path` | `https://admin:***@db.example.com/path` |
| `AKIAIOSFODNN7EXAMPLE rejected` | `*** rejected` |
| `password: hunter2` | `password: ***` |
| `call +1 415-555-2671` or `call (415) 555-2671` | `call ***` |
| `card_number=4111 1111 1111 1111` | `card_number="***"` |
| `Cookie: session=abc123; theme=dark` | `Cookie: "***"` |
| `presignedUrl=https://b.s3.amazonaws.com/f?X-Amz-Signature=abc&X-Amz-Date=20261117T000000Z` | `presignedUrl="***"` |
| `https://cdn.example.com/f?Expires=1700000000&Signature=abc&Key-Pair-Id=APKA1` | `https://cdn.example.com/f?Expires=1700000000&Signature="***"&Key-Pair-Id="***"` |
| `SSN on file 123-45-6789`, `taxId: 12-3456789` | `SSN on file ***`, `taxId: "***"` |
| `email: jane@example.com`, `customerId: C-42` | `email: ***`, `customerId: "***"` |
| `Invalid email: must contain @` | `Invalid email: must contain @` (unchanged) |
| `Invalid token: expired` | `Invalid token: expired` (unchanged) |
| Payload field `"token": "abc123"` or `"token": {"inner": "abc"}` | Same field, value `***` |

A masked `key=value` or `key: value` pair is usually written with quotes around the mask (`token="***"`). If you parse error text, expect the quotes. The exception is the `word: value` form of the ordinary words listed below, which is written without quotes (`password: ***`).

Descriptive text stays readable:

- Ordinary words such as `token`, `key`, `secret`, `password`, `jwt`, `policy`, `bucket`, `otp`, `pin`, `signature`, `passphrase`, `credentials`, `email`, `phone`, `pan`, `dob` and `passport` always hide the value after them in `name=value` or quoted JSON (`"name": "value"`) form.
- In `name: value` form they hide it only when it looks like a credential or personal data: quoted, containing a digit, 20 or more characters long, or, after `email`, containing `@`. So `Missing key: botId` and `Invalid email: must contain @` are kept as they are.
- Phone numbers are masked only when they are phone-shaped and hold at least 7 digits: an international `+` number, or `415-555-2671`, `415.555.2671`, `415 555 2671` or `(415) 555-2671`, optionally with a `+<country>` or `1` prefix.
- Timestamps and offsets (`2026-11-13T10:00:00+05:30`), IP addresses, UUIDs, version strings and plain digit runs such as order numbers stay readable, and so does a card number with no `card_number`-style key before it.

What is not changed:

- `event_type`, `event_sub_type`, `conversation_id`, `statusCode`, and other numbers and booleans. `exceptionCode` is changed only if it contains a sensitive value.
- Text without sensitive values arrives as it was.
- Events other than `error` are delivered as before.
- Values the SDK cannot inspect, and text over 200,000 characters, arrive as `***`. Error events are always delivered, masked rather than dropped.

### Send Events to SDK

To refresh a JWT on your own schedule, use [`refreshToken`](#refresh-a-jwt) instead.

Use `sendEventToSdk(type, eventName?, jwtToken?, data)` when the SDK expects a response from the host app, such as JWT reauthorization. You can also use it to send a supported custom event.

> 🔁 **Reauthorization flow:** when a topic workflow needs authentication, the SDK emits `REAUTHORIZATION_REQUEST`, your app authenticates the customer, then your app responds with `REAUTHORIZATION_SUCCESS` (with a fresh JWT) or `REAUTHORIZATION_FAILURE`. See [Reauthorization requests](#reauthorization-requests).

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
| `error` | An SDK error. Details are in `event_data.error_details`. Sensitive values are masked; see [Sensitive values in error events](#sensitive-values-in-error-events). Initialization failures also carry `event_sub_type` and `event_payload`; see [Initialization error events](#initialization-error-events). `REAUTHORIZATION_SUCCESS` sent without a JWT carries `event_sub_type` `missing_jwt`; see [Reauthorization Success](#reauthorization-success). Event data with a `NaN` or `Infinity` number carries `invalid_payload`; see [Parameters](#parameters). |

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
