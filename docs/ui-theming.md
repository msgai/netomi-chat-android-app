---
title: UI Theming
summary: Override the chat's colors, header, footer, bubbles and dark mode in code.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# UI Theming

[← Back to documentation index](../README.md)

> **What this guide covers:** how to override the chat's visual styling in code: colors, the header, footer, message bubbles, other UI elements and dark mode.
>
> **Read this when:** the Netomi Dashboard styling is not enough and you need code-level control.
>
> 🔹 **Prefer the Dashboard first.** Most visual styling can be configured via the Netomi Dashboard without any code. Use the APIs below only when you need to override styling locally in the app.

## 🌗 Light & Dark Theme

The Dashboard can configure two independent themes:

```json
{
  "lightTheme": { /* same shape as today */ },
  "darkTheme": { /* same shape — every option below is available for dark mode too */ },
  "themeMode": "LIGHT"
}
```

`themeMode` decides which theme is active by default:

| Value   | Behavior |
|---------| --- |
| `LIGHT` | Always use `lightTheme`. |
| `DARK`  | Always use `darkTheme`. |
| `AUTO`  | Follow the device's system appearance (Light/Dark). |

**Backward compatibility:** if `themeMode` is omitted (existing integrations that only configure `lightTheme`), the SDK defaults to `LIGHT` — behavior is unchanged.

### Overriding the theme mode at runtime

Use `overrideThemeMode(_:)` to force a theme mode from your app, regardless of what the Dashboard configured. Unlike the configuration APIs below, this applies **immediately** — it does not require calling before `launch()` and does not require reinitializing the SDK. In `AUTO`, the SDK keeps tracking system appearance changes live.

```kotlin
// Force dark mode, e.g. to match your app's own theme toggle
NCWChatSdk.overrideThemeMode(NCWThemeMode.DARK)

// Follow the system appearance again
NCWChatSdk.overrideThemeMode(NCWThemeMode.AUTO)

// Clear the override and fall back to the Dashboard-configured themeMode
NCWChatSdk.overrideThemeMode(null)

// Read the mode currently in effect (override if set, otherwise the configured value)
val mode = NCWChatSdk.currentThemeMode()
```

### `AUTO` requires your app to support both appearances

`LIGHT` and `DARK` always work, no matter how your app is configured — they force a concrete style on the chat regardless of anything else.

`AUTO` is different: it does not poll the device directly. It inherits whatever appearance your app process is currently allowed to display. If your app forces a single night mode by calling::

```kotlin
AppCompatDelegate.setDefaultNightMode(AppCompatDelegate.MODE_NIGHT_NO)
// or
AppCompatDelegate.setDefaultNightMode(AppCompatDelegate.MODE_NIGHT_YES)
```

Android prevents that app — every window in it, including the chat's — from ever seeing the other style. The device's actual Light/Dark Mode setting never reaches your app, so `AUTO` will always resolve to whichever style is locked.

|Your app's night mode| `theme(LIGHT)` / `overrideThemeMode(LIGHT)` | `theme(DARK)` / `overrideThemeMode(DARK)` | `AUTO`                   |
| --- |---------------------------------------------|-------------------------------------------|--------------------------|
| `MODE_NIGHT_NO` | ✅ works                                     | ✅ works                                   | always resolves to light |
| `MODE_NIGHT_YES` | ✅ works                                     | ✅ works                                   | always resolves to dark  |
| MODE_NIGHT_FOLLOW_SYSTEM (or no forced night mode) | ✅ works                                     | ✅ works                                   | ✅ tracks the device live |

If your app only ever supports a single appearance, that's not an issue by itself — just use the matching explicit `themeMode` (or `overrideThemeMode`) instead of `AUTO`. `AUTO` specifically requires the host app to **not** force a fixed night mode, since it has nothing else to inherit from.

### Scoping code-level overrides to light or dark

There are only **two** override buckets, no matter how you call these APIs: a **default** bucket and a **dark-only** bucket. Where each call writes to, and when each bucket is used, is fixed:

