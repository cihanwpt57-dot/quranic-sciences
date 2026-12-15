# Processing Log: Tafsīr an-Nasafī (Madārik at-Tanzīl), Sūrat as-Sajda to an-Nās

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup
- Recordings: YouTube playlist PLED4Dj-T43rMGwaMZI3DzldnLFxEjlMh5 (yt-dlp, mp3), 511 positions; lesson number = playlist position. 173 and 174 are the same video, so 174 has no recording (510 lessons).
- Whisper: faster-whisper 1.2.1, large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language ar.
- Machines: Kaggle (2 x Tesla T4, float16) for 1-150, the local GTX 1070 Ti (int8_float32) for 151-510. `runs.jsonl` records machine and compute type per lesson.
- Second runs of flagged lessons with the other compute type (Kaggle, 2026-11-28): int8_float16 for lessons whose first run was float16, float16 for those whose first run was int8_float32; Modal (T4, float16) for 275 and 470 with the leading silence skipped (`skip_leading_silence` in overview.json since 2026-11-28). Merged with `merge_whisper.py`, made the Whisper version with `consolidate_whisper.py` (`Whisper/Raw Data/versions.json`).

## Timeline
- 2026-11-23 07:20 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run nasafi-1-40-a: lessons 1-40 imported.
- 2026-11-23 10:35 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run nasafi-41-80-a: lessons 41-80 imported.
- 2026-11-23 14:17 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run nasafi-81-120-a: lessons 81-120 imported.
- 2026-11-23 15:16 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run nasafi-121-135-b: lessons 121-135 imported.
- 2026-11-23 19:32 (local): Whisper was stopped right after a finished lesson for about 19 minutes so that another job could use the GPU, then the chain was started again. No finished lesson was lost; the lesson that was running was redone.
- 2026-11-23 20:34 (local): Local GPU (int8_float32): lessons 301-310 done. 20:05 the chain restarted by gpu_pause.py (detached process) died during lesson 311 with 'forrtl: error (200): program aborting due to window-CLOSE event'; restarted 20:33 from a normal background shell. 20:45 paused for a PC restart (Talip); lesson 311 was running and will be redone.
- 2026-11-24 07:03 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run nasafi-136-150-c: lessons 136-150 imported (kernel had waited in Kaggle's queue since 2026-11-23 15:28).
- 2026-11-24 07:57 (local): Local chain paused on 2026-11-24 for a PC restart (Talip) after lesson 370; the lesson running at that moment is redone on resume.
- 2026-11-26 20:15 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 301-511.
- 2026-11-27 21:27 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 136-300.
- 2026-11-28 01:05-03:00 (local): second runs of the 31 flagged lessons on Kaggle (runs nasafi-second-k, int8_float16, 13 lessons; nasafi-second-l, float16, 18 lessons), 275 and 470 again on Modal with the leading silence skipped; merged and consolidated.
- 2026-11-28 (local): topics and file names from the transcripts (scripts/lesson_topics.py, DeepSeek on OpenRouter; sura name from the YouTube title added where missing), read through, written to overview.json `topics`; all 510 recordings, transcripts and raw data renamed with rename_lessons.py (old names in renames.json). validate.py afterwards: 508 OK, 2 flagged (391, 503), 0 missing.

## Problems and Findings
- After the first runs 31 of 510 lessons were flagged by `validate.py` (13 of 150 Kaggle lessons, 18 of 360 local ones): mostly a few words in Latin script, some loops (290: one word 111x at 13.1 min; 340: 223x at 34.8 min; 503: a segment 25x at 53.8 min) and words without duration.
- 2026-11-28: all 31 got a second run with the other compute type and were merged with the first (`merge_whisper.py`; every replaced passage in `Whisper/Raw Data/<lesson>.merge.json` in OneDrive). After that 29 were clean.
- 275 and 470 begin with digital silence (-91 dB; 9.8 and 2.8 min). Both Whisper runs wrote invented lines there ("ترجمة نانسي قنقر", "اشتركوا في القناة"), 275 also a loop. Run again on Modal with the leading silence skipped and merged with the first run: clean.
- Still flagged, checked and left as they are: 391 (6 Latin words at 69.6 min: the teacher names an English book title, real speech) and 503 (gap of 12.1 min: the recording is digital silence from about 42 to 54 min; the last line "اشتركوا في القناة" at 53:50 is invented, as the skill allows in the Whisper folder).
- Invented filler lines remain in other lessons, in silence before the lesson starts or after it ends (one line in most of them; 276 and 277 begin with several minutes of a live stream waiting room, short silences between noise and greetings, about 12 and 5 such lines). Skipping leading silence does not help there because the silence is not continuous. Not removed: the Whisper folder keeps Whisper's text.
- Final check 2026-11-28 (`validate.py`): 508 OK, 2 flagged (391, 503, see above), 0 missing.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (float16): 155 lessons, 2026-11-23 to 2026-11-28, mean runtime 8.2 min
- Whisper on **kaggle-t4** (int8_float16): 13 lessons, 2026-11-28 to 2026-11-28, mean runtime 7.6 min
- Whisper on **local** (int8_float32): 342 lessons, 2026-11-23 to 2026-11-27, mean runtime 10.6 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 510 transcripts in the text folder, 510 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (merged)`: 0 transcripts in the text folder, 31 raw data files in OneDrive (`Transcripts\Whisper (merged)\Raw Data`)
- `Whisper (no hotwords)`: 0 transcripts in the text folder, 2 raw data files in OneDrive (`Transcripts\Whisper (no hotwords)\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 31 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 31 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 52 min |  | 2026-11-23 03:33, without VAD, kaggle-t4 | 8.6 min | 5879 | 113 | 0.88 | OK |  |  |
| 2 | 62 min |  | 2026-11-23 03:34, without VAD, kaggle-t4 | 9.2 min | 6298 | 101 | 0.93 | OK |  |  |
| 3 | 46 min |  | 2026-11-23 03:40, without VAD, kaggle-t4 | 7.0 min | 4810 | 104 | 0.90 | OK |  |  |
| 4 | 25 min |  | 2026-11-23 03:38, without VAD, kaggle-t4 | 4.3 min | 2555 | 103 | 0.89 | OK |  |  |
| 5 | 58 min |  | 2026-11-23 03:49, without VAD, kaggle-t4 | 8.3 min | 5928 | 103 | 0.90 | OK |  |  |
| 6 | 27 min |  | 2026-11-23 03:43, without VAD, kaggle-t4 | 4.7 min | 2905 | 106 | 0.91 | OK |  |  |
| 7 | 39 min |  | 2026-11-23 03:55, without VAD, kaggle-t4 | 6.3 min | 4076 | 103 | 0.94 | OK |  |  |
| 8 | 32 min |  | 2026-11-23 03:48, without VAD, kaggle-t4 | 4.9 min | 3551 | 110 | 0.92 | OK |  |  |
| 9 | 50 min |  | 2026-11-23 04:02, without VAD, kaggle-t4 | 7.5 min | 5261 | 106 | 0.91 | OK |  |  |
| 10 | 5 min |  | 2026-11-23 03:48, without VAD, kaggle-t4 | 0.8 min | 618 | 119 | 0.96 | OK |  |  |
| 11 | 46 min |  | 2026-11-23 04:09, without VAD, kaggle-t4 | 6.7 min | 4649 | 101 | 0.93 | OK |  |  |
| 12 | 54 min |  | 2026-11-23 03:57, without VAD, kaggle-t4 | 8.6 min | 5701 | 106 | 0.94 | OK |  |  |
| 13 | 71 min |  | 2026-11-23 04:20, without VAD, kaggle-t4 | 10.9 min | 7293 | 103 | 0.92 | OK |  |  |
| 14 | 46 min |  | 2026-11-23 04:05, without VAD, kaggle-t4 | 7.4 min | 4887 | 106 | 0.94 | OK |  |  |
| 15 | 32 min |  | not recorded | not recorded | 3326 | 105 | 0.93 | OK |  |  |
| 16 | 50 min |  | 2026-11-23 04:14, without VAD, kaggle-t4 | 9.5 min | 5424 | 109 | 0.92 | OK |  |  |
| 17 | 44 min |  | 2026-11-23 04:33, without VAD, kaggle-t4 | 6.9 min | 4509 | 102 | 0.92 | OK |  |  |
| 18 | 87 min |  | 2026-11-23 04:29, without VAD, kaggle-t4 | 15.0 min | 9146 | 105 | 0.92 | OK |  |  |
| 19 | 44 min |  | 2026-11-23 04:40, without VAD, kaggle-t4 | 7.0 min | 4304 | 98 | 0.93 | OK |  |  |
| 20 | 76 min |  | 2026-11-23 04:41, without VAD, kaggle-t4 | 12.2 min | 7577 | 100 | 0.93 | OK |  |  |
| 21 | 50 min |  | 2026-11-23 04:48, without VAD, kaggle-t4 | 8.1 min | 5112 | 102 | 0.95 | OK |  |  |
| 22 | 25 min |  | 2026-11-23 04:45, without VAD, kaggle-t4 | 4.0 min | 2567 | 103 | 0.93 | OK |  |  |
| 23 | 70 min |  | 2026-11-23 05:00, without VAD, kaggle-t4 | 11.9 min | 7908 | 114 | 0.93 | OK |  |  |
| 24 | 45 min |  | 2026-11-23 04:52, without VAD, kaggle-t4 | 6.7 min | 4876 | 108 | 0.92 | OK |  |  |
| 25 | 59 min |  | 2026-11-23 05:09, without VAD, kaggle-t4 | 9.4 min | 6346 | 108 | 0.93 | OK |  |  |
| 26 | 31 min |  | 2026-11-23 04:58, without VAD, kaggle-t4 | 5.9 min | 3273 | 105 | 0.93 | OK |  |  |
| 27 | 61 min |  | 2026-11-23 05:19, without VAD, kaggle-t4 | 9.9 min | 6204 | 102 | 0.94 | OK |  |  |
| 28 | 72 min |  | 2026-11-23 05:10, without VAD, kaggle-t4 | 12.5 min | 7993 | 111 | 0.93 | OK |  |  |
| 29 | 51 min |  | 2026-11-23 05:27, without VAD, kaggle-t4 | 8.2 min | 5615 | 110 | 0.92 | OK |  |  |
| 30 | 56 min |  | 2026-11-23 05:20, without VAD, kaggle-t4 | 9.7 min | 6221 | 111 | 0.93 | OK |  |  |
| 31 | 57 min |  | 2026-11-23 05:38, without VAD, kaggle-t4 | 10.2 min | 6146 | 109 | 0.93 | OK |  |  |
| 32 | 61 min |  | 2026-11-23 05:30, without VAD, kaggle-t4 | 9.8 min | 6793 | 112 | 0.92 | OK |  |  |
| 33 | 45 min |  | 2026-11-23 05:48, without VAD, kaggle-t4 | 10.0 min | 5344 | 118 | 0.92 | OK |  |  |
| 34 | 72 min |  | 2026-11-23 05:42, without VAD, kaggle-t4 | 12.5 min | 7683 | 106 | 0.90 | OK |  |  |
| 35 | 55 min |  | 2026-11-23 05:57, without VAD, kaggle-t4 | 9.5 min | 5865 | 107 | 0.95 | OK |  |  |
| 36 | 65 min |  | not recorded | not recorded | 7328 | 113 | 0.93 | OK |  |  |
| 37 | 38 min |  | 2026-11-23 06:04, without VAD, kaggle-t4 | 6.7 min | 3909 | 103 | 0.95 | OK |  |  |
| 38 | 69 min |  | not recorded | not recorded | 8051 | 117 | 0.92 | OK |  |  |
| 39 | 66 min |  | 2026-11-23 06:15, without VAD, kaggle-t4 | 11.2 min | 7389 | 111 | 0.90 | OK |  |  |
| 40 | 63 min |  | 2026-11-23 06:17, without VAD, kaggle-t4 | 9.1 min | 6416 | 102 | 0.90 | OK |  |  |
| 41 | 63 min |  | 2026-11-23 06:37, without VAD, kaggle-t4 | 11.4 min | 6681 | 106 | 0.89 | OK |  |  |
| 42 | 67 min |  | 2026-11-23 06:37, without VAD, kaggle-t4 | 11.6 min | 7189 | 107 | 0.92 | OK |  |  |
| 43 | 90 min |  | 2026-11-23 06:51, without VAD, kaggle-t4 | 14.5 min | 9988 | 111 | 0.91 | OK |  |  |
| 44 | 69 min |  | 2026-11-23 06:46, without VAD, kaggle-t4 | 9.5 min | 7002 | 101 | 0.91 | OK |  |  |
| 45 | 48 min |  | 2026-11-23 06:58, without VAD, kaggle-t4 | 7.0 min | 4962 | 104 | 0.92 | OK |  |  |
| 46 | 66 min |  | 2026-11-23 06:57, without VAD, kaggle-t4 | 10.7 min | 7073 | 107 | 0.91 | OK |  |  |
| 47 | 52 min |  | 2026-11-23 07:06, without VAD, kaggle-t4 | 8.2 min | 5655 | 109 | 0.94 | OK |  |  |
| 48 | 42 min |  | 2026-11-23 07:04, without VAD, kaggle-t4 | 7.1 min | 4345 | 105 | 0.93 | OK |  |  |
| 49 | 36 min |  | 2026-11-23 07:13, without VAD, kaggle-t4 | 7.0 min | 3914 | 110 | 0.91 | OK |  |  |
| 50 | 80 min |  | 2026-11-23 07:19, without VAD, kaggle-t4 | 15.1 min | 8149 | 102 | 0.94 | OK |  |  |
| 51 | 60 min |  | 2026-11-23 07:24, without VAD, kaggle-t4 | 10.3 min | 6359 | 106 | 0.93 | OK |  |  |
| 52 | 68 min |  | 2026-11-23 07:31, without VAD, kaggle-t4 | 11.6 min | 7054 | 104 | 0.94 | OK |  |  |
| 53 | 62 min |  | 2026-11-23 07:34, without VAD, kaggle-t4 | 10.1 min | 6816 | 110 | 0.93 | OK |  |  |
| 54 | 30 min |  | 2026-11-23 07:35, without VAD, kaggle-t4 | 4.6 min | 3360 | 112 | 0.93 | OK |  |  |
| 55 | 40 min |  | 2026-11-23 07:40, without VAD, kaggle-t4 | 5.9 min | 4185 | 104 | 0.94 | OK |  |  |
| 56 | 82 min |  | not recorded | not recorded | 8973 | 109 | 0.94 | OK |  |  |
| 57 | 58 min |  | 2026-11-23 07:48, without VAD, kaggle-t4 | 8.4 min | 5628 | 97 | 0.98 | OK |  |  |
| 58 | 39 min |  | 2026-11-23 07:55, without VAD, kaggle-t4 | 6.2 min | 3824 | 97 | 0.98 | OK |  |  |
| 59 | 35 min |  | 2026-11-23 07:54, without VAD, kaggle-t4 | 6.1 min | 3827 | 110 | 0.93 | OK |  |  |
| 60 | 49 min |  | 2026-11-23 08:04, without VAD, kaggle-t4 | 8.4 min | 5480 | 112 | 0.93 | OK |  |  |
| 61 | 84 min |  | 2026-11-23 08:09, without VAD, kaggle-t4 | 15.3 min | 8924 | 106 | 0.94 | OK |  |  |
| 62 | 17 min |  | 2026-11-23 08:06, without VAD, kaggle-t4 | 2.6 min | 1842 | 108 | 0.95 | OK |  |  |
| 63 | 56 min |  | 2026-11-23 08:18, without VAD, kaggle-t4 | 8.3 min | 5446 | 98 | 0.86 | OK |  |  |
| 64 | 55 min |  | not recorded | not recorded | 5813 | 106 | 0.82 | OK |  |  |
| 65 | 71 min |  | 2026-11-23 08:29, without VAD, kaggle-t4 | 11.4 min | 7730 | 109 | 0.87 | OK |  |  |
| 66 | 21 min |  | 2026-11-23 08:20, without VAD, kaggle-t4 | 3.4 min | 2266 | 106 | 0.88 | OK |  |  |
| 67 | 44 min |  | 2026-11-23 08:36, without VAD, kaggle-t4 | 6.9 min | 4687 | 107 | 0.89 | OK |  |  |
| 68 | 53 min |  | 2026-11-23 08:29, without VAD, kaggle-t4 | 8.5 min | 5824 | 111 | 0.93 | OK |  |  |
| 69 | 52 min |  | 2026-11-23 08:46, without VAD, kaggle-t4 | 10.1 min | 5525 | 107 | 0.92 | OK |  |  |
| 70 | 57 min |  | 2026-11-23 08:38, without VAD, kaggle-t4 | 9.5 min | 5991 | 105 | 0.93 | OK |  |  |
| 71 | 78 min |  | 2026-11-23 08:59, without VAD, kaggle-t4 | 13.0 min | 7876 | 101 | 0.92 | OK |  |  |
| 72 | 42 min |  | 2026-11-23 08:46, without VAD, kaggle-t4 | 7.6 min | 4487 | 107 | 0.92 | OK |  |  |
| 73 | 66 min |  | 2026-11-23 09:11, without VAD, kaggle-t4 | 11.9 min | 7176 | 109 | 0.93 | OK |  |  |
| 74 | 61 min |  | 2026-11-23 08:57, without VAD, kaggle-t4 | 11.5 min | 6431 | 106 | 0.90 | OK |  |  |
| 75 | 43 min |  | 2026-11-23 09:18, without VAD, kaggle-t4 | 6.8 min | 4563 | 106 | 0.90 | OK |  |  |
| 76 | 59 min |  | 2026-11-23 09:08, without VAD, kaggle-t4 | 10.6 min | 6376 | 108 | 0.91 | OK |  |  |
| 77 | 54 min |  | 2026-11-23 09:26, without VAD, kaggle-t4 | 8.5 min | 5752 | 106 | 0.90 | OK |  |  |
| 78 | 33 min |  | 2026-11-23 09:14, without VAD, kaggle-t4 | 5.7 min | 3695 | 111 | 0.96 | OK |  |  |
| 79 | 57 min |  | 2026-11-23 09:33, without VAD, kaggle-t4 | 7.3 min | 5880 | 102 | 0.91 | OK |  |  |
| 80 | 67 min |  | 2026-11-23 09:24, without VAD, kaggle-t4 | 10.0 min | 6863 | 103 | 0.88 | OK |  |  |
| 81 | 48 min |  | 2026-11-23 10:45, without VAD, kaggle-t4 | 7.7 min | 4894 | 102 | 0.92 | OK |  |  |
| 82 | 43 min |  | 2026-11-23 10:44, without VAD, kaggle-t4 | 6.8 min | 4442 | 103 | 0.93 | OK |  |  |
| 83 | 33 min |  | 2026-11-23 10:50, without VAD, kaggle-t4 | 5.0 min | 3320 | 101 | 0.93 | OK |  |  |
| 84 | 33 min |  | 2026-11-23 10:49, without VAD, kaggle-t4 | 5.7 min | 3410 | 102 | 0.92 | OK |  |  |
| 85 | 37 min |  | 2026-11-23 10:57, without VAD, kaggle-t4 | 7.0 min | 4152 | 113 | 0.93 | OK |  |  |
| 86 | 41 min |  | 2026-11-23 10:56, without VAD, kaggle-t4 | 6.4 min | 4206 | 104 | 0.91 | OK |  |  |
| 87 | 50 min |  | 2026-11-23 11:06, without VAD, kaggle-t4 | 9.0 min | 5458 | 109 | 0.92 | OK |  |  |
| 88 | 43 min |  | 2026-11-23 11:03, without VAD, kaggle-t4 | 7.1 min | 4592 | 107 | 0.94 | OK |  |  |
| 89 | 43 min |  | 2026-11-23 11:12, without VAD, kaggle-t4 | 6.6 min | 4758 | 111 | 0.93 | OK |  |  |
| 90 | 36 min |  | 2026-11-23 11:08, without VAD, kaggle-t4 | 5.5 min | 3425 | 95 | 0.98 | OK |  |  |
| 91 | 47 min |  | 2026-11-23 11:19, without VAD, kaggle-t4 | 6.7 min | 4342 | 92 | 0.93 | OK |  |  |
| 92 | 86 min |  | 2026-11-23 11:22, without VAD, kaggle-t4 | 13.8 min | 8461 | 99 | 0.84 | OK |  |  |
| 93 | 32 min |  | not recorded | not recorded | 3441 | 106 | 0.93 | OK |  |  |
| 94 | 51 min |  | 2026-11-23 11:29, without VAD, kaggle-t4 | 6.8 min | 5091 | 101 | 0.93 | OK |  |  |
| 95 | 70 min |  | 2026-11-23 11:36, without VAD, kaggle-t4 | 11.3 min | 7252 | 103 | 0.92 | OK |  |  |
| 96 | 64 min |  | 2026-11-23 11:39, without VAD, kaggle-t4 | 9.6 min | 6510 | 101 | 0.87 | OK |  |  |
| 97 | 50 min |  | 2026-11-23 11:43, without VAD, kaggle-t4 | 6.8 min | 5076 | 102 | 0.91 | OK |  |  |
| 98 | 42 min |  | 2026-11-23 11:46, without VAD, kaggle-t4 | 7.1 min | 4570 | 109 | 0.95 | OK |  |  |
| 99 | 44 min |  | not recorded | not recorded | 4843 | 110 | 0.92 | OK |  |  |
| 100 | 54 min |  | 2026-11-23 11:53, without VAD, kaggle-t4 | 7.7 min | 5589 | 104 | 0.90 | OK |  |  |
| 101 | 52 min |  | 2026-11-23 11:58, without VAD, kaggle-t4 | 7.3 min | 5124 | 99 | 0.90 | OK |  |  |
| 102 | 45 min |  | 2026-11-23 12:02, without VAD, kaggle-t4 | 8.6 min | 4940 | 111 | 0.90 | OK |  |  |
| 103 | 41 min |  | 2026-11-23 12:04, without VAD, kaggle-t4 | 5.9 min | 4178 | 102 | 0.88 | OK |  |  |
| 104 | 37 min |  | 2026-11-23 12:08, without VAD, kaggle-t4 | 6.0 min | 3723 | 101 | 0.92 | OK |  |  |
| 105 | 55 min |  | 2026-11-23 12:12, without VAD, kaggle-t4 | 7.9 min | 5957 | 109 | 0.90 | OK |  |  |
| 106 | 40 min |  | 2026-11-23 12:14, without VAD, kaggle-t4 | 5.9 min | 4246 | 105 | 0.92 | OK |  |  |
| 107 | 58 min |  | 2026-11-23 12:21, without VAD, kaggle-t4 | 9.6 min | 6088 | 105 | 0.93 | OK |  |  |
| 108 | 47 min |  | 2026-11-23 12:22, without VAD, kaggle-t4 | 8.3 min | 4764 | 102 | 0.94 | OK |  |  |
| 109 | 44 min |  | 2026-11-23 12:29, without VAD, kaggle-t4 | 8.1 min | 4500 | 103 | 0.92 | OK |  |  |
| 110 | 57 min |  | 2026-11-23 12:31, without VAD, kaggle-t4 | 9.3 min | 6077 | 106 | 0.91 | OK |  |  |
| 111 | 60 min |  | not recorded | not recorded | 6497 | 108 | 0.92 | OK |  |  |
| 112 | 69 min |  | 2026-11-23 12:43, without VAD, kaggle-t4 | 12.1 min | 7260 | 106 | 0.93 | OK |  |  |
| 113 | 58 min |  | 2026-11-23 12:49, without VAD, kaggle-t4 | 9.2 min | 6114 | 105 | 0.93 | OK |  |  |
| 114 | 69 min |  | 2026-11-23 12:56, without VAD, kaggle-t4 | 12.4 min | 7601 | 110 | 0.90 | OK |  |  |
| 115 | 31 min |  | 2026-11-23 12:54, without VAD, kaggle-t4 | 4.8 min | 3195 | 103 | 0.95 | OK |  |  |
| 116 | 28 min |  | not recorded | not recorded | 3086 | 112 | 0.94 | OK |  |  |
| 117 | 51 min |  | 2026-11-23 13:00, without VAD, kaggle-t4 | 6.0 min | 4959 | 97 | 0.98 | OK |  |  |
| 118 | 94 min |  | 2026-11-23 13:12, without VAD, kaggle-t4 | 11.2 min | 9557 | 101 | 0.98 | OK |  |  |
| 119 | 36 min |  | 2026-11-23 13:06, without VAD, kaggle-t4 | 6.3 min | 3729 | 102 | 0.93 | OK |  |  |
| 120 | 28 min |  | 2026-11-23 13:15, without VAD, kaggle-t4 | 3.5 min | 2764 | 100 | 0.94 | OK |  |  |
| 121 | 48 min |  | 2026-11-23 13:27, without VAD, kaggle-t4 | 7.4 min | 5049 | 105 | 0.90 | OK |  |  |
| 122 | 45 min |  | 2026-11-23 13:27, without VAD, kaggle-t4 | 7.4 min | 4890 | 109 | 0.92 | OK |  |  |
| 123 | 42 min |  | 2026-11-23 13:34, without VAD, kaggle-t4 | 7.3 min | 4331 | 104 | 0.95 | OK |  |  |
| 124 | 50 min |  | 2026-11-23 13:37, without VAD, kaggle-t4 | 9.5 min | 5278 | 105 | 0.92 | OK |  |  |
| 125 | 43 min |  | 2026-11-23 13:42, without VAD, kaggle-t4 | 7.4 min | 4604 | 106 | 0.92 | OK |  |  |
| 126 | 47 min |  | not recorded | not recorded | 4554 | 96 | 0.89 | OK |  |  |
| 127 | 48 min |  | 2026-11-23 13:50, without VAD, kaggle-t4 | 8.6 min | 5155 | 107 | 0.91 | OK |  |  |
| 128 | 43 min |  | 2026-11-23 13:53, without VAD, kaggle-t4 | 9.7 min | 4961 | 116 | 0.94 | OK |  |  |
| 129 | 31 min |  | 2026-11-23 13:56, without VAD, kaggle-t4 | 5.2 min | 3611 | 115 | 0.93 | OK |  |  |
| 130 | 44 min |  | 2026-11-23 14:00, without VAD, kaggle-t4 | 7.1 min | 4593 | 104 | 0.93 | OK |  |  |
| 131 | 18 min |  | 2026-11-23 13:59, without VAD, kaggle-t4 | 3.5 min | 1904 | 106 | 0.94 | OK |  |  |
| 132 | 40 min |  | 2026-11-23 14:05, without VAD, kaggle-t4 | 4.9 min | 3835 | 96 | 0.97 | OK |  |  |
| 133 | 50 min |  | not recorded | not recorded | 5767 | 116 | 0.93 | OK |  |  |
| 134 | 37 min |  | not recorded | not recorded | 4052 | 110 | 0.94 | OK |  |  |
| 135 | 46 min |  | not recorded | not recorded | 5005 | 108 | 0.92 | OK |  |  |
| 136 | 25 min |  | 2026-11-23 20:05, without VAD, kaggle-t4 | 5.2 min | 2525 | 101 | 0.90 | OK |  |  |
| 137 | 39 min |  | 2026-11-23 20:06, without VAD, kaggle-t4 | 6.2 min | 4451 | 114 | 0.96 | OK |  |  |
| 138 | 23 min |  | 2026-11-23 20:09, without VAD, kaggle-t4 | 3.6 min | 2460 | 107 | 0.93 | OK |  |  |
| 139 | 44 min |  | 2026-11-23 20:14, without VAD, kaggle-t4 | 7.6 min | 4554 | 103 | 0.91 | OK |  |  |
| 140 | 35 min |  | 2026-11-23 20:15, without VAD, kaggle-t4 | 6.8 min | 3788 | 108 | 0.91 | OK |  |  |
| 141 | 22 min |  | 2026-11-23 20:17, without VAD, kaggle-t4 | 3.7 min | 2287 | 106 | 0.92 | OK |  |  |
| 142 | 65 min |  | 2026-11-23 20:26, without VAD, kaggle-t4 | 10.5 min | 7139 | 109 | 0.91 | OK |  |  |
| 143 | 56 min |  | 2026-11-23 20:27, without VAD, kaggle-t4 | 9.4 min | 6220 | 110 | 0.91 | OK |  |  |
| 144 | 58 min |  | 2026-11-23 20:35, without VAD, kaggle-t4 | 9.6 min | 5899 | 102 | 0.94 | OK |  |  |
| 145 | 19 min |  | 2026-11-23 20:30, without VAD, kaggle-t4 | 3.3 min | 2037 | 105 | 0.91 | OK |  |  |
| 146 | 27 min |  | 2026-11-23 20:40, without VAD, kaggle-t4 | 4.3 min | 2781 | 103 | 0.93 | OK |  |  |
| 147 | 36 min |  | 2026-11-23 20:35, without VAD, kaggle-t4 | 5.2 min | 3858 | 108 | 0.93 | OK |  |  |
| 148 | 49 min |  | 2026-11-23 20:46, without VAD, kaggle-t4 | 6.1 min | 5084 | 103 | 0.91 | OK |  |  |
| 149 | 24 min |  | 2026-11-23 20:40, without VAD, kaggle-t4 | 4.4 min | 2556 | 106 | 0.89 | OK |  |  |
| 150 | 21 min |  | 2026-11-23 20:49, without VAD, kaggle-t4 | 3.2 min | 2320 | 113 | 0.88 | OK |  |  |
| 151 | 46 min |  | 2026-11-26 20:23, without VAD | 7.7 min | 4737 | 102 | 0.89 | OK |  |  |
| 152 | 67 min |  | 2026-11-26 20:37, without VAD | 13.3 min | 6949 | 103 | 0.89 | OK |  |  |
| 153 | 37 min |  | 2026-11-26 20:44, without VAD | 7.6 min | 4038 | 110 | 0.90 | OK |  |  |
| 154 | 26 min |  | not recorded | not recorded | 2609 | 100 | 0.90 | OK |  |  |
| 155 | 46 min |  | 2026-11-26 20:59, without VAD | 9.5 min | 4760 | 103 | 0.90 | OK |  |  |
| 156 | 37 min |  | 2026-11-26 21:06, without VAD | 6.1 min | 3763 | 103 | 0.92 | OK |  |  |
| 157 | 51 min |  | 2026-11-26 21:15, without VAD | 9.8 min | 5261 | 103 | 0.90 | OK |  |  |
| 158 | 33 min |  | 2026-11-26 21:22, without VAD | 7.0 min | 3425 | 105 | 0.91 | OK |  |  |
| 159 | 57 min |  | 2026-11-26 21:34, without VAD | 11.3 min | 5736 | 101 | 0.92 | OK |  |  |
| 160 | 44 min |  | 2026-11-26 21:41, without VAD | 7.2 min | 4267 | 97 | 0.93 | OK |  |  |
| 161 | 29 min |  | 2026-11-26 21:46, without VAD | 5.5 min | 3047 | 105 | 0.91 | OK |  |  |
| 162 | 39 min |  | 2026-11-26 21:55, without VAD | 8.4 min | 4378 | 113 | 0.91 | OK |  |  |
| 163 | 46 min |  | 2026-11-26 22:03, without VAD | 7.9 min | 4619 | 101 | 0.92 | OK |  |  |
| 164 | 29 min |  | 2026-11-26 22:07, without VAD | 4.7 min | 2950 | 102 | 0.92 | OK |  |  |
| 165 | 36 min |  | 2026-11-26 22:15, without VAD | 8.1 min | 3721 | 103 | 0.91 | OK |  |  |
| 166 | 61 min |  | 2026-11-26 22:27, without VAD | 11.3 min | 6541 | 107 | 0.92 | OK |  |  |
| 167 | 50 min |  | 2026-11-26 22:39, without VAD | 12.1 min | 5494 | 109 | 0.91 | OK |  |  |
| 168 | 22 min |  | 2026-11-26 22:43, without VAD | 4.7 min | 2310 | 104 | 0.91 | OK |  |  |
| 169 | 64 min |  | 2026-11-26 22:55, without VAD | 11.2 min | 6853 | 108 | 0.92 | OK |  |  |
| 170 | 44 min |  | 2026-11-26 23:03, without VAD | 8.4 min | 4771 | 109 | 0.93 | OK |  |  |
| 171 | 57 min |  | 2026-11-26 23:14, without VAD | 10.6 min | 5833 | 103 | 0.89 | OK |  |  |
| 172 | 40 min |  | 2026-11-26 23:21, without VAD | 7.3 min | 4258 | 108 | 0.85 | OK |  |  |
| 173 | 13 min |  | 2026-11-26 23:23, without VAD | 2.4 min | 1428 | 110 | 0.88 | OK |  |  |
| 175 | 19 min |  | 2026-11-26 23:27, without VAD | 3.6 min | 1949 | 102 | 0.93 | OK |  |  |
| 176 | 43 min |  | 2026-11-26 23:37, without VAD | 9.6 min | 4475 | 105 | 0.93 | OK |  |  |
| 177 | 50 min |  | 2026-11-26 23:48, without VAD | 11.0 min | 5268 | 106 | 0.92 | OK |  |  |
| 178 | 53 min |  | 2026-11-26 23:59, without VAD | 11.7 min | 5779 | 110 | 0.92 | OK |  |  |
| 179 | 47 min |  | 2026-11-27 00:10, without VAD | 10.6 min | 5176 | 111 | 0.91 | OK |  |  |
| 180 | 57 min |  | 2026-11-27 00:22, without VAD | 12.2 min | 6059 | 107 | 0.92 | OK |  |  |
| 181 | 51 min |  | 2026-11-27 00:31, without VAD | 8.7 min | 5471 | 108 | 0.93 | OK |  |  |
| 182 | 79 min |  | 2026-11-27 00:45, without VAD | 14.2 min | 8142 | 103 | 0.93 | OK |  |  |
| 183 | 34 min |  | 2026-11-27 00:53, without VAD | 7.9 min | 4003 | 119 | 0.95 | OK |  |  |
| 184 | 49 min |  | 2026-11-27 01:02, without VAD | 9.6 min | 4990 | 102 | 0.93 | OK |  |  |
| 185 | 26 min |  | 2026-11-27 01:08, without VAD | 5.3 min | 2873 | 109 | 0.94 | OK |  |  |
| 186 | 63 min |  | 2026-11-27 01:19, without VAD | 10.8 min | 6771 | 108 | 0.90 | OK |  |  |
| 187 | 9 min |  | 2026-11-27 01:21, without VAD | 2.1 min | 1161 | 126 | 0.95 | OK |  |  |
| 188 | 58 min |  | not recorded | not recorded | 6043 | 105 | 0.92 | OK |  |  |
| 189 | 56 min |  | 2026-11-27 01:43, without VAD | 10.1 min | 5505 | 98 | 0.90 | OK |  |  |
| 190 | 38 min |  | 2026-11-27 01:51, without VAD | 7.9 min | 4098 | 107 | 0.93 | OK |  |  |
| 191 | 27 min |  | 2026-11-27 01:56, without VAD | 4.9 min | 2987 | 110 | 0.91 | OK |  |  |
| 192 | 25 min |  | 2026-11-27 02:01, without VAD | 5.5 min | 2538 | 101 | 0.94 | OK |  |  |
| 193 | 45 min |  | 2026-11-27 02:11, without VAD | 9.6 min | 4484 | 99 | 0.94 | OK |  |  |
| 194 | 48 min |  | 2026-11-27 02:20, without VAD | 9.0 min | 4948 | 103 | 0.94 | OK |  |  |
| 195 | 21 min |  | 2026-11-27 02:23, without VAD | 3.2 min | 2114 | 101 | 0.94 | OK |  |  |
| 196 | 50 min |  | 2026-11-27 02:33, without VAD | 9.4 min | 5289 | 105 | 0.94 | OK |  |  |
| 197 | 53 min |  | 2026-11-27 02:42, without VAD | 9.6 min | 5430 | 103 | 0.95 | OK |  |  |
| 198 | 25 min |  | 2026-11-27 02:46, without VAD | 4.1 min | 2574 | 102 | 0.95 | OK |  |  |
| 199 | 53 min |  | 2026-11-27 02:55, without VAD | 8.7 min | 5454 | 104 | 0.94 | OK |  |  |
| 200 | 50 min |  | 2026-11-27 03:04, without VAD | 8.9 min | 5412 | 108 | 0.93 | OK |  |  |
| 201 | 53 min |  | 2026-11-27 03:18, without VAD | 14.4 min | 5712 | 107 | 0.96 | OK |  |  |
| 202 | 42 min |  | 2026-11-27 03:26, without VAD | 8.0 min | 4459 | 106 | 0.96 | OK |  |  |
| 203 | 53 min |  | 2026-11-27 03:38, without VAD | 11.4 min | 5666 | 107 | 0.94 | OK |  |  |
| 204 | 44 min |  | 2026-11-27 03:48, without VAD | 10.0 min | 4707 | 107 | 0.93 | OK |  |  |
| 205 | 53 min |  | 2026-11-27 03:57, without VAD | 8.9 min | 5281 | 99 | 0.93 | OK |  |  |
| 206 | 59 min |  | 2026-11-27 04:09, without VAD | 12.4 min | 6120 | 104 | 0.92 | OK |  |  |
| 207 | 36 min |  | 2026-11-27 04:17, without VAD | 7.5 min | 3951 | 109 | 0.94 | OK |  |  |
| 208 | 49 min |  | 2026-11-27 04:25, without VAD | 8.9 min | 5036 | 103 | 0.92 | OK |  |  |
| 209 | 50 min |  | 2026-11-27 04:35, without VAD | 9.6 min | 5151 | 104 | 0.91 | OK |  |  |
| 210 | 25 min |  | 2026-11-27 04:40, without VAD | 4.7 min | 2602 | 104 | 0.93 | OK |  |  |
| 211 | 42 min |  | 2026-11-27 04:47, without VAD | 6.8 min | 4233 | 100 | 0.91 | OK |  |  |
| 212 | 36 min |  | 2026-11-27 04:53, without VAD | 6.6 min | 3618 | 100 | 0.92 | OK |  |  |
| 213 | 59 min |  | 2026-11-27 05:02, without VAD | 8.9 min | 5497 | 93 | 0.97 | OK |  |  |
| 214 | 43 min |  | 2026-11-27 05:10, without VAD | 7.7 min | 4449 | 104 | 0.95 | OK |  |  |
| 215 | 38 min |  | 2026-11-27 05:17, without VAD | 7.7 min | 4257 | 113 | 0.92 | OK |  |  |
| 216 | 50 min |  | 2026-11-27 05:27, without VAD | 9.5 min | 5333 | 107 | 0.93 | OK |  |  |
| 217 | 61 min |  | 2026-11-27 05:39, without VAD | 12.3 min | 6516 | 107 | 0.94 | OK |  |  |
| 218 | 73 min |  | 2026-11-27 05:54, without VAD | 14.4 min | 7767 | 106 | 0.94 | OK |  |  |
| 219 | 29 min |  | 2026-11-27 05:58, without VAD | 4.4 min | 2782 | 96 | 0.95 | OK |  |  |
| 220 | 32 min |  | 2026-11-27 06:04, without VAD | 5.6 min | 3324 | 103 | 0.94 | OK |  |  |
| 221 | 27 min |  | 2026-11-27 06:09, without VAD | 5.6 min | 2723 | 101 | 0.94 | OK |  |  |
| 222 | 49 min |  | 2026-11-27 06:17, without VAD | 7.5 min | 4913 | 101 | 0.93 | OK |  |  |
| 223 | 44 min |  | 2026-11-27 06:26, without VAD | 9.6 min | 4379 | 99 | 0.94 | OK |  |  |
| 224 | 63 min |  | 2026-11-27 06:38, without VAD | 12.1 min | 6523 | 104 | 0.94 | OK |  |  |
| 225 | 64 min |  | 2026-11-27 06:50, without VAD | 11.9 min | 6733 | 105 | 0.92 | OK |  |  |
| 226 | 40 min |  | 2026-11-27 06:57, without VAD | 6.8 min | 4390 | 110 | 0.95 | OK |  |  |
| 227 | 51 min |  | 2026-11-27 07:06, without VAD | 9.0 min | 5119 | 100 | 0.94 | OK |  |  |
| 228 | 63 min |  | 2026-11-27 07:18, without VAD | 12.1 min | 6277 | 99 | 0.92 | OK |  |  |
| 229 | 61 min |  | 2026-11-27 07:29, without VAD | 10.4 min | 6338 | 104 | 0.94 | OK |  |  |
| 230 | 48 min |  | 2026-11-27 07:37, without VAD | 8.6 min | 5216 | 110 | 0.94 | OK |  |  |
| 231 | 50 min |  | 2026-11-27 07:48, without VAD | 10.2 min | 5350 | 106 | 0.94 | OK |  |  |
| 232 | 67 min |  | 2026-11-27 07:59, without VAD | 11.9 min | 6661 | 99 | 0.95 | OK |  |  |
| 233 | 81 min |  | 2026-11-27 08:15, without VAD | 15.8 min | 8498 | 104 | 0.92 | OK |  |  |
| 234 | 71 min |  | 2026-11-27 08:29, without VAD | 13.6 min | 7052 | 100 | 0.94 | OK |  |  |
| 235 | 24 min |  | 2026-11-27 08:34, without VAD | 4.7 min | 2662 | 110 | 0.95 | OK |  |  |
| 236 | 69 min |  | 2026-11-27 08:47, without VAD | 13.6 min | 7223 | 104 | 0.95 | OK |  |  |
| 237 | 23 min |  | 2026-11-27 08:51, without VAD | 3.3 min | 2292 | 102 | 0.94 | OK |  |  |
| 238 | 53 min |  | 2026-11-27 09:00, without VAD | 9.7 min | 5352 | 100 | 0.93 | OK |  |  |
| 239 | 24 min |  | 2026-11-27 09:06, without VAD | 6.0 min | 2537 | 104 | 0.91 | OK |  |  |
| 240 | 81 min |  | not recorded | not recorded | 8791 | 109 | 0.94 | OK |  |  |
| 241 | 42 min |  | 2026-11-27 09:33, without VAD | 7.5 min | 4418 | 104 | 0.94 | OK |  |  |
| 242 | 63 min |  | 2026-11-27 09:46, without VAD | 13.0 min | 6682 | 106 | 0.93 | OK |  |  |
| 243 | 47 min |  | 2026-11-27 09:58, without VAD | 12.3 min | 4947 | 105 | 0.94 | OK |  |  |
| 244 | 66 min |  | 2026-11-27 10:14, without VAD | 16.0 min | 7206 | 110 | 0.92 | OK |  |  |
| 245 | 51 min |  | 2026-11-27 10:25, without VAD | 10.9 min | 5517 | 107 | 0.92 | OK |  |  |
| 246 | 43 min |  | 2026-11-27 10:36, without VAD | 10.7 min | 4524 | 105 | 0.93 | OK |  |  |
| 247 | 42 min |  | 2026-11-27 10:44, without VAD | 8.2 min | 4637 | 110 | 0.94 | OK |  |  |
| 248 | 41 min |  | 2026-11-27 10:52, without VAD | 7.7 min | 4260 | 104 | 0.94 | OK |  |  |
| 249 | 44 min |  | 2026-11-27 11:04, without VAD | 12.0 min | 4943 | 112 | 0.95 | OK |  |  |
| 250 | 31 min |  | 2026-11-27 11:10, without VAD | 6.9 min | 3217 | 103 | 0.94 | OK |  |  |
| 251 | 49 min |  | 2026-11-27 11:19, without VAD | 8.8 min | 4621 | 94 | 0.95 | OK |  |  |
| 252 | 44 min |  | 2026-11-27 11:27, without VAD | 7.3 min | 4194 | 96 | 0.94 | OK |  |  |
| 253 | 64 min |  | 2026-11-27 11:39, without VAD | 12.5 min | 6885 | 107 | 0.94 | OK |  |  |
| 254 | 56 min |  | 2026-11-27 11:48, without VAD | 9.1 min | 5261 | 94 | 0.93 | OK |  |  |
| 255 | 45 min |  | 2026-11-27 11:56, without VAD | 7.6 min | 4653 | 103 | 0.91 | OK |  |  |
| 256 | 32 min |  | 2026-11-27 12:03, without VAD | 6.9 min | 3134 | 97 | 0.91 | OK |  |  |
| 257 | 48 min |  | 2026-11-27 12:13, without VAD | 10.3 min | 4801 | 100 | 0.96 | OK |  |  |
| 258 | 69 min |  | 2026-11-27 12:28, without VAD | 15.2 min | 7304 | 106 | 0.93 | OK |  |  |
| 259 | 52 min |  | 2026-11-27 12:39, without VAD | 10.6 min | 5717 | 109 | 0.93 | OK |  |  |
| 260 | 66 min |  | 2026-11-27 12:52, without VAD | 12.6 min | 6823 | 103 | 0.93 | OK |  |  |
| 261 | 63 min |  | 2026-11-27 13:03, without VAD | 11.5 min | 6534 | 104 | 0.94 | OK |  |  |
| 262 | 20 min |  | 2026-11-27 13:06, without VAD | 3.5 min | 2072 | 106 | 0.94 | OK |  |  |
| 263 | 58 min |  | 2026-11-27 13:18, without VAD | 11.7 min | 6087 | 106 | 0.93 | OK |  |  |
| 264 | 53 min |  | 2026-11-27 13:31, without VAD | 12.7 min | 5881 | 110 | 0.93 | OK |  |  |
| 265 | 41 min |  | not recorded | not recorded | 4629 | 113 | 0.93 | OK |  |  |
| 266 | 43 min |  | 2026-11-27 13:48, without VAD | 9.1 min | 4438 | 102 | 0.92 | OK |  |  |
| 267 | 43 min |  | 2026-11-27 13:56, without VAD | 7.2 min | 4633 | 107 | 0.95 | OK |  |  |
| 268 | 45 min |  | 2026-11-27 14:04, without VAD | 8.8 min | 4560 | 101 | 0.94 | OK |  |  |
| 269 | 40 min |  | 2026-11-27 14:13, without VAD | 8.8 min | 4297 | 109 | 0.94 | OK |  |  |
| 270 | 54 min |  | 2026-11-27 14:26, without VAD | 12.8 min | 6053 | 111 | 0.93 | OK |  |  |
| 271 | 55 min |  | 2026-11-27 14:39, without VAD | 12.6 min | 5994 | 108 | 0.92 | OK |  |  |
| 272 | 69 min |  | 2026-11-27 14:52, without VAD | 13.5 min | 7270 | 106 | 0.94 | OK |  |  |
| 273 | 79 min |  | 2026-11-27 15:07, without VAD | 14.7 min | 8597 | 108 | 0.94 | OK |  |  |
| 274 | 59 min |  | 2026-11-27 15:23, without VAD | 16.1 min | 6867 | 117 | 0.97 | OK |  |  |
| 275 | 87 min |  | not recorded | not recorded | 8639 | 99 | 0.97 | OK |  |  |
| 276 | 99 min |  | 2026-11-27 16:03, without VAD | 24.7 min | 10289 | 104 | 0.97 | OK |  |  |
| 277 | 127 min |  | 2026-11-27 16:36, without VAD | 32.9 min | 13767 | 108 | 0.96 | OK |  |  |
| 278 | 44 min |  | 2026-11-27 16:45, without VAD | 9.4 min | 4393 | 100 | 0.93 | OK |  |  |
| 279 | 37 min |  | 2026-11-27 16:56, without VAD | 10.2 min | 4149 | 113 | 0.94 | OK |  |  |
| 280 | 65 min |  | 2026-11-27 17:11, without VAD | 15.4 min | 6995 | 107 | 0.92 | OK |  |  |
| 281 | 37 min |  | 2026-11-27 17:20, without VAD | 9.4 min | 3875 | 104 | 0.93 | OK |  |  |
| 282 | 44 min |  | 2026-11-27 17:31, without VAD | 10.2 min | 4865 | 111 | 0.94 | OK |  |  |
| 283 | 49 min |  | 2026-11-27 17:41, without VAD | 10.8 min | 5127 | 104 | 0.91 | OK |  |  |
| 284 | 32 min |  | 2026-11-27 17:51, without VAD | 9.2 min | 3334 | 104 | 0.93 | OK |  |  |
| 285 | 80 min |  | 2026-11-27 18:06, without VAD | 15.1 min | 8268 | 103 | 0.94 | OK |  |  |
| 286 | 39 min |  | 2026-11-27 18:14, without VAD | 7.8 min | 4056 | 104 | 0.95 | OK |  |  |
| 287 | 22 min |  | 2026-11-27 18:17, without VAD | 3.5 min | 1964 | 88 | 0.75 | OK |  |  |
| 288 | 32 min |  | 2026-11-27 18:22, without VAD | 4.8 min | 3233 | 102 | 0.94 | OK |  |  |
| 289 | 50 min |  | 2026-11-27 18:31, without VAD | 9.5 min | 5367 | 107 | 0.93 | OK |  |  |
| 290 | 29 min |  | not recorded | not recorded | 3006 | 104 | 0.93 | OK |  |  |
| 291 | 86 min |  | 2026-11-27 18:58, without VAD | 19.4 min | 9095 | 106 | 0.95 | OK |  |  |
| 292 | 52 min |  | 2026-11-27 19:09, without VAD | 11.0 min | 5709 | 109 | 0.94 | OK |  |  |
| 293 | 135 min |  | 2026-11-27 20:11, without VAD | 37.7 min | 15103 | 112 | 0.95 | OK |  |  |
| 294 | 48 min |  | 2026-11-27 20:22, without VAD | 10.9 min | 5031 | 105 | 0.93 | OK |  |  |
| 295 | 33 min |  | not recorded | not recorded | 3336 | 101 | 0.93 | OK |  |  |
| 296 | 34 min |  | 2026-11-27 20:35, without VAD | 7.1 min | 3532 | 105 | 0.94 | OK |  |  |
| 297 | 60 min |  | 2026-11-27 20:50, without VAD | 15.5 min | 6517 | 109 | 0.93 | OK |  |  |
| 298 | 51 min |  | 2026-11-27 21:00, without VAD | 9.9 min | 5575 | 109 | 0.95 | OK |  |  |
| 299 | 80 min |  | 2026-11-27 21:20, without VAD | 19.7 min | 8611 | 108 | 0.95 | OK |  |  |
| 300 | 26 min |  | 2026-11-27 21:27, without VAD | 7.2 min | 2809 | 107 | 0.93 | OK |  |  |
| 301 | 55 min |  | 2026-11-23 17:38, without VAD | 81.1 min | 5838 | 106 | 0.96 | OK |  |  |
| 302 | 85 min |  | 2026-11-23 18:05, without VAD | 26.8 min | 9333 | 110 | 0.96 | OK |  |  |
| 303 | 88 min |  | 2026-11-23 18:29, without VAD | 23.7 min | 9919 | 113 | 0.96 | OK |  |  |
| 304 | 47 min |  | 2026-11-23 18:39, without VAD | 9.7 min | 5406 | 115 | 0.94 | OK |  |  |
| 305 | 50 min |  | 2026-11-23 18:48, without VAD | 9.7 min | 5660 | 113 | 0.95 | OK |  |  |
| 306 | 53 min |  | 2026-11-23 18:58, without VAD | 9.6 min | 5734 | 108 | 0.95 | OK |  |  |
| 307 | 45 min |  | 2026-11-23 19:13, without VAD | 14.6 min | 5324 | 119 | 0.95 | OK |  |  |
| 308 | 23 min |  | 2026-11-23 19:39, without VAD | 6.4 min | 2546 | 111 | 0.94 | OK |  |  |
| 309 | 57 min |  | 2026-11-23 19:51, without VAD | 12.3 min | 6529 | 114 | 0.93 | OK |  |  |
| 310 | 39 min |  | 2026-11-23 19:59, without VAD | 8.0 min | 4176 | 107 | 0.92 | OK |  |  |
| 311 | 40 min |  | 2026-11-23 20:59, without VAD | 8.9 min | 4311 | 108 | 0.94 | OK |  |  |
| 312 | 41 min |  | 2026-11-23 21:11, without VAD | 12.7 min | 4586 | 112 | 0.93 | OK |  |  |
| 313 | 43 min |  | 2026-11-23 21:20, without VAD | 8.7 min | 4490 | 105 | 0.94 | OK |  |  |
| 314 | 54 min |  | 2026-11-23 21:31, without VAD | 10.9 min | 5692 | 106 | 0.94 | OK |  |  |
| 315 | 24 min |  | 2026-11-23 21:37, without VAD | 5.7 min | 2649 | 108 | 0.94 | OK |  |  |
| 316 | 48 min |  | 2026-11-23 21:48, without VAD | 10.8 min | 5022 | 106 | 0.92 | OK |  |  |
| 317 | 64 min |  | 2026-11-23 22:02, without VAD | 14.3 min | 6755 | 106 | 0.91 | OK |  |  |
| 318 | 60 min |  | 2026-11-23 22:16, without VAD | 14.4 min | 6938 | 115 | 0.94 | OK |  |  |
| 319 | 37 min |  | 2026-11-23 22:26, without VAD | 9.9 min | 3885 | 104 | 0.95 | OK |  |  |
| 320 | 71 min |  | 2026-11-23 22:44, without VAD | 18.3 min | 7389 | 104 | 0.94 | OK |  |  |
| 321 | 50 min |  | 2026-11-23 22:58, without VAD | 13.3 min | 5214 | 105 | 0.93 | OK |  |  |
| 322 | 38 min |  | 2026-11-23 23:06, without VAD | 8.0 min | 4203 | 110 | 0.94 | OK |  |  |
| 323 | 23 min |  | 2026-11-23 23:10, without VAD | 4.3 min | 2457 | 107 | 0.93 | OK |  |  |
| 324 | 60 min |  | not recorded | not recorded | 6449 | 108 | 0.93 | OK |  |  |
| 325 | 16 min |  | 2026-11-23 23:29, without VAD | 6.2 min | 1696 | 109 | 0.94 | OK |  |  |
| 326 | 31 min |  | 2026-11-23 23:35, without VAD | 5.6 min | 3163 | 102 | 0.95 | OK |  |  |
| 327 | 65 min |  | 2026-11-23 23:50, without VAD | 14.6 min | 6644 | 102 | 0.92 | OK |  |  |
| 328 | 71 min |  | 2026-11-24 00:07, without VAD | 17.0 min | 7683 | 108 | 0.94 | OK |  |  |
| 329 | 54 min |  | 2026-11-24 00:20, without VAD | 13.8 min | 5990 | 110 | 0.93 | OK |  |  |
| 330 | 59 min |  | 2026-11-24 00:33, without VAD | 12.2 min | 5765 | 98 | 0.92 | OK |  |  |
| 331 | 34 min |  | 2026-11-24 00:39, without VAD | 6.7 min | 3394 | 101 | 0.92 | OK |  |  |
| 332 | 46 min |  | 2026-11-24 00:49, without VAD | 9.4 min | 4832 | 104 | 0.94 | OK |  |  |
| 333 | 53 min |  | 2026-11-24 01:00, without VAD | 11.3 min | 5578 | 105 | 0.95 | OK |  |  |
| 334 | 43 min |  | 2026-11-24 01:08, without VAD | 7.8 min | 4607 | 107 | 0.94 | OK |  |  |
| 335 | 32 min |  | 2026-11-24 01:15, without VAD | 7.5 min | 3249 | 102 | 0.95 | OK |  |  |
| 336 | 65 min |  | 2026-11-24 01:29, without VAD | 13.7 min | 7092 | 109 | 0.95 | OK |  |  |
| 337 | 65 min |  | 2026-11-24 01:44, without VAD | 15.3 min | 7406 | 113 | 0.93 | OK |  |  |
| 338 | 53 min |  | 2026-11-24 01:55, without VAD | 10.8 min | 5256 | 99 | 0.95 | OK |  |  |
| 339 | 30 min |  | 2026-11-24 02:01, without VAD | 5.9 min | 3114 | 105 | 0.95 | OK |  |  |
| 340 | 83 min |  | not recorded | not recorded | 9891 | 119 | 0.94 | OK |  |  |
| 341 | 25 min |  | 2026-11-24 02:37, without VAD | 5.6 min | 2549 | 102 | 0.94 | OK |  |  |
| 342 | 90 min |  | 2026-11-24 03:00, without VAD | 22.8 min | 10055 | 111 | 0.94 | OK |  |  |
| 343 | 16 min |  | 2026-11-24 03:03, without VAD | 3.2 min | 1667 | 104 | 0.94 | OK |  |  |
| 344 | 91 min |  | 2026-11-24 03:31, without VAD | 28.5 min | 11155 | 122 | 0.92 | OK |  |  |
| 345 | 19 min |  | 2026-11-24 03:38, without VAD | 6.6 min | 2390 | 128 | 0.94 | OK |  |  |
| 346 | 63 min |  | 2026-11-24 03:50, without VAD | 12.1 min | 6513 | 103 | 0.93 | OK |  |  |
| 347 | 22 min |  | 2026-11-24 03:54, without VAD | 3.8 min | 2242 | 103 | 0.94 | OK |  |  |
| 348 | 38 min |  | 2026-11-24 04:01, without VAD | 7.0 min | 4086 | 109 | 0.95 | OK |  |  |
| 349 | 39 min |  | 2026-11-24 04:10, without VAD | 9.5 min | 3908 | 101 | 0.91 | OK |  |  |
| 350 | 44 min |  | 2026-11-24 04:21, without VAD | 10.4 min | 4911 | 112 | 0.94 | OK |  |  |
| 351 | 21 min |  | 2026-11-24 04:25, without VAD | 4.6 min | 2190 | 103 | 0.95 | OK |  |  |
| 352 | 33 min |  | 2026-11-24 04:31, without VAD | 5.7 min | 3300 | 99 | 0.96 | OK |  |  |
| 353 | 65 min |  | 2026-11-24 04:47, without VAD | 15.8 min | 6906 | 106 | 0.95 | OK |  |  |
| 354 | 72 min |  | 2026-11-24 05:04, without VAD | 17.4 min | 7988 | 111 | 0.94 | OK |  |  |
| 355 | 47 min |  | 2026-11-24 05:18, without VAD | 14.0 min | 5268 | 111 | 0.94 | OK |  |  |
| 356 | 48 min |  | 2026-11-24 05:31, without VAD | 12.7 min | 5099 | 106 | 0.95 | OK |  |  |
| 357 | 36 min |  | 2026-11-24 05:40, without VAD | 8.7 min | 3787 | 107 | 0.96 | OK |  |  |
| 358 | 44 min |  | 2026-11-24 05:48, without VAD | 8.5 min | 4826 | 109 | 0.96 | OK |  |  |
| 359 | 45 min |  | 2026-11-24 05:58, without VAD | 10.2 min | 4895 | 110 | 0.96 | OK |  |  |
| 360 | 51 min |  | 2026-11-24 06:11, without VAD | 13.0 min | 5506 | 108 | 0.94 | OK |  |  |
| 361 | 37 min |  | 2026-11-24 06:18, without VAD | 6.9 min | 3808 | 102 | 0.95 | OK |  |  |
| 362 | 35 min |  | 2026-11-24 06:27, without VAD | 8.7 min | 3836 | 109 | 0.95 | OK |  |  |
| 363 | 35 min |  | 2026-11-24 06:34, without VAD | 7.3 min | 3746 | 107 | 0.96 | OK |  |  |
| 364 | 61 min |  | 2026-11-24 06:49, without VAD | 14.8 min | 6650 | 109 | 0.94 | OK |  |  |
| 365 | 63 min |  | 2026-11-24 07:04, without VAD | 14.8 min | 6601 | 104 | 0.95 | OK |  |  |
| 366 | 36 min |  | 2026-11-24 07:10, without VAD | 6.3 min | 3909 | 107 | 0.94 | OK |  |  |
| 367 | 54 min |  | 2026-11-24 07:24, without VAD | 13.7 min | 6320 | 117 | 0.95 | OK |  |  |
| 368 | 42 min |  | 2026-11-24 07:33, without VAD | 9.1 min | 4645 | 111 | 0.93 | OK |  |  |
| 369 | 49 min |  | not recorded | not recorded | 5854 | 119 | 0.94 | OK |  |  |
| 370 | 40 min |  | 2026-11-24 07:56, without VAD | 12.6 min | 4318 | 109 | 0.94 | OK |  |  |
| 371 | 48 min |  | 2026-11-25 19:28, without VAD | 9.6 min | 5525 | 114 | 0.95 | OK |  |  |
| 372 | 58 min |  | 2026-11-25 19:41, without VAD | 12.2 min | 6523 | 113 | 0.94 | OK |  |  |
| 373 | 48 min |  | 2026-11-25 19:53, without VAD | 12.1 min | 5197 | 108 | 0.94 | OK |  |  |
| 374 | 36 min |  | 2026-11-25 20:02, without VAD | 9.8 min | 3920 | 110 | 0.94 | OK |  |  |
| 375 | 47 min |  | 2026-11-25 20:14, without VAD | 11.7 min | 5349 | 114 | 0.95 | OK |  |  |
| 376 | 67 min |  | 2026-11-25 20:32, without VAD | 18.1 min | 7082 | 106 | 0.95 | OK |  |  |
| 377 | 45 min |  | 2026-11-25 20:45, without VAD | 13.2 min | 5011 | 112 | 0.96 | OK |  |  |
| 378 | 49 min |  | 2026-11-25 20:55, without VAD | 10.0 min | 5217 | 106 | 0.95 | OK |  |  |
| 379 | 60 min |  | 2026-11-25 21:09, without VAD | 14.0 min | 6682 | 112 | 0.94 | OK |  |  |
| 380 | 46 min |  | 2026-11-25 21:20, without VAD | 10.4 min | 5012 | 109 | 0.93 | OK |  |  |
| 381 | 60 min |  | 2026-11-25 21:36, without VAD | 16.6 min | 6739 | 113 | 0.93 | OK |  |  |
| 382 | 49 min |  | 2026-11-25 21:50, without VAD | 13.4 min | 5429 | 111 | 0.95 | OK |  |  |
| 383 | 69 min |  | 2026-11-25 22:10, without VAD | 19.7 min | 7811 | 113 | 0.94 | OK |  |  |
| 384 | 26 min |  | 2026-11-25 22:18, without VAD | 8.4 min | 2723 | 105 | 0.94 | OK |  |  |
| 385 | 47 min |  | 2026-11-25 22:28, without VAD | 10.5 min | 5321 | 113 | 0.95 | OK |  |  |
| 386 | 44 min |  | 2026-11-25 22:38, without VAD | 9.3 min | 4936 | 112 | 0.95 | OK |  |  |
| 387 | 97 min |  | 2026-11-25 22:56, without VAD | 18.3 min | 10639 | 110 | 0.94 | OK |  |  |
| 388 | 83 min |  | 2026-11-25 23:13, without VAD | 16.9 min | 9557 | 115 | 0.92 | OK |  |  |
| 389 | 82 min |  | 2026-11-25 23:30, without VAD | 17.5 min | 8987 | 110 | 0.93 | OK |  |  |
| 390 | 81 min |  | 2026-11-25 23:47, without VAD | 17.0 min | 8980 | 112 | 0.94 | OK |  |  |
| 391 | 81 min |  | not recorded | not recorded | 9428 | 116 | 0.94 | FLAGGED: 6 non-Arabic words, first at 69.6 min |  |  |
| 392 | 76 min |  | 2026-11-26 00:22, without VAD | 13.5 min | 8717 | 115 | 0.90 | OK |  |  |
| 393 | 42 min |  | 2026-11-26 00:29, without VAD | 7.6 min | 4585 | 108 | 0.95 | OK |  |  |
| 394 | 52 min |  | 2026-11-26 00:39, without VAD | 9.9 min | 5847 | 112 | 0.94 | OK |  |  |
| 395 | 46 min |  | 2026-11-26 00:46, without VAD | 7.5 min | 4544 | 99 | 0.93 | OK |  |  |
| 396 | 65 min |  | 2026-11-26 00:59, without VAD | 12.4 min | 7109 | 109 | 0.93 | OK |  |  |
| 397 | 28 min |  | 2026-11-26 01:05, without VAD | 6.0 min | 3151 | 114 | 0.95 | OK |  |  |
| 398 | 66 min |  | 2026-11-26 01:20, without VAD | 15.0 min | 7272 | 110 | 0.93 | OK |  |  |
| 399 | 34 min |  | 2026-11-26 01:27, without VAD | 6.7 min | 3637 | 106 | 0.93 | OK |  |  |
| 400 | 51 min |  | 2026-11-26 01:38, without VAD | 11.5 min | 5304 | 105 | 0.93 | OK |  |  |
| 401 | 50 min |  | 2026-11-26 01:48, without VAD | 9.5 min | 5228 | 104 | 0.92 | OK |  |  |
| 402 | 53 min |  | 2026-11-26 01:58, without VAD | 10.3 min | 5597 | 105 | 0.93 | OK |  |  |
| 403 | 45 min |  | 2026-11-26 02:08, without VAD | 10.1 min | 5000 | 111 | 0.94 | OK |  |  |
| 404 | 30 min |  | 2026-11-26 02:14, without VAD | 6.5 min | 3309 | 112 | 0.94 | OK |  |  |
| 405 | 54 min |  | 2026-11-26 02:25, without VAD | 11.0 min | 5577 | 103 | 0.94 | OK |  |  |
| 406 | 48 min |  | 2026-11-26 02:34, without VAD | 9.0 min | 5023 | 104 | 0.95 | OK |  |  |
| 407 | 60 min |  | 2026-11-26 02:47, without VAD | 12.7 min | 6739 | 113 | 0.94 | OK |  |  |
| 408 | 53 min |  | 2026-11-26 02:59, without VAD | 12.3 min | 6160 | 116 | 0.93 | OK |  |  |
| 409 | 49 min |  | 2026-11-26 03:09, without VAD | 9.5 min | 5259 | 108 | 0.94 | OK |  |  |
| 410 | 45 min |  | 2026-11-26 03:18, without VAD | 9.1 min | 4731 | 105 | 0.94 | OK |  |  |
| 411 | 37 min |  | 2026-11-26 03:26, without VAD | 8.0 min | 4083 | 111 | 0.92 | OK |  |  |
| 412 | 70 min |  | 2026-11-26 03:42, without VAD | 16.0 min | 7697 | 111 | 0.93 | OK |  |  |
| 413 | 62 min |  | 2026-11-26 03:56, without VAD | 14.2 min | 6479 | 104 | 0.93 | OK |  |  |
| 414 | 54 min |  | 2026-11-26 04:06, without VAD | 10.0 min | 5597 | 104 | 0.94 | OK |  |  |
| 415 | 45 min |  | 2026-11-26 04:17, without VAD | 11.2 min | 5021 | 112 | 0.92 | OK |  |  |
| 416 | 45 min |  | 2026-11-26 04:26, without VAD | 8.7 min | 4894 | 110 | 0.94 | OK |  |  |
| 417 | 39 min |  | 2026-11-26 04:33, without VAD | 7.1 min | 4255 | 108 | 0.94 | OK |  |  |
| 418 | 41 min |  | 2026-11-26 04:42, without VAD | 9.2 min | 4554 | 112 | 0.94 | OK |  |  |
| 419 | 55 min |  | 2026-11-26 04:53, without VAD | 10.6 min | 5935 | 109 | 0.93 | OK |  |  |
| 420 | 55 min |  | 2026-11-26 05:06, without VAD | 12.7 min | 6093 | 111 | 0.94 | OK |  |  |
| 421 | 41 min |  | 2026-11-26 05:15, without VAD | 9.2 min | 4600 | 112 | 0.95 | OK |  |  |
| 422 | 44 min |  | 2026-11-26 05:24, without VAD | 8.7 min | 4747 | 107 | 0.92 | OK |  |  |
| 423 | 49 min |  | 2026-11-26 05:33, without VAD | 9.0 min | 5206 | 107 | 0.94 | OK |  |  |
| 424 | 55 min |  | 2026-11-26 05:48, without VAD | 15.4 min | 6024 | 110 | 0.95 | OK |  |  |
| 425 | 32 min |  | 2026-11-26 05:55, without VAD | 6.7 min | 3675 | 115 | 0.93 | OK |  |  |
| 426 | 49 min |  | 2026-11-26 06:05, without VAD | 10.3 min | 5156 | 105 | 0.94 | OK |  |  |
| 427 | 58 min |  | 2026-11-26 06:19, without VAD | 13.8 min | 6207 | 106 | 0.94 | OK |  |  |
| 428 | 59 min |  | 2026-11-26 06:29, without VAD | 10.0 min | 6183 | 105 | 0.93 | OK |  |  |
| 429 | 19 min |  | 2026-11-26 06:32, without VAD | 3.1 min | 2013 | 108 | 0.95 | OK |  |  |
| 430 | 58 min |  | not recorded | not recorded | 5962 | 103 | 0.95 | OK |  |  |
| 431 | 49 min |  | 2026-11-26 06:55, without VAD | 8.3 min | 4862 | 99 | 0.95 | OK |  |  |
| 432 | 55 min |  | 2026-11-26 07:07, without VAD | 12.3 min | 5815 | 106 | 0.94 | OK |  |  |
| 433 | 44 min |  | 2026-11-26 07:17, without VAD | 9.7 min | 4640 | 105 | 0.94 | OK |  |  |
| 434 | 41 min |  | 2026-11-26 07:27, without VAD | 9.9 min | 4258 | 103 | 0.94 | OK |  |  |
| 435 | 60 min |  | 2026-11-26 07:39, without VAD | 12.7 min | 6220 | 103 | 0.94 | OK |  |  |
| 436 | 45 min |  | 2026-11-26 07:49, without VAD | 10.1 min | 4715 | 104 | 0.94 | OK |  |  |
| 437 | 46 min |  | 2026-11-26 07:57, without VAD | 7.8 min | 4890 | 105 | 0.94 | OK |  |  |
| 438 | 40 min |  | 2026-11-26 08:06, without VAD | 8.9 min | 4252 | 106 | 0.93 | OK |  |  |
| 439 | 22 min |  | 2026-11-26 08:12, without VAD | 6.0 min | 2241 | 102 | 0.93 | OK |  |  |
| 440 | 47 min |  | 2026-11-26 08:23, without VAD | 10.7 min | 5113 | 109 | 0.94 | OK |  |  |
| 441 | 56 min |  | not recorded | not recorded | 5787 | 103 | 0.94 | OK |  |  |
| 442 | 70 min |  | 2026-11-26 08:48, without VAD | 14.6 min | 7210 | 102 | 0.94 | OK |  |  |
| 443 | 53 min |  | 2026-11-26 09:01, without VAD | 12.7 min | 5759 | 108 | 0.92 | OK |  |  |
| 444 | 69 min |  | 2026-11-26 09:16, without VAD | 15.5 min | 7327 | 107 | 0.93 | OK |  |  |
| 445 | 34 min |  | 2026-11-26 09:25, without VAD | 9.2 min | 3779 | 111 | 0.94 | OK |  |  |
| 446 | 47 min |  | 2026-11-26 09:35, without VAD | 9.9 min | 4995 | 107 | 0.95 | OK |  |  |
| 447 | 53 min |  | 2026-11-26 09:48, without VAD | 13.1 min | 5845 | 110 | 0.93 | OK |  |  |
| 448 | 46 min |  | 2026-11-26 09:59, without VAD | 10.3 min | 5191 | 112 | 0.93 | OK |  |  |
| 449 | 40 min |  | 2026-11-26 10:06, without VAD | 7.5 min | 4509 | 113 | 0.93 | OK |  |  |
| 450 | 35 min |  | 2026-11-26 10:14, without VAD | 7.5 min | 3453 | 99 | 0.94 | OK |  |  |
| 451 | 31 min |  | 2026-11-26 10:19, without VAD | 5.0 min | 3140 | 100 | 0.94 | OK |  |  |
| 452 | 62 min |  | 2026-11-26 10:30, without VAD | 10.8 min | 6547 | 106 | 0.92 | OK |  |  |
| 453 | 59 min |  | 2026-11-26 10:42, without VAD | 12.0 min | 6503 | 110 | 0.93 | OK |  |  |
| 454 | 40 min |  | 2026-11-26 10:50, without VAD | 8.1 min | 4034 | 101 | 0.93 | OK |  |  |
| 455 | 64 min |  | 2026-11-26 11:02, without VAD | 12.6 min | 6664 | 105 | 0.93 | OK |  |  |
| 456 | 52 min |  | 2026-11-26 11:14, without VAD | 11.8 min | 5692 | 110 | 0.93 | OK |  |  |
| 457 | 49 min |  | 2026-11-26 11:25, without VAD | 11.0 min | 5162 | 106 | 0.95 | OK |  |  |
| 458 | 32 min |  | 2026-11-26 11:32, without VAD | 6.7 min | 3536 | 111 | 0.94 | OK |  |  |
| 459 | 37 min |  | 2026-11-26 11:40, without VAD | 8.0 min | 4094 | 110 | 0.93 | OK |  |  |
| 460 | 55 min |  | not recorded | not recorded | 6368 | 117 | 0.94 | OK |  |  |
| 461 | 53 min |  | 2026-11-26 12:05, without VAD | 11.1 min | 5468 | 104 | 0.95 | OK |  |  |
| 462 | 44 min |  | 2026-11-26 12:13, without VAD | 8.6 min | 4806 | 110 | 0.93 | OK |  |  |
| 463 | 53 min |  | 2026-11-26 12:26, without VAD | 12.7 min | 5949 | 112 | 0.93 | OK |  |  |
| 464 | 35 min |  | not recorded | not recorded | 3969 | 114 | 0.94 | OK |  |  |
| 465 | 48 min |  | 2026-11-26 12:43, without VAD | 9.9 min | 5469 | 113 | 0.95 | OK |  |  |
| 466 | 48 min |  | 2026-11-26 12:52, without VAD | 8.8 min | 5368 | 113 | 0.90 | OK |  |  |
| 467 | 46 min |  | 2026-11-26 13:00, without VAD | 8.7 min | 4668 | 102 | 0.94 | OK |  |  |
| 468 | 60 min |  | 2026-11-26 13:13, without VAD | 12.7 min | 6094 | 102 | 0.94 | OK |  |  |
| 469 | 42 min |  | 2026-11-26 13:21, without VAD | 7.9 min | 4486 | 106 | 0.95 | OK |  |  |
| 470 | 51 min |  | not recorded | not recorded | 5111 | 101 | 0.94 | OK |  |  |
| 471 | 49 min |  | 2026-11-26 13:39, without VAD | 9.3 min | 5139 | 104 | 0.93 | OK |  |  |
| 472 | 40 min |  | 2026-11-26 13:47, without VAD | 8.3 min | 4349 | 109 | 0.91 | OK |  |  |
| 473 | 41 min |  | 2026-11-26 13:54, without VAD | 7.0 min | 4700 | 114 | 0.95 | OK |  |  |
| 474 | 51 min |  | 2026-11-26 14:04, without VAD | 10.6 min | 5584 | 110 | 0.94 | OK |  |  |
| 475 | 63 min |  | 2026-11-26 14:20, without VAD | 15.8 min | 6763 | 108 | 0.94 | OK |  |  |
| 476 | 33 min |  | 2026-11-26 14:26, without VAD | 5.9 min | 3356 | 103 | 0.91 | OK |  |  |
| 477 | 58 min |  | 2026-11-26 14:40, without VAD | 13.5 min | 6135 | 106 | 0.95 | OK |  |  |
| 478 | 39 min |  | 2026-11-26 14:49, without VAD | 9.9 min | 4353 | 110 | 0.94 | OK |  |  |
| 479 | 35 min |  | 2026-11-26 14:55, without VAD | 5.9 min | 3786 | 109 | 0.95 | OK |  |  |
| 480 | 42 min |  | 2026-11-26 15:04, without VAD | 9.2 min | 4403 | 105 | 0.96 | OK |  |  |
| 481 | 34 min |  | 2026-11-26 15:14, without VAD | 9.3 min | 3606 | 105 | 0.95 | OK |  |  |
| 482 | 42 min |  | 2026-11-26 15:27, without VAD | 13.7 min | 4700 | 113 | 0.95 | OK |  |  |
| 483 | 41 min |  | 2026-11-26 15:35, without VAD | 7.4 min | 4224 | 104 | 0.96 | OK |  |  |
| 484 | 52 min |  | 2026-11-26 15:47, without VAD | 11.7 min | 5154 | 99 | 0.94 | OK |  |  |
| 485 | 30 min |  | 2026-11-26 15:54, without VAD | 7.5 min | 3366 | 114 | 0.95 | OK |  |  |
| 486 | 42 min |  | 2026-11-26 16:06, without VAD | 12.0 min | 4743 | 113 | 0.95 | OK |  |  |
| 487 | 19 min |  | 2026-11-26 16:11, without VAD | 5.2 min | 2179 | 113 | 0.95 | OK |  |  |
| 488 | 47 min |  | 2026-11-26 16:20, without VAD | 8.9 min | 4794 | 103 | 0.96 | OK |  |  |
| 489 | 64 min |  | 2026-11-26 16:35, without VAD | 14.9 min | 6719 | 105 | 0.95 | OK |  |  |
| 490 | 42 min |  | 2026-11-26 16:43, without VAD | 8.4 min | 4152 | 100 | 0.95 | OK |  |  |
| 491 | 48 min |  | 2026-11-26 16:54, without VAD | 10.5 min | 4872 | 101 | 0.95 | OK |  |  |
| 492 | 38 min |  | 2026-11-26 17:05, without VAD | 10.6 min | 4322 | 114 | 0.94 | OK |  |  |
| 493 | 38 min |  | 2026-11-26 17:12, without VAD | 7.7 min | 3874 | 102 | 0.94 | OK |  |  |
| 494 | 53 min |  | 2026-11-26 17:23, without VAD | 11.1 min | 5301 | 100 | 0.95 | OK |  |  |
| 495 | 31 min |  | 2026-11-26 17:32, without VAD | 8.4 min | 3175 | 103 | 0.95 | OK |  |  |
| 496 | 55 min |  | 2026-11-26 17:47, without VAD | 15.3 min | 6495 | 118 | 0.92 | OK |  |  |
| 497 | 56 min |  | 2026-11-26 18:02, without VAD | 15.2 min | 6121 | 109 | 0.95 | OK |  |  |
| 498 | 65 min |  | 2026-11-26 18:17, without VAD | 14.9 min | 7128 | 110 | 0.96 | OK |  |  |
| 499 | 51 min |  | 2026-11-26 18:28, without VAD | 11.0 min | 5579 | 110 | 0.96 | OK |  |  |
| 500 | 41 min |  | 2026-11-26 18:38, without VAD | 10.4 min | 4363 | 108 | 0.97 | OK |  |  |
| 501 | 54 min |  | 2026-11-26 18:52, without VAD | 13.9 min | 6204 | 115 | 0.96 | OK |  |  |
| 502 | 41 min |  | 2026-11-26 19:02, without VAD | 9.7 min | 4307 | 105 | 0.94 | OK |  |  |
| 503 | 54 min |  | not recorded | not recorded | 4405 | 82 | 0.97 | FLAGGED: gap of 12.1 min |  |  |
| 504 | 54 min |  | 2026-11-26 19:20, without VAD | 10.7 min | 5719 | 106 | 0.96 | OK |  |  |
| 505 | 28 min |  | 2026-11-26 19:25, without VAD | 5.1 min | 2890 | 105 | 0.97 | OK |  |  |
| 506 | 50 min |  | not recorded | not recorded | 5370 | 108 | 0.96 | OK |  |  |
| 507 | 49 min |  | 2026-11-26 19:45, without VAD | 8.7 min | 5546 | 113 | 0.96 | OK |  |  |
| 508 | 18 min |  | 2026-11-26 19:48, without VAD | 3.0 min | 1967 | 111 | 0.97 | OK |  |  |
| 509 | 37 min |  | 2026-11-26 19:56, without VAD | 8.2 min | 3900 | 106 | 0.97 | OK |  |  |
| 510 | 43 min |  | 2026-11-26 20:04, without VAD | 8.0 min | 4435 | 102 | 0.94 | OK |  |  |
| 511 | 49 min |  | 2026-11-26 20:15, without VAD | 10.3 min | 5410 | 111 | 0.95 | OK |  |  |
<!-- TABLE END -->
