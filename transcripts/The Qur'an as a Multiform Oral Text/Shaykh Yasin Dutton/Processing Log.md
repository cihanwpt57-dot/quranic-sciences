# Processing Log: The Qur'an as a Multiform Oral Text and the Utility of Early Manuscripts (lecture)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Recording: YouTube video KLi3F7jTAtA (channel The Maydan AVACGIS GMU, uploaded 2018-08-03, 5:03:32), audio with yt-dlp (`-x --audio-format mp3 --audio-quality 5`), chosen by Talip on 2026-12-11. Two other channels have re-uploads (TUxyo84VAOQ, sWWLoSzR-sA); not used.
- The audio has sound over the whole length: `silencedetect` at -45 dB / 20 s found no silence, mean volume of 1-minute samples every 30 min between -22 and -30 dB. What is talk, questions or breaks was not checked.
- faster-whisper 1.2.1, large-v3, local GTX 1070 Ti (`int8_float32`), language `auto`, beam 5, word timestamps, no VAD, `condition_on_previous_text` off, no hotwords.
- Language repair: `repair_language.py` (extended on 2026-12-11 for Welsh, see Problems), then `review_language.py --apply`, then `consolidate_whisper.py`. The first run's raw data stays in Proton Drive `Transcripts\Whisper (original)\Raw Data`; every replaced passage is in `Whisper\Raw Data\<stem>.repair.json` there.

## Timeline

- 2026-12-11 18:18: audio downloaded (169 MB mp3).
- 2026-12-11 18:22-20:25: first Whisper run, 303.5 min of audio in 123.5 min, 43,389 words.
- 2026-12-11: `repair_language.py` first crashed with a numpy MemoryError (it transcribed the whole 5 h file for every passage, 5.45 GiB of features); fixed to transcribe only the cut-out passage.
- 2026-12-11: three repair rounds (each started again from the first run, the earlier results moved aside): 1st 218 of 232 passages replaced, 2nd 227 of 232, 3rd (final, 21:15) 114 of 114 merged passages replaced, 85 min of audio, 16.1 min runtime; `review_language.py` put 3 passages back to the first text (real Arabic). Result 42,079 words.

## Problems and Findings

- **Welsh instead of English.** With language `auto` Whisper took about 38 of 304 min for Welsh and wrote a fluent Welsh translation of the English speech (from the first minute on), plus about 10 min of Arabic translation. `validate.py` does not see it (Latin script). Count of Welsh marker words: first run 3,135, final 19 (single words, no passage). Arabic-script words: 1,153 to 340 (the rest are quoted readings and terms; not read through).
- The repair passages were re-read as English on cut-out clips; text at passage edges may differ slightly from a whole-file run.
- `validate.py` flag: a 1-word loop 7x at 36.1 min ("Tick, tick, ..."), probably the speaker counting off a timeline; not listened to.
- Whisper writes some Arabic names and terms in garbled transliteration (e.g. "Ibn Mawjahid" for Ibn Mujahid in the first run).

## Not checked

- Nothing listened to. Quoted readings (qira'at), Arabic terms and names are likely garbled in places. Who asks the questions in the discussion parts is not marked (no diarization).

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 1 lessons, 2026-12-11 to 2026-12-11, mean runtime 16.1 min
- Model large-v3; language setting not recorded; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 1 transcripts in the text folder, 2 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 304 min |  | not recorded | not recorded | 42079 | 139 | 0.92 | FLAGGED: 1-word loop 7x at 36.1 min |  |  |
<!-- TABLE END -->