| Call | Writes to | Used when                                                                                     |
| --- | --- |-----------------------------------------------------------------------------------------------|
| `NCWChatSdk.updateBotConfiguration(config) (unscoped)` | **default** bucket | light mode — and dark mode too, *unless* you've also set a dark-specific override (see below) |
| `NCWChatSdk.theme(LIGHT).updateBotConfiguration(config)` | **default** bucket (identical to the unscoped call above) | same as above                                                                                 |
| `NCWChatSdk.theme(AUTO).updateBotConfiguration(config)` | **default** bucket (identical to the unscoped call above) | same as above — `AUTO` is a mode *selector*, not a separate bucket                            |
| `NCWChatSdk.theme(DARK).updateBotConfiguration(config)` | **dark-only** bucket | dark mode only — takes priority over the default bucket for whichever properties it sets      |

In other words: `theme(LIGHT)` and `theme(AUTO)` are just spellings of the same unscoped call — they all land in the one default bucket. The **only** call that behaves differently is `theme(DARK)`.

If you never call `theme(DARK)`, dark mode silently reuses your default overrides — nothing changes for existing integrations. Call `theme(DARK)` only for the specific properties that should look different in dark mode; everything else still falls back to the default bucket.

```kotlin
// Default bucket — used in light mode, and as the dark-mode fallback
NCWChatSdk.updateBotConfiguration(botConfig)

// Dark-only bucket — wins over the default bucket, but only while the chat is in dark mode
val darkBotConfig = NCWBotConfigOverride(
    backgroundColor = "#000000",
    textColor = "#FFFFFF"
)
NCWChatSdk.theme(NCWThemeMode.DARK).updateBotConfiguration(darkBotConfig)
```

### Clearing code-level overrides at runtime

Use `clearUIConfigurationOverrides()` to drop every code-level override your app has applied and go back to the Dashboard-configured styling. Like `overrideThemeMode(_:)`, this applies **immediately** — no reinitialization, and the current chat session is kept.

It empties **both** buckets at once — the default one and the dark-only one — for every configuration type (header, footer, bot, user, bubble, chat window, other, terms, alerts). There is no way to clear a single bucket or a single configuration type; to change one value, just call the relevant `update*Configuration` again.

```kotlin

NCWChatSdk.clearUIConfigurationOverrides()

```

Calling it when no overrides are set is safe — it does nothing.

| Cleared | Left untouched |
| --- | --- |
| The default bucket (`update*Configuration`, `theme(LIGHT)`, `theme(AUTO)`) | The theme mode — both `overrideThemeMode(_:)` and the Dashboard-configured `themeMode` |
| The dark-only bucket (`theme(DARK)`) | The Dashboard theme payload itself — it is what the chat falls back to |

> ⚠️ **If your Dashboard has no `darkTheme` configured**, a dark-scoped override is what lets the chat render in dark mode at all. Clearing the overrides removes that, so dark mode falls back to the light values until you set a dark override again or configure `darkTheme` in the Dashboard.

## When to apply theming

Call all UI customization APIs **before `launch()`** so the overrides are applied when the chat opens. Changes made after the chat is visible are not guaranteed to take effect on the current session. (The two exceptions are `overrideThemeMode(_:)` and `clearUIConfigurationOverrides()`, which apply immediately — see above.)

