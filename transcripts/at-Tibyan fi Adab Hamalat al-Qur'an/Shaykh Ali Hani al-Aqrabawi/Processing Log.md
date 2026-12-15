# Processing Log: at-Tibyān fī Ādāb Ḥamalat al-Qurʾān (an-Nawawī)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

## Timeline
- 2026-11-23 05:10 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-29.
- 2026-11-24 07:24 (local): Topics and file names: suggested from the Whisper transcripts with scripts/lesson_topics.py (DeepSeek on OpenRouter), read through by Claude, applied with rename_lessons.py.

## Problems and Findings

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 29 lessons, 2026-11-22 to 2026-11-23, mean runtime 15.9 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 29 transcripts in the text folder, 29 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 32 min |  | 2026-11-22 21:42, without VAD | 14.7 min | 3871 | 120 | 0.97 | OK |  |  |
| 2 | 51 min |  | 2026-11-22 21:56, without VAD | 13.9 min | 5713 | 113 | 0.97 | OK |  |  |
| 3 | 54 min |  | 2026-11-22 22:11, without VAD | 14.9 min | 6338 | 118 | 0.96 | OK |  |  |
| 4 | 46 min |  | 2026-11-22 22:26, without VAD | 15.3 min | 5807 | 126 | 0.96 | OK |  |  |
| 5 | 45 min |  | 2026-11-22 22:41, without VAD | 14.4 min | 5303 | 119 | 0.96 | OK |  |  |
| 6 | 57 min |  | 2026-11-22 22:55, without VAD | 13.9 min | 6832 | 120 | 0.96 | OK |  |  |
| 7 | 50 min |  | 2026-11-22 23:07, without VAD | 12.1 min | 6042 | 121 | 0.96 | OK |  |  |
| 8 | 57 min |  | 2026-11-22 23:22, without VAD | 15.7 min | 6492 | 114 | 0.97 | OK |  |  |
| 9 | 49 min |  | 2026-11-22 23:34, without VAD | 11.7 min | 5670 | 115 | 0.96 | OK |  |  |
| 10 | 52 min |  | 2026-11-22 23:48, without VAD | 13.5 min | 6272 | 120 | 0.96 | OK |  |  |
| 11 | 53 min |  | 2026-11-23 00:04, without VAD | 15.8 min | 6606 | 125 | 0.96 | OK |  |  |
| 12 | 44 min |  | 2026-11-23 00:16, without VAD | 12.9 min | 5540 | 125 | 0.96 | OK |  |  |
| 13 | 45 min |  | 2026-11-23 00:30, without VAD | 13.7 min | 5387 | 120 | 0.96 | OK |  |  |
| 14 | 54 min |  | 2026-11-23 00:47, without VAD | 16.7 min | 6592 | 121 | 0.96 | OK |  |  |
| 15 | 52 min |  | 2026-11-23 01:04, without VAD | 17.4 min | 6458 | 123 | 0.96 | OK |  |  |
| 16 | 51 min |  | 2026-11-23 01:17, without VAD | 12.4 min | 6224 | 121 | 0.97 | OK |  |  |
| 17 | 52 min |  | 2026-11-23 01:35, without VAD | 18.9 min | 6091 | 117 | 0.96 | OK |  |  |
| 18 | 50 min |  | 2026-11-23 01:52, without VAD | 16.1 min | 5938 | 119 | 0.97 | OK |  |  |
| 19 | 55 min |  | 2026-11-23 02:06, without VAD | 14.8 min | 6916 | 126 | 0.96 | OK |  |  |
| 20 | 51 min |  | 2026-11-23 02:20, without VAD | 13.4 min | 6432 | 125 | 0.96 | OK |  |  |
| 21 | 53 min |  | 2026-11-23 02:39, without VAD | 19.1 min | 6594 | 125 | 0.96 | OK |  |  |
| 22 | 49 min |  | 2026-11-23 03:00, without VAD | 20.9 min | 6096 | 126 | 0.96 | OK |  |  |
| 23 | 50 min |  | 2026-11-23 03:15, without VAD | 15.5 min | 5673 | 114 | 0.95 | OK |  |  |
| 24 | 54 min |  | 2026-11-23 03:33, without VAD | 17.8 min | 6484 | 121 | 0.96 | OK |  |  |
| 25 | 70 min |  | 2026-11-23 03:56, without VAD | 23.2 min | 8926 | 127 | 0.96 | OK |  |  |
| 26 | 68 min |  | 2026-11-23 04:18, without VAD | 21.5 min | 8488 | 124 | 0.97 | OK |  |  |
| 27 | 77 min |  | 2026-11-23 04:40, without VAD | 22.3 min | 10095 | 130 | 0.95 | OK |  |  |
| 28 | 39 min |  | 2026-11-23 04:51, without VAD | 10.7 min | 5342 | 135 | 0.95 | OK |  |  |
| 29 | 69 min |  | 2026-11-23 05:10, without VAD | 19.3 min | 8605 | 125 | 0.95 | OK |  |  |
<!-- TABLE END -->
