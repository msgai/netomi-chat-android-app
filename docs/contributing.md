---
title: Contributing
summary: How to change the sample app and its documentation.
owner: Netomi Mobile SDK team
status: active
type: library
lastReviewed: 2026-02-01
---

# Contributing

## Code

- Kotlin, `official` code style (`kotlin.code.style=official` in `gradle.properties`); package `com.netomi.sampleapplication`.
- Keep the sample app minimal and illustrative of the SDK's public API (`NCWChatSdk`). SDK behavior changes belong in the SDK, not here.
- Never commit secrets: keystores (`*.jks`, `*.keystore`) are git-ignored; don't add server keys or JWT secrets. Use a placeholder for `bot_ref_id`.
- Build and run the tests before opening a change: see [Testing](testing.md).

## Documentation

- Landing page is `README.md`; section pages live in `docs/` with lowercase-hyphenated names and the six-field frontmatter (`title`, `summary`, `owner`, `status`, `type`, `lastReviewed`).
- SDK API guides are in [Integration guide](integration.md). When SDK usage changes, update the owning guide once and link to it rather than repeating text.
- Update `lastReviewed` when you revise a page.
- `docs/changelog/`, if present, is maintained separately; do not edit it.
