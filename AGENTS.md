# AGENTS.md

Guidance for coding agents. Not published.

## Repo

Android sample app for the Netomi Chat SDK. Gradle (Kotlin DSL), one module `:app`, package `com.netomi.sampleapplication`. The SDK is an external Maven Central dependency (`com.netomi.chat:chat-widget-android`), not source in this repo.

## Commands

- Build/install: `./gradlew :app:installDebug`
- Unit tests: `./gradlew :app:testDebugUnitTest`
- Instrumented tests: `./gradlew :app:connectedDebugAndroidTest`

## Conventions

- Never commit secrets; `app/google-services.json` is Firebase client config: do not copy its contents anywhere. Keep `bot_ref_id` in `strings.xml` as a placeholder.
- Keep SDK usage in `ui/fragment/HomeFragment.kt` illustrative; `NotificationService.kt` handles FCM data messages.

## Docs layout

- Landing page: `README.md`. Required pages in `docs/`: `getting-started.md`, `architecture.md`, `configuration.md`, `deployment.md`, `testing.md`, `contributing.md`; plus `integration.md`, `security.md`, `runbook.md`.
- Extra SDK guides in `docs/`, linked from the README "Integration guide" section: `usage.md`, `ui-theming.md`, `push-notifications.md`, `events-and-auth.md`, `advanced.md`, `migration.md`.
- Every `docs/` page needs the six-field frontmatter (`title`, `summary`, `owner`, `status`, `type`, `lastReviewed`). File names are lowercase-hyphenated.
- `docs/changelog/` (if present) is maintained elsewhere: never edit it.
- Not applicable, so no pages: `api.md`, `events.md`, `data-model.md` (no served HTTP API, message broker usage or database in this repo).
