---
title: Testing
summary: Which tests exist in the sample app and how to run them.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-01
---

# Testing

Only the Android Studio template tests exist:

| Type | File | What it checks |
| --- | --- | --- |
| Local unit (JUnit 4.13.2) | `app/src/test/java/com/netomi/sampleapplication/ExampleUnitTest.kt` | `2 + 2 == 4` (placeholder). |
| Instrumented (AndroidJUnit4, Espresso 3.6.1) | `app/src/androidTest/java/com/netomi/sampleapplication/ExampleInstrumentedTest.kt` | App package name is `com.netomi.sampleapplication`. |

Run:

```bash
./gradlew :app:testDebugUnitTest            # local unit tests
./gradlew :app:connectedDebugAndroidTest    # needs an emulator/device
```

Chat behavior is not covered by automated tests; verify manually by running the app with a valid `bot_ref_id`
([Getting started](getting-started.md)) and exercising launch, push and error flows.
