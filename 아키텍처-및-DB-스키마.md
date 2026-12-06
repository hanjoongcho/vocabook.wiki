[홈](Home) · [English](Architecture-and-Database)

# 아키텍처 및 DB 스키마

## 1. 프로젝트 개요

- **단일 모듈** `:app` 안에서 `ui` / `domain` / `data` / `model` 네 패키지로 나눈 MVVM 구조입니다.
- 화면 상태는 `VocabookViewModel`의 `StateFlow<VocabookUiState>` 하나가 유일한 진실 공급원(SSOT)이고, UI는 상태를 읽고 콜백으로만 위로 알립니다.
- DI는 `VocabookApplication`이 만드는 **수동 DI**입니다. 서버·계정·네트워크가 없고 모든 단어·오답·복습 일정·학습 기록이 기기 안 Room DB와 `SharedPreferences`에 남습니다.

## 2. 기술 스택

| 항목 | 실제 값 | 근거 파일 |
| --- | --- | --- |
| 언어 | Kotlin 2.4.21 | `gradle/libs.versions.toml` |
| UI | Jetpack Compose (BOM `2026.09.00`), Material 3 `1.4.0`, `material-icons-extended` `1.7.8` | `gradle/libs.versions.toml` |
| AndroidX | `core-ktx` 1.16.0, `activity-compose` 1.13.0, `lifecycle-*` 2.11.0 | `gradle/libs.versions.toml` |
| 아키텍처 | `AndroidViewModel` + `StateFlow<VocabookUiState>` 단방향 데이터 흐름, 단일 모듈 `:app` | `ui/VocabookViewModel.kt` |
| 빌드 | Android Gradle Plugin 9.4.1, Gradle 9.6.0, JDK 17 | `gradle/wrapper/gradle-wrapper.properties`, `app/build.gradle.kts` |
| SDK | `compileSdk` 37 / `targetSdk` 37 / `minSdk` 26 | `app/build.gradle.kts` |
| 네임스페이스 | `me.blog.korn123.vocabook` (`applicationId` 동일) | `app/build.gradle.kts` |
| 버전 | `versionCode` 4 / `versionName` `0.3.0` (`-PversionCode`·`-PversionName`으로 덮어쓰기 가능) | `app/build.gradle.kts` |
| 데이터 | Room 2.8.5 + KSP 2.3.15, DB `vocabook.db`, 버전 4, 테이블 `decks`·`words`·`wrong_answers`·`study_logs` | `data/local/VocabookDatabase.kt` |
| 설정 | `SharedPreferences` `vocabook_settings` (키 `quiz_input_mode`) | `data/QuizInputModeStore.kt` |
| 음성 | Android `TextToSpeech`(`Locale.US`, 속도 0.9) — 플래시카드 발음 | `ui/VocabookApp.kt` |
| 다국어 | 한국어 `values/`(기본) · 영어 `values-en/` 1:1, 앱별 언어(Android 13+) `res/xml/locales_config.xml`(`ko`·`en`) + 매니페스트 `android:localeConfig` | `app/src/main/res/values*/strings.xml`, `app/src/main/AndroidManifest.xml` |
| 테스트 | JUnit 4.13.2, Robolectric 4.18.1, `androidx.test:core` 1.7.0 — JVM 테스트 128개, 모두 `app/src/test` | `gradle/libs.versions.toml` |
| CI | GitHub Actions — `v*` 태그 푸시 시 테스트·서명 APK 빌드·Release 첨부 | `.github/workflows/vocabook-release-apk.yml` |
| 라이선스 | GPL-3.0 | `LICENSE` |

## 3. 저장소 구조

