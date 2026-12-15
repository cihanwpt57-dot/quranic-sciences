# Processing Log: at-Tashil li-'Ulum at-Tanzil (Ibn Juzayy), Arabic lessons

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: YouTube playlist (322 videos as mp3, yt-dlp, 2026-12-12) plus Majlis 231 from the teacher's channel; shrunk to 64 kbps mono after Whisper.
- Whisper large-v3 (faster-whisper 1.2.1), language `ar`, no VAD, no hotwords, beam 5, word timestamps.
- Machines: Kaggle (2 x Tesla T4, float16) for 1-283 in two chains of 40-lesson blocks; Runpod community cloud (float16, two transcribe.py processes on one GPU, `runpod_run.py`) for 284-323 after the Kaggle kernel had been queued for 1.5 h (the queued kernel was deleted unused). Second runs for 1, 30, 205, 268 on Runpod (int8_float16), merged with `merge_whisper.py` and consolidated.

## Timeline
- 2026-12-13 02:51 (local): Whisper (large-v3, no VAD, no hotwords) on Kaggle (2 x Tesla T4, float16), run tashil-1-40-a: lessons 1-40 imported.
- 2026-12-13 04:43 (local): Whisper (large-v3, no VAD, no hotwords) on Kaggle (2 x Tesla T4, float16), run tashil-161-201-b: lessons 161-201 imported.
- 2026-12-13 05:22 (local): Whisper (large-v3, no VAD, no hotwords) on Kaggle (2 x Tesla T4, float16), run tashil-41-80-a: lessons 41-80 imported.
- 2026-12-13 08:14 (local): Whisper (large-v3, no VAD, no hotwords) on Kaggle (2 x Tesla T4, float16), run tashil-202-242-b: lessons 202-242 imported.
- 2026-12-13 09:34 (local): Whisper (large-v3, no VAD, no hotwords) on Kaggle (2 x Tesla T4, float16), run tashil-81-120-a: lessons 81-120 imported.
- 2026-12-13 10:32 (local): Whisper (large-v3, no VAD, no hotwords) on Kaggle (2 x Tesla T4, float16), run tashil-243-283-b: lessons 243-283 imported.
- 2026-12-13 12:16 (local): Whisper (large-v3, no VAD, no hotwords) on Kaggle (2 x Tesla T4, float16), run tashil-121-160-a: lessons 121-160 imported.
- 2026-12-13 14:01 (local): Whisper on Runpod (community cloud, NVIDIA GeForce RTX 4090, float16, large-v3, no VAD, 2 workers on one GPU), lessons 284-323 because the Kaggle kernel was queued for hours: imported 40 of 40 into F:\Repo

## Problems and Findings

