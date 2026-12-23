**한국어** | [English](SRS-and-Stats-Rules) · [홈](Home)

# SRS 복습 및 통계 규칙

> **이 위키 페이지는 미러입니다.** 정본(SSOT)은 저장소 문서 [`docs/srs-and-stats-rules.ko.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/srs-and-stats-rules.ko.md)이며, 내용이 다르면 저장소 문서가 기준입니다.

## 요약

- **일정 저장** — 단어마다 `next_review_at`(예정일의 자정, epoch millis) · `review_interval_days` · `mastery_level`(0\~6) · `last_reviewed_at`을 둡니다. 모든 평가는 `ReviewScheduler.schedule(current, result, now, zoneId)` 순수 함수를 거치고, 저장은 `VocabookRepository.recordReview(wordId, result)` 하나로 합니다.
- **간격 단계** — `INTERVAL_STEPS_DAYS = [1, 3, 7, 14, 30, 60]`일이 숙련도 0\~6과 1:1입니다. 정답은 숙련도를 하나 올려 **올라간 단계의 간격**으로, 최고 단계(6)에서는 60일을 유지합니다.
- **평가 결과 3가지** — `Remembered`(`외웠어요`, 퀴즈·집중 복습 정답): 숙련도 +1(최대 6), 올라간 간격 · `Forgot`(`다시 볼래요`, 퀴즈 오답, 힌트를 쓰고 틀린 스펠링): 숙련도 −1(0 아래로 안 내려감), 1일 · `Hinted`(힌트를 쓰고 철자를 맞힌 스펠링): 숙련도 그대로, 1일 뒤, 점수 반영 안 함, 오답 노트에 넣지 않음.
- **날짜 경계** — 기기 시간대의 **자정**입니다. `isDue`는 `next_review_at <= 오늘 자정`이고, 예정일이 지난 단어는 하루가 지나도 계속 복습 대상으로 남습니다. `next_review_at = 0`은 "바로 복습 가능"입니다.
- **스펠링 채점** — 대소문자·앞뒤 공백·낱말 사이 연속 공백(탭 포함)은 무시하고, 하이픈·아포스트로피·글자 사이 공백·낱말 사이 공백 유무는 철자의 일부로 봅니다.
- **힌트** — 첫 글자와 글자 수만 보여 줍니다(`v _ _ _ _ _ _ _ _ _`). 힌트를 쓴 문제는 철자를 맞혀도 `correctCount`에 들어가지 않고 오답 노트에도 넣지 않습니다. 힌트를 쓰고 틀리면 그냥 오답입니다.
- **학습 통계** — 날짜는 기기 시간대 로컬 날짜(`yyyy-MM-dd`), 그래프는 오늘을 포함한 최근 7일 또는 30일이고 기록이 없는 날은 0입니다. 막대 높이는 `푼 문제 + 본 플래시카드`입니다.
- **정답률** — `정답 수 × 100 ÷ 푼 문제 수`의 내림 정수입니다. 전체 정답률은 모든 날의 합, 최근 7일 정답률은 그래프 구간과 상관없이 최근 7일로 셉니다.
- **연속 학습일(streak)** — 오늘 기록이 있으면 오늘부터, 없으면 어제부터 거슬러 올라가며 기록이 있는 날을 셉니다. 오늘 아직 학습하지 않아도 어제까지 이어졌으면 끊기지 않습니다.
- **저장 시점** — 학습 기록은 판을 마칠 때 한 번만 더합니다(퀴즈·집중 복습은 마지막 문제에서 `recordQuizSession`, 플래시카드·오늘의 복습은 마지막 카드에서 `recordFlashcardSession`). 문제별로는 저장하지 않습니다.

규칙 표, 날짜 경계 예시, 힌트·채점 예시, 복습 흐름 예시, 규칙이 정의된 코드는 정본 문서 [`docs/srs-and-stats-rules.ko.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/srs-and-stats-rules.ko.md)에 있습니다.
