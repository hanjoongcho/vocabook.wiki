[Home](Home-en) · [한국어](학습-가이드)

# Study Guide

This page walks through what the app actually does, screen by screen. The rules behind the review intervals, grading, and stats are on [SRS & Stats Rules](SRS-and-Stats-Rules).

## 1. First launch

- On first launch the app creates an **기초 필수 영단어** (essential basic words) deck with **10** sample words (`apple`, `book`, `water`, `friend`, `school`, `happy`, `travel`, `morning`, `music`, `family`).
- The deck name comes from a string resource (`sample_deck_name`) and follows the device language, while the sample meanings and memos are study content and stay in Korean.
- The sample is seeded only when the database is created. It does not come back unless you uninstall and reinstall, so you can delete the whole deck if you do not want it.

## 2. Home screen

From top to bottom the home screen shows these cards.

| Card | What it shows | Tapping it |
| --- | --- | --- |
| My progress | `%1$d words in total` · `%1$d words memorized` · progress `%` | — |
| Study stats | `%1$d-day streak · %2$d%% accuracy` | The study stats dashboard |
| Today's review | `%1$d words due for review`, or `Nothing to review today` when 0 | `Start review` opens Today's review flashcards |
| Missed words | How many misses are waiting (`%1$d missed`) | The missed words list |
| Study all words | The word count across every deck | Pick an answer type, then flashcards or a quiz |
| My decks | Each deck's `%1$d words`, `%1$d memorized`, and progress | The deck detail screen |

- The `Today's review` card appears when there is at least one word, and the `Missed words` card when there are words or waiting misses.
- The answer type you pick under `Study all words` (`Multiple choice` / `Spelling`) is stored on the device and kept after restarting the app.
- The study stats card is always shown, even with no records yet.

## 3. Deck management

- Create a deck with the **`New deck`** button on the right of `My decks`. The name cannot be empty.
- The deck card's **more (⋮)** menu offers `Rename` and `Delete deck`.
- Deleting a deck deletes its words too, after a confirmation dialog that says the deck and its words will be deleted and that this cannot be undone.
- A deck's detail screen shows `%1$d words · %1$d memorized` at the top, then `Add word`, `Flashcards`, `Quiz` (or `Spelling quiz` when that answer type is selected), `Import CSV`, `Export CSV`, and that deck's missed words card.

## 4. Adding and editing words

- `Add word` (or `Add word` on the deck detail screen) opens the editor.

| Field | Required | Example |
| --- | --- | --- |
| Term | Required | `vocabulary` |
| Meaning | Required | `어휘, 단어` |
| Example (optional) | — | `Reading builds your vocabulary.` |
| Memo (optional) | — | `pronounced vuh-KAB-yuh-lair-ee` |

- If the term or meaning is empty the app blocks the save with `Enter both the word and its meaning`.
- A word with the **same spelling** cannot be stored twice in the same deck; the app says the word is already in that deck. Spelling comparison is case-sensitive. The same word can live in different decks.
- Tap the `Memorized` / `Needs review` badge on a word row to change its state directly. It is the same value as `Got it` / `Review again` on flashcards.
- Each word row also shows when it is next due: `Review today` if the date has passed, otherwise `Review in %1$d days`.
- The row's more (⋮) menu offers `Edit` and `Delete`; deleting goes through a confirmation dialog.
- Editing a word's content leaves its review schedule untouched. The schedule changes only when you rate the word on a flashcard or in a quiz.

## 5. CSV import and export

- `Import CSV` and `Export CSV` on a deck detail screen use the Android file picker (SAF). The app never asks for whole-storage permission; it reads or writes only the file you pick.
- The format is a header line followed by data lines.

  ```csv
  word,meaning,example,memo
  apple,a round fruit with red or green skin,I eat an apple every morning.,plural: apples
  triage,"sorting patients by urgency, severity","Nurses triage patients first.","also a noun"
  ```

- Values containing commas, line breaks, or double quotes are wrapped in double quotes and inner `"` becomes `""` (standard CSV). Files with a UTF-8 BOM, CRLF/LF/CR line breaks, and blank lines are all read as-is.
- If the first line is a header, the columns are matched by name. All of these aliases are accepted.

