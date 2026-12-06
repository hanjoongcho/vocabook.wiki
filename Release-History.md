[Home](Home-en) · [한국어](릴리스-히스토리)

# Release History

`hanjoongcho/vocabook` ships as SemVer `v*` tags. Pushing a tag makes GitHub Actions run the unit tests and a signed release build, then attach `app-release.apk` to the GitHub Release. The dates below are the GitHub Release publication times converted to Korea Standard Time (Asia/Seoul); versionCode and DB version were read from `app/build.gradle.kts` and `VocabookDatabase.kt` at each tag.

| Version | versionCode | Released (KST) | DB version | Highlights | PRs |
| --- | --- | --- | --- | --- | --- |
| [v0.0.1](https://github.com/hanjoongcho/vocabook/releases/tag/v0.0.1) | 1 | 2026-12-06 08:42 | 2 | First release. Missed words and focused review (issue [#1](https://github.com/hanjoongcho/vocabook/issues/1)) plus the blue-flashcard, speaker launcher icon. Introduced the `wrong_answers` table. | [#6](https://github.com/hanjoongcho/vocabook/pull/6), [#7](https://github.com/hanjoongcho/vocabook/pull/7) |
| [v0.1.0](https://github.com/hanjoongcho/vocabook/releases/tag/v0.1.0) | 2 | 2026-12-06 10:56 | 3 | Spelling quiz mode (issue [#2](https://github.com/hanjoongcho/vocabook/issues/2)) and the review schedule (SRS) with Today's review (issue [#3](https://github.com/hanjoongcho/vocabook/issues/3)). Four schedule columns on `words` and `MIGRATION_2_3`. | [#8](https://github.com/hanjoongcho/vocabook/pull/8), [#9](https://github.com/hanjoongcho/vocabook/pull/9) |
| [v0.2.0](https://github.com/hanjoongcho/vocabook/releases/tag/v0.2.0) | 3 | 2026-12-06 11:35 | 4 | Study stats dashboard (issue [#4](https://github.com/hanjoongcho/vocabook/issues/4)). Added the `study_logs` table and `MIGRATION_3_4`. | [#10](https://github.com/hanjoongcho/vocabook/pull/10) |
| [v0.3.0](https://github.com/hanjoongcho/vocabook/releases/tag/v0.3.0) | 4 | 2026-12-06 12:13 | 4 | Korean and English support (issue [#5](https://github.com/hanjoongcho/vocabook/issues/5)). `values-en/strings.xml` kept 1:1 with `values/`, Android 13+ per-app language (`locales_config.xml` · `android:localeConfig`), and tests for key/format-argument parity. **Current latest release.** | [#11](https://github.com/hanjoongcho/vocabook/pull/11) |

- All four releases attach `app-release.apk` (about 13 MB).
- Release notes use GitHub's auto-generated form, so the PR titles are the change list.
- From v0.2.0 the tag's `versionName` default is the plain `0.2.0` form. The v0.1.0 tag alone carries the `v` prefix (`v0.1.0`), which was corrected in v0.2.0.

## Timeline at a glance

- **2026-12-05 night to 12-06 midday** — four releases within a day, from the first release (v0.0.1) to bilingual UI (v0.3.0):
  - v0.0.1 missed words and focused review → v0.1.0 spelling quiz plus SRS and Today's review → v0.2.0 study stats → v0.3.0 Korean and English.
- **The DB grew twice**: 2 in v0.0.1 → 3 in v0.1.0 → 4 in v0.2.0, and v0.3.0 left it unchanged.
  - Version 1 (the first schema with only `decks` and `words`) never shipped: the missed-words notebook landed in the first release, so v0.0.1 is already version 2. `1.json` and `MIGRATION_1_2` stay in the repository to cover that path in tests.
  - Every step added a `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE` migration, a schema JSON (`app/schemas/.../N.json`), and a Robolectric migration test. The schema itself is on [Architecture & Database](Architecture-and-Database).
- **Tests grew with every release** — `@Test` 41 in v0.0.1 → 95 in v0.1.0 → 118 in v0.2.0 → 128 in v0.3.0. Each feature brought its rule tests in the same commit, and today CSV, quiz, spelling, review schedule, study stats, miss rules, Room, migrations, and string resources are all covered by JVM tests.

## Publishing a release

```bash
git tag v0.4.0
git push origin v0.4.0
```

1. GitHub Actions sets up JDK 17 and Android SDK (platform 37) and decodes the `KEYSTORE_BASE64` secret into a keystore.
2. It takes the tag name minus `v` as `versionName` and runs `./gradlew testDebugUnitTest assembleRelease` (`v0.4.0` → `0.4.0`). `versionCode` comes from the `app/build.gradle.kts` default at that commit.
3. It verifies the APK signature with `apksigner`, uploads `app-release.apk` as an artifact, and creates a GitHub Release for the tag with the APK and generated release notes.

- A manual run (`workflow_dispatch`) with a `release_tag` input does the same and creates the release; leaving it empty uploads the APK artifact only.
- The required secrets are `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`.
- The full change list for each release is behind the `Full Changelog` link on its Release page (for example [v0.2.0...v0.3.0](https://github.com/hanjoongcho/vocabook/compare/v0.2.0...v0.3.0)).
