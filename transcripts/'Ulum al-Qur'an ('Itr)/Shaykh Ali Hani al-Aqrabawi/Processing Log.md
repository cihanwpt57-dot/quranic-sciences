# Processing Log: ʿUlūm al-Qurʾān (Nūr ad-Dīn ʿItr)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: 163 videos of the playlist (yt-dlp, mp3, about 68 h).
- Whisper: faster-whisper large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language ar, leading silence skipped (skip_leading_silence).
- Machines: the local GTX 1070 Ti (int8_float32) for 1-29, Kaggle (2 x Tesla T4, float16) for 30-163, in blocks taken from the end of the series while the local GPU worked from the start.
- Second runs: 15 (float16 on Kaggle) and 111 (int8_float16 on Kaggle), merged with merge_whisper.py and made the transcript with consolidate_whisper.py.
- Topics and file names (2026-11-29): scripts/lesson_topics.py (DeepSeek on OpenRouter), applied with rename_lessons.py; old names in renames.json.

## Timeline
- 2026-11-29 01:35 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run itr-124-163-a: lessons 124-163 imported.
- 2026-11-29 02:52 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run itr-84-123-b: lessons 84-123 imported.
- 2026-11-29 03:19 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run itr-44-83-c: lessons 44-83 imported.
- 2026-11-29 03:35 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run itr-34-43-d: lessons 34-43 imported.
- 2026-11-29 03:51 (local): Whisper on Kaggle (2 x Tesla T4, float16, large-v3, no VAD, no hotwords), run itr-30-33-e: lessons 30-33 imported.
- 2026-11-29 04:06 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-163.
- 2026-11-29 03:05 (local): second run of 111 merged and consolidated.
- 2026-11-29 04:35 (local): second run of 15 merged and consolidated; topics and file names, all 163 lessons renamed.

## Problems and Findings

- Final validate: 161 OK, 2 flagged, both checked.
- 15: the recording is silent (-85 dB) for about 6 min around 56-62 min; the first run filled it with "اشتركوا في القناة" and "شكراً لكم", the merge dropped those lines, so validate now reports the gap.
- 111: "أرجه" 9 times in a row at 25 min is real, the teacher lists the readings of the word (al-A'raf 111); both runs agree.
- Not checked by listening.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4** (float16): 134 lessons, 2026-11-28 to 2026-11-29, mean runtime 4.5 min
- Whisper on **kaggle-t4** (int8_float16): 1 lessons, 2026-11-29 to 2026-11-29, mean runtime 5.4 min
- Whisper on **local** (int8_float32): 28 lessons, 2026-11-28 to 2026-11-29, mean runtime 9.1 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 163 transcripts in the text folder, 163 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (merged)`: 0 transcripts in the text folder, 2 raw data files in OneDrive (`Transcripts\Whisper (merged)\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 2 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 2 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 48 min |  | 2026-11-28 23:50, without VAD | 17.0 min | 5608 | 118 | 0.98 | OK |  |  |
| 2 | 43 min |  | 2026-11-29 00:01, without VAD | 11.2 min | 5113 | 119 | 0.97 | OK |  |  |
| 3 | 35 min |  | 2026-11-29 00:13, without VAD | 11.7 min | 4091 | 117 | 0.98 | OK |  |  |
| 4 | 18 min |  | 2026-11-29 00:19, without VAD | 6.7 min | 2106 | 116 | 0.98 | OK |  |  |
| 5 | 35 min |  | 2026-11-29 00:27, without VAD | 8.0 min | 3949 | 112 | 0.98 | OK |  |  |
| 6 | 47 min |  | 2026-11-29 00:41, without VAD | 13.8 min | 5290 | 113 | 0.98 | OK |  |  |
| 7 | 35 min |  | 2026-11-29 00:51, without VAD | 9.7 min | 3794 | 108 | 0.97 | OK |  |  |
| 8 | 45 min |  | 2026-11-29 01:02, without VAD | 11.6 min | 5217 | 117 | 0.98 | OK |  |  |
| 9 | 45 min |  | 2026-11-29 01:13, without VAD | 10.5 min | 5222 | 117 | 0.97 | OK |  |  |
| 10 | 48 min |  | 2026-11-29 01:29, without VAD | 15.7 min | 5832 | 120 | 0.97 | OK |  |  |
| 11 | 42 min |  | 2026-11-29 01:39, without VAD | 10.3 min | 5047 | 121 | 0.97 | OK |  |  |
| 12 | 50 min |  | 2026-11-29 01:53, without VAD | 13.5 min | 6221 | 124 | 0.97 | OK |  |  |
| 13 | 46 min |  | 2026-11-29 02:02, without VAD | 9.9 min | 5583 | 121 | 0.98 | OK |  |  |
| 14 | 41 min |  | 2026-11-29 02:14, without VAD | 11.2 min | 4825 | 117 | 0.98 | OK |  |  |
| 15 | 77 min |  | not recorded | not recorded | 6092 | 79 | 0.97 | FLAGGED: gap of 6.3 min |  |  |
| 16 | 28 min |  | 2026-11-29 02:37, without VAD | 6.6 min | 3485 | 124 | 0.98 | OK |  |  |
| 17 | 22 min |  | 2026-11-29 02:44, without VAD | 6.9 min | 2791 | 125 | 0.98 | OK |  |  |
| 18 | 26 min |  | 2026-11-29 02:53, without VAD | 8.4 min | 3156 | 120 | 0.98 | OK |  |  |
| 19 | 30 min |  | 2026-11-29 03:01, without VAD | 8.2 min | 3444 | 114 | 0.98 | OK |  |  |
| 20 | 29 min |  | 2026-11-29 03:09, without VAD | 8.0 min | 3277 | 112 | 0.98 | OK |  |  |
| 21 | 19 min |  | 2026-11-29 03:13, without VAD | 4.6 min | 2244 | 120 | 0.97 | OK |  |  |
| 22 | 21 min |  | 2026-11-29 03:17, without VAD | 4.0 min | 2288 | 112 | 0.97 | OK |  |  |
| 23 | 32 min |  | 2026-11-29 03:27, without VAD | 9.1 min | 3443 | 108 | 0.97 | OK |  |  |
| 24 | 16 min |  | 2026-11-29 03:31, without VAD | 4.5 min | 1978 | 120 | 0.98 | OK |  |  |
| 25 | 40 min |  | 2026-11-29 03:40, without VAD | 9.3 min | 4731 | 119 | 0.98 | OK |  |  |
| 26 | 25 min |  | 2026-11-29 03:46, without VAD | 6.0 min | 2963 | 121 | 0.97 | OK |  |  |
| 27 | 20 min |  | 2026-11-29 03:54, without VAD | 7.7 min | 2393 | 122 | 0.97 | OK |  |  |
| 28 | 26 min |  | 2026-11-29 04:02, without VAD | 8.0 min | 3089 | 117 | 0.97 | OK |  |  |
| 29 | 19 min |  | 2026-11-29 04:06, without VAD | 3.7 min | 2300 | 119 | 0.97 | OK |  |  |
| 30 | 27 min |  | 2026-11-29 02:42, without VAD, kaggle-t4 | 4.7 min | 3152 | 117 | 0.98 | OK |  |  |
| 31 | 35 min |  | 2026-11-29 02:43, without VAD, kaggle-t4 | 6.0 min | 4211 | 121 | 0.97 | OK |  |  |
| 32 | 36 min |  | 2026-11-29 02:49, without VAD, kaggle-t4 | 7.5 min | 4419 | 123 | 0.97 | OK |  |  |
| 33 | 18 min |  | 2026-11-29 02:46, without VAD, kaggle-t4 | 3.2 min | 2287 | 124 | 0.98 | OK |  |  |
| 34 | 23 min |  | 2026-11-29 02:13, without VAD, kaggle-t4 | 4.4 min | 2685 | 119 | 0.98 | OK |  |  |
| 35 | 20 min |  | 2026-11-29 02:14, without VAD, kaggle-t4 | 4.6 min | 2470 | 123 | 0.98 | OK |  |  |
| 36 | 29 min |  | 2026-11-29 02:20, without VAD, kaggle-t4 | 7.0 min | 3329 | 113 | 0.98 | OK |  |  |
| 37 | 14 min |  | 2026-11-29 02:16, without VAD, kaggle-t4 | 2.0 min | 1645 | 121 | 0.98 | OK |  |  |
| 38 | 36 min |  | 2026-11-29 02:29, without VAD, kaggle-t4 | 8.6 min | 4418 | 122 | 0.98 | OK |  |  |
| 39 | 30 min |  | 2026-11-29 02:20, without VAD, kaggle-t4 | 4.2 min | 3076 | 104 | 0.98 | OK |  |  |
| 40 | 21 min |  | 2026-11-29 02:33, without VAD, kaggle-t4 | 3.5 min | 2279 | 107 | 0.98 | OK |  |  |
| 41 | 31 min |  | 2026-11-29 02:26, without VAD, kaggle-t4 | 6.1 min | 3578 | 115 | 0.98 | OK |  |  |
| 42 | 13 min |  | 2026-11-29 02:35, without VAD, kaggle-t4 | 2.1 min | 1576 | 120 | 0.97 | OK |  |  |
| 43 | 25 min |  | 2026-11-29 02:29, without VAD, kaggle-t4 | 3.5 min | 2683 | 106 | 0.97 | OK |  |  |
| 44 | 21 min |  | 2026-11-29 00:42, without VAD, kaggle-t4 | 3.9 min | 2541 | 119 | 0.96 | OK |  |  |
| 45 | 26 min |  | 2026-11-29 00:44, without VAD, kaggle-t4 | 5.6 min | 3127 | 120 | 0.97 | OK |  |  |
| 46 | 22 min |  | 2026-11-29 00:46, without VAD, kaggle-t4 | 4.4 min | 2612 | 119 | 0.97 | OK |  |  |
| 47 | 23 min |  | 2026-11-29 00:48, without VAD, kaggle-t4 | 4.4 min | 2704 | 115 | 0.98 | OK |  |  |
| 48 | 25 min |  | 2026-11-29 00:51, without VAD, kaggle-t4 | 4.9 min | 2837 | 113 | 0.97 | OK |  |  |
| 49 | 30 min |  | 2026-11-29 00:54, without VAD, kaggle-t4 | 6.0 min | 3181 | 106 | 0.98 | OK |  |  |
| 50 | 15 min |  | 2026-11-29 00:54, without VAD, kaggle-t4 | 3.0 min | 1778 | 116 | 0.97 | OK |  |  |
| 51 | 32 min |  | 2026-11-29 01:01, without VAD, kaggle-t4 | 7.1 min | 3931 | 123 | 0.98 | OK |  |  |
| 52 | 27 min |  | 2026-11-29 01:02, without VAD, kaggle-t4 | 7.6 min | 3228 | 119 | 0.98 | OK |  |  |
| 53 | 21 min |  | 2026-11-29 01:05, without VAD, kaggle-t4 | 3.7 min | 2723 | 129 | 0.98 | OK |  |  |
| 54 | 31 min |  | 2026-11-29 01:08, without VAD, kaggle-t4 | 6.6 min | 3674 | 118 | 0.98 | OK |  |  |
| 55 | 17 min |  | 2026-11-29 01:10, without VAD, kaggle-t4 | 4.6 min | 1923 | 116 | 0.97 | OK |  |  |
| 56 | 21 min |  | 2026-11-29 01:16, without VAD, kaggle-t4 | 7.1 min | 2501 | 117 | 0.98 | OK |  |  |
| 57 | 20 min |  | 2026-11-29 01:14, without VAD, kaggle-t4 | 4.3 min | 2360 | 120 | 0.98 | OK |  |  |
| 58 | 26 min |  | 2026-11-29 01:22, without VAD, kaggle-t4 | 6.9 min | 3068 | 119 | 0.98 | OK |  |  |
| 59 | 16 min |  | 2026-11-29 01:17, without VAD, kaggle-t4 | 2.7 min | 1987 | 121 | 0.98 | OK |  |  |
| 60 | 21 min |  | 2026-11-29 01:27, without VAD, kaggle-t4 | 4.4 min | 2433 | 117 | 0.98 | OK |  |  |
| 61 | 20 min |  | 2026-11-29 01:21, without VAD, kaggle-t4 | 4.0 min | 2483 | 123 | 0.97 | OK |  |  |
| 62 | 22 min |  | 2026-11-29 01:31, without VAD, kaggle-t4 | 4.1 min | 2481 | 111 | 0.98 | OK |  |  |
| 63 | 13 min |  | 2026-11-29 01:23, without VAD, kaggle-t4 | 2.7 min | 1472 | 112 | 0.97 | OK |  |  |
| 64 | 23 min |  | 2026-11-29 01:35, without VAD, kaggle-t4 | 3.8 min | 2568 | 112 | 0.97 | OK |  |  |
| 65 | 21 min |  | 2026-11-29 01:27, without VAD, kaggle-t4 | 3.9 min | 2379 | 113 | 0.98 | OK |  |  |
| 66 | 26 min |  | 2026-11-29 01:41, without VAD, kaggle-t4 | 5.9 min | 3070 | 117 | 0.97 | OK |  |  |
| 67 | 22 min |  | 2026-11-29 01:31, without VAD, kaggle-t4 | 4.3 min | 2481 | 114 | 0.97 | OK |  |  |
| 68 | 24 min |  | 2026-11-29 01:46, without VAD, kaggle-t4 | 5.3 min | 2919 | 121 | 0.98 | OK |  |  |
| 69 | 12 min |  | 2026-11-29 01:34, without VAD, kaggle-t4 | 2.4 min | 1337 | 110 | 0.98 | OK |  |  |
| 70 | 26 min |  | 2026-11-29 01:51, without VAD, kaggle-t4 | 5.1 min | 2945 | 113 | 0.97 | OK |  |  |
| 71 | 21 min |  | 2026-11-29 01:38, without VAD, kaggle-t4 | 4.0 min | 2465 | 116 | 0.97 | OK |  |  |
| 72 | 21 min |  | 2026-11-29 01:56, without VAD, kaggle-t4 | 5.1 min | 2392 | 112 | 0.98 | OK |  |  |
| 73 | 17 min |  | 2026-11-29 01:42, without VAD, kaggle-t4 | 4.5 min | 2090 | 123 | 0.97 | OK |  |  |
| 74 | 21 min |  | 2026-11-29 02:00, without VAD, kaggle-t4 | 4.1 min | 2410 | 112 | 0.98 | OK |  |  |
| 75 | 20 min |  | 2026-11-29 01:46, without VAD, kaggle-t4 | 3.7 min | 2388 | 119 | 0.97 | OK |  |  |
| 76 | 29 min |  | 2026-11-29 02:04, without VAD, kaggle-t4 | 3.8 min | 3094 | 107 | 0.98 | OK |  |  |
| 77 | 14 min |  | 2026-11-29 01:48, without VAD, kaggle-t4 | 2.4 min | 1637 | 115 | 0.98 | OK |  |  |
| 78 | 21 min |  | 2026-11-29 02:07, without VAD, kaggle-t4 | 3.5 min | 2476 | 115 | 0.98 | OK |  |  |
| 79 | 9 min |  | 2026-11-29 01:51, without VAD, kaggle-t4 | 2.1 min | 1033 | 109 | 0.97 | OK |  |  |
| 80 | 26 min |  | 2026-11-29 02:11, without VAD, kaggle-t4 | 3.7 min | 2956 | 113 | 0.98 | OK |  |  |
| 81 | 18 min |  | 2026-11-29 01:54, without VAD, kaggle-t4 | 3.1 min | 2080 | 117 | 0.98 | OK |  |  |
| 82 | 27 min |  | 2026-11-29 02:17, without VAD, kaggle-t4 | 5.5 min | 3077 | 114 | 0.98 | OK |  |  |
| 83 | 16 min |  | 2026-11-29 01:57, without VAD, kaggle-t4 | 2.9 min | 1830 | 114 | 0.97 | OK |  |  |
| 84 | 25 min |  | 2026-11-29 00:12, without VAD, kaggle-t4 | 3.9 min | 2828 | 115 | 0.97 | OK |  |  |
| 85 | 12 min |  | 2026-11-29 00:12, without VAD, kaggle-t4 | 3.2 min | 1508 | 122 | 0.98 | OK |  |  |
| 86 | 29 min |  | 2026-11-29 00:18, without VAD, kaggle-t4 | 5.4 min | 3414 | 118 | 0.98 | OK |  |  |
| 87 | 62 min |  | 2026-11-29 00:23, without VAD, kaggle-t4 | 11.6 min | 7675 | 123 | 0.98 | OK |  |  |
| 88 | 19 min |  | 2026-11-29 00:21, without VAD, kaggle-t4 | 3.6 min | 2280 | 122 | 0.97 | OK |  |  |
| 89 | 12 min |  | 2026-11-29 00:25, without VAD, kaggle-t4 | 1.7 min | 1437 | 120 | 0.98 | OK |  |  |
| 90 | 16 min |  | 2026-11-29 00:24, without VAD, kaggle-t4 | 3.0 min | 1805 | 116 | 0.98 | OK |  |  |
| 91 | 22 min |  | 2026-11-29 00:29, without VAD, kaggle-t4 | 4.5 min | 2506 | 114 | 0.98 | OK |  |  |
| 92 | 14 min |  | 2026-11-29 00:27, without VAD, kaggle-t4 | 2.9 min | 1701 | 123 | 0.97 | OK |  |  |
| 93 | 25 min |  | 2026-11-29 00:34, without VAD, kaggle-t4 | 4.8 min | 2783 | 110 | 0.98 | OK |  |  |
| 94 | 18 min |  | 2026-11-29 00:31, without VAD, kaggle-t4 | 3.9 min | 2172 | 120 | 0.98 | OK |  |  |
| 95 | 23 min |  | 2026-11-29 00:39, without VAD, kaggle-t4 | 4.8 min | 2777 | 123 | 0.97 | OK |  |  |
| 96 | 24 min |  | 2026-11-29 00:35, without VAD, kaggle-t4 | 4.3 min | 2961 | 126 | 0.98 | OK |  |  |
| 97 | 17 min |  | 2026-11-29 00:43, without VAD, kaggle-t4 | 3.5 min | 2006 | 115 | 0.98 | OK |  |  |
| 98 | 28 min |  | 2026-11-29 00:41, without VAD, kaggle-t4 | 5.6 min | 3336 | 120 | 0.97 | OK |  |  |
| 99 | 25 min |  | 2026-11-29 00:46, without VAD, kaggle-t4 | 3.8 min | 2225 | 91 | 0.97 | OK |  |  |
| 100 | 23 min |  | 2026-11-29 00:44, without VAD, kaggle-t4 | 3.0 min | 1720 | 74 | 0.96 | OK |  |  |
| 101 | 23 min |  | 2026-11-29 00:50, without VAD, kaggle-t4 | 3.8 min | 2665 | 114 | 0.98 | OK |  |  |
| 102 | 18 min |  | 2026-11-29 00:48, without VAD, kaggle-t4 | 4.3 min | 2283 | 124 | 0.98 | OK |  |  |
| 103 | 25 min |  | 2026-11-29 00:55, without VAD, kaggle-t4 | 4.8 min | 3031 | 120 | 0.98 | OK |  |  |
| 104 | 20 min |  | 2026-11-29 00:53, without VAD, kaggle-t4 | 4.3 min | 2449 | 123 | 0.98 | OK |  |  |
| 105 | 27 min |  | 2026-11-29 01:02, without VAD, kaggle-t4 | 7.2 min | 3042 | 111 | 0.98 | OK |  |  |
| 106 | 21 min |  | 2026-11-29 00:56, without VAD, kaggle-t4 | 3.7 min | 2470 | 117 | 0.98 | OK |  |  |
| 107 | 35 min |  | 2026-11-29 01:11, without VAD, kaggle-t4 | 8.4 min | 4334 | 124 | 0.98 | OK |  |  |
| 108 | 17 min |  | 2026-11-29 01:00, without VAD, kaggle-t4 | 3.5 min | 2128 | 126 | 0.97 | OK |  |  |
| 109 | 33 min |  | 2026-11-29 01:16, without VAD, kaggle-t4 | 5.4 min | 3695 | 114 | 0.97 | OK |  |  |
| 110 | 16 min |  | 2026-11-29 01:03, without VAD, kaggle-t4 | 3.1 min | 1989 | 124 | 0.97 | OK |  |  |
| 111 | 27 min |  | not recorded | not recorded | 3217 | 120 | 0.97 | FLAGGED: 1-word loop 9x at 25.0 min |  |  |
| 112 | 24 min |  | 2026-11-29 01:08, without VAD, kaggle-t4 | 4.8 min | 2831 | 119 | 0.98 | OK |  |  |
| 113 | 24 min |  | 2026-11-29 01:26, without VAD, kaggle-t4 | 4.0 min | 2995 | 125 | 0.98 | OK |  |  |
| 114 | 24 min |  | 2026-11-29 01:14, without VAD, kaggle-t4 | 5.7 min | 2820 | 117 | 0.97 | OK |  |  |
| 115 | 25 min |  | 2026-11-29 01:32, without VAD, kaggle-t4 | 6.0 min | 2856 | 115 | 0.96 | OK |  |  |
| 116 | 25 min |  | 2026-11-29 01:18, without VAD, kaggle-t4 | 4.7 min | 3081 | 125 | 0.97 | OK |  |  |
| 117 | 17 min |  | 2026-11-29 01:35, without VAD, kaggle-t4 | 3.2 min | 1951 | 118 | 0.98 | OK |  |  |
| 118 | 22 min |  | 2026-11-29 01:23, without VAD, kaggle-t4 | 5.0 min | 2758 | 127 | 0.98 | OK |  |  |
| 119 | 28 min |  | 2026-11-29 01:41, without VAD, kaggle-t4 | 6.0 min | 3276 | 117 | 0.98 | OK |  |  |
| 120 | 15 min |  | 2026-11-29 01:27, without VAD, kaggle-t4 | 3.5 min | 1812 | 125 | 0.99 | OK |  |  |
| 121 | 25 min |  | 2026-11-29 01:45, without VAD, kaggle-t4 | 3.7 min | 3052 | 123 | 0.98 | OK |  |  |
| 122 | 13 min |  | 2026-11-29 01:29, without VAD, kaggle-t4 | 2.1 min | 1754 | 132 | 0.98 | OK |  |  |
| 123 | 20 min |  | 2026-11-29 01:49, without VAD, kaggle-t4 | 4.1 min | 2543 | 127 | 0.98 | OK |  |  |
| 124 | 27 min |  | 2026-11-28 22:54, without VAD, kaggle-t4 | 4.4 min | 3280 | 122 | 0.98 | OK |  |  |
| 125 | 26 min |  | 2026-11-28 22:55, without VAD, kaggle-t4 | 5.6 min | 3386 | 132 | 0.98 | OK |  |  |
| 126 | 18 min |  | 2026-11-28 22:57, without VAD, kaggle-t4 | 3.2 min | 2284 | 129 | 0.98 | OK |  |  |
| 127 | 22 min |  | 2026-11-28 23:00, without VAD, kaggle-t4 | 4.6 min | 2864 | 129 | 0.98 | OK |  |  |
| 128 | 24 min |  | 2026-11-28 23:01, without VAD, kaggle-t4 | 3.7 min | 2946 | 121 | 0.97 | OK |  |  |
| 129 | 26 min |  | 2026-11-28 23:06, without VAD, kaggle-t4 | 6.1 min | 3108 | 121 | 0.98 | OK |  |  |
| 130 | 16 min |  | 2026-11-28 23:04, without VAD, kaggle-t4 | 3.5 min | 1981 | 122 | 0.97 | OK |  |  |
| 131 | 31 min |  | 2026-11-28 23:13, without VAD, kaggle-t4 | 7.0 min | 3492 | 113 | 0.97 | OK |  |  |
| 132 | 19 min |  | 2026-11-28 23:08, without VAD, kaggle-t4 | 3.9 min | 2096 | 110 | 0.97 | OK |  |  |
| 133 | 26 min |  | 2026-11-28 23:18, without VAD, kaggle-t4 | 5.0 min | 3175 | 121 | 0.98 | OK |  |  |
| 134 | 23 min |  | 2026-11-28 23:12, without VAD, kaggle-t4 | 3.7 min | 2512 | 110 | 0.97 | OK |  |  |
| 135 | 31 min |  | 2026-11-28 23:24, without VAD, kaggle-t4 | 6.5 min | 3767 | 122 | 0.97 | OK |  |  |
| 136 | 19 min |  | 2026-11-28 23:14, without VAD, kaggle-t4 | 2.8 min | 2267 | 119 | 0.97 | OK |  |  |
| 137 | 32 min |  | 2026-11-28 23:30, without VAD, kaggle-t4 | 6.1 min | 4014 | 127 | 0.98 | OK |  |  |
| 138 | 18 min |  | 2026-11-28 23:18, without VAD, kaggle-t4 | 3.7 min | 2277 | 124 | 0.97 | OK |  |  |
| 139 | 33 min |  | 2026-11-28 23:36, without VAD, kaggle-t4 | 5.3 min | 4011 | 122 | 0.98 | OK |  |  |
| 140 | 14 min |  | 2026-11-28 23:21, without VAD, kaggle-t4 | 3.0 min | 1675 | 122 | 0.97 | OK |  |  |
| 141 | 29 min |  | 2026-11-28 23:42, without VAD, kaggle-t4 | 6.1 min | 3763 | 130 | 0.97 | OK |  |  |
| 142 | 20 min |  | 2026-11-28 23:25, without VAD, kaggle-t4 | 3.8 min | 2427 | 119 | 0.97 | OK |  |  |
| 143 | 25 min |  | 2026-11-28 23:46, without VAD, kaggle-t4 | 4.3 min | 2984 | 118 | 0.98 | OK |  |  |
| 144 | 17 min |  | 2026-11-28 23:28, without VAD, kaggle-t4 | 2.8 min | 1949 | 114 | 0.98 | OK |  |  |
| 145 | 28 min |  | 2026-11-28 23:51, without VAD, kaggle-t4 | 5.3 min | 3071 | 110 | 0.98 | OK |  |  |
| 146 | 15 min |  | 2026-11-28 23:30, without VAD, kaggle-t4 | 2.5 min | 1577 | 108 | 0.98 | OK |  |  |
| 147 | 31 min |  | 2026-11-28 23:57, without VAD, kaggle-t4 | 6.0 min | 3876 | 123 | 0.98 | OK |  |  |
| 148 | 13 min |  | 2026-11-28 23:33, without VAD, kaggle-t4 | 2.3 min | 1538 | 123 | 0.98 | OK |  |  |
| 149 | 24 min |  | 2026-11-29 00:02, without VAD, kaggle-t4 | 4.6 min | 2813 | 117 | 0.98 | OK |  |  |
| 150 | 19 min |  | 2026-11-28 23:38, without VAD, kaggle-t4 | 5.1 min | 2311 | 122 | 0.97 | OK |  |  |
| 151 | 25 min |  | 2026-11-29 00:06, without VAD, kaggle-t4 | 3.7 min | 3029 | 123 | 0.98 | OK |  |  |
| 152 | 23 min |  | 2026-11-28 23:42, without VAD, kaggle-t4 | 4.5 min | 2972 | 127 | 0.97 | OK |  |  |
| 153 | 31 min |  | 2026-11-29 00:10, without VAD, kaggle-t4 | 4.7 min | 3770 | 120 | 0.98 | OK |  |  |
| 154 | 15 min |  | 2026-11-28 23:45, without VAD, kaggle-t4 | 2.6 min | 1787 | 122 | 0.98 | OK |  |  |
| 155 | 28 min |  | 2026-11-29 00:15, without VAD, kaggle-t4 | 4.6 min | 3263 | 116 | 0.98 | OK |  |  |
| 156 | 17 min |  | 2026-11-28 23:48, without VAD, kaggle-t4 | 3.1 min | 2015 | 115 | 0.97 | OK |  |  |
| 157 | 30 min |  | 2026-11-29 00:21, without VAD, kaggle-t4 | 5.8 min | 3578 | 121 | 0.97 | OK |  |  |
| 158 | 17 min |  | 2026-11-28 23:51, without VAD, kaggle-t4 | 2.6 min | 1956 | 116 | 0.97 | OK |  |  |
| 159 | 28 min |  | 2026-11-29 00:26, without VAD, kaggle-t4 | 5.0 min | 3231 | 117 | 0.97 | OK |  |  |
| 160 | 20 min |  | 2026-11-28 23:54, without VAD, kaggle-t4 | 3.5 min | 2308 | 113 | 0.98 | OK |  |  |
| 161 | 28 min |  | 2026-11-29 00:31, without VAD, kaggle-t4 | 5.5 min | 3391 | 122 | 0.98 | OK |  |  |
| 162 | 26 min |  | 2026-11-28 23:59, without VAD, kaggle-t4 | 5.1 min | 3345 | 126 | 0.97 | OK |  |  |
| 163 | 8 min |  | 2026-11-29 00:33, without VAD, kaggle-t4 | 2.0 min | 1164 | 140 | 0.97 | OK |  |  |
<!-- TABLE END -->
