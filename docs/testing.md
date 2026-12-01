---
title: Testing
summary: How to run the sample app's unit and instrumented tests, and their current state.
owner: Netomi Mobile SDK team
status: active
type: library
lastReviewed: 2026-02-01
---

# Testing

| Type | Command | Location |
| --- | --- | --- |
| Local unit tests (JUnit 4) | `./gradlew :app:testDebugUnitTest` | `app/src/test/java/com/netomi/sampleapplication/ExampleUnitTest.kt` |
| Instrumented tests (AndroidX JUnit, Espresso; needs emulator/device) | `./gradlew :app:connectedDebugAndroidTest` | `app/src/androidTest/java/com/netomi/sampleapplication/ExampleInstrumentedTest.kt` |

Both existing tests are Android Studio template placeholders: `ExampleUnitTest` asserts `2 + 2 == 4`, and `ExampleInstrumentedTest` checks the package name `com.netomi.sampleapplication`. There is no coverage of the SDK integration or `NotificationService`; add new tests next to these files.

Manual check: run the app ([Getting started](getting-started.md)), tap the chat button, and confirm the chat opens. Use the [Runbook](runbook.md) if it does not.
