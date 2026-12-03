# AGENTS.md

Guidance for coding agents. Not published.

## What this repo is
Android sample app (`:app`, Kotlin, View Binding) consuming `com.netomi.chat:chat-widget-android:4.0.1`, plus SDK integration docs. SDK source is not here.

## Commands (run from repo root)
- Build: `./gradlew :app:assembleDebug`
- Unit tests: `./gradlew :app:testDebugUnitTest`
- Instrumented tests: `./gradlew :app:connectedDebugAndroidTest` (device/emulator)

## Key paths
- `app/src/main/java/com/netomi/sampleapplication/` – app code (`ui/fragment/HomeFragment.kt` is where the SDK is initialized/launched; `NotificationService.kt` handles FCM).
- `app/src/main/res/values/strings.xml` – `bot_ref_id` placeholder.
- `app/build.gradle.kts`, `gradle/libs.versions.toml` – versions.
- `app/google-services.json` – Firebase config; never copy its values.

## Documentation layout
- `README.md` is the landing page (Netomi Repo Docs Standard); every `docs/*.md` page has the same six-field frontmatter.
- Standard pages: `docs/getting-started.md`, `architecture.md`, `configuration.md`, `deployment.md`, `testing.md`, `contributing.md`, `security.md`, `runbook.md` (troubleshooting), `integration.md`.
- Extra SDK deep dives, linked from the landing page and `docs/integration.md`: `installation.md`, `usage.md`, `ui-theming.md`, `push-notifications.md`, `events-and-auth.md`, `migration.md`.
- Keep file names lowercase-hyphenated; do not create duplicate pages for a section. No `docs/changelog/` or `specs/` exists here.

## Gotchas
- `HomeFragment` has an unused helper calling `NCWChatSdk.setFCMToken(...)`, which `docs/migration.md` says was removed in favor of `setPushToken(...)`; use `setPushToken`.
- `app/build.gradle.kts` uses desugar_jdk_libs 2.1.3, targetSdk 34 and compileSdk 35, whereas `docs/installation.md` quotes SDK-recommended values (2.0.4, 36).
- Only Markdown files should be changed when working on docs.
