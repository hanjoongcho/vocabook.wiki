**한국어** | [English](Home-en)

# vocabook 위키

직접 만드는 **오프라인 안드로이드 영어 단어장**입니다. 단어를 손으로 입력하거나 CSV로 한꺼번에 가져와 단어장(덱)별로 모으고, TTS 발음이 붙은 플래시카드와 4지선다·스펠링 퀴즈로 외웁니다. 복습 주기(SRS)가 단어마다 다시 볼 날을 정해 홈의 **오늘의 복습**으로 알려 주고, **학습 통계** 대시보드에서 최근 학습량·정답률·연속 학습일을 확인합니다. 서버·계정·네트워크가 없고, 단어와 학습 기록이 모두 기기 안 Room DB에 남습니다. 화면 문구는 기기 언어 설정에 따라 한국어와 영어로 바뀝니다.

| 항목 | 내용 |
| --- | --- |
| 최신 릴리스 | [v0.3.0](https://github.com/hanjoongcho/vocabook/releases/tag/v0.3.0) (versionCode 4, 2026-12-06) |
| 패키지 | `me.blog.korn123.vocabook` |
| 지원 버전 | Android 8.0 (API 26) 이상 |
| 기술 스택 | Kotlin 2.4.21 · Jetpack Compose · MVVM · Room |
| 라이선스 | GPL-3.0 |
| 저장소 | [hanjoongcho/vocabook](https://github.com/hanjoongcho/vocabook) |

## 무엇을 할 수 있나요

- **단어장(덱) 관리** — 여러 단어장을 만들고 이름을 바꾸거나 지웁니다. 처음 실행하면 기초 필수 영단어 10개가 든 샘플 단어장이 만들어집니다.
- **단어 CRUD** — 영단어·뜻·예문·메모를 입력하고, 단어마다 `외움` / `복습 필요` 상태를 직접 바꿉니다.
- **CSV 가져오기·내보내기** — `word,meaning,example,memo` 형식으로 한꺼번에 넣고 빼며, 한국어·영어 헤더 별칭을 모두 받습니다.
- **플래시카드** — 카드를 탭해 3D로 뒤집고, 안드로이드 기본 TTS로 영어 발음을 듣습니다.
- **퀴즈 2종** — 뜻을 고르는 4지선다와 철자를 직접 입력하는 스펠링 퀴즈. 힌트를 쓰면 그 문제는 점수에서 빠집니다.
- **오답 노트·집중 복습** — 틀린 단어와 `다시 볼래요`로 표시한 단어를 모아 최대 10문제로 다시 풉니다.
- **복습 주기(SRS)·오늘의 복습** — `1 → 3 → 7 → 14 → 30 → 60`일 간격으로 다음 복습일을 잡고, 홈에서 오늘 복습할 단어를 시작합니다.
- **학습 통계 대시보드** — 최근 7·30일 일별 학습량, 전체/최근 7일 정답률, 연속 학습일, 단어장별 암기율.
- **한국어·영어 UI** — 기기 언어를 따라가고, Android 13 이상에서는 앱별 언어도 고를 수 있습니다.

## 위키 목차

| 페이지 | 내용 |
| --- | --- |
| [학습 가이드](학습-가이드) | 단어장 관리, 단어 추가, CSV 가져오기·내보내기, 플래시카드와 TTS 발음, 4지선다·스펠링 퀴즈, 오답 노트와 집중 복습, 오늘의 복습, 학습 통계, 언어 설정 |
| [SRS 복습 및 통계 규칙](SRS-복습-및-통계-규칙) | 복습 간격 단계, 날짜 경계, 스펠링 채점·힌트 정책, 연속 학습일·정답률·암기율 계산 |
| [아키텍처 및 DB 스키마](아키텍처-및-DB-스키마) | 기술 스택, 저장소·패키지 구조와 계층 규칙, 수동 DI, Room DB v1→v4 테이블·마이그레이션, 테스트 전략, 빌드·CI |
| [릴리스 히스토리](릴리스-히스토리) | `v0.0.1` \~ `v0.3.0` 릴리스 태그·날짜·주요 변경사항 |

## 설치

- 최신 APK는 [Releases](https://github.com/hanjoongcho/vocabook/releases/latest)에서 `app-release.apk`로 내려받습니다. 첫 릴리스는 [v0.0.1](https://github.com/hanjoongcho/vocabook/releases/tag/v0.0.1)입니다.
- 릴리스는 `v*` 형식의 SemVer 태그로 배포되며, 태그를 푸시하면 GitHub Actions가 단위 테스트와 서명된 릴리스 APK 빌드를 거쳐 Release에 APK를 자동 첨부합니다.
- 최소 지원 버전은 Android 8.0(API 26)입니다. Android Studio에서 저장소를 열고 `Run`을 실행하거나 `./gradlew assembleDebug`로 직접 빌드할 수도 있습니다.

## 이 위키의 기준

모든 수치·규칙·날짜는 2026-12-06 기준 `hanjoongcho/vocabook` `origin/main`의 실제 코드와 GitHub 릴리스 데이터를 직접 확인해 작성했습니다. 코드는 커밋 `2de4619`에서 확인했고, 그 뒤 `main`에 올라온 `a7e758a`는 README 문서 변경뿐이라 코드 내용은 같습니다. 코드와 위키가 어긋나면 코드가 기준입니다.

- 저장소: <https://github.com/hanjoongcho/vocabook>
- 이슈: <https://github.com/hanjoongcho/vocabook/issues>
- 릴리스: <https://github.com/hanjoongcho/vocabook/releases>
