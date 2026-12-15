# Processing Log: Tefsir Dersleri (tafsir of the whole Qur'an), Turkish lessons

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recordings: YouTube playlist (369 videos as mp3, yt-dlp, 2026-12-12/13); shrunk to 64 kbps mono after Whisper.
- Whisper large-v3 (faster-whisper 1.2.1), language `tr` (first Turkish series; tested on lesson 3), no VAD, no hotwords, beam 5, word timestamps.
- Machines: local GTX 1070 Ti (int8_float32) for lessons 1-49; Runpod community cloud (RTX 4090 0.34 USD/h and RTX 3090 0.22 USD/h, float16, two transcribe.py processes per GPU, `runpod_run.py`) for 50-369, on up to three pods at once, about 3.50 USD in total. Second runs for 56 76 82 111 120 129 on Runpod (int8_float16), merged with `merge_whisper.py` and consolidated.
- Speed: Turkish runs at about 0.35x audio length on the local GPU (twice as slow as Arabic); a 4090 needs about 2 min of wall time per audio hour with two processes.

## Timeline
- 2026-12-13 11:27 (local): Whisper on Runpod (community cloud, RTX 3090, float16, large-v3, no VAD, 2 workers on one GPU), lessons 200-299: all 100 imported, 146 min, about 0.54 USD.
- 2026-12-13 11:35 (local): Whisper on Runpod (community cloud, RTX 4090, float16, large-v3, no VAD, 2 workers on one GPU), lessons 300-364: first host failed at model load (CUDA unknown error, 0.16 USD, nothing imported), second host imported all 65.
- 2026-12-13 13:18 (local): Whisper on Runpod (community cloud, RTX 4090, float16, large-v3, no VAD, 2 workers on one GPU), lessons 100-199: all 99 open lessons imported, 257 min (upload shared with two other pods), about 1.45 USD. Local GPU: lessons 1-49 (int8_float32).
- 2026-12-13 13:27 (local): Whisper on Runpod (community cloud, float16, large-v3, no VAD, 2 workers on one GPU), lessons 50-99: all imported.

## Problems and Findings

