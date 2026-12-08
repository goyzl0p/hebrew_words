# Hebrew · 576 Words — Trainer

[Open the app](https://websamurai01.github.io/hebrewcommonwords/) · [Русская версия](README_RU.md)

A single-page offline app for learning Hebrew words. 576 words at A1–A2 level, 10 parts of speech, 5 difficulty levels. Letter-by-letter learning, memory checks, a searchable word list, a category progress map and a daily history.

---

## Quick start

1. [Open the app](https://websamurai01.github.io/hebrewcommonwords/).
2. Pick a part of speech and a level in the filters. “All” means no limit.
3. On **Learn**, type the shown word letter by letter from right to left.
4. Open **Review** to practise what you learned.
5. Open **Progress** to find weak categories.

The app needs no install and works offline. Fonts are bundled in `fonts/`.

---

## Filters

The filters are shared by learning, practice and the word list. The screen shows only a bar with the current choice and a **Filters** button. The button opens a bottom sheet.

- **Part of speech:** all, nouns, verbs, adjectives, adverbs, numerals, pronouns, particles, prepositions, interjections, conjunctions. Full names, no abbreviations.
- **Level:** all, 1–5. Dot colour: green, yellow, orange, red, black.
- A count next to a name uses the other filter too.
- **Select all** selects every word in the current filter, including unlearned words.
- **Clear** removes the selection in the current filter.
- **Reset filter** returns “all parts of speech” and “all levels”.
- **Show N** closes the sheet.

---

## Learn

The card shows an emoji, the meaning, audio buttons and letter cells.

- Type one letter per cell, from right to left.
- The last letter turns into its final form (מ → ם).
- The answer is checked when every cell is filled.
- On a mistake the red cells stay in place. Correct letters are not erased. Fix only the red cells.
- A correct answer marks the word as learned and adds one new word to today’s history.
- When every word in the filter is learned, a message and a reset button appear.

---

## Review

Three tabs: **Practice**, **Words**, **Progress**.

### Practice

- **“Translation → Hebrew”** shows the meaning; type the word.
- **“Hebrew → Translation”** shows the word; type the meaning. Russian and English answers are accepted.
- A Hebrew prompt can use plain script, niqqud or cursive.
- If words are selected, only they are practised. If nothing is selected, all learned words in the filter are used.
- Selected unlearned words are practised too. They do not become learned.
- “Show answer” records a mistake and puts the word back in the queue.

### Words

- The full dictionary, not only learned words.
- Search by Hebrew, meaning or transliteration.
- A checkbox selects a word for practice.
- A “new” badge marks an unlearned word.
- Sort: in order, hardest first, easiest first.
- A percent and a bar show practice accuracy.

### Progress

The “part of speech × level” map:

- a rectangle shows the learned share of that category;
- colour shows answer accuracy: green ≥ 80%, yellow 50–79%, red < 50%;
- the right column shows learned words and all words of that part of speech;
- the bottom row shows totals per level;
- tapping a cell sets the filter and opens Learn.

History:

- new words per day, last 30 days;
- accuracy per day, last 30 days;
- total learned, day streak, 7-day accuracy.

History is stored per day: new words, correct answers, mistakes.

---

## Settings

The ⚙️ button in the header opens the settings sheet.

- **Theme:** light, dark, system.
- **Emoji:** on / off.
- **Transliteration:** on / off. It appears under the meaning on the Learn card and in the word list.
- **Interface language:** Russian or English.
- **Reset progress:** deletes learned words, statistics and history.

The ⌨️ button in the header toggles the on-screen keyboard.

---

## Speech

- 🔊 and 🐢 buttons on the Learn card and a 🔊 button in the word list.
- Ready mp3 files live in `audio/`, one per word. The voice is `he-IL-HilaNeural`.
- The slow button plays the same file at speed 0.75.
- If a file is missing or the browser cannot play it, the system voice is used.
- On iOS, sound starts only after a tap.

---

## Data

Dictionary sources live in `vocabulary/*.json`. One file per part of speech. Fields:

```json
{
  "hebrew": "לחם",
  "hebrewNikud": "לֶחֶם",
  "translit": "лехем",
  "translitEn": "lechem",
  "ru": "хлеб",
  "en": "bread",
  "pos": "noun",
  "level": 1,
  "emoji": "🍞",
  "topic": "food"
}
```

- `pos`: `noun`, `verb`, `adj`, `adv`, `num`, `pron`, `part`, `prep`, `interj`, `conj`.
- `level`: 1–5, where 1 is the basics and 5 is rare or literary.
- `hebrew` has no niqqud; `hebrewNikud` has full niqqud.
- `translit` and `translitEn` are shown only when the transliteration setting is on, and are also a fallback for speech.
- `audio` is added by the build script and points to `audio/*.mp3`.

Build `js/data.js` from the JSON files:

```fish
python3 tools/build-data.py
```

The script checks fields, levels, parts of speech and duplicates, sorts words by level and part of speech, and adds the audio path.

Generate audio for new words (needs the `edge-tts` package):

```fish
pip install edge-tts
python3 tools/build-audio.py
```

The script skips files that already exist. Change the voice with `VOICE=he-IL-AvriNeural python3 tools/build-audio.py`.

---

## Storage

| Key | Contents |
|---|---|
| `hebrew_v3_learned` | learned words |
| `hebrew_v3_stats` | answer accuracy per word |
| `hebrew_v3_selected` | words selected for practice |
| `hebrew_v3_history` | daily history |
| `hebrew_v3_pos` | part-of-speech filter |
| `hebrew_v3_level` | level filter |
| `hebrew_v3_sort` | word list sort |
| `hebrew_v3_lang` | interface language |
| `hebrew_v3_keyboard` | on-screen keyboard state |
| `hebrew_v3_emoji` | emoji visibility |
| `hebrew_v3_translit` | transliteration visibility |
| `hebrew_v3_reverse` | practice mode |
| `hebrew_v3_script` | Hebrew script style |
| `hebrew_theme_v1` | theme: `light`, `dark` or `system` |

Version 2 keys (`hebrew100_*`) are no longer read. Old progress is not migrated.

---

## Limits

- No spaced repetition. The practice queue is random.
- History lives only in the browser. Clearing site data deletes progress.
- The mp3 files take about 7 MB. New words must be voiced by the script.
- If an audio file is missing, quality depends on system voices.
