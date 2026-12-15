# Processing Log: Sharh al-Muqaddima al-Jazariyya (Shaykh Abdur Rashid Sufi)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Source: Whisper transcription by Cihan, a friend of Talip, published in github.com/cihanwpt57-dot/jazariyya-abdur-rashid-sufi. Talip asked on 2026-12-11 to take it into this repo as a normal Whisper transcription (folder `Whisper`), naming him in the info files.
- Settings, from his README and scripts (`werkzeuge/`): audio with yt-dlp (`-x --audio-format mp3 --audio-quality 5`), faster-whisper, model large-v3, compute type float16, on Modal, NVIDIA L4; `transcribe(language="ar", beam_size=5, word_timestamps=True, condition_on_previous_text=False, vad_filter=False)`, no initial prompt, no hotwords, default temperature fallback. These are this repo's own settings for Arabic lessons.
- His raw JSON per lesson (`rohdaten/`, words as w/s/e/p) was converted by `scripts/cihan_import/import_cihan_whisper.py` into this repo's raw format (words as text/start/end/probability, his avg_logprob per segment kept, field `source`) in Proton Drive `Transcripts\Whisper\Raw Data`; the transcripts in `Whisper/` were written from it with `transcribe.to_markdown`, the writer of this repo's own runs. His own text files (`vortraege/`, `lesen/`) were not used.
- `runs.jsonl`: machine with "(Cihan)", date = first commit of his repo, run time not known. No recordings are kept here, so the table below has no rows; the video ids are in `youtube_ids`.

## Timeline

- early December 2026: transcribed by Cihan.
- 2026-12-11: imported here (10 lessons), file names = lesson numbers from the YouTube titles, topics set by Claude from term counts (see Problems and Findings); checked with validate.py's checks against the raw data.

## Problems and Findings

- Lesson 3: 8 non-Arabic words from 19.0 min.
- The YouTube titles give only the lesson number. Topics were set by Claude from how often the chapter terms of al-Jazariyya occur in each transcript; they are rough and were not read through.
- Lesson 1 begins with Qur'an recitation and a hadith before the lesson.

## Not checked

- Nothing listened to. Arabic terms, verses of the poem and recited examples are likely garbled in places.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **modal-l4 (Cihan)** (float16): 10 lessons, 2026-12-05 to 2026-12-05
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 10 transcripts in the text folder, 10 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
<!-- TABLE END -->