- 'Altyazı M.K.' is a Whisper invention in music or silence (311 lines in 159 lessons, mostly at the end of a video). In 56, 76, 82 (end of video) and 111, 120, 129 (near the start) it repeats 6-15x; both runs wrote it, so the merge kept it and validate.py still flags these six. Not speech.
- Runpod: one host failed at model load (`CUDA failed with error unknown error`, 0.16 USD, nothing imported); the run was repeated on another host. Two pods were first started on the secure cloud (0.89 USD/h) and terminated after a few minutes.
- Spot check of content (2026-12-13, lessons 30-41, 200): Turkish tafsir lessons by the teacher as expected. Not checked by ear.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 49 lessons, 2026-12-12 to 2026-12-13, mean runtime 20.6 min
- Whisper on **runpod-3090** (float16): 147 lessons, 2026-12-13 to 2026-12-13, mean runtime 3.9 min
- Whisper on **runpod-3090** (int8_float16): 6 lessons, 2026-12-13 to 2026-12-13, mean runtime 6.4 min
- Whisper on **runpod-4090** (float16): 166 lessons, 2026-12-13 to 2026-12-13, mean runtime 4.3 min
- Model large-v3; language setting tr; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 368 transcripts in the text folder, 374 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 6 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 6 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 67 min |  | 2026-12-12 18:28, without VAD | 9.6 min | 6853 | 103 | 0.94 | OK |  |  |
| 2 | 44 min |  | 2026-12-12 18:34, without VAD | 6.4 min | 4518 | 102 | 0.94 | OK |  |  |
| 3 | 61 min |  | 2026-12-12 18:18, without VAD | 9.2 min | 6055 | 100 | 0.94 | OK |  |  |
| 4 | 76 min |  | 2026-12-12 18:45, without VAD | 10.7 min | 6703 | 88 | 0.96 | OK |  |  |
| 5 | 71 min |  | 2026-12-12 18:55, without VAD | 9.6 min | 6115 | 86 | 0.95 | OK |  |  |
| 6 | 73 min |  | 2026-12-12 19:04, without VAD | 9.5 min | 5877 | 81 | 0.95 | OK |  |  |
| 7 | 57 min |  | 2026-12-12 19:12, without VAD | 7.8 min | 4885 | 86 | 0.96 | OK |  |  |
| 8 | 50 min |  | 2026-12-12 19:20, without VAD | 7.5 min | 4346 | 87 | 0.95 | OK |  |  |
| 9 | 52 min |  | 2026-12-12 19:27, without VAD | 7.3 min | 4392 | 85 | 0.96 | OK |  |  |
| 10 | 68 min |  | 2026-12-12 19:36, without VAD | 9.2 min | 5663 | 83 | 0.95 | OK |  |  |
| 11 | 65 min |  | 2026-12-12 19:44, without VAD | 8.3 min | 5181 | 80 | 0.94 | OK |  |  |
| 12 | 71 min |  | 2026-12-12 19:53, without VAD | 9.1 min | 5767 | 81 | 0.94 | OK |  |  |
| 13 | 68 min |  | 2026-12-12 20:03, without VAD | 9.5 min | 5630 | 83 | 0.93 | OK |  |  |
| 14 | 67 min |  | 2026-12-12 20:12, without VAD | 9.0 min | 5565 | 83 | 0.95 | OK |  |  |
| 15 | 71 min |  | 2026-12-12 20:21, without VAD | 9.0 min | 5686 | 81 | 0.95 | OK |  |  |
| 16 | 69 min |  | 2026-12-12 20:30, without VAD | 9.4 min | 5829 | 84 | 0.94 | OK |  |  |
| 17 | 68 min |  | 2026-12-12 20:39, without VAD | 8.5 min | 5286 | 78 | 0.94 | OK |  |  |
| 18 | 63 min |  | 2026-12-12 20:47, without VAD | 8.2 min | 5003 | 80 | 0.95 | OK |  |  |
| 19 | 59 min |  | 2026-12-12 20:54, without VAD | 7.4 min | 4689 | 80 | 0.95 | OK |  |  |
| 20 | 63 min |  | 2026-12-12 23:23, without VAD | 18.1 min | 4891 | 78 | 0.94 | OK |  |  |
| 21 | 62 min |  | 2026-12-12 23:47, without VAD | 24.0 min | 4525 | 73 | 0.94 | OK |  |  |
| 22 | 61 min |  | 2026-12-13 00:08, without VAD | 20.9 min | 4856 | 79 | 0.95 | OK |  |  |
| 23 | 62 min |  | 2026-12-13 00:29, without VAD | 20.7 min | 4788 | 78 | 0.95 | OK |  |  |
| 24 | 73 min |  | 2026-12-13 00:54, without VAD | 25.5 min | 5881 | 80 | 0.95 | OK |  |  |
| 25 | 72 min |  | 2026-12-13 01:19, without VAD | 24.7 min | 5725 | 79 | 0.95 | OK |  |  |
| 26 | 73 min |  | 2026-12-13 01:44, without VAD | 25.0 min | 5927 | 81 | 0.95 | OK |  |  |
| 27 | 70 min |  | 2026-12-13 02:09, without VAD | 24.6 min | 5858 | 84 | 0.95 | OK |  |  |
| 28 | 80 min |  | 2026-12-13 02:36, without VAD | 27.4 min | 6518 | 82 | 0.94 | OK |  |  |
| 29 | 70 min |  | 2026-12-13 03:02, without VAD | 25.8 min | 6061 | 87 | 0.95 | OK |  |  |
| 30 | 75 min |  | 2026-12-13 03:30, without VAD | 27.7 min | 6461 | 86 | 0.96 | OK |  |  |
| 31 | 73 min |  | 2026-12-13 03:55, without VAD | 25.5 min | 6025 | 82 | 0.95 | OK |  |  |
| 32 | 58 min |  | 2026-12-13 04:16, without VAD | 20.6 min | 4815 | 84 | 0.95 | OK |  |  |
| 33 | 77 min |  | 2026-12-13 04:43, without VAD | 27.0 min | 6298 | 82 | 0.95 | OK |  |  |
| 34 | 74 min |  | 2026-12-13 05:11, without VAD | 28.0 min | 6300 | 85 | 0.95 | OK |  |  |
| 35 | 83 min |  | 2026-12-13 05:43, without VAD | 31.7 min | 7402 | 89 | 0.95 | OK |  |  |
| 36 | 79 min |  | 2026-12-13 06:11, without VAD | 28.0 min | 6429 | 81 | 0.95 | OK |  |  |
| 37 | 87 min |  | 2026-12-13 06:43, without VAD | 32.2 min | 7329 | 84 | 0.95 | OK |  |  |
| 38 | 90 min |  | 2026-12-13 07:17, without VAD | 34.1 min | 8295 | 92 | 0.95 | OK |  |  |
| 39 | 69 min |  | 2026-12-13 07:41, without VAD | 24.5 min | 5790 | 84 | 0.95 | OK |  |  |
| 40 | 86 min |  | 2026-12-13 08:14, without VAD | 33.0 min | 7743 | 90 | 0.95 | OK |  |  |
| 41 | 77 min |  | 2026-12-13 08:43, without VAD | 28.5 min | 6786 | 88 | 0.95 | OK |  |  |
| 42 | 74 min |  | 2026-12-13 09:13, without VAD | 29.5 min | 6473 | 87 | 0.95 | OK |  |  |
| 43 | 80 min |  | 2026-12-13 09:41, without VAD | 28.2 min | 6628 | 83 | 0.95 | OK |  |  |
| 44 | 89 min |  | 2026-12-13 10:15, without VAD | 34.5 min | 7770 | 88 | 0.95 | OK |  |  |
| 45 | 90 min |  | 2026-12-13 10:48, without VAD | 33.2 min | 7608 | 85 | 0.95 | OK |  |  |
| 46 | 85 min |  | 2026-12-13 11:26, without VAD | 37.9 min | 7051 | 83 | 0.95 | OK |  |  |
| 47 | 83 min |  | 2026-12-13 12:00, without VAD | 33.8 min | 7432 | 89 | 0.95 | OK |  |  |
| 48 | 84 min |  | 2026-12-13 12:35, without VAD | 35.1 min | 7567 | 90 | 0.95 | OK |  |  |
| 49 | 84 min |  | 2026-12-13 13:11, without VAD | 33.4 min | 7317 | 87 | 0.95 | OK |  |  |
| 50 | 83 min |  | 2026-12-13 09:57, without VAD, runpod-3090 | 6.9 min | 7142 | 86 | 0.95 | OK |  |  |
| 51 | 102 min |  | 2026-12-13 09:58, without VAD, runpod-3090 | 7.4 min | 8587 | 84 | 0.95 | OK |  |  |
| 52 | 69 min |  | 2026-12-13 10:06, without VAD, runpod-3090 | 8.4 min | 6076 | 88 | 0.95 | OK |  |  |
| 53 | 106 min |  | 2026-12-13 10:04, without VAD, runpod-3090 | 6.4 min | 8844 | 83 | 0.95 | OK |  |  |
| 54 | 92 min |  | 2026-12-13 10:13, without VAD, runpod-3090 | 7.2 min | 8054 | 87 | 0.95 | OK |  |  |
| 55 | 98 min |  | 2026-12-13 10:11, without VAD, runpod-3090 | 7.5 min | 8127 | 83 | 0.95 | OK |  |  |
| 56 | 144 min |  | not recorded | not recorded | 11688 | 81 | 0.95 | FLAGGED: 3-word loop 15x at 143.6 min |  |  |
| 57 | 105 min |  | 2026-12-13 10:18, without VAD, runpod-3090 | 6.8 min | 8561 | 81 | 0.95 | OK |  |  |
| 58 | 97 min |  | 2026-12-13 10:35, without VAD, runpod-3090 | 10.8 min | 8132 | 83 | 0.95 | OK |  |  |
| 59 | 107 min |  | 2026-12-13 10:26, without VAD, runpod-3090 | 8.1 min | 9289 | 87 | 0.95 | OK |  |  |
| 60 | 87 min |  | 2026-12-13 10:44, without VAD, runpod-3090 | 9.2 min | 7569 | 87 | 0.95 | OK |  |  |
| 61 | 81 min |  | 2026-12-13 10:31, without VAD, runpod-3090 | 5.0 min | 6816 | 84 | 0.96 | OK |  |  |
| 62 | 82 min |  | 2026-12-13 10:50, without VAD, runpod-3090 | 5.4 min | 7533 | 92 | 0.96 | OK |  |  |
| 63 | 75 min |  | 2026-12-13 10:36, without VAD, runpod-3090 | 4.5 min | 6781 | 90 | 0.95 | OK |  |  |
| 64 | 92 min |  | 2026-12-13 10:57, without VAD, runpod-3090 | 7.1 min | 8420 | 92 | 0.95 | OK |  |  |
| 65 | 71 min |  | 2026-12-13 10:40, without VAD, runpod-3090 | 4.4 min | 6460 | 91 | 0.96 | OK |  |  |
| 66 | 74 min |  | 2026-12-13 11:03, without VAD, runpod-3090 | 5.8 min | 6691 | 91 | 0.96 | OK |  |  |
| 67 | 72 min |  | 2026-12-13 10:46, without VAD, runpod-3090 | 5.9 min | 6620 | 92 | 0.95 | OK |  |  |
| 68 | 76 min |  | 2026-12-13 11:09, without VAD, runpod-3090 | 6.0 min | 6921 | 91 | 0.95 | OK |  |  |
| 69 | 96 min |  | 2026-12-13 10:55, without VAD, runpod-3090 | 9.2 min | 8854 | 92 | 0.94 | OK |  |  |
| 70 | 68 min |  | 2026-12-13 11:14, without VAD, runpod-3090 | 5.4 min | 6393 | 94 | 0.95 | OK |  |  |
| 71 | 72 min |  | 2026-12-13 11:01, without VAD, runpod-3090 | 5.7 min | 6325 | 87 | 0.96 | OK |  |  |
| 72 | 80 min |  | 2026-12-13 11:19, without VAD, runpod-3090 | 5.0 min | 6879 | 85 | 0.95 | OK |  |  |
| 73 | 71 min |  | 2026-12-13 11:07, without VAD, runpod-3090 | 5.8 min | 6427 | 90 | 0.95 | OK |  |  |
| 74 | 71 min |  | 2026-12-13 11:23, without VAD, runpod-3090 | 4.2 min | 6346 | 89 | 0.95 | OK |  |  |
| 75 | 48 min |  | 2026-12-13 11:11, without VAD, runpod-3090 | 3.9 min | 4842 | 101 | 0.96 | OK |  |  |
| 76 | 84 min |  | not recorded | not recorded | 6943 | 83 | 0.95 | FLAGGED: 3-word loop 6x at 84.0 min |  |  |
| 77 | 78 min |  | 2026-12-13 11:20, without VAD, runpod-3090 | 9.0 min | 6938 | 89 | 0.95 | OK |  |  |
| 78 | 81 min |  | 2026-12-13 11:35, without VAD, runpod-3090 | 5.7 min | 7041 | 87 | 0.95 | OK |  |  |
| 79 | 91 min |  | 2026-12-13 11:29, without VAD, runpod-3090 | 8.8 min | 7910 | 87 | 0.95 | OK |  |  |
| 80 | 86 min |  | 2026-12-13 11:41, without VAD, runpod-3090 | 6.6 min | 7355 | 86 | 0.95 | OK |  |  |
| 81 | 83 min |  | 2026-12-13 11:35, without VAD, runpod-3090 | 6.7 min | 6964 | 84 | 0.95 | OK |  |  |
| 82 | 87 min |  | not recorded | not recorded | 6885 | 79 | 0.95 | FLAGGED: 3-word loop 14x at 87.2 min |  |  |
| 83 | 84 min |  | 2026-12-13 11:42, without VAD, runpod-3090 | 6.5 min | 7314 | 87 | 0.95 | OK |  |  |
| 84 | 81 min |  | 2026-12-13 11:54, without VAD, runpod-3090 | 6.0 min | 7036 | 87 | 0.95 | OK |  |  |
| 85 | 85 min |  | 2026-12-13 11:48, without VAD, runpod-3090 | 6.6 min | 7402 | 87 | 0.95 | OK |  |  |
| 86 | 82 min |  | 2026-12-13 12:00, without VAD, runpod-3090 | 6.4 min | 7958 | 97 | 0.95 | OK |  |  |
| 87 | 93 min |  | 2026-12-13 11:56, without VAD, runpod-3090 | 7.3 min | 8230 | 88 | 0.95 | OK |  |  |
| 88 | 83 min |  | 2026-12-13 12:06, without VAD, runpod-3090 | 6.2 min | 7791 | 93 | 0.96 | OK |  |  |
| 89 | 84 min |  | 2026-12-13 12:02, without VAD, runpod-3090 | 6.8 min | 7881 | 94 | 0.96 | OK |  |  |
| 90 | 71 min |  | 2026-12-13 12:12, without VAD, runpod-3090 | 5.6 min | 6635 | 94 | 0.95 | OK |  |  |
| 91 | 77 min |  | 2026-12-13 12:08, without VAD, runpod-3090 | 6.0 min | 6915 | 90 | 0.95 | OK |  |  |
| 92 | 35 min |  | 2026-12-13 12:14, without VAD, runpod-3090 | 2.2 min | 3096 | 89 | 0.96 | OK |  |  |
| 93 | 45 min |  | 2026-12-13 12:12, without VAD, runpod-3090 | 3.3 min | 3763 | 84 | 0.95 | OK |  |  |
| 94 | 64 min |  | 2026-12-13 12:19, without VAD, runpod-3090 | 4.5 min | 5128 | 80 | 0.95 | OK |  |  |
| 95 | 72 min |  | 2026-12-13 12:18, without VAD, runpod-3090 | 5.8 min | 5912 | 83 | 0.95 | OK |  |  |
| 96 | 61 min |  | 2026-12-13 12:23, without VAD, runpod-3090 | 4.7 min | 5162 | 84 | 0.95 | OK |  |  |
| 97 | 61 min |  | 2026-12-13 12:22, without VAD, runpod-3090 | 4.3 min | 4913 | 81 | 0.95 | OK |  |  |
| 98 | 58 min |  | 2026-12-13 12:27, without VAD, runpod-3090 | 3.4 min | 4554 | 79 | 0.95 | OK |  |  |
| 99 | 59 min |  | 2026-12-13 12:26, without VAD, runpod-3090 | 4.2 min | 4645 | 79 | 0.94 | OK |  |  |
| 100 | 63 min |  | 2026-12-13 08:18, without VAD, runpod-4090 | 3.8 min | 5172 | 82 | 0.95 | OK |  |  |
| 101 | 61 min |  | 2026-12-13 08:18, without VAD, runpod-4090 | 3.9 min | 5144 | 85 | 0.95 | OK |  |  |
| 102 | 77 min |  | 2026-12-13 08:23, without VAD, runpod-4090 | 5.0 min | 6737 | 88 | 0.95 | OK |  |  |
| 103 | 80 min |  | 2026-12-13 08:23, without VAD, runpod-4090 | 5.1 min | 6726 | 84 | 0.95 | OK |  |  |
| 104 | 59 min |  | 2026-12-13 08:27, without VAD, runpod-4090 | 3.7 min | 4799 | 82 | 0.95 | OK |  |  |
| 105 | 88 min |  | 2026-12-13 08:29, without VAD, runpod-4090 | 5.5 min | 7389 | 84 | 0.95 | OK |  |  |
| 106 | 73 min |  | 2026-12-13 08:31, without VAD, runpod-4090 | 4.2 min | 5763 | 79 | 0.94 | OK |  |  |
| 107 | 67 min |  | 2026-12-13 08:33, without VAD, runpod-4090 | 4.1 min | 5774 | 86 | 0.96 | OK |  |  |
| 108 | 78 min |  | 2026-12-13 08:36, without VAD, runpod-4090 | 4.8 min | 6580 | 84 | 0.95 | OK |  |  |
| 109 | 73 min |  | 2026-12-13 08:38, without VAD, runpod-4090 | 4.6 min | 6137 | 84 | 0.95 | OK |  |  |
| 110 | 81 min |  | 2026-12-13 08:41, without VAD, runpod-4090 | 4.9 min | 6462 | 79 | 0.95 | OK |  |  |
| 111 | 91 min |  | not recorded | not recorded | 7600 | 84 | 0.95 | FLAGGED: 3-word loop 11x at 5.2 min |  |  |
| 112 | 40 min |  | 2026-12-13 08:44, without VAD, runpod-4090 | 2.6 min | 3420 | 86 | 0.96 | OK |  |  |
| 113 | 83 min |  | 2026-12-13 08:49, without VAD, runpod-4090 | 5.5 min | 6916 | 84 | 0.95 | OK |  |  |
| 114 | 69 min |  | 2026-12-13 08:48, without VAD, runpod-4090 | 4.7 min | 6073 | 88 | 0.96 | OK |  |  |
| 115 | 69 min |  | 2026-12-13 08:54, without VAD, runpod-4090 | 4.4 min | 5807 | 84 | 0.95 | OK |  |  |
| 116 | 67 min |  | 2026-12-13 08:52, without VAD, runpod-4090 | 4.1 min | 5507 | 83 | 0.95 | OK |  |  |
| 117 | 80 min |  | 2026-12-13 08:59, without VAD, runpod-4090 | 5.6 min | 7108 | 89 | 0.96 | OK |  |  |
| 118 | 72 min |  | 2026-12-13 08:57, without VAD, runpod-4090 | 4.8 min | 6589 | 92 | 0.96 | OK |  |  |
| 119 | 65 min |  | 2026-12-13 09:03, without VAD, runpod-4090 | 4.3 min | 5698 | 88 | 0.95 | OK |  |  |
| 120 | 85 min |  | not recorded | not recorded | 6725 | 79 | 0.96 | FLAGGED: 3-word loop 9x at 9.9 min |  |  |
| 121 | 66 min |  | 2026-12-13 09:08, without VAD, runpod-4090 | 4.4 min | 5575 | 85 | 0.95 | OK |  |  |
| 122 | 77 min |  | 2026-12-13 09:07, without VAD, runpod-4090 | 5.1 min | 6716 | 87 | 0.95 | OK |  |  |
| 123 | 73 min |  | 2026-12-13 09:13, without VAD, runpod-4090 | 4.9 min | 6402 | 88 | 0.95 | OK |  |  |
| 124 | 64 min |  | 2026-12-13 09:11, without VAD, runpod-4090 | 3.9 min | 5064 | 79 | 0.96 | OK |  |  |
| 125 | 72 min |  | 2026-12-13 09:17, without VAD, runpod-4090 | 4.7 min | 5986 | 83 | 0.96 | OK |  |  |
| 126 | 56 min |  | 2026-12-13 09:15, without VAD, runpod-4090 | 3.7 min | 4606 | 82 | 0.95 | OK |  |  |
| 127 | 80 min |  | 2026-12-13 09:22, without VAD, runpod-4090 | 4.7 min | 5858 | 73 | 0.95 | OK |  |  |
| 128 | 55 min |  | 2026-12-13 09:19, without VAD, runpod-4090 | 3.6 min | 4766 | 86 | 0.96 | OK |  |  |
| 129 | 63 min |  | not recorded | not recorded | 5525 | 88 | 0.95 | FLAGGED: 3-word loop 7x at 3.2 min |  |  |
| 130 | 64 min |  | 2026-12-13 09:23, without VAD, runpod-4090 | 4.1 min | 5548 | 86 | 0.96 | OK |  |  |
| 131 | 69 min |  | 2026-12-13 09:31, without VAD, runpod-4090 | 4.5 min | 5616 | 81 | 0.96 | OK |  |  |
| 132 | 73 min |  | 2026-12-13 09:27, without VAD, runpod-4090 | 4.7 min | 6122 | 83 | 0.96 | OK |  |  |
| 133 | 60 min |  | 2026-12-13 09:35, without VAD, runpod-4090 | 3.9 min | 4961 | 83 | 0.95 | OK |  |  |
| 134 | 55 min |  | 2026-12-13 09:31, without VAD, runpod-4090 | 3.8 min | 4709 | 86 | 0.95 | OK |  |  |
| 135 | 86 min |  | 2026-12-13 09:40, without VAD, runpod-4090 | 5.5 min | 7125 | 83 | 0.96 | OK |  |  |
| 136 | 62 min |  | 2026-12-13 09:36, without VAD, runpod-4090 | 4.2 min | 5266 | 85 | 0.95 | OK |  |  |
| 137 | 75 min |  | 2026-12-13 09:45, without VAD, runpod-4090 | 5.0 min | 6197 | 82 | 0.95 | OK |  |  |
| 138 | 58 min |  | 2026-12-13 09:39, without VAD, runpod-4090 | 4.0 min | 4911 | 85 | 0.95 | OK |  |  |
| 139 | 54 min |  | 2026-12-13 09:49, without VAD, runpod-4090 | 4.0 min | 4609 | 86 | 0.95 | OK |  |  |
| 140 | 75 min |  | 2026-12-13 09:44, without VAD, runpod-4090 | 4.9 min | 5787 | 77 | 0.96 | OK |  |  |
| 141 | 69 min |  | 2026-12-13 09:54, without VAD, runpod-4090 | 4.8 min | 5746 | 83 | 0.95 | OK |  |  |
| 142 | 71 min |  | 2026-12-13 09:49, without VAD, runpod-4090 | 5.0 min | 5788 | 82 | 0.95 | OK |  |  |
| 143 | 77 min |  | 2026-12-13 09:59, without VAD, runpod-4090 | 4.6 min | 6251 | 81 | 0.95 | OK |  |  |
| 144 | 80 min |  | 2026-12-13 09:55, without VAD, runpod-4090 | 5.2 min | 6443 | 81 | 0.96 | OK |  |  |
| 145 | 98 min |  | 2026-12-13 10:06, without VAD, runpod-4090 | 7.4 min | 9460 | 97 | 0.95 | OK |  |  |
| 146 | 124 min |  | 2026-12-13 10:03, without VAD, runpod-4090 | 8.8 min | 11331 | 91 | 0.95 | OK |  |  |
| 147 | 111 min |  | 2026-12-13 10:14, without VAD, runpod-4090 | 7.5 min | 9715 | 87 | 0.95 | OK |  |  |
| 148 | 120 min |  | 2026-12-13 10:11, without VAD, runpod-4090 | 7.6 min | 9488 | 79 | 0.95 | OK |  |  |
| 149 | 112 min |  | 2026-12-13 10:21, without VAD, runpod-4090 | 7.3 min | 10013 | 90 | 0.95 | OK |  |  |
| 150 | 110 min |  | 2026-12-13 10:18, without VAD, runpod-4090 | 7.5 min | 9941 | 90 | 0.95 | OK |  |  |
| 151 | 107 min |  | 2026-12-13 10:28, without VAD, runpod-4090 | 6.8 min | 9343 | 87 | 0.95 | OK |  |  |
| 152 | 96 min |  | 2026-12-13 10:25, without VAD, runpod-4090 | 6.3 min | 8136 | 85 | 0.95 | OK |  |  |
| 153 | 119 min |  | 2026-12-13 10:36, without VAD, runpod-4090 | 8.2 min | 9794 | 82 | 0.95 | OK |  |  |
| 154 | 114 min |  | 2026-12-13 10:32, without VAD, runpod-4090 | 7.6 min | 9739 | 86 | 0.95 | OK |  |  |
| 155 | 122 min |  | 2026-12-13 10:44, without VAD, runpod-4090 | 7.8 min | 10780 | 89 | 0.96 | OK |  |  |
| 156 | 114 min |  | 2026-12-13 10:40, without VAD, runpod-4090 | 7.5 min | 9703 | 85 | 0.96 | OK |  |  |
| 157 | 119 min |  | 2026-12-13 10:52, without VAD, runpod-4090 | 7.9 min | 10588 | 89 | 0.95 | OK |  |  |
| 158 | 114 min |  | 2026-12-13 10:47, without VAD, runpod-4090 | 7.5 min | 9682 | 85 | 0.96 | OK |  |  |
| 159 | 121 min |  | 2026-12-13 10:59, without VAD, runpod-4090 | 7.6 min | 10490 | 87 | 0.95 | OK |  |  |
| 160 | 115 min |  | 2026-12-13 10:55, without VAD, runpod-4090 | 7.8 min | 9672 | 84 | 0.95 | OK |  |  |
| 161 | 117 min |  | 2026-12-13 11:07, without VAD, runpod-4090 | 8.1 min | 10956 | 94 | 0.95 | OK |  |  |
| 162 | 119 min |  | 2026-12-13 11:03, without VAD, runpod-4090 | 7.8 min | 10516 | 88 | 0.96 | OK |  |  |
| 163 | 108 min |  | 2026-12-13 11:14, without VAD, runpod-4090 | 6.9 min | 8893 | 82 | 0.95 | OK |  |  |
| 164 | 115 min |  | 2026-12-13 11:10, without VAD, runpod-4090 | 6.9 min | 9529 | 83 | 0.95 | OK |  |  |
| 165 | 111 min |  | 2026-12-13 11:21, without VAD, runpod-4090 | 6.7 min | 8906 | 80 | 0.95 | OK |  |  |
| 166 | 129 min |  | 2026-12-13 11:18, without VAD, runpod-4090 | 7.9 min | 10671 | 83 | 0.96 | OK |  |  |
| 167 | 130 min |  | 2026-12-13 11:29, without VAD, runpod-4090 | 7.8 min | 9768 | 75 | 0.95 | OK |  |  |
| 168 | 132 min |  | 2026-12-13 11:25, without VAD, runpod-4090 | 7.5 min | 9426 | 71 | 0.95 | OK |  |  |
| 169 | 97 min |  | 2026-12-13 11:34, without VAD, runpod-4090 | 5.8 min | 7579 | 78 | 0.94 | OK |  |  |
| 170 | 133 min |  | 2026-12-13 11:34, without VAD, runpod-4090 | 8.4 min | 10226 | 77 | 0.95 | OK |  |  |
| 171 | 95 min |  | 2026-12-13 11:40, without VAD, runpod-4090 | 5.9 min | 7561 | 80 | 0.96 | OK |  |  |
| 172 | 112 min |  | 2026-12-13 11:40, without VAD, runpod-4090 | 6.7 min | 8846 | 79 | 0.95 | OK |  |  |
| 173 | 112 min |  | 2026-12-13 11:47, without VAD, runpod-4090 | 7.1 min | 9399 | 84 | 0.95 | OK |  |  |
| 174 | 44 min |  | 2026-12-13 11:43, without VAD, runpod-4090 | 3.0 min | 3990 | 92 | 0.93 | OK |  |  |
| 175 | 31 min |  | 2026-12-13 11:49, without VAD, runpod-4090 | 1.9 min | 2770 | 91 | 0.94 | OK |  |  |
| 177 | 66 min |  | 2026-12-13 11:48, without VAD, runpod-4090 | 4.9 min | 6474 | 99 | 0.94 | OK |  |  |
| 178 | 57 min |  | 2026-12-13 11:53, without VAD, runpod-4090 | 3.9 min | 5467 | 96 | 0.94 | OK |  |  |
| 179 | 27 min |  | 2026-12-13 11:50, without VAD, runpod-4090 | 1.8 min | 2398 | 90 | 0.94 | OK |  |  |
| 180 | 35 min |  | 2026-12-13 11:56, without VAD, runpod-4090 | 2.4 min | 3165 | 90 | 0.93 | OK |  |  |
| 181 | 50 min |  | 2026-12-13 11:53, without VAD, runpod-4090 | 3.3 min | 4581 | 92 | 0.94 | OK |  |  |
| 182 | 37 min |  | 2026-12-13 11:58, without VAD, runpod-4090 | 2.5 min | 3351 | 90 | 0.94 | OK |  |  |
| 183 | 45 min |  | 2026-12-13 11:56, without VAD, runpod-4090 | 3.0 min | 4262 | 96 | 0.94 | OK |  |  |
| 184 | 28 min |  | 2026-12-13 12:00, without VAD, runpod-4090 | 1.8 min | 2434 | 86 | 0.93 | OK |  |  |
| 185 | 29 min |  | 2026-12-13 11:59, without VAD, runpod-4090 | 2.1 min | 2675 | 91 | 0.94 | OK |  |  |
| 186 | 39 min |  | 2026-12-13 12:03, without VAD, runpod-4090 | 2.5 min | 3518 | 91 | 0.93 | OK |  |  |
| 187 | 48 min |  | 2026-12-13 12:02, without VAD, runpod-4090 | 3.4 min | 4758 | 99 | 0.94 | OK |  |  |
| 188 | 42 min |  | 2026-12-13 12:05, without VAD, runpod-4090 | 2.9 min | 3961 | 95 | 0.94 | OK |  |  |
| 189 | 34 min |  | 2026-12-13 12:04, without VAD, runpod-4090 | 2.3 min | 3072 | 91 | 0.94 | OK |  |  |
| 190 | 28 min |  | 2026-12-13 12:07, without VAD, runpod-4090 | 1.8 min | 2498 | 90 | 0.93 | OK |  |  |
| 191 | 25 min |  | 2026-12-13 12:06, without VAD, runpod-4090 | 1.9 min | 2270 | 92 | 0.94 | OK |  |  |
| 192 | 25 min |  | 2026-12-13 12:09, without VAD, runpod-4090 | 1.8 min | 2254 | 90 | 0.93 | OK |  |  |
| 193 | 37 min |  | 2026-12-13 12:08, without VAD, runpod-4090 | 2.4 min | 3356 | 92 | 0.94 | OK |  |  |
| 194 | 40 min |  | 2026-12-13 12:12, without VAD, runpod-4090 | 2.8 min | 3671 | 92 | 0.94 | OK |  |  |
| 195 | 40 min |  | 2026-12-13 12:11, without VAD, runpod-4090 | 2.7 min | 3666 | 93 | 0.94 | OK |  |  |
| 196 | 40 min |  | 2026-12-13 12:15, without VAD, runpod-4090 | 3.0 min | 3635 | 91 | 0.93 | OK |  |  |
| 197 | 24 min |  | 2026-12-13 12:13, without VAD, runpod-4090 | 1.5 min | 2108 | 87 | 0.93 | OK |  |  |
| 198 | 29 min |  | 2026-12-13 12:16, without VAD, runpod-4090 | 1.5 min | 2534 | 88 | 0.94 | OK |  |  |
| 199 | 32 min |  | 2026-12-13 12:15, without VAD, runpod-4090 | 2.4 min | 3026 | 95 | 0.94 | OK |  |  |
| 200 | 32 min |  | 2026-12-13 08:08, without VAD, runpod-3090 | 2.6 min | 3010 | 94 | 0.93 | OK |  |  |
| 201 | 24 min |  | 2026-12-13 08:07, without VAD, runpod-3090 | 1.9 min | 2220 | 93 | 0.93 | OK |  |  |
| 202 | 20 min |  | 2026-12-13 08:09, without VAD, runpod-3090 | 1.6 min | 1763 | 88 | 0.93 | OK |  |  |
| 203 | 27 min |  | 2026-12-13 08:09, without VAD, runpod-3090 | 2.2 min | 2550 | 94 | 0.94 | OK |  |  |
| 204 | 34 min |  | 2026-12-13 08:12, without VAD, runpod-3090 | 2.7 min | 3243 | 96 | 0.94 | OK |  |  |
| 205 | 39 min |  | 2026-12-13 08:12, without VAD, runpod-3090 | 3.1 min | 3686 | 95 | 0.94 | OK |  |  |
| 206 | 27 min |  | 2026-12-13 08:14, without VAD, runpod-3090 | 2.1 min | 2467 | 92 | 0.94 | OK |  |  |
| 207 | 22 min |  | 2026-12-13 08:14, without VAD, runpod-3090 | 1.8 min | 1964 | 87 | 0.93 | OK |  |  |
| 208 | 30 min |  | 2026-12-13 08:17, without VAD, runpod-3090 | 2.4 min | 2740 | 92 | 0.93 | OK |  |  |
| 209 | 43 min |  | 2026-12-13 08:18, without VAD, runpod-3090 | 3.6 min | 4259 | 99 | 0.94 | OK |  |  |
| 210 | 30 min |  | 2026-12-13 08:19, without VAD, runpod-3090 | 2.4 min | 2911 | 96 | 0.94 | OK |  |  |
| 211 | 29 min |  | 2026-12-13 08:20, without VAD, runpod-3090 | 2.3 min | 2735 | 94 | 0.94 | OK |  |  |
| 212 | 29 min |  | 2026-12-13 08:21, without VAD, runpod-3090 | 2.4 min | 2790 | 97 | 0.94 | OK |  |  |
| 213 | 29 min |  | 2026-12-13 08:22, without VAD, runpod-3090 | 2.2 min | 2713 | 95 | 0.93 | OK |  |  |
| 214 | 37 min |  | 2026-12-13 08:25, without VAD, runpod-3090 | 3.1 min | 3567 | 96 | 0.93 | OK |  |  |
| 215 | 29 min |  | 2026-12-13 08:25, without VAD, runpod-3090 | 2.4 min | 2832 | 97 | 0.93 | OK |  |  |
| 216 | 17 min |  | 2026-12-13 08:26, without VAD, runpod-3090 | 1.3 min | 1515 | 89 | 0.92 | OK |  |  |
| 217 | 37 min |  | 2026-12-13 08:28, without VAD, runpod-3090 | 3.1 min | 3762 | 102 | 0.95 | OK |  |  |
| 218 | 33 min |  | 2026-12-13 08:28, without VAD, runpod-3090 | 2.6 min | 3065 | 93 | 0.94 | OK |  |  |
| 219 | 33 min |  | 2026-12-13 08:31, without VAD, runpod-3090 | 2.7 min | 3219 | 96 | 0.94 | OK |  |  |
| 220 | 36 min |  | 2026-12-13 08:31, without VAD, runpod-3090 | 3.1 min | 3577 | 99 | 0.94 | OK |  |  |
| 221 | 37 min |  | 2026-12-13 08:34, without VAD, runpod-3090 | 3.0 min | 3454 | 93 | 0.93 | OK |  |  |
| 222 | 32 min |  | 2026-12-13 08:34, without VAD, runpod-3090 | 2.6 min | 3060 | 94 | 0.93 | OK |  |  |
| 223 | 30 min |  | 2026-12-13 08:36, without VAD, runpod-3090 | 2.3 min | 2693 | 91 | 0.94 | OK |  |  |
| 224 | 28 min |  | 2026-12-13 08:36, without VAD, runpod-3090 | 2.3 min | 2485 | 90 | 0.93 | OK |  |  |
| 225 | 23 min |  | 2026-12-13 08:38, without VAD, runpod-3090 | 1.8 min | 2024 | 87 | 0.93 | OK |  |  |
| 226 | 45 min |  | 2026-12-13 08:40, without VAD, runpod-3090 | 3.6 min | 4132 | 93 | 0.94 | OK |  |  |
| 227 | 32 min |  | 2026-12-13 08:40, without VAD, runpod-3090 | 2.4 min | 2798 | 87 | 0.93 | OK |  |  |
| 228 | 34 min |  | 2026-12-13 08:43, without VAD, runpod-3090 | 2.8 min | 3139 | 91 | 0.93 | OK |  |  |
| 229 | 46 min |  | 2026-12-13 08:43, without VAD, runpod-3090 | 3.1 min | 3698 | 80 | 0.94 | OK |  |  |
| 230 | 28 min |  | 2026-12-13 08:45, without VAD, runpod-3090 | 2.2 min | 2454 | 88 | 0.94 | OK |  |  |
| 231 | 23 min |  | 2026-12-13 08:45, without VAD, runpod-3090 | 1.6 min | 1853 | 81 | 0.93 | OK |  |  |
| 232 | 18 min |  | 2026-12-13 08:46, without VAD, runpod-3090 | 1.4 min | 1638 | 89 | 0.93 | OK |  |  |
| 233 | 20 min |  | 2026-12-13 08:46, without VAD, runpod-3090 | 1.5 min | 1754 | 86 | 0.93 | OK |  |  |
| 234 | 40 min |  | 2026-12-13 08:49, without VAD, runpod-3090 | 3.0 min | 3609 | 90 | 0.94 | OK |  |  |
| 235 | 37 min |  | 2026-12-13 08:50, without VAD, runpod-3090 | 3.1 min | 3399 | 92 | 0.94 | OK |  |  |
| 236 | 33 min |  | 2026-12-13 08:52, without VAD, runpod-3090 | 2.6 min | 3229 | 97 | 0.94 | OK |  |  |
| 237 | 13 min |  | 2026-12-13 08:51, without VAD, runpod-3090 | 1.0 min | 1028 | 78 | 0.94 | OK |  |  |
| 238 | 41 min |  | 2026-12-13 08:55, without VAD, runpod-3090 | 3.1 min | 3567 | 88 | 0.94 | OK |  |  |
| 239 | 35 min |  | 2026-12-13 08:53, without VAD, runpod-3090 | 2.8 min | 3232 | 91 | 0.94 | OK |  |  |
| 240 | 18 min |  | 2026-12-13 08:56, without VAD, runpod-3090 | 1.5 min | 1758 | 95 | 0.93 | OK |  |  |
| 241 | 25 min |  | 2026-12-13 08:55, without VAD, runpod-3090 | 2.0 min | 2297 | 92 | 0.94 | OK |  |  |
| 242 | 24 min |  | 2026-12-13 08:58, without VAD, runpod-3090 | 2.0 min | 2138 | 89 | 0.93 | OK |  |  |
| 243 | 44 min |  | 2026-12-13 08:59, without VAD, runpod-3090 | 3.3 min | 3970 | 90 | 0.94 | OK |  |  |
| 244 | 20 min |  | 2026-12-13 09:00, without VAD, runpod-3090 | 1.4 min | 1656 | 83 | 0.94 | OK |  |  |
| 245 | 32 min |  | 2026-12-13 09:01, without VAD, runpod-3090 | 2.5 min | 2828 | 87 | 0.94 | OK |  |  |
| 246 | 12 min |  | 2026-12-13 09:01, without VAD, runpod-3090 | 0.9 min | 894 | 72 | 0.94 | OK |  |  |
| 247 | 39 min |  | 2026-12-13 09:04, without VAD, runpod-3090 | 3.0 min | 3255 | 84 | 0.94 | OK |  |  |
| 248 | 30 min |  | 2026-12-13 09:03, without VAD, runpod-3090 | 2.2 min | 2698 | 91 | 0.95 | OK |  |  |
| 249 | 31 min |  | 2026-12-13 09:07, without VAD, runpod-3090 | 2.3 min | 2660 | 87 | 0.95 | OK |  |  |
| 250 | 43 min |  | 2026-12-13 09:06, without VAD, runpod-3090 | 3.4 min | 3937 | 91 | 0.95 | OK |  |  |
| 251 | 28 min |  | 2026-12-13 09:09, without VAD, runpod-3090 | 2.3 min | 2531 | 91 | 0.94 | OK |  |  |
| 252 | 53 min |  | 2026-12-13 09:11, without VAD, runpod-3090 | 4.4 min | 4964 | 93 | 0.94 | OK |  |  |
| 253 | 25 min |  | 2026-12-13 09:11, without VAD, runpod-3090 | 2.1 min | 2299 | 92 | 0.94 | OK |  |  |
| 254 | 19 min |  | 2026-12-13 09:12, without VAD, runpod-3090 | 1.5 min | 1625 | 84 | 0.92 | OK |  |  |
| 255 | 24 min |  | 2026-12-13 09:13, without VAD, runpod-3090 | 1.9 min | 2302 | 96 | 0.94 | OK |  |  |
| 256 | 31 min |  | 2026-12-13 09:15, without VAD, runpod-3090 | 2.4 min | 2646 | 86 | 0.94 | OK |  |  |
| 257 | 31 min |  | 2026-12-13 09:15, without VAD, runpod-3090 | 2.5 min | 2780 | 88 | 0.94 | OK |  |  |
| 258 | 39 min |  | 2026-12-13 09:18, without VAD, runpod-3090 | 3.2 min | 3723 | 95 | 0.95 | OK |  |  |
| 259 | 36 min |  | 2026-12-13 09:18, without VAD, runpod-3090 | 2.9 min | 3479 | 96 | 0.95 | OK |  |  |
| 260 | 32 min |  | 2026-12-13 09:20, without VAD, runpod-3090 | 2.5 min | 2866 | 88 | 0.94 | OK |  |  |
| 261 | 36 min |  | 2026-12-13 09:21, without VAD, runpod-3090 | 2.9 min | 3440 | 95 | 0.95 | OK |  |  |
| 262 | 34 min |  | 2026-12-13 09:23, without VAD, runpod-3090 | 2.6 min | 3164 | 92 | 0.93 | OK |  |  |
| 263 | 33 min |  | 2026-12-13 09:24, without VAD, runpod-3090 | 2.6 min | 3002 | 90 | 0.94 | OK |  |  |
| 264 | 27 min |  | 2026-12-13 09:25, without VAD, runpod-3090 | 2.0 min | 2388 | 88 | 0.94 | OK |  |  |
| 265 | 30 min |  | 2026-12-13 09:26, without VAD, runpod-3090 | 2.3 min | 2638 | 88 | 0.94 | OK |  |  |
| 266 | 61 min |  | 2026-12-13 09:30, without VAD, runpod-3090 | 4.7 min | 5344 | 88 | 0.94 | OK |  |  |
| 267 | 21 min |  | 2026-12-13 09:28, without VAD, runpod-3090 | 1.7 min | 1837 | 88 | 0.94 | OK |  |  |
| 268 | 22 min |  | 2026-12-13 09:31, without VAD, runpod-3090 | 1.8 min | 1838 | 83 | 0.94 | OK |  |  |
| 269 | 20 min |  | 2026-12-13 09:29, without VAD, runpod-3090 | 1.6 min | 1557 | 79 | 0.93 | OK |  |  |
| 270 | 81 min |  | 2026-12-13 09:38, without VAD, runpod-3090 | 6.5 min | 7927 | 98 | 0.95 | OK |  |  |
| 271 | 36 min |  | 2026-12-13 09:32, without VAD, runpod-3090 | 2.8 min | 3330 | 92 | 0.94 | OK |  |  |
| 272 | 36 min |  | 2026-12-13 09:41, without VAD, runpod-3090 | 3.0 min | 3158 | 88 | 0.95 | OK |  |  |
| 273 | 47 min |  | 2026-12-13 09:36, without VAD, runpod-3090 | 3.7 min | 3976 | 84 | 0.94 | OK |  |  |
| 274 | 55 min |  | 2026-12-13 09:45, without VAD, runpod-3090 | 4.3 min | 5023 | 91 | 0.94 | OK |  |  |
| 275 | 39 min |  | 2026-12-13 09:39, without VAD, runpod-3090 | 2.9 min | 3363 | 87 | 0.95 | OK |  |  |
| 276 | 24 min |  | 2026-12-13 09:47, without VAD, runpod-3090 | 1.7 min | 2086 | 87 | 0.94 | OK |  |  |
| 277 | 36 min |  | 2026-12-13 09:41, without VAD, runpod-3090 | 2.6 min | 3305 | 92 | 0.94 | OK |  |  |
| 278 | 39 min |  | 2026-12-13 09:50, without VAD, runpod-3090 | 3.0 min | 3499 | 89 | 0.95 | OK |  |  |
| 279 | 26 min |  | 2026-12-13 09:43, without VAD, runpod-3090 | 2.0 min | 2337 | 89 | 0.95 | OK |  |  |
| 280 | 67 min |  | 2026-12-13 09:55, without VAD, runpod-3090 | 5.5 min | 6204 | 93 | 0.94 | OK |  |  |
| 281 | 35 min |  | 2026-12-13 09:46, without VAD, runpod-3090 | 2.7 min | 3157 | 90 | 0.94 | OK |  |  |
| 282 | 33 min |  | 2026-12-13 09:58, without VAD, runpod-3090 | 2.5 min | 2791 | 86 | 0.94 | OK |  |  |
| 283 | 38 min |  | 2026-12-13 09:49, without VAD, runpod-3090 | 3.2 min | 3181 | 83 | 0.94 | OK |  |  |
| 284 | 62 min |  | 2026-12-13 10:03, without VAD, runpod-3090 | 5.0 min | 5860 | 95 | 0.94 | OK |  |  |
| 285 | 57 min |  | 2026-12-13 09:54, without VAD, runpod-3090 | 4.4 min | 5262 | 92 | 0.94 | OK |  |  |
| 286 | 58 min |  | 2026-12-13 10:08, without VAD, runpod-3090 | 4.6 min | 5309 | 91 | 0.94 | OK |  |  |
| 287 | 56 min |  | 2026-12-13 09:58, without VAD, runpod-3090 | 4.3 min | 4951 | 88 | 0.94 | OK |  |  |
| 288 | 61 min |  | 2026-12-13 10:13, without VAD, runpod-3090 | 5.3 min | 6065 | 99 | 0.95 | OK |  |  |
| 289 | 46 min |  | 2026-12-13 10:02, without VAD, runpod-3090 | 3.6 min | 4070 | 89 | 0.95 | OK |  |  |
| 290 | 20 min |  | 2026-12-13 10:14, without VAD, runpod-3090 | 1.5 min | 1684 | 82 | 0.94 | OK |  |  |
| 291 | 50 min |  | 2026-12-13 10:06, without VAD, runpod-3090 | 4.2 min | 4922 | 98 | 0.95 | OK |  |  |
| 292 | 24 min |  | 2026-12-13 10:16, without VAD, runpod-3090 | 2.0 min | 2362 | 99 | 0.94 | OK |  |  |
| 293 | 78 min |  | 2026-12-13 10:13, without VAD, runpod-3090 | 7.1 min | 8279 | 106 | 0.95 | OK |  |  |
| 294 | 39 min |  | 2026-12-13 10:20, without VAD, runpod-3090 | 3.5 min | 3803 | 96 | 0.95 | OK |  |  |
| 295 | 39 min |  | 2026-12-13 10:17, without VAD, runpod-3090 | 3.7 min | 3852 | 99 | 0.95 | OK |  |  |
| 296 | 59 min |  | 2026-12-13 10:25, without VAD, runpod-3090 | 5.2 min | 5938 | 100 | 0.96 | OK |  |  |
| 297 | 36 min |  | 2026-12-13 10:20, without VAD, runpod-3090 | 3.2 min | 3365 | 93 | 0.95 | OK |  |  |
| 298 | 21 min |  | 2026-12-13 10:26, without VAD, runpod-3090 | 1.3 min | 1760 | 84 | 0.95 | OK |  |  |
| 299 | 71 min |  | 2026-12-13 10:26, without VAD, runpod-3090 | 6.1 min | 6806 | 96 | 0.96 | OK |  |  |
| 300 | 39 min |  | 2026-12-13 08:36, without VAD, runpod-4090 | 2.6 min | 3529 | 91 | 0.95 | OK |  |  |
| 301 | 50 min |  | 2026-12-13 08:37, without VAD, runpod-4090 | 3.9 min | 5297 | 105 | 0.96 | OK |  |  |
| 302 | 62 min |  | 2026-12-13 08:40, without VAD, runpod-4090 | 4.6 min | 6229 | 100 | 0.95 | OK |  |  |
| 303 | 48 min |  | 2026-12-13 08:40, without VAD, runpod-4090 | 3.4 min | 4716 | 98 | 0.95 | OK |  |  |
| 304 | 36 min |  | 2026-12-13 08:43, without VAD, runpod-4090 | 2.5 min | 3347 | 93 | 0.95 | OK |  |  |
| 305 | 69 min |  | 2026-12-13 08:45, without VAD, runpod-4090 | 4.9 min | 7170 | 103 | 0.91 | OK |  |  |
| 306 | 59 min |  | 2026-12-13 08:47, without VAD, runpod-4090 | 4.3 min | 5771 | 98 | 0.95 | OK |  |  |
| 307 | 84 min |  | 2026-12-13 08:52, without VAD, runpod-4090 | 6.2 min | 8239 | 98 | 0.94 | OK |  |  |
| 308 | 57 min |  | 2026-12-13 08:51, without VAD, runpod-4090 | 4.2 min | 5724 | 100 | 0.94 | OK |  |  |
| 309 | 30 min |  | 2026-12-13 08:54, without VAD, runpod-4090 | 2.3 min | 3035 | 100 | 0.94 | OK |  |  |
| 310 | 73 min |  | 2026-12-13 08:57, without VAD, runpod-4090 | 5.2 min | 7319 | 101 | 0.95 | OK |  |  |
| 311 | 51 min |  | 2026-12-13 08:58, without VAD, runpod-4090 | 3.6 min | 4719 | 92 | 0.94 | OK |  |  |
| 312 | 49 min |  | 2026-12-13 09:00, without VAD, runpod-4090 | 3.6 min | 4547 | 92 | 0.94 | OK |  |  |
| 313 | 63 min |  | 2026-12-13 09:02, without VAD, runpod-4090 | 4.5 min | 6376 | 101 | 0.95 | OK |  |  |
| 314 | 53 min |  | 2026-12-13 09:04, without VAD, runpod-4090 | 3.7 min | 4952 | 93 | 0.95 | OK |  |  |
| 315 | 37 min |  | 2026-12-13 09:05, without VAD, runpod-4090 | 2.6 min | 3515 | 96 | 0.94 | OK |  |  |
| 316 | 25 min |  | 2026-12-13 09:06, without VAD, runpod-4090 | 1.8 min | 2386 | 95 | 0.93 | OK |  |  |
| 317 | 58 min |  | 2026-12-13 09:09, without VAD, runpod-4090 | 3.9 min | 5299 | 91 | 0.94 | OK |  |  |
| 318 | 77 min |  | 2026-12-13 09:11, without VAD, runpod-4090 | 5.2 min | 7152 | 93 | 0.95 | OK |  |  |
| 319 | 64 min |  | 2026-12-13 09:13, without VAD, runpod-4090 | 4.6 min | 6667 | 104 | 0.95 | OK |  |  |
| 320 | 66 min |  | 2026-12-13 09:15, without VAD, runpod-4090 | 4.5 min | 6630 | 101 | 0.95 | OK |  |  |
| 321 | 37 min |  | 2026-12-13 09:16, without VAD, runpod-4090 | 2.5 min | 3666 | 98 | 0.95 | OK |  |  |
| 322 | 54 min |  | 2026-12-13 09:19, without VAD, runpod-4090 | 3.6 min | 5333 | 98 | 0.95 | OK |  |  |
| 323 | 56 min |  | 2026-12-13 09:20, without VAD, runpod-4090 | 3.8 min | 5261 | 93 | 0.95 | OK |  |  |
| 324 | 64 min |  | 2026-12-13 09:23, without VAD, runpod-4090 | 4.4 min | 6405 | 100 | 0.95 | OK |  |  |
| 325 | 63 min |  | 2026-12-13 09:24, without VAD, runpod-4090 | 4.4 min | 6356 | 100 | 0.95 | OK |  |  |
| 326 | 85 min |  | 2026-12-13 09:29, without VAD, runpod-4090 | 5.8 min | 8332 | 98 | 0.95 | OK |  |  |
| 327 | 83 min |  | 2026-12-13 09:30, without VAD, runpod-4090 | 5.7 min | 7965 | 96 | 0.95 | OK |  |  |
| 328 | 22 min |  | 2026-12-13 09:31, without VAD, runpod-4090 | 1.4 min | 2031 | 91 | 0.95 | OK |  |  |
| 329 | 61 min |  | 2026-12-13 09:34, without VAD, runpod-4090 | 3.9 min | 5640 | 92 | 0.95 | OK |  |  |
| 330 | 47 min |  | 2026-12-13 09:34, without VAD, runpod-4090 | 3.1 min | 4421 | 95 | 0.95 | OK |  |  |
| 331 | 71 min |  | 2026-12-13 09:38, without VAD, runpod-4090 | 4.7 min | 6528 | 93 | 0.95 | OK |  |  |
| 332 | 24 min |  | 2026-12-13 09:35, without VAD, runpod-4090 | 1.5 min | 2068 | 85 | 0.94 | OK |  |  |
| 333 | 59 min |  | 2026-12-13 09:42, without VAD, runpod-4090 | 3.9 min | 5350 | 90 | 0.96 | OK |  |  |
| 334 | 44 min |  | 2026-12-13 09:38, without VAD, runpod-4090 | 3.0 min | 3988 | 90 | 0.95 | OK |  |  |
| 335 | 67 min |  | 2026-12-13 09:46, without VAD, runpod-4090 | 4.4 min | 6462 | 97 | 0.95 | OK |  |  |
| 336 | 39 min |  | 2026-12-13 09:41, without VAD, runpod-4090 | 2.5 min | 3411 | 88 | 0.95 | OK |  |  |
| 337 | 76 min |  | 2026-12-13 09:52, without VAD, runpod-4090 | 5.2 min | 7456 | 99 | 0.95 | OK |  |  |
| 338 | 33 min |  | 2026-12-13 09:43, without VAD, runpod-4090 | 2.0 min | 3028 | 93 | 0.94 | OK |  |  |
| 339 | 52 min |  | 2026-12-13 09:55, without VAD, runpod-4090 | 3.4 min | 4923 | 95 | 0.95 | OK |  |  |
| 340 | 59 min |  | 2026-12-13 09:47, without VAD, runpod-4090 | 3.9 min | 5309 | 90 | 0.95 | OK |  |  |
| 341 | 67 min |  | 2026-12-13 09:59, without VAD, runpod-4090 | 4.2 min | 6028 | 90 | 0.95 | OK |  |  |
| 342 | 56 min |  | 2026-12-13 09:50, without VAD, runpod-4090 | 3.6 min | 4972 | 89 | 0.95 | OK |  |  |
| 343 | 51 min |  | 2026-12-13 10:02, without VAD, runpod-4090 | 3.2 min | 4460 | 88 | 0.95 | OK |  |  |
| 344 | 54 min |  | 2026-12-13 09:54, without VAD, runpod-4090 | 3.3 min | 4754 | 89 | 0.95 | OK |  |  |
| 345 | 82 min |  | 2026-12-13 10:08, without VAD, runpod-4090 | 5.3 min | 7098 | 86 | 0.95 | OK |  |  |
| 346 | 86 min |  | 2026-12-13 09:59, without VAD, runpod-4090 | 5.5 min | 7765 | 90 | 0.94 | OK |  |  |
| 347 | 72 min |  | 2026-12-13 10:12, without VAD, runpod-4090 | 4.7 min | 6688 | 93 | 0.95 | OK |  |  |
| 348 | 65 min |  | 2026-12-13 10:03, without VAD, runpod-4090 | 4.0 min | 5801 | 90 | 0.95 | OK |  |  |
| 349 | 55 min |  | 2026-12-13 10:16, without VAD, runpod-4090 | 3.9 min | 5212 | 95 | 0.95 | OK |  |  |
| 350 | 53 min |  | 2026-12-13 10:07, without VAD, runpod-4090 | 3.7 min | 5120 | 97 | 0.95 | OK |  |  |
| 351 | 58 min |  | 2026-12-13 10:20, without VAD, runpod-4090 | 4.1 min | 5675 | 98 | 0.95 | OK |  |  |
| 352 | 50 min |  | 2026-12-13 10:10, without VAD, runpod-4090 | 3.2 min | 4600 | 93 | 0.96 | OK |  |  |
| 353 | 47 min |  | 2026-12-13 10:23, without VAD, runpod-4090 | 3.1 min | 4371 | 93 | 0.94 | OK |  |  |
| 354 | 34 min |  | 2026-12-13 10:12, without VAD, runpod-4090 | 2.2 min | 3258 | 95 | 0.95 | OK |  |  |
| 355 | 44 min |  | 2026-12-13 10:26, without VAD, runpod-4090 | 2.6 min | 4033 | 92 | 0.95 | OK |  |  |
| 356 | 51 min |  | 2026-12-13 10:16, without VAD, runpod-4090 | 3.5 min | 4621 | 91 | 0.96 | OK |  |  |
| 357 | 55 min |  | 2026-12-13 10:28, without VAD, runpod-4090 | 2.4 min | 4669 | 84 | 0.95 | OK |  |  |
| 358 | 36 min |  | 2026-12-13 10:18, without VAD, runpod-4090 | 2.2 min | 3162 | 87 | 0.95 | OK |  |  |
| 359 | 51 min |  | 2026-12-13 10:31, without VAD, runpod-4090 | 2.3 min | 4612 | 91 | 0.95 | OK |  |  |
| 360 | 42 min |  | 2026-12-13 10:21, without VAD, runpod-4090 | 2.8 min | 3973 | 94 | 0.95 | OK |  |  |
| 361 | 40 min |  | 2026-12-13 10:32, without VAD, runpod-4090 | 1.8 min | 3702 | 93 | 0.96 | OK |  |  |
| 362 | 49 min |  | 2026-12-13 10:24, without VAD, runpod-4090 | 3.3 min | 4463 | 91 | 0.95 | OK |  |  |
| 363 | 43 min |  | 2026-12-13 10:34, without VAD, runpod-4090 | 1.9 min | 3845 | 90 | 0.95 | OK |  |  |
| 364 | 20 min |  | 2026-12-13 10:25, without VAD, runpod-4090 | 1.3 min | 1749 | 89 | 0.96 | OK |  |  |
| 365 | 29 min |  | 2026-12-13 07:51, without VAD, runpod-4090 | 1.9 min | 2444 | 84 | 0.96 | OK |  |  |
| 366 | 47 min |  | 2026-12-13 07:52, without VAD, runpod-4090 | 3.0 min | 4243 | 89 | 0.96 | OK |  |  |
| 367 | 25 min |  | 2026-12-13 07:53, without VAD, runpod-4090 | 1.8 min | 2637 | 104 | 0.96 | OK |  |  |
| 368 | 35 min |  | 2026-12-13 07:55, without VAD, runpod-4090 | 2.5 min | 3936 | 113 | 0.96 | OK |  |  |
| 369 | 50 min |  | 2026-12-13 07:56, without VAD, runpod-4090 | 3.3 min | 5525 | 110 | 0.96 | OK |  |  |
<!-- TABLE END -->