```text
vocabook/
├── app/
│   ├── build.gradle.kts                     # 앱 모듈 설정 (SDK, 릴리스 서명, 버전, 의존성)
│   ├── proguard-rules.pro
│   ├── schemas/
│   │   └── me.blog.korn123.vocabook.data.local.VocabookDatabase/
│   │       ├── 1.json                       # 버전 1 · decks·words
│   │       ├── 2.json                       # 버전 2 · wrong_answers 추가 (MIGRATION_1_2)
│   │       ├── 3.json                       # 버전 3 · words에 복습 일정 4개 컬럼 (MIGRATION_2_3)
│   │       └── 4.json                       # 버전 4 · study_logs 추가 (MIGRATION_3_4)
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml          # android:localeConfig 연결
│       │   ├── java/me/blog/korn123/vocabook/  # 4절 패키지 구조 참고
│       │   └── res/                         # strings.xml(한/영), 아이콘, 테마, xml/locales_config.xml
│       └── test/java/me/blog/korn123/vocabook/
│           ├── CsvCodecTest.kt              # (9) CSV 파싱·포매팅·따옴표·BOM·헤더 별칭
│           ├── LocalizedResourcesTest.kt    # (4) EnglishResourcesTest·KoreanResourcesTest — 로캘별 문구 선택
│           ├── QuizEngineTest.kt            # (24) 문제 생성·보기 중복·채점·힌트·결과
│           ├── QuizInputModeStoreTest.kt    # (5) 입력 방식 저장·복원
│           ├── ReviewMigrationTest.kt       # (1) 2 → 3 마이그레이션
│           ├── ReviewRoomTest.kt            # (6) Robolectric 위 복습 일정 영속성
│           ├── ReviewSchedulerTest.kt       # (11) 간격·숙련도·날짜 경계·복습 대상
│           ├── SpellingRulesTest.kt         # (17) 채점·힌트·예문 가리기
│           ├── StringsResourceParityTest.kt # (6) 두 strings.xml 키·포맷 인자·locales_config
│           ├── StudyLogMigrationTest.kt     # (1) 3 → 4 마이그레이션
│           ├── StudyLogRoomTest.kt          # (9) 날짜별 누적 upsert
│           ├── StudyStatsTest.kt            # (13) 그래프 구간·streak·정답률
│           ├── VocabookRoomTest.kt          # (6) 단어장·단어 CRUD, UNIQUE·CASCADE
│           ├── WrongAnswerMigrationTest.kt  # (1) 1 → 2 → 3 → 4 경로
│           ├── WrongAnswerRoomTest.kt       # (8) Robolectric 위 오답 노트 영속성
│           └── WrongAnswerRulesTest.kt      # (7) 누적·해제·정렬·집중 복습 대상
├── gradle/
│   ├── libs.versions.toml                   # 의존성 버전 카탈로그
│   └── wrapper/gradle-wrapper.properties (+ gradle-wrapper.jar)
├── .github/workflows/vocabook-release-apk.yml # 릴리스 APK 빌드·배포 워크플로
├── AGENTS.md                                # AI 코딩 에이전트용 작업 컨벤션
├── README.md                                # README (한국어)
├── README.en.md                             # README (English)
├── LICENSE                                  # GPL-3.0
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew / gradlew.bat
```

- 테스트는 `app/src/test`(JVM)에만 있고, `app/src/androidTest` 소스셋과 Compose UI 테스트는 없습니다.
- 스키마 JSON은 KSP의 `room.schemaLocation`이 `app/schemas`로 내보내고, DB를 바꿀 때마다 새 `N+1.json`을 같은 커밋에 넣습니다.

## 4. 패키지 구조

