# Processing Log: Ibn Juzayy's Tafsir Introductions (at-Tashil li-'Ulum at-Tanzil), English lessons

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Source: YouTube playlist PLIOnWT8NHksO8GbnQoL-YhDgo2zkOMjO7 (Ibn Ashur Centre), 12 videos, about 16.2 h, downloaded as mp3 on 2026-12-12.
- Whisper large-v3 (faster-whisper 1.2.1) on the local GTX 1070 Ti, `int8_float32`, beam 5, word timestamps, no VAD, `condition_on_previous_text` off, no hotwords, language `auto` (English lessons with Arabic quotations).
- Local GPU only (Talip, 2026-12-12: no Kaggle until he says so).

## Timeline

- 2026-12-12 14:09-16:04: Whisper, lessons 1-12, right after al-Waraqat in the same chain.
- 2026-12-12 evening: `repair_language.py`, `review_language.py --apply`, `consolidate_whisper.py --apply`, `validate.py` (11 OK, 1 flagged).

## Problems and Findings

- **English speech written as Arabic (language `auto`):** 80 marked passages; 38 were transcribed again as English, the rest kept (Arabic recitation, or the English reading was weak); `review_language.py` put 4 of the 38 back. Most passages were in lessons 9-12, where the teacher reads and discusses much Arabic text.
- **Lesson 12 flagged:** the word "etrog" 8 times in a row at about 65.5 min, in a passage on the citron (al-utrujja) of the hadith; probably a short Whisper loop around a real word. Left as is.

## Not checked

- Nothing was listened to. Short wrong-language bits (under 12 Arabic words) are not searched for. Topics are the YouTube titles, not checked against the text.
- No second Whisper run: a second opinion needs another compute type (float16), which the local card cannot do, and Kaggle was not to be used.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 12 lessons, 2026-12-12 to 2026-12-12, mean runtime 0.6 min
- Model large-v3; language setting not recorded; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 12 transcripts in the text folder, 24 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 12 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 82 min |  | 2026-12-12 15:58, without VAD | 0.5 min | 10320 | 125 | 0.91 | OK |  |  |
| 2 | 76 min |  | 2026-12-12 15:59, without VAD | 1.0 min | 10161 | 134 | 0.91 | OK |  |  |
| 3 | 80 min |  | 2026-12-12 15:59, without VAD | 0.6 min | 9805 | 123 | 0.91 | OK |  |  |
| 4 | 72 min |  | not recorded | not recorded | 9327 | 129 | 0.92 | OK |  |  |
| 5 | 60 min |  | not recorded | not recorded | 7856 | 130 | 0.91 | OK |  |  |
| 6 | 79 min |  | 2026-12-12 16:01, without VAD | 0.4 min | 11290 | 143 | 0.91 | OK |  |  |
| 7 | 80 min |  | not recorded | not recorded | 10482 | 130 | 0.91 | OK |  |  |
| 8 | 77 min |  | not recorded | not recorded | 10190 | 131 | 0.92 | OK |  |  |
| 9 | 103 min |  | 2026-12-12 16:02, without VAD | 0.2 min | 16546 | 161 | 0.91 | OK |  |  |
| 10 | 90 min |  | 2026-12-12 16:03, without VAD | 0.7 min | 12210 | 136 | 0.91 | OK |  |  |
| 11 | 83 min |  | 2026-12-12 16:04, without VAD | 1.0 min | 11006 | 132 | 0.90 | OK |  |  |
| 12 | 88 min |  | 2026-12-12 16:04, without VAD | 0.5 min | 11724 | 134 | 0.92 | FLAGGED: 1-word loop 8x at 65.5 min |  |  |
<!-- TABLE END -->
