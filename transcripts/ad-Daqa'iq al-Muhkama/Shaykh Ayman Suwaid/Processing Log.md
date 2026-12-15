# Processing Log: ad-Daqa'iq al-Muhkama fi Sharh al-Muqaddima (Shaykh Ayman Suwaid)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Source: Whisper transcription by Cihan, a friend of Talip, published in github.com/cihanwpt57-dot/daqaiq-al-muhkama-ayman-suwaid. Talip asked on 2026-12-11 to take it into this repo as a normal Whisper transcription (folder `Whisper`), naming him in the info files.
- Settings, from his README and scripts (`werkzeuge/`): audio with yt-dlp (`-x --audio-format mp3 --audio-quality 5`), faster-whisper, model large-v3, compute type float16, on Modal, NVIDIA L4 (up to 10 GPUs in parallel); `transcribe(language="ar", beam_size=5, word_timestamps=True, condition_on_previous_text=False, vad_filter=False)`, no initial prompt, no hotwords, default temperature fallback. These are this repo's own settings for Arabic lessons.
- His raw JSON per lesson (`rohdaten/`, words as w/s/e/p) was converted by `scripts/cihan_import/import_cihan_whisper.py` into this repo's raw format (words as text/start/end/probability, his avg_logprob per segment kept, field `source`) in Proton Drive `Transcripts\Whisper\Raw Data`; the transcripts in `Whisper/` were written from it with `transcribe.to_markdown`, the writer of this repo's own runs. His own text files (`vortraege/`, `lesen/`) were not used.
- `runs.jsonl`: machine with "(Cihan)", date = first commit of his repo, run time not known. The recordings were downloaded here afterwards (see Timeline); the video ids are in `youtube_ids`.

## Timeline

- December 2026 (his repo was private until 2026-12-11): transcribed by Cihan.
- 2026-12-11: imported here (14 lessons), file names = lesson numbers from the YouTube titles, topics set by Claude from term counts (see Problems and Findings); checked with validate.py's checks against the raw data.
- 2026-12-11: recordings downloaded (yt-dlp mp3) under the transcripts' names into Proton Drive and shrunk to 64 kbps mono (`scripts/shrink_mp3.py`, 2.7 -> 2.0 GB for both Suwaid series); validate.py: every recording's length matches the raw data.

## Problems and Findings

- Lesson 1: a word repeated 7 times at 30.6 min; lesson 10: a word repeated 7 times at 65.9 min. Probably recited or practised examples, not checked.
- All YouTube titles are alike apart from the session number. Topics were set by Claude from how often the chapter terms of al-Jazariyya occur in each transcript; they are rough and were not read through.

## Not checked

- Nothing listened to. Arabic terms, verses of the poem and recited examples are likely garbled in places.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **modal-l4 (Cihan)** (float16): 14 lessons, 2026-12-11 to 2026-12-11
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 14 transcripts in the text folder, 14 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 80 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 7767 | 97 | 0.96 | FLAGGED: 1-word loop 7x at 30.6 min |  |  |
| 2 | 71 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 7306 | 103 | 0.95 | OK |  |  |
| 3 | 68 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 6786 | 99 | 0.97 | OK |  |  |
| 4 | 81 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 7407 | 91 | 0.96 | OK |  |  |
| 5 | 71 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 6198 | 87 | 0.95 | OK |  |  |
| 6 | 69 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 6486 | 93 | 0.91 | OK |  |  |
| 7 | 72 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 7215 | 101 | 0.96 | OK |  |  |
| 8 | 75 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 6802 | 91 | 0.93 | OK |  |  |
| 9 | 77 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 7120 | 93 | 0.94 | OK |  |  |
| 10 | 88 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 7919 | 90 | 0.91 | FLAGGED: 1-word loop 7x at 65.9 min |  |  |
| 11 | 87 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 7723 | 88 | 0.95 | OK |  |  |
| 12 | 89 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 9080 | 102 | 0.93 | OK |  |  |
| 13 | 84 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 8937 | 106 | 0.94 | OK |  |  |
| 14 | 55 min |  | 2026-12-11, without VAD, modal-l4 (Cihan) | not recorded | 5610 | 101 | 0.94 | OK |  |  |
<!-- TABLE END -->