| Column | Accepted header names |
| --- | --- |
| Term | `word`, `words`, `term`, `english`, `단어`, `영단어` |
| Meaning | `meaning`, `definition`, `뜻`, `의미` |
| Example | `example`, `examples`, `sentence`, `예문`, `예시` |
| Memo | `memo`, `note`, `notes`, `메모`, `노트` |

- Without a header the columns are read as `word,meaning,example,memo`.
- Lines with an empty term and words **already in the deck (ignoring case)** are skipped, and the app reports both counts (`Imported %1$d words and skipped %2$d`).
- Imported words start with `next_review_at = 0` (due right away), so they are targets of the first `Today's review`.
- Export writes the deck's words with the `word,meaning,example,memo` header, and names the file after the deck (`<deck name>.csv`).
- If the file cannot be read or written, the app says so instead of failing silently.

## 6. Flashcards and pronunciation

- There are two entry points: `Study all words › Flashcards` on the home screen (every deck mixed together) and `Flashcards` on a deck detail screen (that deck only).
- Tapping a card flips it in 3D between the term and the meaning, example, and memo. The progress label at the top is `current / total`.
- **`Play pronunciation`** reads the term with the Android system TTS. The language is fixed to English (`Locale.US`) because that is the study target, and the rate is slightly slow at `0.9`. On a device without TTS the app says it cannot play English pronunciation.
- **`Got it`** stores the word as memorized, and **`Review again`** sends it back to needs-review. Both move on to the next card and reschedule the word.
- Words marked `Review again` also go into the missed words list.
- After the last card the app reports that the flashcard round is finished, returns to the screen you came from, and adds the cards viewed and the newly memorized count to that day's study record.

## 7. Quizzes

### Answer type

Pick `Multiple choice` or `Spelling` under `Answer type` on the home screen or a deck detail screen. The choice is stored on the device (`SharedPreferences` `vocabook_settings` / `quiz_input_mode`) and kept after restarting the app.

### Multiple choice

- **Up to 10 questions** are drawn at random from the selected deck (or all words). A deck with fewer than 10 words asks as many as it has.
- The choices are the meanings of four different words, and the correct position is shuffled every time. Choices are de-duplicated by meaning so that two words with the same meaning cannot produce the same choice twice.
- Building the choices needs **four different words with four different meanings**. Otherwise the app explains that at least 4 words are needed, shows the current count, and offers a way to add words.
- Answering shows correct/incorrect immediately by color, and a wrong answer also reveals the correct meaning.

### Spelling

