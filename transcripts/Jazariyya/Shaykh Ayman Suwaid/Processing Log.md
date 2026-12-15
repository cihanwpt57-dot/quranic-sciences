# Processing Log: Sharh al-Muqaddima al-Jazariyya (Shaykh Ayman Suwaid)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Source: Whisper transcription by Cihan, a friend of Talip, published in github.com/cihanwpt57-dot/jazariyya-ayman-suwaid. Talip asked on 2026-12-11 to take it into this repo as a normal Whisper transcription (folder `Whisper`), naming him in the info files.
- Settings, from his README and scripts (`werkzeuge/`): audio with yt-dlp (`-x --audio-format mp3 --audio-quality 5`), faster-whisper, model large-v3, compute type float16, on Modal, NVIDIA L4 (up to 10 GPUs in parallel); `transcribe(language="ar", beam_size=5, word_timestamps=True, condition_on_previous_text=False, vad_filter=False)`, no initial prompt, no hotwords, default temperature fallback. These are this repo's own settings for Arabic lessons.
- His raw JSON per lesson (`rohdaten/`, words as w/s/e/p) was converted by `scripts/cihan_import/import_cihan_whisper.py` into this repo's raw format (words as text/start/end/probability, his avg_logprob per segment kept, field `source`) in Proton Drive `Transcripts\Whisper\Raw Data`; the transcripts in `Whisper/` were written from it with `transcribe.to_markdown`, the writer of this repo's own runs. His own text files (`vortraege/`, `lesen/`) were not used.
- `runs.jsonl`: machine with "(Cihan)", date = first commit of his repo, run time not known. The recordings were downloaded here afterwards (see Timeline); the video ids are in `youtube_ids`.

## Timeline

- 29 November 2026: transcribed by Cihan.
- 2026-12-11: imported here (81 lessons), file names from the shortened YouTube titles, topics translated from the titles by Claude; checked with validate.py's checks against the raw data.
- 2026-12-11: recordings downloaded (yt-dlp mp3) under the transcripts' names into Proton Drive and shrunk to 64 kbps mono (`scripts/shrink_mp3.py`, 2.7 -> 2.0 GB for both Suwaid series); validate.py: every recording's length matches the raw data.

## Problems and Findings

- Lesson 16 (qalqala): a segment repeated 6 times; probably the teacher's own repeated practice examples, not checked.
- Lesson 54: 9 non-Arabic words from 9.8 min (Whisper writing Latin letters in a few places).

## Not checked