```text
app/src/main/java/me/blog/korn123/vocabook/
├── VocabookApplication.kt      # 수동 DI 진입점 (Room DB → Repository)
├── MainActivity.kt             # Compose 진입점, ViewModel 콜백 연결
├── model/
│   └── VocabookModels.kt       # Deck, Word, WrongAnswer, WrongNote, DeckSummary, Screen(sealed interface),
│                               #   FlashcardSession, QuizInputMode, QuizQuestion, QuizSession, QuizAnswerOutcome,
│                               #   QuizState, WrongReviewState, ImportSummary, Notice, VocabookUiState
├── domain/                     # 순수 Kotlin 규칙 (Android 의존 없음)
│   ├── CsvCodec.kt             # CSV 파서·포매터 (따옴표·줄바꿈·BOM·헤더 별칭)
│   ├── QuizEngine.kt           # 4지선다·스펠링 문제 생성, 채점(힌트 포함), 다음 문제
│   ├── ReviewScheduler.kt      # 복습 간격·숙련도·날짜 경계(ZoneId), 오늘 복습 대상 고르기
│   ├── SpellingRules.kt        # 스펠링 정규화·채점, 첫 글자 힌트, 예문 속 정답 가리기
│   ├── StudyStats.kt           # 일별 학습량 그룹화·빈 날 0 채우기·streak·정답률
│   └── WrongAnswerRules.kt     # 오답 기록·누적·해제, 정렬, 집중 복습 대상 고르기
├── data/
│   ├── VocabookRepository.kt   # 인터페이스 + DefaultVocabookRepository + Entity↔Model 매퍼
│   ├── StudyStatsRepository.kt # 일별 학습 기록 관찰·판 단위 누적 저장
│   ├── QuizInputModeStore.kt   # 퀴즈 입력 방식 선택을 SharedPreferences에 저장·복원
│   └── local/
│       ├── DeckEntity.kt       # decks 테이블
│       ├── WordEntity.kt       # words 테이블
│       ├── WrongAnswerEntity.kt # wrong_answers 테이블 (단어당 한 행)
│       ├── StudyLogEntity.kt   # study_logs 테이블 (날짜당 한 행)
│       ├── DeckDao.kt          # 단어장 CRUD
│       ├── WordDao.kt          # 단어 CRUD·암기 상태·복습 예정 조회·Flow 관찰
│       ├── WrongAnswerDao.kt   # 오답 기록 조회·누적·해제
│       ├── StudyLogDao.kt      # 학습 기록 조회·날짜별 누적(upsert)
│       └── VocabookDatabase.kt # @Database v4, MIGRATION_1_2·2_3·3_4, 첫 실행 샘플 단어장 시드
└── ui/
    ├── VocabookApp.kt          # 홈·단어장 상세·플래시카드·퀴즈·오답 노트·오늘의 복습·학습 통계 화면과 다이얼로그
    ├── VocabookViewModel.kt    # 화면 상태(StateFlow)와 사용자 동작
    └── theme/Theme.kt          # Material 3 색·테마

app/src/main/res/
├── values/strings.xml          # 한국어(기본) UI 문구 — 모든 키의 원본
├── values-en/strings.xml       # 영어 UI 문구 — values와 1:1(키·포맷 인자 동일)
└── xml/locales_config.xml      # Android 13+ 앱별 언어 설정(ko·en)
```

## 5. 계층 규칙

1. **`model/`과 `domain/`에는 `android`, `androidx` import를 넣지 않습니다.** 순수 Kotlin이어야 JVM 테스트가 빠르고, UI 없이 규칙을 검증할 수 있습니다.
2. `model/`은 데이터와 화면 상태만 담고, 저장소나 Android API를 알지 못합니다. 사용자에게 보여 줄 문구(리소스 id 포함)도 넣지 않습니다.
3. `domain/`은 값을 받아 값을 돌려주는 규칙만 담습니다. `CsvCodec`은 `String` ↔ `CsvWordRow`, `QuizEngine`은 `List<Word>` → `List<QuizQuestion>`·채점된 `QuizSession`, `SpellingRules`는 `String` → 정규화된 철자·힌트·가려진 예문, `ReviewScheduler`는 `ReviewState` + `ReviewResult` + 현재 시각 → 다음 `ReviewState`, `StudyStats`는 `StudyLog` 목록 + 현재 시각 → `StudySummary`, `WrongAnswerRules`는 `WrongAnswer?` + 단어 id → 갱신된 `WrongAnswer`처럼 값만 주고받습니다.
4. `data/`만 Room을 압니다. 화면은 `VocabookRepository` 인터페이스만 쓰고 DAO를 직접 호출하지 않습니다.
5. `ui/`는 `VocabookUiState` 하나를 그리고, 사용자 동작은 `VocabookViewModel`의 함수로 올려 보냅니다. 화면에서 DB·파일을 직접 만지지 않습니다(SAF 입출력만 Compose에서 처리하고, CSV 변환은 `CsvCodec`·저장소에 맡깁니다).
6. 모든 사용자 노출 문구는 `res/values/strings.xml`(한국어)에 두고 `stringResource()`로 참조합니다. 문구를 추가·수정하면 `values-en/strings.xml`도 **같은 키·같은 포맷 인자**로 함께 고칩니다.
7. 숫자·날짜 계산은 `clock: () -> Long`과 `ZoneId`를 주입받아 처리합니다. 덕분에 테스트가 `Asia/Seoul`과 고정 시각으로 검증할 수 있습니다.

