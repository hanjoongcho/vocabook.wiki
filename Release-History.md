[한국어](릴리스-히스토리) · **English** · [Home](Home-en)

# Release History

> **This wiki page is a mirror.** The canonical document (SSOT) is [`docs/release-history.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/release-history.en.md) in the repository; where this page differs, the repository document wins.

`hanjoongcho/vocabook` ships as SemVer `v*` tags. Pushing a tag makes GitHub Actions run the unit tests and a signed release build, then attach `app-release.apk` to the Release. Dates below are GitHub Release publication times in Korea time (Asia/Seoul).

| Version | versionCode | Released (KST) | DB version | Highlights |
| --- | --- | --- | --- | --- |
| [v0.8.0](https://github.com/hanjoongcho/vocabook/releases/tag/v0.8.0) | 9 | 2026-12-23 05:58 | 4 | Cat vocabulary-card launcher icon and the app primary color aligned to the launcher teal tone. Added the launcher icon to the README. |
| [v0.9.0](https://github.com/hanjoongcho/vocabook/releases/tag/v0.9.0) | 10 | 2026-12-23 06:39 | 4 | Restored the app theme to its original indigo (`#4F46E5`) and recolored the cat launcher icon background to match. |
| [v0.10.0](https://github.com/hanjoongcho/vocabook/releases/tag/v0.10.0) | 11 | 2026-12-23 07:06 | 4 | Launcher app name changed — `단어장` in Korean, `VocaBook` in English. **Current latest release.** |

- The first release is [v0.0.1](https://github.com/hanjoongcho/vocabook/releases/tag/v0.0.1) (versionCode 1, 2026-12-06 08:42); the full v0.0.1–v0.7.0 table is in the canonical document.
- The DB grew from 2 in v0.0.1 → 3 in v0.1.0 → 4 in v0.2.0, and v0.3.0 through v0.10.0 stayed at 4.
- The JVM tests stayed at 198 through v0.8.0–v0.10.0.

The full table of tags, versionCodes, dates, DB versions, and PR links, plus the timeline and the release procedure, is in the canonical document [`docs/release-history.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/release-history.en.md).