- Nothing listened to. Arabic terms, verses of the poem and recited examples are likely garbled in places.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **modal-l4 (Cihan)** (float16): 81 lessons, 2026-12-01 to 2026-12-01
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 81 transcripts in the text folder, 81 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 47 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4672 | 99 | 0.98 | OK |  |  |
| 2 | 19 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2121 | 113 | 0.98 | OK |  |  |
| 3 | 27 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2951 | 109 | 0.99 | OK |  |  |
| 4 | 47 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 5198 | 110 | 0.98 | OK |  |  |
| 5 | 40 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4365 | 110 | 0.98 | OK |  |  |
| 6 | 18 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 1711 | 95 | 0.98 | OK |  |  |
| 7 | 32 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3281 | 102 | 0.98 | OK |  |  |
| 8 | 27 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2594 | 96 | 0.98 | OK |  |  |
| 9 | 25 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2622 | 103 | 0.98 | OK |  |  |
| 10 | 33 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3364 | 101 | 0.97 | OK |  |  |
| 11 | 25 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2476 | 97 | 0.98 | OK |  |  |
| 12 | 29 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2814 | 98 | 0.98 | OK |  |  |
| 13 | 31 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2869 | 93 | 0.98 | OK |  |  |
| 14 | 26 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2466 | 93 | 0.98 | OK |  |  |
| 15 | 33 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3291 | 99 | 0.98 | OK |  |  |
| 16 | 35 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3642 | 103 | 0.97 | FLAGGED: segment repeated 6x |  |  |
| 17 | 36 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3527 | 98 | 0.98 | OK |  |  |
| 18 | 41 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4138 | 101 | 0.97 | OK |  |  |
| 19 | 37 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3931 | 107 | 0.98 | OK |  |  |
| 20 | 37 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4293 | 116 | 0.98 | OK |  |  |
| 21 | 41 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4613 | 112 | 0.99 | OK |  |  |
| 22 | 45 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4593 | 102 | 0.98 | OK |  |  |
| 23 | 49 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 5184 | 105 | 0.98 | OK |  |  |
| 24 | 48 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4766 | 98 | 0.98 | OK |  |  |
| 25 | 63 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 6191 | 99 | 0.98 | OK |  |  |
| 26 | 60 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 6017 | 101 | 0.98 | OK |  |  |
| 27 | 49 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4408 | 90 | 0.98 | OK |  |  |
| 28 | 57 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 5140 | 90 | 0.98 | OK |  |  |
| 29 | 61 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 5686 | 93 | 0.98 | OK |  |  |
| 30 | 57 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 5622 | 98 | 0.98 | OK |  |  |
| 31 | 48 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4419 | 92 | 0.97 | OK |  |  |
| 32 | 50 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4503 | 90 | 0.97 | OK |  |  |
| 33 | 46 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4214 | 92 | 0.97 | OK |  |  |
| 34 | 43 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4432 | 102 | 0.97 | OK |  |  |
| 35 | 41 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4148 | 102 | 0.97 | OK |  |  |
| 36 | 40 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4055 | 102 | 0.98 | OK |  |  |
| 37 | 38 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3788 | 99 | 0.98 | OK |  |  |
| 38 | 43 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4057 | 94 | 0.98 | OK |  |  |
| 39 | 41 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4214 | 103 | 0.98 | OK |  |  |
| 40 | 50 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4721 | 94 | 0.98 | OK |  |  |
| 41 | 50 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 5009 | 100 | 0.97 | OK |  |  |
| 42 | 47 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4466 | 94 | 0.97 | OK |  |  |
| 43 | 53 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 5448 | 104 | 0.97 | OK |  |  |
| 44 | 44 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4508 | 103 | 0.97 | OK |  |  |
| 45 | 40 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3920 | 98 | 0.98 | OK |  |  |
| 46 | 33 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3192 | 97 | 0.97 | OK |  |  |
| 47 | 39 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3789 | 98 | 0.97 | OK |  |  |
| 48 | 41 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4081 | 99 | 0.98 | OK |  |  |
| 49 | 47 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4638 | 99 | 0.97 | OK |  |  |
| 50 | 29 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3008 | 105 | 0.98 | OK |  |  |
| 51 | 25 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2374 | 95 | 0.97 | OK |  |  |
| 52 | 23 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2312 | 100 | 0.97 | OK |  |  |
| 53 | 30 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3044 | 101 | 0.97 | OK |  |  |
| 54 | 39 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3676 | 94 | 0.97 | FLAGGED: 9 non-Arabic words, first at 9.8 min |  |  |
| 55 | 47 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4670 | 98 | 0.97 | OK |  |  |
| 56 | 48 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4671 | 97 | 0.97 | OK |  |  |
| 57 | 21 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 1800 | 86 | 0.97 | OK |  |  |
| 58 | 48 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4757 | 100 | 0.98 | OK |  |  |
| 59 | 31 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3229 | 105 | 0.98 | OK |  |  |
| 60 | 37 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3936 | 107 | 0.98 | OK |  |  |
| 61 | 27 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2971 | 112 | 0.98 | OK |  |  |
| 62 | 40 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3950 | 99 | 0.98 | OK |  |  |
| 63 | 32 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3200 | 99 | 0.98 | OK |  |  |
| 64 | 19 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 1838 | 99 | 0.98 | OK |  |  |
| 65 | 30 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3108 | 105 | 0.98 | OK |  |  |
| 66 | 21 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 1998 | 95 | 0.97 | OK |  |  |
| 67 | 36 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3903 | 109 | 0.98 | OK |  |  |
| 68 | 23 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2382 | 102 | 0.97 | OK |  |  |
| 69 | 21 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2190 | 107 | 0.98 | OK |  |  |
| 70 | 26 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2860 | 109 | 0.98 | OK |  |  |
| 71 | 31 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3433 | 110 | 0.97 | OK |  |  |
| 72 | 32 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3020 | 95 | 0.97 | OK |  |  |
| 73 | 36 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3579 | 99 | 0.98 | OK |  |  |
| 74 | 39 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3953 | 100 | 0.97 | OK |  |  |
| 75 | 41 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4224 | 103 | 0.97 | OK |  |  |
| 76 | 43 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 4103 | 96 | 0.98 | OK |  |  |
| 77 | 37 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 3686 | 101 | 0.98 | OK |  |  |
| 78 | 10 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 781 | 75 | 0.97 | OK |  |  |
| 79 | 28 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2784 | 99 | 0.98 | OK |  |  |
| 80 | 14 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 1053 | 75 | 0.97 | OK |  |  |
| 81 | 27 min |  | 2026-12-01, without VAD, modal-l4 (Cihan) | not recorded | 2828 | 107 | 0.98 | OK |  |  |
<!-- TABLE END -->
