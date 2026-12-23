[한국어](학습-가이드) · **English** · [Home](Home-en)

# Study Guide

> **This wiki page is a mirror.** The canonical document (SSOT) is [`docs/study-guide.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/study-guide.en.md) in the repository; where this page differs, the repository document wins.

## Summary

- **First launch** — 100 elementary starter words arrive as four themed decks (Animals & Nature · School & Family · Food & Home · Actions, Colors & Feelings, 25 words each). They are seeded once, and an existing install fills in only the missing decks (`starter_decks_100_seeded`).
- **Home screen** — from top to bottom: learner profile, your progress, study stats, Today's review, Missed words, Study all words, and My decks.
- **Learner profile (photo · name)** — set the name and photo on the card at the top of Home. The photo is picked with `PickVisualMedia`, dragged and pinched (1–4×) into place, and cropped to a 512×512 JPEG in app-internal storage (`filesDir/vocabook_profile/`). With a name set, the home card, quiz results, and flashcard completion screen address the learner by name.
- **Decks and words** — create, rename, and delete decks (deleting removes their words too); add, edit, and delete words with term and meaning (required) plus example and memo (optional); switch each word between `Memorized` and `Needs review`. The same spelling cannot be stored twice in one deck.
- **Clipboard JSON fill** — copy a `{"word", "meaning", "example", "memo"}` JSON object and open **Add word** to pre-fill the four fields (code blocks allowed; editing an existing word never reads the clipboard).
- **CSV import and export** — a `word,meaning,example,memo` header plus data rows, accepting Korean and English header aliases, a UTF-8 BOM, and quoted commas or line breaks. Lines with an empty term and duplicate words (case-insensitive) are skipped.
- **Flashcards** — tap a card to flip it in 3D and use `Play pronunciation` for the Android system TTS (US English, 0.9× speed). `Got it` and `Review again` change the memorized state and the review schedule.
- **Quizzes** — answer input is `Multiple choice` (four meanings as choices, 4 words needed) or `Spelling` (meaning plus an example with the word masked as `___`, 1 word enough). Hint shows the first letter and letter count; a question answered with a hint leaves both the score and the missed-words notebook.
- **Missed words and focused review** — quiz misses and `Review again` words collect here, most-missed first. Focused review draws up to 10 multiple-choice questions from the waiting misses.
- **Today's review** — due words (due at midnight of their due day) appear as flashcards in earliest-due order.
- **Study stats** — a last-7-day/30-day daily bar chart, overall and last-7-day accuracy, day streak, study days, and memorized ratio per deck.
- **Language and storage** — strings come in `values/strings.xml` (Korean) and `values-en/strings.xml` (English), with Android 13+ per-app language under Settings → Apps → VocaBook → Language. Data lives in the Room DB `vocabook.db`, `SharedPreferences`, and an app-internal photo file.

The full screen-by-screen usage, CSV examples and alias table, flashcard/quiz/missed-words/Today's review/study stats wording and behaviour are in the canonical document [`docs/study-guide.en.md`](https://github.com/hanjoongcho/vocabook/blob/main/docs/study-guide.en.md).
