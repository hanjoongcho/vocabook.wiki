**한국어** | [English](Home-en)

# 단어장 (vocabook) 위키

> **이 위키는 열람용 미러입니다.** 정본(SSOT)은 저장소의 [`docs/`](https://github.com/hanjoongcho/vocabook/tree/main/docs) 문서이며, 이 위키와 저장소 문서가 다르면 저장소 문서가 기준입니다.

직접 만드는 **오프라인 안드로이드 영어 단어장**입니다. 단어를 손으로 입력하거나 CSV로 한꺼번에 가져와 단어장(덱)별로 모으고, TTS 발음이 붙은 플래시카드와 4지선다·스펠링 퀴즈로 외웁니다. 복습 주기(SRS)가 단어마다 다시 볼 날을 정해 홈의 **오늘의 복습**으로 알려 주고, **학습 통계** 대시보드에서 최근 학습량·정답률·연속 학습일을 확인합니다. 학습자 사진과 이름을 등록하면 홈·퀴즈 결과·플래시카드 완료 화면이 그 이름으로 말을 걸어 줍니다. 서버·계정·네트워크가 없고, 단어와 학습 기록이 모두 기기 안 Room DB에, 프로필은 기기 안 `SharedPreferences`와 앱 내부 파일에 남습니다. 화면 문구는 기기 언어 설정에 따라 한국어와 영어로 바뀝니다.

| 항목 | 내용 |
| --- | --- |
| 최신 릴리스 | [v0.10.0](https://github.com/hanjoongcho/vocabook/releases/tag/v0.10.0) (versionCode 11, 2026-12-23) |
| 앱 이름 | 한국어 `단어장` · 영어 `VocaBook` |
| 패키지 | `me.blog.korn123.vocabook` |
| 지원 버전 | Android 8.0 (API 26) 이상 |
| 기술 스택 | Kotlin 2.4.21 · Jetpack Compose · MVVM · Room |
| 라이선스 | GPL-3.0 |
| 저장소 | [hanjoongcho/vocabook](https://github.com/hanjoongcho/vocabook) |

## 무엇을 할 수 있나요

- **단어장(덱) 관리** — 여러 단어장을 만들고 이름을 바꾸거나 지웁니다. 처음 실행하면 초등 저학년 기초 단어 100개가 주제별 4권(동물과 자연 · 학교와 가족 · 음식과 집 · 동작 · 색 · 마음, 권당 25단어)으로 만들어집니다. 이미 쓰던 앱을 업데이트하면 빠진 기초 단어장만 한 번 채웁니다.
- **단어 CRUD** — 영단어·뜻·예문·메모를 입력하고, 단어마다 `외움` / `복습 필요` 상태를 직접 바꿉니다.
- **클립보드 JSON 자동 채우기** — 채팅·번역 앱에서 `{"word", "meaning", "example", "memo"}` JSON을 복사해 두고 **단어 추가** 팝업을 열면 네 칸이 미리 채워집니다(코드블록으로 감싼 JSON도 읽고, 기존 단어 수정에는 읽지 않습니다).
- **학습자 프로필** — 홈 맨 위 카드에서 사진과 이름을 등록합니다. 고른 사진은 드래그·1~4배 핀치로 위치를 맞춰 원형 아바타에 맞게 잘라(512×512 JPEG) 앱 내부 저장소에 두고, 이름을 넣으면 홈 카드와 퀴즈 결과·플래시카드 완료 화면이 그 이름으로 인사합니다.
- **CSV 가져오기·내보내기** — `word,meaning,example,memo` 형식으로 한꺼번에 넣고 빼며, 한국어·영어 헤더 별칭을 모두 받습니다.
- **플래시카드** — 카드를 탭해 3D로 뒤집고, 안드로이드 기본 TTS로 영어 발음을 듣습니다.
- **퀴즈 2종** — 뜻을 고르는 4지선다와 철자를 직접 입력하는 스펠링 퀴즈. 힌트를 쓰면 그 문제는 점수에서 빠집니다.
- **오답 노트·집중 복습** — 틀린 단어와 `다시 볼래요`로 표시한 단어를 모아 최대 10문제로 다시 풉니다.
- **복습 주기(SRS)·오늘의 복습** — `1 → 3 → 7 → 14 → 30 → 60`일 간격으로 다음 복습일을 잡고, 홈에서 오늘 복습할 단어를 시작합니다.
- **학습 통계 대시보드** — 최근 7·30일 일별 학습량, 전체/최근 7일 정답률, 연속 학습일, 단어장별 암기율.
- **한국어·영어 UI** — 기기 언어를 따라가고, Android 13 이상에서는 앱별 언어도 고를 수 있습니다.

## 위키 목차

| 페이지 | 정본 문서 | 내용 |
| --- | --- | --- |
| [학습 가이드](학습-가이드) | [`docs/study-guide.ko.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/study-guide.ko.md) | 처음 실행 때 만들어지는 기초 단어장 4권, 홈 화면과 학습자 프로필(이름·사진 크롭), 단어장 관리, 단어 추가와 클립보드 JSON 채우기, CSV 가져오기·내보내기, 플래시카드와 TTS 발음, 4지선다·스펠링 퀴즈, 오답 노트와 집중 복습, 오늘의 복습, 학습 통계, 언어 설정 |
| [SRS 복습 및 통계 규칙](SRS-복습-및-통계-규칙) | [`docs/srs-and-stats-rules.ko.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/srs-and-stats-rules.ko.md) | 복습 간격 단계, 날짜 경계, 스펠링 채점·힌트 정책, 연속 학습일·정답률·암기율 계산 |
| [아키텍처 및 DB 스키마](아키텍처-및-DB-스키마) | [`docs/architecture.ko.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/architecture.ko.md) | 기술 스택, 저장소·패키지 구조와 계층 규칙, 수동 DI, Room DB v1→v4 테이블·마이그레이션, 기초 단어장 시드와 `SharedPreferences`(퀴즈 방식·학습자 프로필), 테스트 198개, 빌드·CI |
| [릴리스 히스토리](릴리스-히스토리) | [`docs/release-history.ko.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/release-history.ko.md) | `v0.0.1` \~ `v0.10.0` 릴리스 태그·날짜·주요 변경사항 |

## 설치

- 최신 APK는 [Releases](https://github.com/hanjoongcho/vocabook/releases/latest)에서 `app-release.apk`로 내려받습니다. 첫 릴리스는 [v0.0.1](https://github.com/hanjoongcho/vocabook/releases/tag/v0.0.1)입니다.
- 릴리스는 `v*` 형식의 SemVer 태그로 배포되며, 태그를 푸시하면 GitHub Actions가 단위 테스트와 서명된 릴리스 APK 빌드를 거쳐 Release에 APK를 자동 첨부합니다.
- 최소 지원 버전은 Android 8.0(API 26)입니다. Android Studio에서 저장소를 열고 `Run`을 실행하거나 `./gradlew assembleDebug`로 직접 빌드할 수도 있습니다.

## 이 위키의 기준

이 위키는 저장소 `docs/` 정본 문서를 열람용으로 요약한 미러입니다. 모든 수치·규칙·날짜의 기준은 2026-12-23 `hanjoongcho/vocabook` `origin/main`(커밋 `2ee2ff9`, `v0.10.0`, `versionCode` 11, JVM 테스트 198개)의 코드와 저장소 문서, GitHub 릴리스 데이터입니다. 위키와 저장소 문서가 어긋나면 저장소 문서가 기준입니다.

- 저장소: <https://github.com/hanjoongcho/vocabook>
- 이슈: <https://github.com/hanjoongcho/vocabook/issues>
- 릴리스: <https://github.com/hanjoongcho/vocabook/releases>
