<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Hebrew · 576 Words">
</picture>

[![Live](https://img.shields.io/badge/live-open-c8654d?style=flat-square)](https://goyzl0p.github.io/hebrew_words/)
![Offline](https://img.shields.io/badge/offline-yes-6b8e4e?style=flat-square)
![No build](https://img.shields.io/badge/build-none-2d7d8c?style=flat-square)

</div>

## What is inside

- 576 words at A1–A2 level.
- 10 parts of speech and 5 difficulty levels.
- Letter-by-letter learning, two-way practice, word list, progress map.
- Ready audio, on-screen keyboard, offline.

## Quick start

1. Pick a part of speech and a level in **Filters**.
2. Type the word letter by letter from right to left.
3. On a mistake fix only the red cells.
4. Practise learned words in **Review**.
5. Open **Progress** to find weak categories.

## Filters

- The Filters sheet: part of speech, level, counts.
- **Select all** and **Clear** work on the current filter.
- **Reset filter** returns all parts of speech and levels.

## Learn

- The card shows an emoji, the meaning, audio and letter cells.
- The last letter turns into its final form.
- On a mistake correct letters stay. Fix only the red cells.

## Review

- **Practice:** translation → Hebrew or Hebrew → translation. Russian and English answers are accepted.
- **Words:** the full list, search, checkboxes, sort, accuracy.
- **Progress:** a part-of-speech × level map, streak, accuracy, 30-day history.

## Settings

- Theme: light, dark, system.
- Emoji: on / off.
- Transliteration: on / off.
- Interface language: Russian or English.
- Reset progress.

## Speech

- Ready mp3 files live in `audio/`, voice `he-IL-HilaNeural`.
- The slow button plays the same file at 0.75.
- If a file is missing, the system voice is used.

## For developers

<details>
<summary>Data, build, storage</summary>

Dictionary sources: `vocabulary/*.json`, one file per part of speech.

```json
{"hebrew":"לחם","hebrewNikud":"לֶחֶם","translit":"лехем","translitEn":"lechem",
 "ru":"хлеб","en":"bread","pos":"noun","level":1,"emoji":"🍞","topic":"food"}
```

- `pos`: `noun`, `verb`, `adj`, `adv`, `num`, `pron`, `part`, `prep`, `interj`, `conj`.
- `level`: 1–5, where 1 is the basics and 5 is rare or literary.

Build:

```fish
python3 tools/build-data.py
pip install edge-tts
python3 tools/build-audio.py
```

`localStorage` keys: `hebrew_v3_learned`, `hebrew_v3_stats`, `hebrew_v3_selected`, `hebrew_v3_history`, `hebrew_v3_pos`, `hebrew_v3_level`, `hebrew_v3_sort`, `hebrew_v3_lang`, `hebrew_v3_keyboard`, `hebrew_v3_emoji`, `hebrew_v3_translit`, `hebrew_v3_reverse`, `hebrew_v3_script`, `hebrew_theme_v1`.

Version 2 keys (`hebrew100_*`) are no longer read.

</details>

## Limits

- No spaced repetition: the practice queue is random.
- Progress lives only in the browser.
- The mp3 files take about 7 MB. New words must be voiced by the script.