## 6. 상태 관리와 화면 전환

- 화면은 `Screen` sealed interface로 표현합니다: `Home`, `DeckDetail(deckId)`, `Flashcard(deckId?)`, `Quiz(deckId?)`, `DailyReview`, `WrongNotes(deckId?)`, `Stats`. `deckId`가 `null`이면 전체 단어장이 대상입니다.
- `VocabookApp`이 `when (state.screen)`으로 화면을 고르고, 뒤로 가기는 `VocabookViewModel.goBack()`이 화면별 목적지를 정합니다. 시스템 뒤로 가기는 `BackHandler`로 받습니다.
- `VocabookUiState`는 단어장·단어·오답·학습 기록 네 Flow를 `combine`해 만들고, `dueReviewCount`·`allProgressFraction`·집중 복습 대상 같은 파생 값은 상태 확장으로 계산합니다.
- 퀴즈·집중 복습·플래시카드는 진행 상태를 `QuizState`(Idle·InProgress·Finished·NotEnoughWords)·`WrongReviewState`·`FlashcardSession`으로 따로 들고 있어, 화면을 빠져나가면 그 판은 끝납니다.
- 스낵바 안내는 `Notice` sealed 값을 상태에 실어 보내고, 화면이 한 번 보여 준 뒤 `consumeNotice()`로 지웁니다.

## 7. 수동 DI

- `VocabookApplication`이 `vocabookRepository`, `studyStatsRepository`, `quizInputModeStore`를 `by lazy`로 만들어 둡니다.
- `VocabookViewModel`은 `application as VocabookApplication`에서 이들을 받고, `Random`·`clock`·`zoneId`도 기본 인자로 주입받습니다. 테스트는 가짜 저장소와 고정 시계를 넣어 ViewModel 없이도 규칙을 검증합니다.
- Hilt·Dagger 같은 DI 프레임워크는 쓰지 않습니다.

## 8. Room DB 스키마 (v1 → v4)

`vocabook.db` — 스키마는 `app/schemas/me.blog.korn123.vocabook.data.local.VocabookDatabase/`에 버전별 JSON으로 내보냅니다.

### `decks` (버전 1)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| `id` | INTEGER PK AUTOINCREMENT | 단어장 id |
| `name` | TEXT NOT NULL | 단어장 이름 |
| `created_at` | INTEGER NOT NULL | 만든 시각(epoch millis) |

### `words` (버전 1, 버전 3에서 복습 일정 추가)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| `id` | INTEGER PK AUTOINCREMENT | 단어 id |
| `deck_id` | INTEGER NOT NULL | `decks.id` FK, `ON DELETE CASCADE` |
| `term` | TEXT NOT NULL | 영단어 |
| `meaning` | TEXT NOT NULL | 뜻 |
| `example` | TEXT NOT NULL | 예문(빈 문자열 허용) |
| `memo` | TEXT NOT NULL | 메모(빈 문자열 허용) |
| `is_memorized` | INTEGER NOT NULL | 0/1, `외웠어요` 상태 |
| `created_at` | INTEGER NOT NULL | 만든 시각 |
| `updated_at` | INTEGER NOT NULL | 마지막 수정 시각 |
| `next_review_at` | INTEGER NOT NULL DEFAULT 0 | 복습 예정일의 자정(epoch millis). `0` = 바로 복습 가능 |
| `review_interval_days` | INTEGER NOT NULL DEFAULT 0 | 현재 복습 간격(일). `0` = 아직 평가 전 |
| `mastery_level` | INTEGER NOT NULL DEFAULT 0 | 숙련도 단계(0\~6) |
| `last_reviewed_at` | INTEGER NOT NULL DEFAULT 0 | 마지막으로 평가한 시각 |