- Kaggle queue: the first kernel waited 3 h (21:18-00:27), later ones up to 2 h; one block was moved to Runpod.
- 2026-12-13: git could not add no. 202 ("Filename too long", Windows path limit); `core.longpaths` was switched on for this clone.
- Renumbering of 231-233 and the missing 207: see overview.json notes.
- No. 1 still has a one-word loop (7x) at its very end (69.1 min) after the merge. Not checked by ear.
- Spot check of content: commentary on at-Tashil (Majalis, sura by sura) as the titles say. Not checked by ear.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (float16): 278 lessons, 2026-12-12 to 2026-12-13, mean runtime 6.8 min
- Whisper on **runpod-4090** (float16): 40 lessons, 2026-12-13 to 2026-12-13, mean runtime 4.8 min
- Whisper on **runpod-4090** (int8_float16): 4 lessons, 2026-12-13 to 2026-12-13, mean runtime 4.9 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 322 transcripts in the text folder, 326 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 4 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 4 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 69 min |  | not recorded | not recorded | 5399 | 78 | 0.98 | FLAGGED: 1-word loop 7x at 69.1 min |  |  |
| 2 | 67 min |  | 2026-12-12 23:35, without VAD, kaggle-t4 | 8.6 min | 5123 | 77 | 0.98 | OK |  |  |
| 3 | 83 min |  | 2026-12-12 23:41, without VAD, kaggle-t4 | 8.2 min | 6895 | 83 | 0.98 | OK |  |  |
| 4 | 80 min |  | 2026-12-12 23:43, without VAD, kaggle-t4 | 8.6 min | 6516 | 81 | 0.98 | OK |  |  |
| 5 | 82 min |  | 2026-12-12 23:52, without VAD, kaggle-t4 | 10.5 min | 6811 | 83 | 0.97 | OK |  |  |
| 6 | 66 min |  | 2026-12-12 23:51, without VAD, kaggle-t4 | 7.5 min | 5157 | 78 | 0.97 | OK |  |  |
| 7 | 72 min |  | 2026-12-13 00:00, without VAD, kaggle-t4 | 7.8 min | 5589 | 77 | 0.97 | OK |  |  |
| 8 | 75 min |  | 2026-12-12 23:58, without VAD, kaggle-t4 | 7.2 min | 5741 | 76 | 0.97 | OK |  |  |
| 9 | 73 min |  | 2026-12-13 00:07, without VAD, kaggle-t4 | 7.1 min | 5552 | 76 | 0.97 | OK |  |  |
| 10 | 68 min |  | 2026-12-13 00:05, without VAD, kaggle-t4 | 7.2 min | 5323 | 79 | 0.97 | OK |  |  |
| 11 | 66 min |  | 2026-12-13 00:13, without VAD, kaggle-t4 | 6.2 min | 5126 | 78 | 0.97 | OK |  |  |
| 12 | 47 min |  | 2026-12-13 00:10, without VAD, kaggle-t4 | 5.3 min | 3920 | 83 | 0.97 | OK |  |  |
| 13 | 58 min |  | 2026-12-13 00:20, without VAD, kaggle-t4 | 7.2 min | 4494 | 78 | 0.97 | OK |  |  |
| 14 | 56 min |  | 2026-12-13 00:15, without VAD, kaggle-t4 | 5.0 min | 4008 | 71 | 0.97 | OK |  |  |
| 15 | 56 min |  | 2026-12-13 00:26, without VAD, kaggle-t4 | 6.1 min | 4283 | 77 | 0.97 | OK |  |  |
| 16 | 61 min |  | 2026-12-13 00:24, without VAD, kaggle-t4 | 8.3 min | 5028 | 82 | 0.97 | OK |  |  |
| 17 | 60 min |  | 2026-12-13 00:33, without VAD, kaggle-t4 | 6.2 min | 4751 | 79 | 0.97 | OK |  |  |
| 18 | 50 min |  | 2026-12-13 00:28, without VAD, kaggle-t4 | 4.7 min | 3771 | 75 | 0.97 | OK |  |  |
| 19 | 55 min |  | 2026-12-13 00:39, without VAD, kaggle-t4 | 6.4 min | 4474 | 81 | 0.97 | OK |  |  |
| 20 | 61 min |  | 2026-12-13 00:35, without VAD, kaggle-t4 | 6.4 min | 4832 | 79 | 0.97 | OK |  |  |
| 21 | 61 min |  | 2026-12-13 00:46, without VAD, kaggle-t4 | 6.9 min | 5103 | 84 | 0.97 | OK |  |  |
| 22 | 62 min |  | 2026-12-13 00:41, without VAD, kaggle-t4 | 6.2 min | 4839 | 78 | 0.96 | OK |  |  |
| 23 | 65 min |  | 2026-12-13 00:54, without VAD, kaggle-t4 | 8.2 min | 5148 | 79 | 0.97 | OK |  |  |
| 24 | 62 min |  | 2026-12-13 00:48, without VAD, kaggle-t4 | 6.8 min | 4796 | 77 | 0.97 | OK |  |  |
| 25 | 63 min |  | 2026-12-13 01:00, without VAD, kaggle-t4 | 6.3 min | 4491 | 71 | 0.96 | OK |  |  |
| 26 | 65 min |  | 2026-12-13 00:56, without VAD, kaggle-t4 | 7.8 min | 5010 | 77 | 0.97 | OK |  |  |
| 27 | 65 min |  | 2026-12-13 01:07, without VAD, kaggle-t4 | 6.5 min | 5017 | 77 | 0.97 | OK |  |  |
| 28 | 65 min |  | 2026-12-13 01:02, without VAD, kaggle-t4 | 6.4 min | 4794 | 73 | 0.96 | OK |  |  |
| 29 | 68 min |  | 2026-12-13 01:14, without VAD, kaggle-t4 | 7.1 min | 5343 | 79 | 0.97 | OK |  |  |
| 30 | 67 min |  | not recorded | not recorded | 5387 | 81 | 0.97 | OK |  |  |
| 31 | 68 min |  | 2026-12-13 01:22, without VAD, kaggle-t4 | 7.5 min | 5103 | 75 | 0.97 | OK |  |  |
| 32 | 66 min |  | 2026-12-13 01:17, without VAD, kaggle-t4 | 6.5 min | 5049 | 76 | 0.97 | OK |  |  |
| 33 | 66 min |  | 2026-12-13 01:30, without VAD, kaggle-t4 | 8.1 min | 5077 | 77 | 0.97 | OK |  |  |
| 34 | 60 min |  | 2026-12-13 01:23, without VAD, kaggle-t4 | 6.1 min | 4501 | 75 | 0.97 | OK |  |  |
| 35 | 65 min |  | 2026-12-13 01:36, without VAD, kaggle-t4 | 6.6 min | 4847 | 75 | 0.97 | OK |  |  |
| 36 | 65 min |  | 2026-12-13 01:31, without VAD, kaggle-t4 | 8.3 min | 5003 | 77 | 0.97 | OK |  |  |
| 37 | 58 min |  | 2026-12-13 01:43, without VAD, kaggle-t4 | 6.4 min | 4575 | 79 | 0.96 | OK |  |  |
| 38 | 65 min |  | 2026-12-13 01:38, without VAD, kaggle-t4 | 7.0 min | 5105 | 79 | 0.96 | OK |  |  |
| 39 | 65 min |  | 2026-12-13 01:50, without VAD, kaggle-t4 | 7.3 min | 4988 | 76 | 0.97 | OK |  |  |
| 40 | 63 min |  | 2026-12-13 01:46, without VAD, kaggle-t4 | 7.1 min | 4752 | 75 | 0.97 | OK |  |  |
| 41 | 53 min |  | 2026-12-13 02:03, without VAD, kaggle-t4 | 6.3 min | 4039 | 76 | 0.97 | OK |  |  |
| 42 | 61 min |  | 2026-12-13 02:03, without VAD, kaggle-t4 | 6.4 min | 4609 | 75 | 0.96 | OK |  |  |
| 43 | 60 min |  | 2026-12-13 02:09, without VAD, kaggle-t4 | 6.4 min | 4407 | 73 | 0.97 | OK |  |  |
| 44 | 56 min |  | 2026-12-13 02:08, without VAD, kaggle-t4 | 5.3 min | 4337 | 77 | 0.97 | OK |  |  |
| 45 | 58 min |  | 2026-12-13 02:15, without VAD, kaggle-t4 | 5.9 min | 4164 | 71 | 0.97 | OK |  |  |
| 46 | 57 min |  | 2026-12-13 02:14, without VAD, kaggle-t4 | 6.3 min | 4328 | 76 | 0.97 | OK |  |  |
| 47 | 59 min |  | 2026-12-13 02:21, without VAD, kaggle-t4 | 6.2 min | 4652 | 78 | 0.97 | OK |  |  |
| 48 | 59 min |  | 2026-12-13 02:20, without VAD, kaggle-t4 | 6.1 min | 4685 | 79 | 0.97 | OK |  |  |
| 49 | 57 min |  | 2026-12-13 02:28, without VAD, kaggle-t4 | 6.5 min | 4331 | 76 | 0.97 | OK |  |  |
| 50 | 57 min |  | 2026-12-13 02:26, without VAD, kaggle-t4 | 5.8 min | 4334 | 76 | 0.97 | OK |  |  |
| 51 | 60 min |  | 2026-12-13 02:34, without VAD, kaggle-t4 | 6.3 min | 4272 | 72 | 0.97 | OK |  |  |
| 52 | 54 min |  | 2026-12-13 02:32, without VAD, kaggle-t4 | 5.6 min | 4123 | 76 | 0.97 | OK |  |  |
| 53 | 60 min |  | 2026-12-13 02:40, without VAD, kaggle-t4 | 5.9 min | 4213 | 71 | 0.97 | OK |  |  |
| 54 | 56 min |  | 2026-12-13 02:38, without VAD, kaggle-t4 | 5.7 min | 4361 | 77 | 0.97 | OK |  |  |
| 55 | 55 min |  | 2026-12-13 02:46, without VAD, kaggle-t4 | 6.1 min | 3868 | 70 | 0.97 | OK |  |  |
| 56 | 58 min |  | 2026-12-13 02:44, without VAD, kaggle-t4 | 6.0 min | 4271 | 73 | 0.97 | OK |  |  |
| 57 | 60 min |  | 2026-12-13 02:53, without VAD, kaggle-t4 | 6.9 min | 4724 | 79 | 0.97 | OK |  |  |
| 58 | 48 min |  | 2026-12-13 02:49, without VAD, kaggle-t4 | 4.9 min | 4075 | 86 | 0.97 | OK |  |  |
| 59 | 56 min |  | 2026-12-13 03:00, without VAD, kaggle-t4 | 6.7 min | 4674 | 84 | 0.97 | OK |  |  |
| 60 | 61 min |  | 2026-12-13 02:56, without VAD, kaggle-t4 | 7.4 min | 4858 | 80 | 0.97 | OK |  |  |
| 61 | 60 min |  | 2026-12-13 03:06, without VAD, kaggle-t4 | 5.9 min | 4493 | 74 | 0.97 | OK |  |  |
| 62 | 64 min |  | 2026-12-13 03:03, without VAD, kaggle-t4 | 7.1 min | 4854 | 76 | 0.96 | OK |  |  |
| 63 | 67 min |  | 2026-12-13 03:14, without VAD, kaggle-t4 | 8.2 min | 5801 | 86 | 0.97 | OK |  |  |
| 64 | 66 min |  | 2026-12-13 03:10, without VAD, kaggle-t4 | 6.6 min | 5124 | 77 | 0.97 | OK |  |  |
| 65 | 66 min |  | 2026-12-13 03:21, without VAD, kaggle-t4 | 7.2 min | 5055 | 76 | 0.97 | OK |  |  |
| 66 | 71 min |  | 2026-12-13 03:17, without VAD, kaggle-t4 | 6.9 min | 5009 | 71 | 0.97 | OK |  |  |
| 67 | 73 min |  | 2026-12-13 03:29, without VAD, kaggle-t4 | 8.0 min | 5797 | 80 | 0.97 | OK |  |  |
| 68 | 75 min |  | 2026-12-13 03:24, without VAD, kaggle-t4 | 7.6 min | 5824 | 77 | 0.97 | OK |  |  |
| 69 | 76 min |  | 2026-12-13 03:37, without VAD, kaggle-t4 | 7.7 min | 5849 | 77 | 0.97 | OK |  |  |
| 70 | 79 min |  | 2026-12-13 03:32, without VAD, kaggle-t4 | 7.9 min | 6180 | 78 | 0.98 | OK |  |  |
| 71 | 83 min |  | 2026-12-13 03:47, without VAD, kaggle-t4 | 10.4 min | 6938 | 83 | 0.97 | OK |  |  |
| 72 | 83 min |  | 2026-12-13 03:42, without VAD, kaggle-t4 | 9.7 min | 6850 | 83 | 0.96 | OK |  |  |
| 73 | 88 min |  | 2026-12-13 03:56, without VAD, kaggle-t4 | 9.0 min | 6949 | 79 | 0.97 | OK |  |  |
| 74 | 80 min |  | 2026-12-13 03:50, without VAD, kaggle-t4 | 8.8 min | 6568 | 82 | 0.97 | OK |  |  |
| 75 | 74 min |  | 2026-12-13 04:05, without VAD, kaggle-t4 | 8.7 min | 5999 | 81 | 0.97 | OK |  |  |
| 76 | 84 min |  | 2026-12-13 04:00, without VAD, kaggle-t4 | 9.2 min | 6734 | 80 | 0.97 | OK |  |  |
| 77 | 87 min |  | 2026-12-13 04:14, without VAD, kaggle-t4 | 8.9 min | 6669 | 77 | 0.97 | OK |  |  |
| 78 | 80 min |  | 2026-12-13 04:07, without VAD, kaggle-t4 | 7.7 min | 6049 | 76 | 0.96 | OK |  |  |
| 79 | 72 min |  | 2026-12-13 04:21, without VAD, kaggle-t4 | 7.6 min | 5867 | 81 | 0.97 | OK |  |  |
| 80 | 80 min |  | 2026-12-13 04:16, without VAD, kaggle-t4 | 8.6 min | 6367 | 80 | 0.98 | OK |  |  |
| 81 | 79 min |  | 2026-12-13 06:32, without VAD, kaggle-t4 | 8.6 min | 6251 | 79 | 0.97 | OK |  |  |
| 82 | 67 min |  | 2026-12-13 06:31, without VAD, kaggle-t4 | 8.3 min | 5328 | 80 | 0.97 | OK |  |  |
| 83 | 70 min |  | 2026-12-13 06:38, without VAD, kaggle-t4 | 6.7 min | 5743 | 83 | 0.97 | OK |  |  |
| 84 | 50 min |  | 2026-12-13 06:37, without VAD, kaggle-t4 | 5.5 min | 4370 | 87 | 0.97 | OK |  |  |
| 85 | 58 min |  | 2026-12-13 06:44, without VAD, kaggle-t4 | 5.5 min | 4303 | 74 | 0.97 | OK |  |  |
| 86 | 48 min |  | 2026-12-13 06:41, without VAD, kaggle-t4 | 4.5 min | 3575 | 74 | 0.97 | OK |  |  |
| 87 | 57 min |  | 2026-12-13 06:50, without VAD, kaggle-t4 | 5.8 min | 4246 | 75 | 0.97 | OK |  |  |
| 88 | 46 min |  | 2026-12-13 06:46, without VAD, kaggle-t4 | 4.8 min | 3670 | 80 | 0.97 | OK |  |  |
| 89 | 54 min |  | 2026-12-13 06:55, without VAD, kaggle-t4 | 5.3 min | 4032 | 74 | 0.97 | OK |  |  |
| 90 | 50 min |  | 2026-12-13 06:51, without VAD, kaggle-t4 | 4.6 min | 3689 | 74 | 0.97 | OK |  |  |
| 91 | 57 min |  | 2026-12-13 07:01, without VAD, kaggle-t4 | 6.2 min | 4347 | 76 | 0.97 | OK |  |  |
| 92 | 62 min |  | 2026-12-13 06:57, without VAD, kaggle-t4 | 6.5 min | 4617 | 74 | 0.97 | OK |  |  |
| 93 | 59 min |  | 2026-12-13 07:07, without VAD, kaggle-t4 | 5.6 min | 4518 | 77 | 0.97 | OK |  |  |
| 94 | 64 min |  | 2026-12-13 07:04, without VAD, kaggle-t4 | 6.6 min | 4868 | 76 | 0.97 | OK |  |  |
| 95 | 61 min |  | 2026-12-13 07:13, without VAD, kaggle-t4 | 6.1 min | 4694 | 77 | 0.97 | OK |  |  |
| 96 | 54 min |  | 2026-12-13 07:10, without VAD, kaggle-t4 | 5.8 min | 4147 | 77 | 0.96 | OK |  |  |
| 97 | 64 min |  | 2026-12-13 07:20, without VAD, kaggle-t4 | 6.9 min | 5137 | 80 | 0.97 | OK |  |  |
| 98 | 66 min |  | 2026-12-13 07:17, without VAD, kaggle-t4 | 6.9 min | 5216 | 79 | 0.97 | OK |  |  |
| 99 | 71 min |  | 2026-12-13 07:27, without VAD, kaggle-t4 | 7.2 min | 5571 | 78 | 0.97 | OK |  |  |
| 100 | 63 min |  | 2026-12-13 07:23, without VAD, kaggle-t4 | 6.8 min | 4842 | 77 | 0.97 | OK |  |  |
| 101 | 66 min |  | 2026-12-13 07:34, without VAD, kaggle-t4 | 7.1 min | 5380 | 82 | 0.97 | OK |  |  |
| 102 | 59 min |  | 2026-12-13 07:29, without VAD, kaggle-t4 | 5.5 min | 4562 | 78 | 0.97 | OK |  |  |
| 103 | 55 min |  | 2026-12-13 07:40, without VAD, kaggle-t4 | 5.9 min | 4445 | 81 | 0.97 | OK |  |  |
| 104 | 59 min |  | 2026-12-13 07:35, without VAD, kaggle-t4 | 6.3 min | 4396 | 75 | 0.96 | OK |  |  |
| 105 | 62 min |  | 2026-12-13 07:47, without VAD, kaggle-t4 | 7.5 min | 4991 | 80 | 0.96 | OK |  |  |
| 106 | 64 min |  | 2026-12-13 07:41, without VAD, kaggle-t4 | 6.3 min | 4992 | 78 | 0.97 | OK |  |  |
| 107 | 55 min |  | 2026-12-13 07:53, without VAD, kaggle-t4 | 5.7 min | 4280 | 78 | 0.97 | OK |  |  |
| 108 | 61 min |  | 2026-12-13 07:48, without VAD, kaggle-t4 | 6.4 min | 4799 | 79 | 0.97 | OK |  |  |
| 109 | 65 min |  | 2026-12-13 08:00, without VAD, kaggle-t4 | 6.9 min | 4989 | 77 | 0.97 | OK |  |  |
| 110 | 61 min |  | 2026-12-13 07:55, without VAD, kaggle-t4 | 6.9 min | 4783 | 78 | 0.97 | OK |  |  |
| 111 | 62 min |  | 2026-12-13 08:06, without VAD, kaggle-t4 | 6.5 min | 4896 | 79 | 0.97 | OK |  |  |
| 112 | 61 min |  | 2026-12-13 08:01, without VAD, kaggle-t4 | 6.2 min | 4882 | 80 | 0.98 | OK |  |  |
| 113 | 61 min |  | 2026-12-13 08:12, without VAD, kaggle-t4 | 6.0 min | 4816 | 79 | 0.97 | OK |  |  |
| 114 | 60 min |  | 2026-12-13 08:07, without VAD, kaggle-t4 | 6.3 min | 4702 | 79 | 0.98 | OK |  |  |
| 115 | 59 min |  | 2026-12-13 08:19, without VAD, kaggle-t4 | 6.5 min | 4764 | 81 | 0.98 | OK |  |  |
| 116 | 61 min |  | 2026-12-13 08:13, without VAD, kaggle-t4 | 6.0 min | 4710 | 77 | 0.97 | OK |  |  |
| 117 | 62 min |  | 2026-12-13 08:26, without VAD, kaggle-t4 | 7.0 min | 4912 | 80 | 0.99 | OK |  |  |
| 118 | 54 min |  | 2026-12-13 08:18, without VAD, kaggle-t4 | 5.4 min | 4204 | 77 | 0.97 | OK |  |  |
| 119 | 57 min |  | 2026-12-13 08:31, without VAD, kaggle-t4 | 5.5 min | 4273 | 75 | 0.97 | OK |  |  |
| 120 | 60 min |  | 2026-12-13 08:25, without VAD, kaggle-t4 | 6.1 min | 4511 | 76 | 0.98 | OK |  |  |
| 121 | 57 min |  | 2026-12-13 08:47, without VAD, kaggle-t4 | 7.9 min | 4580 | 80 | 0.97 | OK |  |  |
| 122 | 60 min |  | 2026-12-13 08:45, without VAD, kaggle-t4 | 6.6 min | 4737 | 79 | 0.98 | OK |  |  |
| 123 | 57 min |  | 2026-12-13 08:53, without VAD, kaggle-t4 | 6.1 min | 4397 | 77 | 0.97 | OK |  |  |
| 124 | 54 min |  | 2026-12-13 08:51, without VAD, kaggle-t4 | 5.4 min | 3967 | 73 | 0.97 | OK |  |  |
| 125 | 60 min |  | 2026-12-13 09:02, without VAD, kaggle-t4 | 9.7 min | 4724 | 79 | 0.97 | OK |  |  |
| 126 | 57 min |  | 2026-12-13 08:57, without VAD, kaggle-t4 | 6.6 min | 4644 | 81 | 0.97 | OK |  |  |
| 127 | 59 min |  | 2026-12-13 09:11, without VAD, kaggle-t4 | 8.7 min | 4697 | 79 | 0.97 | OK |  |  |
| 128 | 60 min |  | 2026-12-13 09:03, without VAD, kaggle-t4 | 5.5 min | 4353 | 73 | 0.97 | OK |  |  |
| 129 | 60 min |  | 2026-12-13 09:17, without VAD, kaggle-t4 | 6.0 min | 4559 | 76 | 0.97 | OK |  |  |
| 130 | 60 min |  | 2026-12-13 09:09, without VAD, kaggle-t4 | 6.6 min | 4650 | 78 | 0.97 | OK |  |  |
| 131 | 65 min |  | 2026-12-13 09:23, without VAD, kaggle-t4 | 6.4 min | 4878 | 75 | 0.97 | OK |  |  |
| 132 | 64 min |  | 2026-12-13 09:16, without VAD, kaggle-t4 | 6.9 min | 5257 | 83 | 0.97 | OK |  |  |
| 133 | 66 min |  | 2026-12-13 09:31, without VAD, kaggle-t4 | 8.0 min | 5380 | 82 | 0.97 | OK |  |  |
| 134 | 58 min |  | 2026-12-13 09:24, without VAD, kaggle-t4 | 7.8 min | 4565 | 78 | 0.97 | OK |  |  |
| 135 | 64 min |  | 2026-12-13 09:39, without VAD, kaggle-t4 | 7.1 min | 4981 | 78 | 0.97 | OK |  |  |
| 136 | 76 min |  | 2026-12-13 09:33, without VAD, kaggle-t4 | 8.7 min | 6058 | 79 | 0.98 | OK |  |  |
| 137 | 82 min |  | 2026-12-13 09:50, without VAD, kaggle-t4 | 11.3 min | 6705 | 82 | 0.97 | OK |  |  |
| 138 | 84 min |  | 2026-12-13 09:42, without VAD, kaggle-t4 | 8.7 min | 6775 | 80 | 0.97 | OK |  |  |
| 139 | 79 min |  | 2026-12-13 09:58, without VAD, kaggle-t4 | 8.6 min | 6108 | 78 | 0.97 | OK |  |  |
| 140 | 79 min |  | 2026-12-13 09:51, without VAD, kaggle-t4 | 9.4 min | 6401 | 81 | 0.97 | OK |  |  |
| 141 | 79 min |  | 2026-12-13 10:07, without VAD, kaggle-t4 | 8.2 min | 6245 | 79 | 0.97 | OK |  |  |
| 142 | 85 min |  | 2026-12-13 10:00, without VAD, kaggle-t4 | 9.3 min | 6664 | 78 | 0.97 | OK |  |  |
| 143 | 76 min |  | 2026-12-13 10:15, without VAD, kaggle-t4 | 8.5 min | 6070 | 80 | 0.97 | OK |  |  |
| 144 | 82 min |  | 2026-12-13 10:09, without VAD, kaggle-t4 | 8.4 min | 6350 | 78 | 0.98 | OK |  |  |
| 145 | 80 min |  | 2026-12-13 10:24, without VAD, kaggle-t4 | 9.1 min | 6847 | 85 | 0.97 | OK |  |  |
| 146 | 76 min |  | 2026-12-13 10:17, without VAD, kaggle-t4 | 8.3 min | 6149 | 81 | 0.97 | OK |  |  |
| 147 | 69 min |  | 2026-12-13 10:32, without VAD, kaggle-t4 | 8.2 min | 5539 | 80 | 0.97 | OK |  |  |
| 148 | 72 min |  | 2026-12-13 10:25, without VAD, kaggle-t4 | 8.2 min | 5843 | 82 | 0.98 | OK |  |  |
| 149 | 71 min |  | 2026-12-13 10:40, without VAD, kaggle-t4 | 7.5 min | 5729 | 81 | 0.97 | OK |  |  |
| 150 | 70 min |  | 2026-12-13 10:33, without VAD, kaggle-t4 | 7.9 min | 5449 | 77 | 0.98 | OK |  |  |
| 151 | 67 min |  | 2026-12-13 10:48, without VAD, kaggle-t4 | 7.9 min | 5404 | 81 | 0.97 | OK |  |  |
| 152 | 66 min |  | 2026-12-13 10:41, without VAD, kaggle-t4 | 7.6 min | 5333 | 80 | 0.97 | OK |  |  |
| 153 | 67 min |  | 2026-12-13 10:55, without VAD, kaggle-t4 | 7.7 min | 5216 | 78 | 0.97 | OK |  |  |
| 154 | 68 min |  | 2026-12-13 10:49, without VAD, kaggle-t4 | 8.4 min | 5347 | 79 | 0.97 | OK |  |  |
| 155 | 64 min |  | 2026-12-13 11:02, without VAD, kaggle-t4 | 6.5 min | 4775 | 74 | 0.96 | OK |  |  |
| 156 | 64 min |  | 2026-12-13 10:55, without VAD, kaggle-t4 | 6.4 min | 4713 | 73 | 0.98 | OK |  |  |
| 157 | 67 min |  | 2026-12-13 11:08, without VAD, kaggle-t4 | 6.3 min | 4998 | 74 | 0.98 | OK |  |  |
| 158 | 53 min |  | 2026-12-13 11:01, without VAD, kaggle-t4 | 5.5 min | 3998 | 75 | 0.98 | OK |  |  |
| 159 | 60 min |  | 2026-12-13 11:14, without VAD, kaggle-t4 | 6.0 min | 4804 | 80 | 0.98 | OK |  |  |
| 160 | 57 min |  | 2026-12-13 11:06, without VAD, kaggle-t4 | 5.6 min | 4448 | 78 | 0.98 | OK |  |  |
| 161 | 64 min |  | 2026-12-13 01:42, without VAD, kaggle-t4 | 6.3 min | 5064 | 79 | 0.98 | OK |  |  |
| 162 | 64 min |  | 2026-12-13 01:43, without VAD, kaggle-t4 | 6.8 min | 4601 | 72 | 0.98 | OK |  |  |
| 163 | 59 min |  | 2026-12-13 01:48, without VAD, kaggle-t4 | 6.2 min | 4483 | 76 | 0.99 | OK |  |  |
| 164 | 62 min |  | 2026-12-13 01:49, without VAD, kaggle-t4 | 6.5 min | 4610 | 75 | 0.98 | OK |  |  |
| 165 | 60 min |  | 2026-12-13 01:54, without VAD, kaggle-t4 | 5.6 min | 4415 | 74 | 0.98 | OK |  |  |
| 166 | 51 min |  | 2026-12-13 01:55, without VAD, kaggle-t4 | 5.6 min | 3790 | 75 | 0.98 | OK |  |  |
| 167 | 60 min |  | 2026-12-13 02:00, without VAD, kaggle-t4 | 5.6 min | 4258 | 71 | 0.98 | OK |  |  |
| 168 | 58 min |  | 2026-12-13 02:01, without VAD, kaggle-t4 | 5.9 min | 4440 | 77 | 0.98 | OK |  |  |
| 169 | 53 min |  | 2026-12-13 02:04, without VAD, kaggle-t4 | 4.7 min | 3694 | 70 | 0.98 | OK |  |  |
| 170 | 63 min |  | 2026-12-13 02:08, without VAD, kaggle-t4 | 6.8 min | 4800 | 77 | 0.98 | OK |  |  |
| 171 | 61 min |  | 2026-12-13 02:10, without VAD, kaggle-t4 | 5.4 min | 4331 | 71 | 0.98 | OK |  |  |
| 172 | 61 min |  | 2026-12-13 02:14, without VAD, kaggle-t4 | 6.1 min | 4766 | 78 | 0.98 | OK |  |  |
| 173 | 63 min |  | 2026-12-13 02:15, without VAD, kaggle-t4 | 5.8 min | 4793 | 76 | 0.99 | OK |  |  |
| 174 | 63 min |  | 2026-12-13 02:21, without VAD, kaggle-t4 | 6.9 min | 4952 | 78 | 0.98 | OK |  |  |
| 175 | 65 min |  | 2026-12-13 02:22, without VAD, kaggle-t4 | 6.7 min | 4767 | 73 | 0.99 | OK |  |  |
| 176 | 67 min |  | 2026-12-13 02:27, without VAD, kaggle-t4 | 6.7 min | 5301 | 79 | 0.98 | OK |  |  |
| 177 | 60 min |  | 2026-12-13 02:28, without VAD, kaggle-t4 | 6.1 min | 4442 | 74 | 0.98 | OK |  |  |
| 178 | 63 min |  | 2026-12-13 02:33, without VAD, kaggle-t4 | 5.8 min | 4560 | 72 | 0.98 | OK |  |  |
| 179 | 66 min |  | 2026-12-13 02:35, without VAD, kaggle-t4 | 7.1 min | 4964 | 75 | 0.99 | OK |  |  |
| 180 | 67 min |  | 2026-12-13 02:39, without VAD, kaggle-t4 | 6.1 min | 4799 | 72 | 0.99 | OK |  |  |
| 181 | 67 min |  | 2026-12-13 02:42, without VAD, kaggle-t4 | 7.1 min | 5120 | 76 | 0.99 | OK |  |  |
| 182 | 62 min |  | 2026-12-13 02:45, without VAD, kaggle-t4 | 5.7 min | 4351 | 70 | 0.99 | OK |  |  |
| 183 | 67 min |  | 2026-12-13 02:48, without VAD, kaggle-t4 | 6.1 min | 5007 | 75 | 0.98 | OK |  |  |
| 184 | 67 min |  | 2026-12-13 02:51, without VAD, kaggle-t4 | 5.9 min | 4813 | 72 | 0.98 | OK |  |  |
| 185 | 56 min |  | 2026-12-13 02:53, without VAD, kaggle-t4 | 4.9 min | 3929 | 70 | 0.98 | OK |  |  |
| 186 | 66 min |  | 2026-12-13 02:58, without VAD, kaggle-t4 | 7.1 min | 4812 | 73 | 0.99 | OK |  |  |
| 187 | 65 min |  | 2026-12-13 03:00, without VAD, kaggle-t4 | 6.7 min | 4914 | 76 | 0.98 | OK |  |  |
| 188 | 62 min |  | 2026-12-13 03:05, without VAD, kaggle-t4 | 6.8 min | 4829 | 78 | 0.99 | OK |  |  |
| 189 | 64 min |  | 2026-12-13 03:06, without VAD, kaggle-t4 | 6.0 min | 4669 | 73 | 0.98 | OK |  |  |
| 190 | 58 min |  | 2026-12-13 03:11, without VAD, kaggle-t4 | 5.9 min | 4370 | 76 | 0.98 | OK |  |  |
| 191 | 63 min |  | 2026-12-13 03:12, without VAD, kaggle-t4 | 6.1 min | 4428 | 70 | 0.98 | OK |  |  |
| 192 | 61 min |  | 2026-12-13 03:17, without VAD, kaggle-t4 | 6.2 min | 4541 | 74 | 0.99 | OK |  |  |
| 193 | 63 min |  | 2026-12-13 03:19, without VAD, kaggle-t4 | 6.4 min | 4394 | 70 | 0.98 | OK |  |  |
| 194 | 44 min |  | 2026-12-13 03:21, without VAD, kaggle-t4 | 4.0 min | 3082 | 71 | 0.99 | OK |  |  |
| 195 | 61 min |  | 2026-12-13 03:24, without VAD, kaggle-t4 | 5.8 min | 4347 | 71 | 0.99 | OK |  |  |
| 196 | 57 min |  | 2026-12-13 03:26, without VAD, kaggle-t4 | 5.7 min | 4183 | 74 | 0.98 | OK |  |  |
| 197 | 48 min |  | 2026-12-13 03:29, without VAD, kaggle-t4 | 5.0 min | 3959 | 82 | 0.98 | OK |  |  |
| 198 | 60 min |  | 2026-12-13 03:33, without VAD, kaggle-t4 | 6.5 min | 4720 | 78 | 0.98 | OK |  |  |
| 199 | 49 min |  | 2026-12-13 03:34, without VAD, kaggle-t4 | 4.7 min | 3442 | 71 | 0.98 | OK |  |  |
| 200 | 55 min |  | 2026-12-13 03:38, without VAD, kaggle-t4 | 5.1 min | 3901 | 71 | 0.99 | OK |  |  |
| 201 | 60 min |  | 2026-12-13 03:40, without VAD, kaggle-t4 | 6.2 min | 4499 | 75 | 0.98 | OK |  |  |
| 202 | 53 min |  | 2026-12-13 04:45, without VAD, kaggle-t4 | 5.4 min | 3846 | 73 | 0.99 | OK |  |  |
| 203 | 60 min |  | 2026-12-13 04:45, without VAD, kaggle-t4 | 5.8 min | 4348 | 73 | 0.98 | OK |  |  |
| 204 | 65 min |  | 2026-12-13 04:51, without VAD, kaggle-t4 | 6.4 min | 4576 | 71 | 0.98 | OK |  |  |
| 205 | 63 min |  | not recorded | not recorded | 4571 | 72 | 0.98 | OK |  |  |
| 206 | 65 min |  | 2026-12-13 04:57, without VAD, kaggle-t4 | 6.3 min | 5013 | 77 | 0.99 | OK |  |  |
| 207 | 65 min |  | 2026-12-13 04:59, without VAD, kaggle-t4 | 6.5 min | 4765 | 73 | 0.99 | OK |  |  |
| 208 | 66 min |  | 2026-12-13 05:04, without VAD, kaggle-t4 | 6.3 min | 5187 | 78 | 0.98 | OK |  |  |
| 209 | 65 min |  | 2026-12-13 05:06, without VAD, kaggle-t4 | 7.5 min | 4917 | 76 | 0.98 | OK |  |  |
| 210 | 65 min |  | 2026-12-13 05:10, without VAD, kaggle-t4 | 6.5 min | 5096 | 78 | 0.98 | OK |  |  |
| 211 | 70 min |  | 2026-12-13 05:14, without VAD, kaggle-t4 | 8.0 min | 5842 | 83 | 0.98 | OK |  |  |
| 212 | 69 min |  | 2026-12-13 05:17, without VAD, kaggle-t4 | 6.9 min | 5350 | 78 | 0.98 | OK |  |  |
| 213 | 74 min |  | 2026-12-13 05:21, without VAD, kaggle-t4 | 6.8 min | 5491 | 74 | 0.98 | OK |  |  |
| 214 | 73 min |  | 2026-12-13 05:25, without VAD, kaggle-t4 | 7.7 min | 5629 | 77 | 0.98 | OK |  |  |
| 215 | 92 min |  | 2026-12-13 05:30, without VAD, kaggle-t4 | 9.6 min | 7749 | 85 | 0.98 | OK |  |  |
| 216 | 86 min |  | 2026-12-13 05:34, without VAD, kaggle-t4 | 9.6 min | 6961 | 81 | 0.99 | OK |  |  |
| 217 | 88 min |  | 2026-12-13 05:40, without VAD, kaggle-t4 | 9.8 min | 7063 | 81 | 0.98 | OK |  |  |
| 218 | 87 min |  | 2026-12-13 05:44, without VAD, kaggle-t4 | 9.6 min | 6923 | 80 | 0.98 | OK |  |  |
| 219 | 80 min |  | 2026-12-13 05:48, without VAD, kaggle-t4 | 8.0 min | 6208 | 78 | 0.98 | OK |  |  |
| 220 | 92 min |  | 2026-12-13 05:53, without VAD, kaggle-t4 | 8.9 min | 6887 | 75 | 0.98 | OK |  |  |
| 221 | 88 min |  | 2026-12-13 05:59, without VAD, kaggle-t4 | 10.5 min | 7365 | 84 | 0.98 | OK |  |  |
| 222 | 94 min |  | 2026-12-13 06:01, without VAD, kaggle-t4 | 8.4 min | 6881 | 74 | 0.98 | OK |  |  |
| 223 | 92 min |  | 2026-12-13 06:09, without VAD, kaggle-t4 | 9.8 min | 7332 | 79 | 0.98 | OK |  |  |
| 224 | 93 min |  | 2026-12-13 06:10, without VAD, kaggle-t4 | 8.9 min | 7073 | 76 | 0.98 | OK |  |  |
| 225 | 82 min |  | 2026-12-13 06:17, without VAD, kaggle-t4 | 8.5 min | 6406 | 78 | 0.98 | OK |  |  |
| 226 | 71 min |  | 2026-12-13 06:17, without VAD, kaggle-t4 | 7.2 min | 5424 | 76 | 0.98 | OK |  |  |
| 227 | 74 min |  | 2026-12-13 06:24, without VAD, kaggle-t4 | 7.1 min | 5458 | 74 | 0.98 | OK |  |  |
| 228 | 82 min |  | 2026-12-13 06:25, without VAD, kaggle-t4 | 7.7 min | 6010 | 73 | 0.98 | OK |  |  |
| 229 | 75 min |  | 2026-12-13 06:32, without VAD, kaggle-t4 | 8.4 min | 5975 | 80 | 0.98 | OK |  |  |
| 230 | 77 min |  | 2026-12-13 06:32, without VAD, kaggle-t4 | 7.1 min | 5642 | 74 | 0.98 | OK |  |  |
| 231 | 70 min |  | 2026-12-13 12:59, without VAD, runpod-4090 | 5.1 min | 5484 | 78 | 0.98 | OK |  |  |
| 232 | 69 min |  | 2026-12-13 06:40, without VAD, kaggle-t4 | 7.1 min | 5178 | 75 | 0.98 | OK |  |  |
| 233 | 69 min |  | 2026-12-13 06:39, without VAD, kaggle-t4 | 6.9 min | 5384 | 78 | 0.98 | OK |  |  |
| 234 | 67 min |  | 2026-12-13 06:46, without VAD, kaggle-t4 | 6.6 min | 5238 | 78 | 0.98 | OK |  |  |
| 235 | 66 min |  | 2026-12-13 06:46, without VAD, kaggle-t4 | 6.8 min | 5161 | 78 | 0.98 | OK |  |  |
| 236 | 66 min |  | 2026-12-13 06:53, without VAD, kaggle-t4 | 7.0 min | 5241 | 80 | 0.98 | OK |  |  |
| 237 | 67 min |  | 2026-12-13 06:52, without VAD, kaggle-t4 | 6.7 min | 4883 | 73 | 0.98 | OK |  |  |
| 238 | 68 min |  | 2026-12-13 07:00, without VAD, kaggle-t4 | 6.8 min | 4978 | 73 | 0.97 | OK |  |  |
| 239 | 64 min |  | 2026-12-13 06:59, without VAD, kaggle-t4 | 6.9 min | 5076 | 80 | 0.98 | OK |  |  |
| 240 | 59 min |  | 2026-12-13 07:06, without VAD, kaggle-t4 | 6.0 min | 4452 | 76 | 0.98 | OK |  |  |
| 241 | 58 min |  | 2026-12-13 07:05, without VAD, kaggle-t4 | 5.4 min | 4527 | 78 | 0.98 | OK |  |  |
| 242 | 64 min |  | 2026-12-13 07:12, without VAD, kaggle-t4 | 5.5 min | 4772 | 75 | 0.98 | OK |  |  |
| 243 | 69 min |  | 2026-12-13 07:29, without VAD, kaggle-t4 | 8.9 min | 5785 | 84 | 0.98 | OK |  |  |
| 244 | 58 min |  | 2026-12-13 07:26, without VAD, kaggle-t4 | 5.3 min | 4328 | 75 | 0.98 | OK |  |  |
| 245 | 60 min |  | 2026-12-13 07:36, without VAD, kaggle-t4 | 6.2 min | 4639 | 77 | 0.98 | OK |  |  |
| 246 | 62 min |  | 2026-12-13 07:32, without VAD, kaggle-t4 | 6.2 min | 4650 | 74 | 0.98 | OK |  |  |
| 247 | 63 min |  | 2026-12-13 07:43, without VAD, kaggle-t4 | 7.4 min | 4962 | 78 | 0.98 | OK |  |  |
| 248 | 63 min |  | 2026-12-13 07:38, without VAD, kaggle-t4 | 6.0 min | 4563 | 72 | 0.98 | OK |  |  |
| 249 | 60 min |  | 2026-12-13 07:50, without VAD, kaggle-t4 | 6.8 min | 4580 | 76 | 0.98 | OK |  |  |
| 250 | 39 min |  | 2026-12-13 07:42, without VAD, kaggle-t4 | 3.9 min | 2817 | 73 | 0.98 | OK |  |  |
| 251 | 61 min |  | 2026-12-13 07:56, without VAD, kaggle-t4 | 5.8 min | 4348 | 72 | 0.98 | OK |  |  |
| 252 | 62 min |  | 2026-12-13 07:48, without VAD, kaggle-t4 | 5.8 min | 4698 | 75 | 0.99 | OK |  |  |
| 253 | 58 min |  | 2026-12-13 08:01, without VAD, kaggle-t4 | 5.4 min | 3963 | 69 | 0.98 | OK |  |  |
| 254 | 66 min |  | 2026-12-13 07:54, without VAD, kaggle-t4 | 6.3 min | 4810 | 73 | 0.98 | OK |  |  |
| 255 | 61 min |  | 2026-12-13 08:06, without VAD, kaggle-t4 | 5.3 min | 4387 | 72 | 0.99 | OK |  |  |
| 256 | 68 min |  | 2026-12-13 08:00, without VAD, kaggle-t4 | 6.4 min | 5045 | 74 | 0.99 | OK |  |  |
| 257 | 59 min |  | 2026-12-13 08:12, without VAD, kaggle-t4 | 5.7 min | 4414 | 75 | 0.98 | OK |  |  |
| 258 | 68 min |  | 2026-12-13 08:07, without VAD, kaggle-t4 | 6.9 min | 4936 | 72 | 0.98 | OK |  |  |
| 259 | 61 min |  | 2026-12-13 08:18, without VAD, kaggle-t4 | 6.0 min | 4317 | 70 | 0.98 | OK |  |  |
| 260 | 63 min |  | 2026-12-13 08:13, without VAD, kaggle-t4 | 5.8 min | 4749 | 76 | 0.99 | OK |  |  |
| 261 | 64 min |  | 2026-12-13 08:25, without VAD, kaggle-t4 | 6.6 min | 4646 | 72 | 0.98 | OK |  |  |
| 262 | 66 min |  | 2026-12-13 08:21, without VAD, kaggle-t4 | 8.2 min | 4963 | 75 | 0.98 | OK |  |  |
| 263 | 48 min |  | 2026-12-13 08:30, without VAD, kaggle-t4 | 5.2 min | 3643 | 77 | 0.98 | OK |  |  |
| 264 | 63 min |  | 2026-12-13 08:29, without VAD, kaggle-t4 | 7.4 min | 4841 | 76 | 0.99 | OK |  |  |
| 265 | 64 min |  | 2026-12-13 08:36, without VAD, kaggle-t4 | 6.1 min | 4279 | 67 | 0.98 | OK |  |  |
| 266 | 65 min |  | 2026-12-13 08:35, without VAD, kaggle-t4 | 6.4 min | 4836 | 75 | 0.99 | OK |  |  |
| 267 | 64 min |  | 2026-12-13 08:42, without VAD, kaggle-t4 | 6.1 min | 4807 | 75 | 0.98 | OK |  |  |
| 268 | 71 min |  | not recorded | not recorded | 5204 | 73 | 0.98 | OK |  |  |
| 269 | 50 min |  | 2026-12-13 08:47, without VAD, kaggle-t4 | 4.7 min | 3555 | 72 | 0.99 | OK |  |  |
| 270 | 68 min |  | 2026-12-13 08:49, without VAD, kaggle-t4 | 7.1 min | 5023 | 74 | 0.99 | OK |  |  |
| 271 | 70 min |  | 2026-12-13 08:55, without VAD, kaggle-t4 | 7.8 min | 5284 | 75 | 0.98 | OK |  |  |
| 272 | 66 min |  | 2026-12-13 08:56, without VAD, kaggle-t4 | 6.5 min | 4958 | 75 | 0.99 | OK |  |  |
| 273 | 61 min |  | 2026-12-13 09:01, without VAD, kaggle-t4 | 6.1 min | 4619 | 76 | 0.98 | OK |  |  |
| 274 | 69 min |  | 2026-12-13 09:02, without VAD, kaggle-t4 | 6.4 min | 4809 | 70 | 0.98 | OK |  |  |
| 275 | 64 min |  | 2026-12-13 09:07, without VAD, kaggle-t4 | 6.6 min | 4886 | 76 | 0.98 | OK |  |  |
| 276 | 66 min |  | 2026-12-13 09:08, without VAD, kaggle-t4 | 6.0 min | 4489 | 68 | 0.98 | OK |  |  |
| 277 | 55 min |  | 2026-12-13 09:13, without VAD, kaggle-t4 | 5.4 min | 4181 | 76 | 0.98 | OK |  |  |
| 278 | 66 min |  | 2026-12-13 09:15, without VAD, kaggle-t4 | 6.5 min | 5069 | 77 | 0.99 | OK |  |  |
| 279 | 66 min |  | 2026-12-13 09:19, without VAD, kaggle-t4 | 6.6 min | 4775 | 72 | 0.98 | OK |  |  |
| 280 | 64 min |  | 2026-12-13 09:21, without VAD, kaggle-t4 | 6.1 min | 4834 | 75 | 0.98 | OK |  |  |
| 281 | 59 min |  | 2026-12-13 09:25, without VAD, kaggle-t4 | 5.2 min | 4178 | 71 | 0.98 | OK |  |  |
| 282 | 61 min |  | 2026-12-13 09:27, without VAD, kaggle-t4 | 6.5 min | 4500 | 73 | 0.98 | OK |  |  |
| 283 | 59 min |  | 2026-12-13 09:30, without VAD, kaggle-t4 | 5.2 min | 4268 | 72 | 0.98 | OK |  |  |
| 284 | 62 min |  | 2026-12-13 11:28, without VAD, runpod-4090 | 3.9 min | 4289 | 69 | 0.98 | OK |  |  |
| 285 | 63 min |  | 2026-12-13 11:28, without VAD, runpod-4090 | 3.9 min | 4609 | 73 | 0.98 | OK |  |  |
| 286 | 61 min |  | 2026-12-13 11:32, without VAD, runpod-4090 | 3.9 min | 4680 | 76 | 0.98 | OK |  |  |
| 287 | 62 min |  | 2026-12-13 11:32, without VAD, runpod-4090 | 4.0 min | 4552 | 73 | 0.98 | OK |  |  |
| 288 | 53 min |  | 2026-12-13 11:35, without VAD, runpod-4090 | 3.1 min | 3556 | 67 | 0.98 | OK |  |  |
| 289 | 59 min |  | 2026-12-13 11:36, without VAD, runpod-4090 | 3.6 min | 3869 | 65 | 0.98 | OK |  |  |
| 290 | 61 min |  | 2026-12-13 11:40, without VAD, runpod-4090 | 4.4 min | 4532 | 74 | 0.98 | OK |  |  |
| 291 | 64 min |  | 2026-12-13 11:40, without VAD, runpod-4090 | 3.8 min | 4370 | 69 | 0.98 | OK |  |  |
| 292 | 40 min |  | 2026-12-13 11:43, without VAD, runpod-4090 | 2.9 min | 3211 | 80 | 0.98 | OK |  |  |
| 293 | 70 min |  | 2026-12-13 11:44, without VAD, runpod-4090 | 4.6 min | 5477 | 78 | 0.99 | OK |  |  |
| 294 | 59 min |  | 2026-12-13 11:47, without VAD, runpod-4090 | 3.8 min | 4285 | 73 | 0.98 | OK |  |  |
| 295 | 56 min |  | 2026-12-13 11:48, without VAD, runpod-4090 | 3.3 min | 4083 | 73 | 0.99 | OK |  |  |
| 296 | 57 min |  | 2026-12-13 11:50, without VAD, runpod-4090 | 3.5 min | 4238 | 74 | 0.98 | OK |  |  |
| 297 | 64 min |  | 2026-12-13 11:52, without VAD, runpod-4090 | 4.1 min | 4728 | 74 | 0.98 | OK |  |  |
| 298 | 63 min |  | 2026-12-13 11:54, without VAD, runpod-4090 | 4.0 min | 4535 | 72 | 0.98 | OK |  |  |
| 299 | 62 min |  | 2026-12-13 11:56, without VAD, runpod-4090 | 4.4 min | 4620 | 75 | 0.98 | OK |  |  |
| 300 | 60 min |  | 2026-12-13 11:58, without VAD, runpod-4090 | 4.0 min | 4618 | 78 | 0.98 | OK |  |  |
| 301 | 61 min |  | 2026-12-13 12:00, without VAD, runpod-4090 | 3.9 min | 4490 | 74 | 0.98 | OK |  |  |
| 302 | 61 min |  | 2026-12-13 12:02, without VAD, runpod-4090 | 3.8 min | 4466 | 73 | 0.98 | OK |  |  |
| 303 | 60 min |  | 2026-12-13 12:04, without VAD, runpod-4090 | 3.4 min | 4346 | 73 | 0.98 | OK |  |  |
| 304 | 63 min |  | 2026-12-13 12:06, without VAD, runpod-4090 | 4.1 min | 4837 | 77 | 0.98 | OK |  |  |
| 305 | 60 min |  | 2026-12-13 12:07, without VAD, runpod-4090 | 3.5 min | 4569 | 76 | 0.98 | OK |  |  |
| 306 | 74 min |  | 2026-12-13 12:11, without VAD, runpod-4090 | 4.9 min | 5388 | 73 | 0.98 | OK |  |  |
| 307 | 79 min |  | 2026-12-13 12:12, without VAD, runpod-4090 | 5.1 min | 6089 | 77 | 0.99 | OK |  |  |
| 308 | 84 min |  | 2026-12-13 12:16, without VAD, runpod-4090 | 5.3 min | 6299 | 75 | 0.98 | OK |  |  |
| 309 | 83 min |  | 2026-12-13 12:17, without VAD, runpod-4090 | 5.3 min | 6631 | 80 | 0.99 | OK |  |  |
| 310 | 85 min |  | 2026-12-13 12:22, without VAD, runpod-4090 | 5.6 min | 6658 | 78 | 0.99 | OK |  |  |
| 311 | 85 min |  | 2026-12-13 12:23, without VAD, runpod-4090 | 5.1 min | 6354 | 75 | 0.98 | OK |  |  |
| 312 | 97 min |  | 2026-12-13 12:28, without VAD, runpod-4090 | 6.1 min | 7343 | 76 | 0.99 | OK |  |  |
| 313 | 83 min |  | 2026-12-13 12:28, without VAD, runpod-4090 | 5.2 min | 5903 | 71 | 0.98 | OK |  |  |
| 314 | 84 min |  | 2026-12-13 12:33, without VAD, runpod-4090 | 5.7 min | 6357 | 75 | 0.99 | OK |  |  |
| 315 | 92 min |  | 2026-12-13 12:34, without VAD, runpod-4090 | 6.2 min | 6918 | 75 | 0.99 | OK |  |  |
| 316 | 95 min |  | 2026-12-13 12:40, without VAD, runpod-4090 | 6.2 min | 7395 | 78 | 0.99 | OK |  |  |
| 317 | 89 min |  | 2026-12-13 12:40, without VAD, runpod-4090 | 5.9 min | 7063 | 79 | 0.98 | OK |  |  |
| 318 | 101 min |  | 2026-12-13 12:46, without VAD, runpod-4090 | 6.5 min | 7913 | 78 | 0.98 | OK |  |  |
| 319 | 100 min |  | 2026-12-13 12:47, without VAD, runpod-4090 | 7.2 min | 8249 | 82 | 0.98 | OK |  |  |
| 320 | 100 min |  | 2026-12-13 12:53, without VAD, runpod-4090 | 7.0 min | 8131 | 82 | 0.98 | OK |  |  |
| 321 | 102 min |  | 2026-12-13 12:54, without VAD, runpod-4090 | 7.0 min | 8112 | 80 | 0.98 | OK |  |  |
| 322 | 89 min |  | 2026-12-13 13:00, without VAD, runpod-4090 | 6.8 min | 7285 | 82 | 0.99 | OK |  |  |
<!-- TABLE END -->
