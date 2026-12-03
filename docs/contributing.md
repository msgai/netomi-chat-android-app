---
title: Contributing
summary: How to change the sample app and its documentation.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Contributing

- Set up and run the app via [Getting started](getting-started.md); code layout is in [Architecture](architecture.md).
- Kotlin code style is `official` (`gradle.properties`); the app uses View Binding (`buildFeatures.viewBinding`).
- Keep SDK calls in `HomeFragment`-style UI code and call only public `NCWChatSdk` APIs.
- Do not commit real bot IDs, JWTs, push tokens or Firebase credentials; use placeholders.
- Run `./gradlew :app:testDebugUnitTest` before sending changes ([Testing](testing.md)).
- Docs: one page per topic under `docs/`, lowercase hyphenated file names, the six-field frontmatter on every page, and no duplicated content; link to the owning page instead. When SDK behavior or version changes, update [Usage](usage.md), [Migration Guide](migration.md) and the version in [Configuration](configuration.md).