- 인덱스: `index_words_deck_id`, `index_words_deck_id_term`(UNIQUE) — 같은 단어장 안에서 같은 철자의 단어는 한 번만 저장합니다.
- 복습 대상은 `WordDao.getDue(dueBefore)`가 `next_review_at <= 오늘 자정`으로 걸러 냅니다(`ORDER BY next_review_at ASC, id ASC`).
- 단어 내용을 수정해도 복습 일정은 그대로 둡니다. 일정은 플래시카드·퀴즈 평가에서만 바뀝니다.
- 처음 실행할 때 `SeedCallback`이 `기초 필수 영단어` 단어장과 샘플 10개를 넣습니다. 앱을 지웠다 다시 설치하지 않는 한 다시 넣지 않습니다.

### `wrong_answers` (버전 2)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| `word_id` | INTEGER PK | `words.id` FK, `ON DELETE CASCADE` — 단어 하나에 행 하나 |
| `wrong_count` | INTEGER NOT NULL | 누적 오답 횟수(해제해도 유지) |
| `is_active` | INTEGER NOT NULL | 1 = 복습 대기, 0 = 해제(복습 완료·전체 비우기) |
| `last_wrong_answer` | TEXT NOT NULL | 마지막에 고른 보기(플래시카드 `다시 볼래요`는 빈 문자열) |
| `last_wrong_at` | INTEGER NOT NULL | 마지막 오답 시각 |
| `updated_at` | INTEGER NOT NULL | 마지막으로 행을 바꾼 시각 |

- 인덱스: `index_wrong_answers_is_active` — 활성 오답만 세고 거릅니다.
- 같은 단어를 또 틀리면 행을 새로 만들지 않고 `wrong_count`·`last_wrong_answer`·`last_wrong_at`만 갱신합니다(`WrongAnswerRules.record`).

### `study_logs` (버전 4)

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| `date` | TEXT PK | 기기 시간대 기준 로컬 날짜 `yyyy-MM-dd` — 하루에 한 행 |
| `questions_answered` | INTEGER NOT NULL | 그날 퀴즈(4지선다·스펠링·집중 복습)로 푼 문제 수 누적 |
| `questions_correct` | INTEGER NOT NULL | 그날 점수에 들어간 정답 수 누적(힌트를 쓴 답은 제외) |
| `flashcards_viewed` | INTEGER NOT NULL | 그날 플래시카드(일반·오늘의 복습)로 넘긴 카드 수 누적 |
| `newly_memorized` | INTEGER NOT NULL | 그날 `외웠어요`로 새로 외운 카드 수 누적 |
| `updated_at` | INTEGER NOT NULL | 마지막으로 그날 행을 더한 시각 |

- 판을 마칠 때마다 `StudyLogDao.accumulate()`가 `INSERT … ON CONFLICT(date) DO UPDATE`로 같은 날 행에 값을 더합니다.
- `date`가 문자열이라 사전순 정렬이 곧 날짜순이고, `getSince(fromDate)`가 최근 구간만 읽습니다.
- 단어·단어장·오답과 외래키로 묶지 않았습니다. 단어장을 지워도 지난 학습 기록은 남습니다.

### 마이그레이션 이력

| 버전 | 변경 | 테스트 |
| --- | --- | --- |
| 1 → 2 | `wrong_answers` 테이블과 `is_active` 인덱스 생성. 기존 단어장·단어는 그대로 | `WrongAnswerMigrationTest` |
| 2 → 3 | `words`에 `next_review_at`·`review_interval_days`·`mastery_level`·`last_reviewed_at`을 `DEFAULT 0`으로 추가. 기존 단어는 `0`이라 바로 복습 대상 | `ReviewMigrationTest` |
| 3 → 4 | `study_logs`(`date` PK + 누적 카운터 4개 + `updated_at`) 생성. 기존 데이터는 그대로 | `StudyLogMigrationTest` |

