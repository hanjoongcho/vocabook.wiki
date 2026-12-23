**한국어** | [English](Architecture-and-Database) · [홈](Home)

# 아키텍처 및 DB 스키마

> **이 위키 페이지는 미러입니다.** 정본(SSOT)은 저장소 문서 [`docs/architecture.ko.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/architecture.ko.md)이며, 내용이 다르면 저장소 문서가 기준입니다.

## 요약

- **구조** — 단일 모듈 `:app` 안에서 `ui` / `domain` / `data` / `model` 네 패키지로 나눈 MVVM입니다. `VocabookViewModel`의 `StateFlow<VocabookUiState>` 하나가 화면 상태의 단일 진실 공급원(SSOT)이고, DI는 `VocabookApplication`이 만드는 **수동 DI**입니다. 서버·계정·네트워크가 없습니다.
- **기술 스택** — Kotlin 2.4.21, Jetpack Compose(BOM `2026.09.00`)·Material 3 `1.4.0`, Android Gradle Plugin 9.4.1, Gradle 9.6.0, JDK 17, `compileSdk` 37 / `targetSdk` 37 / `minSdk` 26. 패키지는 `me.blog.korn123.vocabook`, 현재 `versionCode` 11 / `versionName` `v0.10.0`입니다.
- **데이터** — Room 2.8.5 + KSP 2.3.15, DB `vocabook.db` 버전 4. 테이블은 `decks` · `words` · `wrong_answers`(v2) · `study_logs`(v4)이고, 마이그레이션은 `MIGRATION_1_2` · `MIGRATION_2_3` · `MIGRATION_3_4`입니다. 설정은 `SharedPreferences` `vocabook_settings`(`quiz_input_mode`)와 `vocabook_prefs`(`learner_name`·`learner_photo_path`·`starter_decks_100_seeded`)에 둡니다.
- **기초 단어장 시드** — 4권 × 25단어 = 100단어. 새 설치는 `SeedCallback.onCreate`, 업데이트 설치는 `StarterDeckSeeder`가 깃발을 보고 빠진 권만 한 번 채웁니다.
- **계층 규칙** — `model/`·`domain/`에는 `android`·`androidx` import를 넣지 않습니다. `data/`만 Room을 알고, `ui/`는 `VocabookUiState` 하나를 그리고 사용자 동작은 ViewModel 함수로 올려 보냅니다.
- **테스트** — 모두 `app/src/test`(JVM)의 JUnit·Robolectric 테스트로, 2026-12-23 기준 **`@Test` 198개(24개 클래스·22개 파일)**입니다. `app/src/androidTest`와 Compose UI 테스트는 없습니다.
- **빌드·CI** — `v*` 태그 푸시 시 `.github/workflows/vocabook-release-apk.yml`이 `./gradlew testDebugUnitTest assembleRelease`를 실행하고, `apksigner` 검증 뒤 `app-release.apk`를 GitHub Release에 첨부합니다.

저장소 구조·패키지별 파일·DB 테이블 컬럼·마이그레이션·프로필 사진 파일·CSV와 클립보드 JSON 파서·다국어·테스트 전략·빌드 절차 전체는 정본 문서 [`docs/architecture.ko.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/architecture.ko.md)에 있습니다.
