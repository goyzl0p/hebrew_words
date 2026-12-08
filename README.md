<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Hebrew · 576 Words">
</picture>

[![Live](https://img.shields.io/badge/live-open-c8654d?style=flat-square)](https://goyzl0p.github.io/hebrew_words/)
![Offline](https://img.shields.io/badge/offline-yes-6b8e4e?style=flat-square)
![No build](https://img.shields.io/badge/build-none-2d7d8c?style=flat-square)

</div>

> **Mission:** A small offline trainer for the most useful Hebrew words. Ten parts of speech, five levels, and a progress map that shows where to go next.

---

## 1. At a Glance

| Fact | Value |
|---|---|
| **Words** | 576, A1–A2 |
| **Parts of speech** | 10 |
| **Levels** | 5, from basics to rare |
| **Audio** | 576 bundled mp3 files |
| **Build** | none |
| **Network** | not needed |

---

## 2. Quick Start

1. Open [the app](https://goyzl0p.github.io/hebrew_words/).
2. Pick a part of speech and a level in **Filters**.
3. Type the word letter by letter, right to left.
4. Fix only the red cells after a mistake.
5. Review learned words in **Review**.
6. Open **Progress** to find weak categories.

---

## 3. Screens

| Screen | What it does |
|---|---|
| **Learn** | Shows an emoji, the meaning, audio and letter cells. |
| **Practice** | Asks for the word or the meaning, in both directions. |
| **Words** | The full list with search, checkboxes, sort and accuracy. |
| **Progress** | A part-of-speech × level map, streak, accuracy and 30-day history. |

### Filters

The Filters sheet holds the part of speech, the level and their counts. **Select all** and **Clear** work on the current filter. **Reset filter** returns everything.

### Settings

Theme, emoji, transliteration, interface language and reset progress. The theme can follow the system.

---

## 4. For Developers

The dictionary lives in `vocabulary/*.json`. One file per part of speech.

```json
{"hebrew":"לחם","hebrewNikud":"לֶחֶם","translit":"лехем","translitEn":"lechem",
 "ru":"хлеб","en":"bread","pos":"noun","level":1,"emoji":"🍞","topic":"food"}
```

Build the data and the audio:

```fish
python3 tools/build-data.py
pip install edge-tts
python3 tools/build-audio.py
```

<details>
<summary>Storage keys</summary>

`hebrew_v3_learned`, `hebrew_v3_stats`, `hebrew_v3_selected`, `hebrew_v3_history`, `hebrew_v3_pos`, `hebrew_v3_level`, `hebrew_v3_sort`, `hebrew_v3_lang`, `hebrew_v3_keyboard`, `hebrew_v3_emoji`, `hebrew_v3_translit`, `hebrew_v3_reverse`, `hebrew_v3_script`, `hebrew_theme_v1`.

</details>

---

## 5. Limits

- No spaced repetition: the practice queue is random.
- Progress lives only in the browser.
- The mp3 files take about 7 MB.

---

## 6. Roadmap

- [ ] Spaced repetition.
- [ ] Progress sync between devices.
- [ ] Import of the old `hebrew100_*` progress.

---

*Offline by design. No account, no server, no tracking.*