> Each configuration object below is **independent**. Apply only the ones you need. You do not have to set every property; unspecified properties keep their default values. Colors are passed as hex strings (e.g. `"#2196F3"`).
>⚠️ **`theme(LIGHT)` and `theme(AUTO)` are not separate buckets — they're the same call as the unscoped method shown below.** `NCWChatSdk.updateTermsConfiguration(config)`, `NCWChatSdk.theme(LIGHT).updateTermsConfiguration(config)`, and `NCWChatSdk.theme(AUTO).updateTermsConfiguration(config)` all write to the one **default** bucket — calling more than one of them just overwrites the same values again. The **only** call that writes somewhere different is `theme(DARK)`. Each section below shows the unscoped form + `theme(DARK)` for brevity; swap in `theme(LIGHT)`/`theme(AUTO)` if you prefer to be explicit, but don't call both the unscoped form *and* `theme(LIGHT)` expecting two different results. See [Scoping code-level overrides to light or dark](#scoping-code-level-overrides-to-light-or-dark) above.
---

## 🧩 Header

The app bar at the top of the chat.
**Default** — used in light mode, and as the dark-mode fallback for anything not set below:

```kotlin
val headerConfig = NCWHeaderConfig(
    backgroundColor = "#2196F3",                // Header background color
    tintColor = "#FFFFFF",                      // Icon and text tint
    logoImage = "https://example.com/logo.png"  // Optional logo image
)
NCWChatSdk.updateHeaderConfiguration(headerConfig)
```

**Dark mode override** — optional, wins over the default above only while the chat is in dark mode:

```kotlin
val darkHeader = NCWHeaderConfigOverride(
    backgroundColor = "#000000"
)
NCWChatSdk.theme(NCWThemeMode.DARK).updateHeaderConfiguration(darkHeader)
```

**Gradient header** — set `isGradientApplied = true` and list your `gradientColors`. `gradientDirection` uses the same index values as the web widget and iOS, so one config renders the same direction on every platform:

| `gradientDirection` | Direction (start → end) |
| --- | --- |
| `0` | Bottom-right → top-left |
| `1` | Bottom → top |
| `2` | Bottom-left → top-right |
| `3` | Right → left |
| `4` | Not defined; uses the default (left → right) |
| `5` (default) | Left → right |
| `6` | Top-right → bottom-left |
| `7` | Top → bottom |
| `8` | Top-left → bottom-right |

- If you leave `gradientDirection` unset, or pass `4` or any other value, the header uses left → right.
- **One color:** the header blends that color into a 20% lighter shade at a fixed 114° angle, and `gradientDirection` is ignored.
- **Two or more colors:** the gradient follows `gradientDirection`.
- **No colors, or any invalid color in the list:** no gradient is drawn and the header uses `backgroundColor`. Use `#RRGGBB` or `#RRGGBBAA` for every entry.
- When `isGradientApplied` is `false`, the header uses `backgroundColor`.

> ⚠️ **Visual change in this release (Android only).** Earlier Android SDK versions read `gradientDirection` in Android's own order, which did not match web or iOS. If you set `gradientDirection` explicitly, your header now points a different way. Use the table below to keep your previous Android look, or keep the new value to match web and iOS.
>
> - An unset `gradientDirection`, or a value below `0` or above `8`, still renders left → right, the same as before.
> - **One color:** previously a solid `backgroundColor`, now a 114° blend into a 20% lighter shade.
> - **Invalid color in the list:** previously a gradient from the remaining valid colors (when two or more were valid), now the solid `backgroundColor`.

| Your value | Previous Android direction | Value that gives the same direction now |
| --- | --- | --- |
| `0` | Top → bottom | `7` |
| `1` | Top-right → bottom-left | `6` |
| `2` | Right → left | `3` |
| `3` | Bottom-right → top-left | `0` |
| `4` | Bottom → top | `1` |
| `5` | Bottom-left → top-right | `2` |
| `6` | Left → right | `5` (or leave unset) |
| `7` | Top-left → bottom-right | `8` |
| `8` | Left → right | `5` (or leave unset) |

```kotlin
NCWChatSdk.updateHeaderConfiguration(
    NCWHeaderConfigOverride(
        isGradientApplied = true,
        gradientColors = listOf("#2196F3", "#21CBF3"),
        gradientDirection = 5                       // Left → right
    )
)
```


---

## 🧩 Footer

The message input area at the bottom.

```kotlin
val footerConfig = NCWFooterConfig(
    backgroundColor = "#FFFFFF",                 // Footer background
    inputBoxBackgroundColor = "#F0F0F0",         // Input box background
    isNetomiBrandingEnabled = true,              // Show "Powered by Netomi" branding
    netomiBrandingText = "Powered by Netomi",    // Branding text
    netomiBrandingTextColor = "#999999"          // Branding text color
)
NCWChatSdk.updateFooterConfiguration(footerConfig)
```
**Dark mode override**:

```kotlin
val darkFooter = NCWFooterConfigOverride(
    backgroundColor = "#000000",
    inputBoxTextColor = "#FFFFFF"
)
NCWChatSdk.theme(NCWThemeMode.DARK).updateFooterConfiguration(darkFooter)
```

---

## 🧩 Bot Message Bubbles

Styling for bot messages and their quick replies.

```kotlin
val botConfig = NCWBotConfig(
    backgroundColor = "#E0E0E0",                 // Bot message background
    textColor = "#000000",                       // Bot message text color
    quickReplyBackgroundColor = "#D0D0D0",       // Quick reply pill color
    quickReplyBorderColor = "#D0D0D0",           // Quick reply border color
    quickReplyTextColor = "#000000"              // Quick reply text color
)
NCWChatSdk.updateBotConfiguration(botConfig)
```

**Dark mode override**:

```kotlin
val darkBotConfig = NCWBotConfigOverride(
    backgroundColor = "#A9A9A9", 
    textColor = "#FFFFFF"
)

NCWChatSdk.theme(NCWThemeMode.DARK).updateBotConfiguration(darkBotConfig)
```
---

## 🧩 User Message Bubbles

Styling for messages sent by the user.

```kotlin
val userConfig = NCWUserConfigOverride(
    backgroundColor = "#4CAF50",                 // User message bubble color
    textColor = "#FFFFFF",                       // User message text color
    retryColor = "#D32F2F"                       // "Not sent" label (text and icon) on a failed message
)
NCWChatSdk.updateUserConfiguration(userConfig)
```


`retryColor` is optional. When neither your app nor the bot configuration sets it — or the value is not a valid `#RRGGBB` / `#RRGGBBAA` color — the label keeps its existing color, `#FF7661`, in both light and dark mode.

**Dark mode override**:

```kotlin
val darkUserConfig = NCWUserConfigOverride(
    backgroundColor = "#1976D2",
    retryColor = "#FF8A80"
)

NCWChatSdk.theme(NCWThemeMode.DARK).updateUserConfiguration(darkUserConfig)
```

---

## 🧩 Bubble (General Style)

Shared bubble styling applied to all messages.

```kotlin
val bubbleConfig = NCWBubbleConfig(
    borderRadius = "12",                         // Corner radius for messages (string value)
    timeStampColor = "#666666"                   // Timestamp text color
)
NCWChatSdk.updateBubbleConfiguration(bubbleConfig)
```
**Dark mode override** — `borderRadius` isn't set here, so it still falls back to the default above:

```kotlin
val darkBubbleConfig = NCWBubbleConfig(
    timeStampColor = "#D3D3D3"
)

NCWChatSdk.theme(NCWThemeMode.DARK).updateBubbleConfiguration(darkBubbleConfig)
```

---

## 🧩 Chat Window Background

The background behind all chat bubbles.

```kotlin
val windowConfig = NCWChatWindowConfig(
    chatWindowBackgroundColor = "#FFFFFF"        // Chat screen background
)
NCWChatSdk.updateChatWindowConfiguration(windowConfig)
```
**Dark mode override**:

```kotlin
val darkWindowConfig = NCWChatWindowConfig(
    chatWindowBackgroundColor = "#000000"
)

NCWChatSdk.theme(NCWThemeMode.DARK).updateChatWindowConfiguration(darkWindowConfig)
```

---

## 🧩 Other Options

Styling for additional elements such as the download-transcript button.

```kotlin
val otherConfig = NCWOtherConfig(
    downloadTranscriptColor = "#008000",         // Download-transcript button color
    titleColor = "#000000",                      // Title text color
    descriptionColor = "#333333",                // Description / subtext color
    backgroundColor = "#FFFFFF"                  // Info section background
)
NCWChatSdk.updateOtherConfiguration(otherConfig)
```

**Dark mode override**:

```kotlin
val darkOtherConfig = NCWOtherConfig(
    backgroundColor = "#000000",
    titleColor = "#FFFFFF",
    descriptionColor = "#D3D3D3"
)

NCWChatSdk.theme(NCWThemeMode.DARK).updateOtherConfiguration(darkOtherConfig)
```

### Form bottom sheet: half or full view

`showBottomSheetHalfView` controls how form (web URL) bottom sheets open:

- `true`: the sheet opens half-expanded, and the user can drag it to full height.
- `false`: the sheet opens fully expanded and can't be dragged.

The SDK resolves the value in this order: your override, then the bot configuration, then
`false` (full view, the existing behavior). If you don't set it, nothing changes.

**Kotlin**:

```kotlin
NCWChatSdk.updateOtherConfiguration(
    NCWOtherConfigOverride(showBottomSheetHalfView = true)
)
```

The value is read when a sheet opens, so set it before the form is shown.

---

## 🧩 Terms & Conditions

Styling for the terms and conditions bottom sheet (when enabled for your bot).

```kotlin
val termsConfig = NCWTermsThemeConfig(
    // set the properties you want to override
)
NCWChatSdk.updateTermsThemeConfiguration(termsConfig)
```

**Dark mode override**:

```kotlin
val darkTermsConfig = NCWTermsThemeConfig(
    backgroundColor = "#000000",
    titleColor = "#FFFFFF"
)

NCWChatSdk.theme(NCWThemeMode.DARK).updateTermsConfiguration(darkTermsConfig)
```

---

## 🧩 Connection Status Banner

Styling for the banner shown while the chat is connecting, connected, or has lost its connection. Each
state has its own background and text color. The banner text itself comes from the localized
connection-status strings, which are unchanged.

```kotlin
val otherConfig = NCWOtherConfiguration()
otherConfig.connectionStatusConfig.warningColor = Color.parseColor("#FFCC00")   // "Connecting" background
otherConfig.connectionStatusConfig.successColor = Color.parseColor("#34C759")   // "Connected" background
otherConfig.connectionStatusConfig.errorColor = Color.parseColor("#FF3B30")     // "Connection lost" background
otherConfig.connectionStatusConfig.warningTextColor = Color.WHITE
otherConfig.connectionStatusConfig.successTextColor = Color.WHITE
otherConfig.connectionStatusConfig.errorTextColor = Color.WHITE
NCWChatSDK.updateOtherConfiguration(config = otherConfig)
```

You only need to set the colors you want to change; everything else keeps its default.

> 🔹 Colors configured through the Dashboard accept standard 6-digit (`RRGGBB`) hex as well as 8-digit
> (`RRGGBBAA`) hex for colors that need transparency. The alpha channel is the last two digits.

**Dark mode override**:

```kotlin
val darkOtherConfig = NCWOtherConfiguration()
darkOtherConfig.connectionStatusConfig.errorColor = Color.argb(255, 255, 138, 117)
NCWChatSDK.theme(Theme.DARK).updateOtherConfiguration(config = darkOtherConfig)
```

---


## 🧩 Alerts

Styling for alert banners shown in the chat (when enabled for your bot).

```kotlin
val alertsConfig = NCWAlertThemeConfig(
    // set the properties you want to override
)
NCWChatSdk.updateAlertThemeConfiguration(alertsConfig)
```
**Dark mode override**:

```kotlin
val darkAlertsConfig = NCWAlertsConfig(
    highAlert = NCWAlertConfig.defaultHigh()
    // Customize colors for dark mode as needed
)

NCWChatSdk.theme(NCWThemeMode.DARK).updateAlertsConfiguration(darkAlertsConfig)
```

---

## ✅ Apply, Then Launch

After setting the configurations you need, launch the chat so the styling is applied:

```kotlin
// Apply styling before launching so it takes effect when the chat opens.
NCWChatSdk.launch(context = this)
```

---

### ➡️ Related

- Open the chat after styling → **[Usage](usage.md)**
- Customize the initial menu shown to users → **[Configuration](configuration.md)**
- Theming not taking effect? → **[Operations and troubleshooting](runbook.md)**