- 마이그레이션 테스트는 이전 버전 스키마를 만든 뒤 Room으로 실제로 열어 스키마 검증·기본값·CASCADE·기존 데이터 보존을 확인합니다. `WrongAnswerMigrationTest`는 1 → 2 → 3 → 4 경로를 한 번에 검증합니다.

### DAO 규칙

- 조회는 `Flow<T>`(관찰) 또는 `suspend`(단발), 쓰기는 `suspend`입니다. 앱 코드에 `allowMainThreadQueries()`는 없습니다.
- 날짜별 누적은 `INSERT … ON CONFLICT(date) DO UPDATE` 쿼리 하나(`accumulate`)로 처리합니다.
- 스키마를 바꾸면 버전을 올리고 `MIGRATION_n_n+1`을 추가한 뒤 `app/schemas`에 새 JSON을 함께 커밋합니다.

## 9. SharedPreferences

| 파일 | 키 | 저장 값 | 쓰는 곳 |
| --- | --- | --- | --- |
| `vocabook_settings` | `quiz_input_mode` | 고른 답 입력 방식(`MULTIPLE_CHOICE` / `SPELLING` 문자열) | `data/QuizInputModeStore.kt` |

- 저장 문자열은 `QuizInputMode.storageValue` 하나만 쓰고, 모르는 값(예전 버전이 남긴 값 포함)은 `4지선다`로 되돌립니다.
- 이 밖의 앱 상태(선택한 단어장, 화면 위치, 통계 구간)는 저장하지 않아 앱을 다시 열면 홈부터 시작합니다.

## 10. CSV 코덱

- `CsvCodec.parse()`는 UTF-8 BOM·CRLF·LF·CR·빈 줄을 처리하고, 큰따옴표로 감싼 값 안의 쉼표·줄바꿈·`""`를 그대로 담습니다.
- 첫 줄이 알려진 헤더 이름이면 그 순서를 따르고, 아니면 `word,meaning,example,memo` 순서로 읽습니다. 헤더 별칭 목록은 `columnAliases`에 있습니다.
- `CsvCodec.formatWords()`는 헤더 한 줄을 먼저 쓰고 단어마다 한 줄씩 쓰며, 필요할 때만 큰따옴표로 감쌉니다.
- 중복 판정은 `VocabookRepository.importCsv()`가 합니다. 단어장의 기존 철자를 소문자로 모아 두고, 같은 철자(대소문자 무시)는 건너뛰어 `skipped`에 더합니다. UNIQUE 인덱스에 걸려 들어가지 못한 행도 `skipped`로 셉니다.

## 11. 문자열과 다국어

- 화면 문구는 `res/values/strings.xml`(한국어)과 `res/values-en/strings.xml`(영어) 두 벌이고, 키 집합과 포맷 인자가 1:1로 같습니다(각 208줄, 2026-12-06 기준).
- `StringsResourceParityTest`가 두 파일의 키·포맷 인자(`%1$d`, `%2$s`, `%%`) 일치, 빈 값·영어 문구 속 한글, `locales_config.xml`·매니페스트 연결을 **소스 XML에서** 검사합니다.
- `EnglishResourcesTest`(`qualifiers = "en"`)·`KoreanResourcesTest`(`qualifiers = "ko"`)는 Robolectric으로 실제 리소스 해석을 확인합니다. 그래서 `testOptions.unitTests.isIncludeAndroidResources = true`를 끄면 안 됩니다.
- 직역 대신 화면에서 자연스러운 영어를 씁니다(`외웠어요` → `Got it`, `다시 볼래요` → `Review again`, `오답 노트` → `Missed words`).
- 날짜는 `date_pattern` 리소스(한국어 `yyyy.MM.dd`, 영어 `MMM d, yyyy`)를 쓰고, 통계 요일 머리글은 화면 로캘의 `DateTimeFormatter.ofPattern("E", locale)`로 만듭니다.

