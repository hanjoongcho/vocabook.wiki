[한국어](아키텍처-및-DB-스키마) · **English** · [Home](Home-en)

# Architecture & Database

> **This wiki page is a mirror.** The canonical document (SSOT) is [`docs/architecture.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/architecture.en.md) in the repository; where this page differs, the repository document wins.

## Summary

- **Structure** — one module `:app` split into `ui` / `domain` / `data` / `model` packages in an MVVM arrangement. A single `StateFlow<VocabookUiState>` in `VocabookViewModel` is the single source of truth for screen state, and DI is **manual**, wired in `VocabookApplication`. There is no server, account, or network.
- **Tech stack** — Kotlin 2.4.21, Jetpack Compose (BOM `2026.09.00`) · Material 3 `1.4.0`, Android Gradle Plugin 9.4.1, Gradle 9.6.0, JDK 17, `compileSdk` 37 / `targetSdk` 37 / `minSdk` 26. Package `me.blog.korn123.vocabook`, current `versionCode` 11 / `versionName` `v0.10.0`.
- **Data** — Room 2.8.5 + KSP 2.3.15, DB `vocabook.db` version 4. Tables are `decks`, `words`, `wrong_answers` (v2), and `study_logs` (v4); migrations are `MIGRATION_1_2`, `MIGRATION_2_3`, and `MIGRATION_3_4`. Settings live in `SharedPreferences` `vocabook_settings` (`quiz_input_mode`) and `vocabook_prefs` (`learner_name`, `learner_photo_path`, `starter_decks_100_seeded`).
- **Starter-deck seeding** — 4 decks × 25 words = 100 words. A new install seeds them in `SeedCallback.onCreate`; an update install uses `StarterDeckSeeder`, which checks the flag and fills only the missing decks once.
- **Layer rules** — `model/` and `domain/` take no `android` or `androidx` imports. Only `data/` knows Room; `ui/` draws a single `VocabookUiState` and sends user actions up through ViewModel functions.
- **Tests** — all in `app/src/test` (JVM) with JUnit and Robolectric: as of 2026-12-23, **198 `@Test` methods in 24 classes across 22 files**. There is no `app/src/androidTest` source set and no Compose UI test.
- **Build and CI** — pushing a `v*` tag runs `.github/workflows/vocabook-release-apk.yml`, which runs `./gradlew testDebugUnitTest assembleRelease`, verifies the signature with `apksigner`, and attaches `app-release.apk` to the GitHub Release.

The full repository layout, per-package files, DB table columns, migrations, profile photo files, CSV and clipboard JSON parsers, localisation, test strategy, and build procedure are in the canonical document [`docs/architecture.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/architecture.en.md).
