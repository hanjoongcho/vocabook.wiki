[한국어](Home) | **English**

# VocaBook (vocabook) Wiki

> **This wiki is a reading mirror.** The canonical documents (the single source of truth) live in the repository under [`docs/`](https://github.com/hanjoongcho/vocabook/tree/main/docs). Where the wiki and the repository documents disagree, the repository documents win.

An **offline Android English wordbook** you build yourself. Type words in by hand or import them in bulk from a CSV file, group them into decks, and learn them with flashcards that speak and with multiple-choice or spelling quizzes. A spaced repetition schedule (SRS) decides when each word comes back and shows it in **Today's review** on the home screen, and the **study stats** dashboard shows how much you studied recently, your accuracy, and your streak. Register a learner photo and name and the home screen, quiz results, and flashcard completion screen address you by name. There is no server, no account, and no network: every word and study record stays in a Room DB on the device, and the profile stays in on-device `SharedPreferences` and app-internal storage. On-screen text follows the device language and switches between Korean and English.

| Item | Value |
| --- | --- |
| Latest release | [v0.10.0](https://github.com/hanjoongcho/vocabook/releases/tag/v0.10.0) (versionCode 11, 2026-12-23) |
| App name | `VocaBook` (English) · `단어장` (Korean) |
| Package | `me.blog.korn123.vocabook` |
| Minimum Android | Android 8.0 (API 26) |
| Stack | Kotlin 2.4.21 · Jetpack Compose · MVVM · Room |
| License | GPL-3.0 |
| Repository | [hanjoongcho/vocabook](https://github.com/hanjoongcho/vocabook) |

## What you can do

- **Deck management** — create several decks, rename them, or delete them. On first launch 100 elementary starter words are seeded as four themed decks (Animals & Nature · School & Family · Food & Home · Actions, Colors & Feelings, 25 words each). Updating an existing install fills in only the starter decks it is missing, once.
- **Word CRUD** — add a term, meaning, example, and memo, and switch each word between `Memorized` and `Needs review`.
- **Clipboard JSON autofill** — copy a `{"word", "meaning", "example", "memo"}` JSON object from a chat or translation app, open **Add word**, and the four fields are filled in for you (JSON wrapped in a code block works too, and editing an existing word never reads the clipboard).
- **Learner profile** — set a photo and name on the card at the top of the home screen. The photo is dragged and pinched (1–4×) into place, cropped to fit the round avatar (512×512 JPEG) and kept in app-internal storage; with a name set, the home card, quiz results, and flashcard completion screen greet you by name.
- **CSV import and export** — move a whole deck in and out in `word,meaning,example,memo` format, with Korean and English header aliases accepted.
- **Flashcards** — tap a card to flip it in 3D, and hear the pronunciation through the Android system TTS.
- **Two quizzes** — multiple choice on the meaning, or spelling the word from its meaning. A question answered with a hint does not count toward the score.
- **Missed words and focused review** — words you miss, plus words you mark `Review again`, gather in one list and come back as up to 10 questions.
- **Spaced repetition and Today's review** — each word's next review is scheduled on a `1 → 3 → 7 → 14 → 30 → 60` day ladder, and the home screen shows what is due today.
- **Study stats dashboard** — daily study volume for the last 7 or 30 days, overall and last-7-day accuracy, day streak, and memorized ratio per deck.
- **Korean and English UI** — follows the device language, and on Android 13 and later you can also pick a per-app language.

## Wiki contents

| Page | Canonical document | What it covers |
| --- | --- | --- |
| [Study Guide](Study-Guide) | [`docs/study-guide.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/study-guide.en.md) | The four starter decks seeded on first launch, the home screen and learner profile (name, photo cropping), deck management, adding words and clipboard JSON autofill, CSV import and export, flashcards and TTS pronunciation, multiple-choice and spelling quizzes, missed words and focused review, Today's review, study stats, language settings |
| [SRS & Stats Rules](SRS-and-Stats-Rules) | [`docs/srs-and-stats-rules.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/srs-and-stats-rules.en.md) | Review interval steps, the date boundary, spelling grading and hint policy, how streak, accuracy, and memorized ratio are computed |
| [Architecture & Database](Architecture-and-Database) | [`docs/architecture.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/architecture.en.md) | Tech stack, repository and package layout with layer rules, manual DI, Room DB v1→v4 tables and migrations, starter-deck seeding and `SharedPreferences` (answer type, learner profile), 198 tests, build and CI |
| [Release History](Release-History) | [`docs/release-history.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/release-history.en.md) | Release tags, dates, and highlights from `v0.0.1` to `v0.10.0` |

## Download

- The latest APK is available as `app-release.apk` on [Releases](https://github.com/hanjoongcho/vocabook/releases/latest). The first release is [v0.0.1](https://github.com/hanjoongcho/vocabook/releases/tag/v0.0.1).
- Releases ship as SemVer `v*` tags; pushing a tag makes GitHub Actions run the unit tests and a signed release build, then attach the APK to the GitHub Release.
- The minimum supported version is Android 8.0 (API 26). You can also open the repository in Android Studio and press `Run`, or build a debug APK with `./gradlew assembleDebug`.

## Basis of this wiki

This wiki is a reading mirror that summarises the canonical documents in the repository's `docs/` directory. Every number, rule, and date here follows the code and repository documents of `hanjoongcho/vocabook` `origin/main` (commit `2ee2ff9`, `v0.10.0`, `versionCode` 11, 198 JVM tests) and the GitHub release data as of 2026-12-23. Where the wiki and a repository document disagree, the repository document wins.

- Repository: <https://github.com/hanjoongcho/vocabook>
- Issues: <https://github.com/hanjoongcho/vocabook/issues>
- Releases: <https://github.com/hanjoongcho/vocabook/releases>
