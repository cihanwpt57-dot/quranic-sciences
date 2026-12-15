# Processing Log: Qur'anic Sciences in 30 Days

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

## Timeline
- 2026-12-02 11:31 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-30.
- 2026-12-02 12:09 (local): 2026-12-02: topics by scripts/lesson_topics.py (DeepSeek on OpenRouter); files renamed to the teacher's own part titles with rename_lessons.py (old names in renames.json). All 30 lessons OK in validate.py, no second runs needed.

## Problems and Findings

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 30 lessons, 2026-12-02 to 2026-12-04, mean runtime 4.3 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 30 transcripts in the text folder, 41 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 11 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (repaired)`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Whisper (repaired)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 46 min |  | 2026-12-02 08:19, without VAD | 5.8 min | 7939 | 174 | 0.95 | OK |  |  |
| 2 | 45 min |  | 2026-12-04 07:26, without VAD | 0.5 min | 7775 | 172 | 0.94 | OK |  |  |
| 3 | 47 min |  | 2026-12-04 07:27, without VAD | 0.3 min | 8144 | 172 | 0.94 | OK |  |  |
| 4 | 49 min |  | 2026-12-04 07:27, without VAD | 0.3 min | 8264 | 168 | 0.95 | OK |  |  |
| 5 | 44 min |  | 2026-12-04 07:28, without VAD | 0.6 min | 7322 | 166 | 0.93 | OK |  |  |
| 6 | 44 min |  | 2026-12-04 07:28, without VAD | 0.7 min | 7323 | 165 | 0.93 | OK |  |  |
| 7 | 50 min |  | 2026-12-02 08:58, without VAD | 6.5 min | 8070 | 161 | 0.95 | OK |  |  |
| 8 | 49 min |  | 2026-12-04 07:29, without VAD | 0.6 min | 8455 | 172 | 0.94 | OK |  |  |
| 9 | 48 min |  | 2026-12-04 07:30, without VAD | 0.7 min | 8271 | 171 | 0.94 | OK |  |  |
| 10 | 52 min |  | 2026-12-04 07:31, without VAD | 1.3 min | 8776 | 170 | 0.94 | OK |  |  |
| 11 | 49 min |  | 2026-12-04 07:31, without VAD | 0.5 min | 8363 | 172 | 0.94 | OK |  |  |
| 12 | 49 min |  | 2026-12-02 09:34, without VAD | 7.0 min | 8020 | 164 | 0.95 | OK |  |  |
| 13 | 45 min |  | 2026-12-02 09:40, without VAD | 6.7 min | 7639 | 169 | 0.95 | OK |  |  |
| 14 | 43 min |  | 2026-12-02 09:46, without VAD | 6.0 min | 6946 | 161 | 0.94 | OK |  |  |
| 15 | 46 min |  | 2026-12-04 07:32, without VAD | 0.2 min | 7180 | 155 | 0.93 | OK |  |  |
| 16 | 45 min |  | 2026-12-02 09:59, without VAD | 5.5 min | 7066 | 159 | 0.93 | OK |  |  |
| 17 | 53 min |  | 2026-12-02 10:05, without VAD | 6.8 min | 9341 | 175 | 0.94 | OK |  |  |
| 18 | 47 min |  | 2026-12-02 10:11, without VAD | 5.6 min | 7337 | 158 | 0.92 | OK |  |  |
| 19 | 44 min |  | 2026-12-02 10:17, without VAD | 5.6 min | 7848 | 178 | 0.93 | OK |  |  |
| 20 | 42 min |  | 2026-12-02 10:22, without VAD | 5.2 min | 7191 | 173 | 0.93 | OK |  |  |
| 21 | 53 min |  | 2026-12-02 10:28, without VAD | 6.5 min | 9221 | 174 | 0.94 | OK |  |  |
| 22 | 51 min |  | 2026-12-02 10:35, without VAD | 6.6 min | 8746 | 171 | 0.94 | OK |  |  |
| 23 | 54 min |  | 2026-12-02 10:42, without VAD | 6.7 min | 8911 | 165 | 0.94 | OK |  |  |
| 24 | 56 min |  | 2026-12-02 10:49, without VAD | 7.6 min | 9528 | 170 | 0.94 | OK |  |  |
| 25 | 57 min |  | 2026-12-02 10:56, without VAD | 7.1 min | 8959 | 157 | 0.94 | OK |  |  |
| 26 | 50 min |  | 2026-12-02 11:03, without VAD | 7.0 min | 8199 | 163 | 0.94 | OK |  |  |
| 27 | 47 min |  | 2026-12-02 11:09, without VAD | 5.8 min | 7628 | 163 | 0.95 | OK |  |  |
| 28 | 58 min |  | 2026-12-02 11:17, without VAD | 7.8 min | 8733 | 152 | 0.93 | OK |  |  |
| 29 | 52 min |  | 2026-12-04 07:35, without VAD | 0.2 min | 8688 | 168 | 0.93 | OK |  |  |
| 30 | 53 min |  | 2026-12-02 11:31, without VAD | 6.8 min | 8758 | 165 | 0.93 | OK |  |  |
<!-- TABLE END -->

## Language repair (2026-12-04)

Whisper with language auto had written some English passages as an Arabic or Urdu translation. `repair_language.py` (large-v3, local, int8_float32) transcribed them again as English; `review_language.py` then put back the passages where the teacher really read Arabic (the English run had translated or transliterated the reading). Result: 26 passages (10 min) replaced in 11 lessons (2, 3, 4, 5, 6, 8, 9, 10, 11, 15, 29); every passage with its old and new text is in `Whisper\Raw Data\<lesson>.repair.json` (OneDrive). Not listened to.
