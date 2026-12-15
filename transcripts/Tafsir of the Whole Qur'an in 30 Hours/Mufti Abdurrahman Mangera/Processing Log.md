# Processing Log: Tafsir of the Whole Qur'an in 30 Hours

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup
- Recordings: ZamZam Academy YouTube playlist PLTgDm4XwxaRL88bIXJsBxj6hqJTCqIFya ("30 Days with the Qur'an"), 30 videos, downloaded 2026-12-07 with yt-dlp as mp3 (quality 5); one part (juz') of the Qur'an per lesson. Recordings in Proton Drive `#Durūs\Tafsir\Tafsir of the Whole Qur'an in 30 Hours\Mufti Abdurrahman Mangera` (moved there from OneDrive on 2026-12-08 after the run).
- Whisper: faster-whisper 1.2.1, large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language auto (English lessons with Arabic recitation), local GTX 1070 Ti, int8_float32.

## Timeline
- 2026-12-08 04:17 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-30.
- 2026-12-08 (no GPU): validated (30 OK, 0 flagged), so no second runs. Recordings and transcripts renamed to `NNN - Juz' N (<first verse> - <last verse>) [id]` (renames.json); topics = the juz' boundaries of the standard mushaf, checked against the openings of lessons 15 and 30. Overview.html refreshed.

## Problems and Findings
- Lessons 1-30 ran 2026-12-07 23:30 to 2026-12-08 04:17, about 9 min runtime per hour of audio.
- Very fast speech (165-188 words per minute) with high confidence (0.94); nothing flagged.
- Not checked: the text itself (unreviewed machine output); Arabic recitation is written in Latin letters or in Arabic, mixed; whether each lesson really ends at the juz' boundary.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 30 lessons, 2026-12-07 to 2026-12-08, mean runtime 9.6 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 30 transcripts in the text folder, 30 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 58 min |  | 2026-12-07 23:38, without VAD | 7.9 min | 9347 | 162 | 0.93 | OK |  |  |
| 2 | 58 min |  | 2026-12-07 23:47, without VAD | 9.0 min | 9627 | 167 | 0.95 | OK |  |  |
| 3 | 62 min |  | 2026-12-07 23:57, without VAD | 9.8 min | 10593 | 170 | 0.95 | OK |  |  |
| 4 | 59 min |  | 2026-12-08 00:06, without VAD | 8.8 min | 10194 | 172 | 0.94 | OK |  |  |
| 5 | 63 min |  | 2026-12-08 00:15, without VAD | 9.6 min | 11054 | 175 | 0.95 | OK |  |  |
| 6 | 63 min |  | 2026-12-08 00:25, without VAD | 9.3 min | 10628 | 169 | 0.94 | OK |  |  |
| 7 | 67 min |  | 2026-12-08 00:35, without VAD | 10.4 min | 11104 | 166 | 0.94 | OK |  |  |
| 8 | 64 min |  | 2026-12-08 00:45, without VAD | 9.6 min | 10398 | 161 | 0.94 | OK |  |  |
| 9 | 65 min |  | 2026-12-08 00:54, without VAD | 9.8 min | 10473 | 160 | 0.94 | OK |  |  |
| 10 | 63 min |  | 2026-12-08 01:04, without VAD | 9.4 min | 11016 | 175 | 0.95 | OK |  |  |
| 11 | 63 min |  | 2026-12-08 01:13, without VAD | 9.3 min | 10237 | 163 | 0.95 | OK |  |  |
| 12 | 66 min |  | 2026-12-08 01:22, without VAD | 9.0 min | 11188 | 171 | 0.95 | OK |  |  |
| 13 | 63 min |  | 2026-12-08 01:30, without VAD | 8.3 min | 10500 | 167 | 0.94 | OK |  |  |
| 14 | 66 min |  | 2026-12-08 01:39, without VAD | 9.0 min | 11172 | 170 | 0.94 | OK |  |  |
| 15 | 64 min |  | 2026-12-08 01:48, without VAD | 8.9 min | 10766 | 169 | 0.94 | OK |  |  |
| 16 | 66 min |  | 2026-12-08 01:58, without VAD | 9.6 min | 11203 | 169 | 0.95 | OK |  |  |
| 17 | 62 min |  | 2026-12-08 02:07, without VAD | 8.8 min | 10157 | 165 | 0.94 | OK |  |  |
| 18 | 66 min |  | 2026-12-08 02:15, without VAD | 8.8 min | 11025 | 167 | 0.95 | OK |  |  |
| 19 | 67 min |  | 2026-12-08 02:25, without VAD | 9.6 min | 11121 | 166 | 0.94 | OK |  |  |
| 20 | 67 min |  | 2026-12-08 02:34, without VAD | 9.2 min | 11078 | 166 | 0.95 | OK |  |  |
| 21 | 71 min |  | 2026-12-08 02:44, without VAD | 10.0 min | 12393 | 174 | 0.95 | OK |  |  |
| 22 | 66 min |  | 2026-12-08 02:53, without VAD | 8.8 min | 10791 | 164 | 0.94 | OK |  |  |
| 23 | 68 min |  | 2026-12-08 03:03, without VAD | 9.5 min | 10575 | 157 | 0.94 | OK |  |  |
| 24 | 66 min |  | 2026-12-08 03:13, without VAD | 9.9 min | 11000 | 165 | 0.94 | OK |  |  |
| 25 | 68 min |  | 2026-12-08 03:22, without VAD | 9.6 min | 11233 | 165 | 0.94 | OK |  |  |
| 26 | 67 min |  | 2026-12-08 03:32, without VAD | 9.4 min | 11870 | 176 | 0.94 | OK |  |  |
| 27 | 74 min |  | 2026-12-08 03:42, without VAD | 10.4 min | 13109 | 177 | 0.94 | OK |  |  |
| 28 | 72 min |  | 2026-12-08 03:52, without VAD | 9.7 min | 13466 | 188 | 0.95 | OK |  |  |
| 29 | 68 min |  | 2026-12-08 04:02, without VAD | 9.9 min | 11901 | 175 | 0.94 | OK |  |  |
| 30 | 105 min |  | 2026-12-08 04:17, without VAD | 15.3 min | 18339 | 175 | 0.94 | OK |  |  |
<!-- TABLE END -->