## 12. 테스트 전략

테스트는 모두 `app/src/test`(JVM)에 있고 `@Test` **128개**입니다(2026-12-06 `origin/main` 커밋 `2de4619` 기준).

| 대상 | 방식 | 대표 파일 |
| --- | --- | --- |
| `domain` 규칙 | 순수 JUnit. Android 없이 초 단위로 실행 | `CsvCodecTest`, `QuizEngineTest`, `SpellingRulesTest`, `ReviewSchedulerTest`, `StudyStatsTest`, `WrongAnswerRulesTest` |
| `data/local` (실제 SQL·영속성) | Robolectric + in-memory Room | `VocabookRoomTest`, `ReviewRoomTest`, `WrongAnswerRoomTest`, `StudyLogRoomTest` |
| DB 마이그레이션 | 이전 버전 스키마를 직접 만들고 Room으로 열어 검증 | `WrongAnswerMigrationTest`, `ReviewMigrationTest`, `StudyLogMigrationTest` |
| 설정 영속성 | Robolectric + 실제 `SharedPreferences` | `QuizInputModeStoreTest` |
| 문자열 리소스 | 소스 XML 검사 + Robolectric 로캘 해석 | `StringsResourceParityTest`, `LocalizedResourcesTest` |

- 무작위성이 끼는 로직은 `Random(seed)`를 주입해 재현 가능하게 테스트합니다(`QuizEngine.buildQuiz(words, random = Random(42))`).
- 시간이 끼는 로직은 `clock`과 `ZoneId`를 고정해 `Asia/Seoul` 기준으로 검증합니다.

```bash
./gradlew testDebugUnitTest                   # 전체 단위 테스트
./gradlew testDebugUnitTest assembleDebug     # 변경 후 최소 검증
```

## 13. 빌드와 CI

- JDK 17과 Android SDK 플랫폼 37이 필요합니다. `compileSdk`가 37이라 플랫폼이 없으면 빌드가 먼저 실패합니다.
- 릴리스 서명은 환경 변수 `ANDROID_KEYSTORE_PATH`·`ANDROID_KEYSTORE_PASSWORD`·`ANDROID_KEY_ALIAS`·`ANDROID_KEY_PASSWORD`가 모두 있을 때만 켜지고, 없으면 서명되지 않은 APK가 나옵니다(정상 동작).
- `.github/workflows/vocabook-release-apk.yml`은 `v*` 태그 푸시(또는 수동 실행 `release_tag`) 시 JDK 17·SDK 37을 준비하고 `./gradlew testDebugUnitTest assembleRelease`를 실행합니다. 이어 `apksigner`로 서명을 검증하고 APK를 아티팩트로 올린 뒤, 태그 이름으로 GitHub Release를 만들어 APK와 자동 생성된 릴리스 노트를 첨부합니다.
- 태그 이름에서 `v`를 뗀 값이 `versionName`으로 들어가고(`v0.3.0` → `0.3.0`), `versionCode`는 그 태그의 `app/build.gradle.kts` 기본값을 씁니다. 필요한 시크릿은 `KEYSTORE_BASE64`·`KEYSTORE_PASSWORD`·`KEY_ALIAS`·`KEY_PASSWORD` 네 가지입니다.

## 14. 이 저장소에 없는 것

아래 기술은 현재 코드·의존성에 없습니다. 있는 것처럼 설명하지 않습니다.

- Hilt / Dagger (DI는 수동)
- Navigation Compose / Type-safe routes (화면 전환은 `Screen` + `when`)
- UseCase 클래스 계층 (규칙은 `object`·확장 함수)
- Retrofit·OkHttp 등 네트워크, DataStore, WorkManager
- 멀티모듈, `app/src/androidTest`, `@Preview` 함수
- 앱 자체 백업·복원 기능 (단어장을 옮기려면 `CSV 내보내기`를 씁니다)
