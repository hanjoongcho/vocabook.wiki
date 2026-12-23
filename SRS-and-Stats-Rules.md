[한국어](SRS-복습-및-통계-규칙) · **English** · [Home](Home-en)

# SRS & Stats Rules

> **This wiki page is a mirror.** The canonical document (SSOT) is [`docs/srs-and-stats-rules.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/srs-and-stats-rules.en.md) in the repository; where this page differs, the repository document wins.

## Summary

- **Stored schedule** — each word keeps `next_review_at` (midnight of the due day, epoch millis), `review_interval_days`, `mastery_level` (0–6), and `last_reviewed_at`. Every evaluation goes through the pure function `ReviewScheduler.schedule(current, result, now, zoneId)`, and saving happens only in `VocabookRepository.recordReview(wordId, result)`.
- **Interval ladder** — `INTERVAL_STEPS_DAYS = [1, 3, 7, 14, 30, 60]` days maps 1:1 to mastery levels 0–6. A correct answer raises the level by one and sets the interval of the new level; at the top level (6) it stays 60 days.
- **Three results** — `Remembered` (`Got it`, correct quiz/focused-review answer): level +1 (max 6), interval of the new level · `Forgot` (`Review again`, wrong quiz answer, hinted spelling that is wrong): level −1 (never below 0), 1 day · `Hinted` (spelling right with a hint): level unchanged, 1 day, counts toward no score and goes to no missed-words entry.
- **Date boundary** — **midnight in the device time zone**. `isDue` is `next_review_at <= today's midnight`, and a word that became due stays due the next day too. `next_review_at = 0` means "ready to review now".
- **Spelling grading** — case, leading/trailing spaces, and runs of spaces between words (tabs included) are ignored; hyphens, apostrophes, spaces between letters, and the presence or absence of a space between words are part of the spelling.
- **Hint** — shows only the first letter and the letter count (`v _ _ _ _ _ _ _ _ _`). A hinted question never enters `correctCount` even when the spelling is right, and never enters the missed-words notebook. A hinted and wrong spelling is simply wrong.
- **Study stats** — dates are local dates (`yyyy-MM-dd`) in the device time zone; the chart covers the last 7 or 30 days including today, with no-record days at 0. Bar height is `questions answered + flashcards viewed`.
- **Accuracy** — `correct × 100 ÷ answered`, floored to an integer. Overall accuracy sums every day; last-7-day accuracy always covers the last 7 days regardless of the chart range.
- **Day streak** — count back from today when today has a record, otherwise from yesterday. Not studying yet today does not break a streak that reached yesterday.
- **When it is saved** — study records are added once per finished round (quiz/focused review call `recordQuizSession` at the last question; flashcards/Today's review call `recordFlashcardSession` at the last card). Nothing is stored per question.

The rule tables, date-boundary examples, hint and grading examples, review walkthrough, and the files that define each rule are in the canonical document [`docs/srs-and-stats-rules.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/srs-and-stats-rules.en.md).