- You see the meaning (and an example with the answer masked as `___`) and type the English spelling. Submit with the keyboard `Done` or the `Submit` button.
- **A single word with a meaning** is enough to start. Words without a meaning are left out of the quiz.
- **`Hint`** shows the first letter and the letter count in the form `v _ _ _ _ _ _ _ _ _`. Word boundaries stay as spaces, and hyphens and apostrophes stay visible.
- Using the hint warns on screen that the question will not count toward the score. **A question answered correctly with a hint does not count toward the score and is not added to missed words.** Using a hint and getting it wrong is a miss, so it is recorded in missed words.
- The grading rules (case, spaces, hyphens) are in [SRS & Stats Rules › Spelling grading](SRS-and-Stats-Rules#5-spelling-grading).

### Result screen

- After the last question the result screen shows the number correct, the accuracy percentage, and an encouraging line, with `Try again` starting a fresh round.
- There are three encouraging lines. If every scored answer was correct: `Perfect! You knew every word.` If the only non-scoring answers were hinted correct ones: `You spelled them all correctly. Try without hints next time?` Otherwise: `Nice work! A little more review will help.`
- If any question used a hint, the screen adds `%1$d questions answered with a hint didn't count toward your score` (with the actual count).
- Both answer types share the same result screen.

## 8. Missed words and focused review

### Where misses come from

- Words missed in the multiple-choice and spelling quizzes
- Words marked `Review again` on a flashcard
- Words answered with a hint and missed in the spelling quiz

A word that was released after a correct answer comes back on the list if you miss it again.

### The missed words screen

- The `Missed words` card on the home screen counts every deck's misses; the card on a deck detail screen counts only that deck's. With nothing waiting it says `No missed words to review`.
- The list is ordered by **most misses** (then the most recent miss). Each entry shows the term, meaning, `%1$d misses`, `Last missed %1$s`, and `Last answer: '…'`. Entries marked from a flashcard show `Flashcard 'Review again'` instead of the last answer.
- Missing the same word again keeps one row and only raises the count.
- `Done` releases a single entry, and `Clear all` releases the waiting misses in the range you are looking at after a confirmation dialog. **Releasing keeps the miss count and the last-miss history.**
- Dates follow the device language format (Korean `2026.12.06`, English `Dec 6, 2026`).

### Focused review

- `Start focused review (%1$d questions)` draws **up to 10 questions without duplicates** from the waiting misses. Questions come only from missed words, while the choices are filled from all words.
- The answer type is **fixed to multiple choice**. The missed words screen has no answer type selector.
- A correct answer releases that word from the list; a miss raises its count.
- At the end `Review results` shows the number correct and accuracy, with a way back to the list or another round.
- With fewer than 4 words in total, the app explains that it cannot build the choices.

## 9. Today's review

- The `Today's review` card on the home screen shows how many words are due. It counts words whose due date (that day's midnight) has arrived.
- `Start review` puts those words into a flashcard session **ordered by the earliest due time**.
- Each `Got it` / `Review again` immediately sets the next review date. After the last card the app reports that today's review is finished and returns home.
- Missing a day does not lose the target: a word that became due stays due until you review it.
- How the interval grows and shrinks is laid out in [SRS & Stats Rules](SRS-and-Stats-Rules).

## 10. Study stats dashboard

Open it from the `Study stats` card on the home screen. The screen title is `Study stats` and the subtitle is `Your recent study pace and accuracy`.

- **Daily study bar chart** — switch between `Last 7 days` and `Last 30 days`. A bar is that day's `quiz questions answered + flashcards viewed`. If you have not studied today yet, today's bar is 0, and `Peak %1$d a day` labels the axis maximum. The chart is drawn with Compose `Canvas`, without a chart library.
- **Accuracy** — `Overall accuracy` and `7-day accuracy` side by side, each with its `%1$d / %2$d questions` denominator.
- **Day streak** — if there is a record today it counts from today, otherwise from yesterday backwards through the days you studied. Missing today does not break a streak that ran through yesterday.
- **Study days** — the number of days with a record.
- **Memorized by deck** — each deck's `%1$d of %2$d memorized` and percentage.
- With no study records at all, an empty-state card appears instead of the chart.

## 11. Language settings

- Every user-facing string lives in `res/values/strings.xml` (Korean) and `res/values-en/strings.xml` (English), and the app never forces a locale. An English device shows English; any other language falls back to Korean.
- On Android 13 (API 33) and later you can set a **per-app language** in Settings → Apps → vocabook → Language (`ko` and `en` are registered in `res/xml/locales_config.xml`).
- Snackbars, dialogs, accessibility labels, and the CSV file name all come from resources, and dates use the device language's format.
- TTS pronunciation stays on `Locale.US` regardless of the UI language, because English is the study target.

## 12. Where data is stored

- Every word, deck, miss, review schedule, and study record lives in the on-device Room DB `vocabook.db`. There is no server, no account, and no network.

| Table | What it holds |
| --- | --- |
| `decks` | Decks |
| `words` | Words and their review schedule (due date, interval, mastery, last review time) |
| `wrong_answers` | Missed words (one row per word) |
| `study_logs` | Daily study summary (one row per date) |

- Only the quiz answer type is kept in `SharedPreferences` (`vocabook_settings` / `quiz_input_mode`).
- Uninstalling the app deletes the DB and the settings together. There is no built-in backup yet, so export any deck you want to keep with `Export CSV`.
- Table definitions and migrations are in [Architecture & Database](Architecture-and-Database).
