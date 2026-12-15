# Processing Log: Seekers Complete Qur'an Tafsir (Shaykh Abdul-Rahim Reasat)

The texts in this series were **not** made with this repo's method. They are Whisper transcripts made by another user and imported unchanged in substance. Times are local (UTC+1).

## Setup

- Source: GitHub repo `cihanwpt57-dot/seekers-tafsir`, commit `943c44e` ("Eine Datei pro Vortrag fuer die GitHub-Suche, Hinweise fuer Claude"), cloned on 2026-11-23. The repo has no licence; its README says: private use only, rights to the lectures with SeekersGuidance.
- What the source says about the method: faster-whisper large-v3, English with Arabic quotations partly in Arabic script, November 2026; talks 704-707, 709, 713, 715, 718, 723 and 724 from the left stereo channel only (opposite-phase channels in the original).
- Settings, as reported by the source repo's owner (Cihan) on 2026-11-23 from his scripts, Kaggle logs and session notes: faster-whisper (version not logged, probably 1.2.1), model large-v3 (Systran CTranslate2), compute type float16, Kaggle 2 x Tesla T4 with one process per GPU. `transcribe(language="en", beam_size=5, word_timestamps=True, condition_on_previous_text=False, vad_filter=False)`, no initial prompt, no hotwords, default temperature fallback. These are this repo's own settings, except the language: this repo uses `auto` for English lessons with Arabic quotations, he fixed `en`.
- No post-editing: no language model, no text changes. The long-vowel transliteration ("as-salāmu ʿalaykum") comes from Whisper itself. Paragraphs: segments joined in order; a paragraph ends once it is at least 60 s long and its last segment ends with . ? or !, at the latest after 120 s; its timestamp is the start of its first segment, rounded down to the second.
- Audio: yt-dlp 2026.10.26, `-x --audio-format mp3 --audio-quality 5`, best source format (mostly webm/Opus 251, about 133 kbit/s), 48 kHz stereo. Talks 704-707, 709, 713, 715, 718, 723, 724 have opposite-phase channels in the source (a fresh m4a download showed the same); they were cut to the left channel with `ffmpeg -i in.mp3 -af "pan=mono|c0=c0" -ar 16000 -b:a 64k` and transcribed again on 2026-11-23 08:22-08:41 with the same settings.
- His checks (automatic only, no listening): 117-176 words per minute (median 144), longest gap without text 44 s, no long silence at file ends, mean avg_logprob per talk (this found the 10 opposite-phase talks), 0 invented closing lines ("Thank you for watching" and the like) in the last 5 segments, 5 talks spot-checked on a 30 s excerpt with the base model. 13 places where one segment repeats 4 times or more, mostly short and probably real (recitation, formulas); notable: 614 "Arabic" 13 times from about 18:00 (probably Arabic recitation written as a placeholder), 439 "you" 7 times, 053 "..." 8 times. Not changed.
- Run time: 2026-11-22 01:59 to 2026-11-23 03:06 in five Kaggle runs, about 17.5 h of kernel time on 2 x T4 (plus about 2 h for a part started twice by mistake).
- His raw data (Whisper JSON with word timestamps and avg_logprob per segment, 723 files, 218 MB) and the audio (723 MP3, 16.8 GB) still exist on his PC; not in this repo or in OneDrive.
- Raw data: Cihan sent his Whisper JSONs (723 files, 220 MB unpacked, two zips via Telegram) on 2026-11-23. `scripts/seekers_import/import_seekers_raw.py` turned them into this repo's raw format (words as text/start/end/probability, his avg_logprob per segment kept, field `source`) in OneDrive `#Durūs\Tafsir\Seekers Complete Qur'an Tafsir\Shaykh Abdul-Rahim Reasat\Transcripts\Whisper\Raw Data`, wrote the transcripts in `Whisper/` with `transcribe.to_markdown` (the writer of our own runs, one line per block of speech) and `Whisper/Raw Data/runs.jsonl` (machine `kaggle-t4 (Cihan)`, run time per talk not known). The joined segment texts of all 723 JSONs are identical, character for character apart from spaces, to the paragraph texts first imported, so it is the same run. The paragraph version (`Whisper (seekers-tafsir)`) was removed: one version per engine.
- Recordings: until 2026-12-08 the 723 mp3 lay only in 27 zips (one per sura, `Transcripts\Sura NNN - ... (N Vortraege).zip`), so there was no `Overview.html` and `validate.py` skipped its length check. On 2026-12-08 (Talip: normal audio files the repo can cite, no zips) they were unpacked into the recordings folder under the transcripts' names (`NNN - Sura ... .mp3`), every duration checked against runs.jsonl (all within 0.5 min), the video ids written to overview.json `youtube_ids`, the zips deleted. The recordings were then re-encoded to 32 kbps mono (`scripts/shrink_mp3.py`, as the whole archive); all 21 talks 704-724 from the left channel only, because their channels are in opposite phase and a mono mix cancels the speech. The source listed only ten of them (704-707, 709, 713, 715, 718, 723, 724, transcribed from the left channel); the other eleven (708, 710-712, 714, 716, 717, 719-722) were found by the volume check of shrink_mp3.py (a mono mix is 21-24 dB quieter than the original, not silent). Their transcripts were probably made from a weakened mono mix; validate.py flags only 717 of them, and the text was not compared with a left-channel run.
- First import step (2026-11-23, replaced the same day by the raw data import above): `scripts/seekers_import/import_seekers_tafsir.py <clone> --apply`. File name `NNN - <topic>.md` with NNN = playlist position and the topic from the source's list (`Sura <name> <verses>`, or the cleaned title for the four talks without a sura). Heading `# NNN - <video title> [video id]`. Each paragraph line `**[mm:ss](https://www.youtube.com/watch?v=ID&t=Ns)** text` became `[mm:ss](https://youtu.be/ID?t=N) text`; the text itself is unchanged. Source folder `Whisper (seekers-tafsir)`, so that it is never mixed with a Whisper run of this repo.

## Timeline

- 2026-11-23: raw data received and converted, transcripts rewritten from it, validate.py run (see Setup and Problems).
- 2026-11-23: the owner answered the questions about his method (see Setup).
- 2026-11-23: repo inspected and imported (723 talks, 14,338 timestamped paragraphs); `overview.json` written from the source's `vortraege.json` (topics = sura and verses, `chapter_map` by sura).
- 2026-12-08: recordings unpacked from the zips, renamed to the transcripts' names, shrunk to 32 kbps mono, zips deleted; Overview.html and validate.py with length check (see Setup).
- 2026-12-09 21:10 (local): Second runs (local, int8) of the flagged lessons 53, 69, 439, 502, 592, 614, 649, 713, 717, merged with the first runs (merge_whisper.py, consolidated); validate afterwards: 722 OK, 1 flagged, 0 missing
- 2026-12-13 00:38 (local): Whisper locally (GTX 1070 Ti, int8_float32, large-v3, no VAD), new lessons 725-728 of the ongoing series: all imported.

## Problems and Findings

- `validate.py` on all 723 (2026-11-23): 714 OK, 9 flagged:
  - 053 FLAGGED 156/min conf 0.91 | segment repeated 8x; 1-word loop 8x at 1.9 min
  - 069 FLAGGED 135/min conf 0.91 | 10 words without duration at 12.5 min
  - 439 FLAGGED 120/min conf 0.93 | segment repeated 7x; 1-word loop 7x at 32.6 min
  - 502 FLAGGED 155/min conf 0.94 | 2-word loop 11x at 19.2 min
  - 592 FLAGGED 156/min conf 0.93 | 2-word loop 18x at 0.5 min; 9 words without duration at 0.5 min
  - 614 FLAGGED 145/min conf 0.92 | segment repeated 13x; 1-word loop 13x at 18.1 min
  - 649 FLAGGED 149/min conf 0.93 | segment repeated 6x; 3-word loop 6x at 0.8 min
  - 713 FLAGGED 152/min conf 0.93 | 2-word loop 8x at 29.6 min
  - 717 FLAGGED 147/min conf 0.89 | 10 words without duration at 1.0 min
- Like this repo's own English transcripts, the writer puts a space before word pieces that Whisper returns without one ("As -salāmu", "al -Ghazzi"); the raw data has the original tokens.

- Playlist position 50 is a video that is no longer available; from position 50 on, the number in the video titles is one less than the position (source README).
- Four talks are not tafsir: 374 (Kitab al-Ayman, al-Maydani's al-Lubab), 391 and 392 (Live SeekersAnswers), 582 (Live SeekersAnswers with Shaykh Faraz Rabbani). They stay in the series because they are in the playlist.
- The source assigns talk 457 to Surat Al 'Imran although it lies inside a later part of the playlist; taken over as is, not checked.
- Surat at-Tawbah is interrupted by talks 391-392, so it has two entries in the chapter map.

- **725, 727, 728 unusable (2026-12-14):** validate flagged 727 and 728 for 1-word loops; reading them showed the whole text is fluent but invented English unrelated to the lesson, also in 725 (mean confidence 0.60 against 0.85 in 726). The mp3 files look normal (48 kHz stereo, -23 dB, no phase cancellation), but Whisper's language detection on a 30-s piece gives Latin 0.82 (725) and 0.55 (727) against English 0.84 for 726. A second Whisper run is not expected to help; a different engine would be needed.

## Not checked

- No sample of the text was compared with the audio.
- The sura and verse ranges of the topics are the source's, not checked against the text.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **kaggle-t4 (Cihan)** (float16): 714 lessons, 2026-11-22 to 2026-11-23
- Whisper on **local** (int8): 9 lessons, 2026-12-09 to 2026-12-09, mean runtime 3.6 min
- Whisper on **local** (int8_float32): 4 lessons, 2026-12-12 to 2026-12-12, mean runtime 6.0 min
- Model large-v3; language setting en; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 727 transcripts in the text folder, 736 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 9 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 9 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5035 | 153 | 0.91 | OK |  |  |
| 2 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5110 | 164 | 0.92 | OK |  |  |
| 3 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5146 | 160 | 0.92 | OK |  |  |
| 4 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5270 | 150 | 0.89 | OK |  |  |
| 5 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3611 | 144 | 0.92 | OK |  |  |
| 6 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5678 | 164 | 0.92 | OK |  |  |
| 7 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5424 | 157 | 0.92 | OK |  |  |
| 8 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5206 | 161 | 0.92 | OK |  |  |
| 9 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4857 | 153 | 0.91 | OK |  |  |
| 10 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5333 | 151 | 0.92 | OK |  |  |
| 11 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6053 | 162 | 0.92 | OK |  |  |
| 12 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5579 | 157 | 0.91 | OK |  |  |
| 13 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5342 | 158 | 0.90 | OK |  |  |
| 14 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5181 | 146 | 0.91 | OK |  |  |
| 15 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4124 | 143 | 0.91 | OK |  |  |
| 16 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4951 | 153 | 0.91 | OK |  |  |
| 17 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5226 | 136 | 0.86 | OK |  |  |
| 18 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5395 | 147 | 0.91 | OK |  |  |
| 19 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4628 | 143 | 0.92 | OK |  |  |
| 20 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5249 | 153 | 0.92 | OK |  |  |
| 21 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4446 | 140 | 0.90 | OK |  |  |
| 22 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5093 | 151 | 0.92 | OK |  |  |
| 23 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4978 | 149 | 0.92 | OK |  |  |
| 24 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4942 | 145 | 0.91 | OK |  |  |
| 25 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5013 | 150 | 0.91 | OK |  |  |
| 26 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6508 | 157 | 0.91 | OK |  |  |
| 27 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4757 | 147 | 0.91 | OK |  |  |
| 28 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5931 | 154 | 0.92 | OK |  |  |
| 29 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5596 | 146 | 0.91 | OK |  |  |
| 30 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5481 | 148 | 0.92 | OK |  |  |
| 31 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5805 | 153 | 0.92 | OK |  |  |
| 32 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4901 | 145 | 0.91 | OK |  |  |
| 33 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5609 | 151 | 0.91 | OK |  |  |
| 34 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4239 | 147 | 0.92 | OK |  |  |
| 35 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5062 | 143 | 0.90 | OK |  |  |
| 36 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4692 | 151 | 0.90 | OK |  |  |
| 37 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4632 | 154 | 0.91 | OK |  |  |
| 38 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5758 | 149 | 0.92 | OK |  |  |
| 39 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6078 | 152 | 0.91 | OK |  |  |
| 40 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4342 | 150 | 0.90 | OK |  |  |
| 41 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3980 | 142 | 0.91 | OK |  |  |
| 42 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5561 | 149 | 0.91 | OK |  |  |
| 43 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5354 | 147 | 0.91 | OK |  |  |
| 44 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6321 | 155 | 0.91 | OK |  |  |
| 45 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6261 | 155 | 0.92 | OK |  |  |
| 46 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4790 | 143 | 0.91 | OK |  |  |
| 47 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4483 | 142 | 0.92 | OK |  |  |
| 48 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5181 | 142 | 0.92 | OK |  |  |
| 49 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5257 | 149 | 0.90 | OK |  |  |
| 51 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5493 | 149 | 0.92 | OK |  |  |
| 52 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5439 | 154 | 0.91 | OK |  |  |
| 53 | 32 min |  | not recorded | not recorded | 5108 | 160 | 0.92 | OK |  |  |
| 54 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4217 | 133 | 0.91 | OK |  |  |
| 55 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4374 | 150 | 0.92 | OK |  |  |
| 56 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4973 | 136 | 0.90 | OK |  |  |
| 57 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5656 | 151 | 0.91 | OK |  |  |
| 58 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6454 | 152 | 0.91 | OK |  |  |
| 59 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4119 | 140 | 0.91 | OK |  |  |
| 60 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3571 | 144 | 0.93 | OK |  |  |
| 61 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4905 | 143 | 0.91 | OK |  |  |
| 62 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5227 | 144 | 0.92 | OK |  |  |
| 63 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4994 | 149 | 0.91 | OK |  |  |
| 64 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5336 | 141 | 0.92 | OK |  |  |
| 65 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5070 | 146 | 0.92 | OK |  |  |
| 66 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5712 | 150 | 0.93 | OK |  |  |
| 67 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5581 | 155 | 0.92 | OK |  |  |
| 68 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4581 | 140 | 0.92 | OK |  |  |
| 69 | 24 min |  | not recorded | not recorded | 3274 | 137 | 0.92 | OK |  |  |
| 70 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4633 | 141 | 0.92 | OK |  |  |
| 71 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4432 | 151 | 0.92 | OK |  |  |
| 72 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4318 | 150 | 0.92 | OK |  |  |
| 73 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5101 | 163 | 0.92 | OK |  |  |
| 74 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4304 | 141 | 0.91 | OK |  |  |
| 75 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5508 | 154 | 0.92 | OK |  |  |
| 76 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5305 | 145 | 0.91 | OK |  |  |
| 77 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5251 | 157 | 0.92 | OK |  |  |
| 78 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4168 | 147 | 0.92 | OK |  |  |
| 79 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4761 | 150 | 0.91 | OK |  |  |
| 80 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5764 | 150 | 0.92 | OK |  |  |
| 81 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4102 | 140 | 0.91 | OK |  |  |
| 82 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5107 | 150 | 0.92 | OK |  |  |
| 83 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4636 | 145 | 0.92 | OK |  |  |
| 84 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5254 | 149 | 0.91 | OK |  |  |
| 85 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5076 | 148 | 0.91 | OK |  |  |
| 86 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3909 | 138 | 0.91 | OK |  |  |
| 87 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4623 | 149 | 0.91 | OK |  |  |
| 88 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4840 | 152 | 0.91 | OK |  |  |
| 89 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4945 | 153 | 0.91 | OK |  |  |
| 90 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4564 | 151 | 0.91 | OK |  |  |
| 91 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4803 | 148 | 0.92 | OK |  |  |
| 92 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5718 | 143 | 0.91 | OK |  |  |
| 93 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5831 | 150 | 0.92 | OK |  |  |
| 94 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5336 | 140 | 0.90 | OK |  |  |
| 95 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4908 | 150 | 0.91 | OK |  |  |
| 96 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4713 | 145 | 0.90 | OK |  |  |
| 97 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5607 | 143 | 0.91 | OK |  |  |
| 98 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5879 | 142 | 0.90 | OK |  |  |
| 99 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4083 | 141 | 0.90 | OK |  |  |
| 100 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5615 | 149 | 0.91 | OK |  |  |
| 101 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5395 | 143 | 0.91 | OK |  |  |
| 102 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6340 | 150 | 0.91 | OK |  |  |
| 103 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5151 | 142 | 0.90 | OK |  |  |
| 104 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5571 | 149 | 0.90 | OK |  |  |
| 105 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5337 | 141 | 0.90 | OK |  |  |
| 106 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4983 | 144 | 0.89 | OK |  |  |
| 107 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4629 | 140 | 0.90 | OK |  |  |
| 108 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4666 | 145 | 0.91 | OK |  |  |
| 109 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5940 | 141 | 0.90 | OK |  |  |
| 110 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5606 | 147 | 0.90 | OK |  |  |
| 111 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4294 | 136 | 0.92 | OK |  |  |
| 112 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5508 | 150 | 0.91 | OK |  |  |
| 113 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5008 | 148 | 0.92 | OK |  |  |
| 114 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3886 | 137 | 0.92 | OK |  |  |
| 115 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4605 | 145 | 0.92 | OK |  |  |
| 116 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4348 | 143 | 0.91 | OK |  |  |
| 117 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4484 | 143 | 0.91 | OK |  |  |
| 118 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5319 | 141 | 0.91 | OK |  |  |
| 119 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5702 | 145 | 0.91 | OK |  |  |
| 120 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4701 | 138 | 0.91 | OK |  |  |
| 121 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5486 | 140 | 0.91 | OK |  |  |
| 122 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5811 | 136 | 0.91 | OK |  |  |
| 123 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5003 | 137 | 0.92 | OK |  |  |
| 124 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5392 | 149 | 0.91 | OK |  |  |
| 125 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5693 | 138 | 0.91 | OK |  |  |
| 126 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5981 | 140 | 0.90 | OK |  |  |
| 127 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5987 | 139 | 0.92 | OK |  |  |
| 128 | 49 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6935 | 141 | 0.92 | OK |  |  |
| 129 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5286 | 148 | 0.92 | OK |  |  |
| 130 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4619 | 145 | 0.91 | OK |  |  |
| 131 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3633 | 140 | 0.91 | OK |  |  |
| 132 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3772 | 137 | 0.90 | OK |  |  |
| 133 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3462 | 145 | 0.91 | OK |  |  |
| 134 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4720 | 149 | 0.91 | OK |  |  |
| 135 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5782 | 137 | 0.92 | OK |  |  |
| 136 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5016 | 140 | 0.92 | OK |  |  |
| 137 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5668 | 139 | 0.92 | OK |  |  |
| 138 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4504 | 148 | 0.92 | OK |  |  |
| 139 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4378 | 134 | 0.91 | OK |  |  |
| 140 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4303 | 140 | 0.91 | OK |  |  |
| 141 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4339 | 143 | 0.90 | OK |  |  |
| 142 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4377 | 140 | 0.91 | OK |  |  |
| 143 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5805 | 146 | 0.91 | OK |  |  |
| 144 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5859 | 146 | 0.92 | OK |  |  |
| 145 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4442 | 132 | 0.91 | OK |  |  |
| 146 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4049 | 134 | 0.90 | OK |  |  |
| 147 | 45 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6558 | 147 | 0.91 | OK |  |  |
| 148 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5335 | 150 | 0.91 | OK |  |  |
| 149 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6131 | 147 | 0.92 | OK |  |  |
| 150 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5740 | 150 | 0.92 | OK |  |  |
| 151 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4327 | 140 | 0.91 | OK |  |  |
| 152 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5933 | 139 | 0.90 | OK |  |  |
| 153 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5555 | 142 | 0.92 | OK |  |  |
| 154 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4663 | 147 | 0.91 | OK |  |  |
| 155 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5719 | 151 | 0.92 | OK |  |  |
| 156 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4104 | 140 | 0.93 | OK |  |  |
| 157 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5011 | 141 | 0.93 | OK |  |  |
| 158 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5132 | 147 | 0.93 | OK |  |  |
| 159 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4313 | 150 | 0.92 | OK |  |  |
| 160 | 45 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6941 | 153 | 0.93 | OK |  |  |
| 161 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4570 | 143 | 0.93 | OK |  |  |
| 162 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4627 | 150 | 0.93 | OK |  |  |
| 163 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5905 | 148 | 0.93 | OK |  |  |
| 164 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5170 | 141 | 0.91 | OK |  |  |
| 165 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3979 | 138 | 0.92 | OK |  |  |
| 166 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6000 | 146 | 0.92 | OK |  |  |
| 167 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5331 | 142 | 0.92 | OK |  |  |
| 168 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4321 | 139 | 0.91 | OK |  |  |
| 169 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4938 | 147 | 0.93 | OK |  |  |
| 170 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4766 | 145 | 0.92 | OK |  |  |
| 171 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5121 | 141 | 0.92 | OK |  |  |
| 172 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5856 | 145 | 0.93 | OK |  |  |
| 173 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3905 | 142 | 0.93 | OK |  |  |
| 174 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4839 | 141 | 0.92 | OK |  |  |
| 175 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4780 | 142 | 0.91 | OK |  |  |
| 176 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3944 | 147 | 0.94 | OK |  |  |
| 177 | 19 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2483 | 131 | 0.93 | OK |  |  |
| 178 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4080 | 139 | 0.92 | OK |  |  |
| 179 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4427 | 139 | 0.92 | OK |  |  |
| 180 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5084 | 144 | 0.92 | OK |  |  |
| 181 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4644 | 137 | 0.92 | OK |  |  |
| 182 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3095 | 139 | 0.93 | OK |  |  |
| 183 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4236 | 144 | 0.92 | OK |  |  |
| 184 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3642 | 134 | 0.93 | OK |  |  |
| 185 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4289 | 141 | 0.91 | OK |  |  |
| 186 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4926 | 143 | 0.93 | OK |  |  |
| 187 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4800 | 141 | 0.93 | OK |  |  |
| 188 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3001 | 135 | 0.92 | OK |  |  |
| 189 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4383 | 137 | 0.92 | OK |  |  |
| 190 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4888 | 149 | 0.93 | OK |  |  |
| 191 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4034 | 144 | 0.92 | OK |  |  |
| 192 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4015 | 143 | 0.93 | OK |  |  |
| 193 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4483 | 136 | 0.92 | OK |  |  |
| 194 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3833 | 143 | 0.92 | OK |  |  |
| 195 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4018 | 143 | 0.92 | OK |  |  |
| 196 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5138 | 139 | 0.92 | OK |  |  |
| 197 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3426 | 133 | 0.92 | OK |  |  |
| 198 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4086 | 142 | 0.93 | OK |  |  |
| 199 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5036 | 146 | 0.93 | OK |  |  |
| 200 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4788 | 142 | 0.92 | OK |  |  |
| 201 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6217 | 145 | 0.93 | OK |  |  |
| 202 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4588 | 144 | 0.93 | OK |  |  |
| 203 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4552 | 142 | 0.93 | OK |  |  |
| 204 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5929 | 143 | 0.92 | OK |  |  |
| 205 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4569 | 139 | 0.92 | OK |  |  |
| 206 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5942 | 138 | 0.92 | OK |  |  |
| 207 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6124 | 145 | 0.92 | OK |  |  |
| 208 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4912 | 132 | 0.91 | OK |  |  |
| 209 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4052 | 137 | 0.92 | OK |  |  |
| 210 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5423 | 134 | 0.92 | OK |  |  |
| 211 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5010 | 139 | 0.93 | OK |  |  |
| 212 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5452 | 150 | 0.92 | OK |  |  |
| 213 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4630 | 146 | 0.92 | OK |  |  |
| 214 | 45 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6782 | 149 | 0.92 | OK |  |  |
| 215 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5187 | 153 | 0.93 | OK |  |  |
| 216 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5820 | 143 | 0.93 | OK |  |  |
| 217 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5788 | 145 | 0.93 | OK |  |  |
| 218 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4215 | 138 | 0.93 | OK |  |  |
| 219 | 46 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6563 | 142 | 0.93 | OK |  |  |
| 220 | 44 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6062 | 139 | 0.92 | OK |  |  |
| 221 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4536 | 148 | 0.91 | OK |  |  |
| 222 | 44 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6372 | 143 | 0.92 | OK |  |  |
| 223 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4306 | 132 | 0.91 | OK |  |  |
| 224 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5050 | 139 | 0.92 | OK |  |  |
| 225 | 44 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6102 | 139 | 0.92 | OK |  |  |
| 226 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3635 | 135 | 0.92 | OK |  |  |
| 227 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5685 | 143 | 0.92 | OK |  |  |
| 228 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4992 | 140 | 0.93 | OK |  |  |
| 229 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4638 | 142 | 0.92 | OK |  |  |
| 230 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3249 | 129 | 0.92 | OK |  |  |
| 231 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4427 | 136 | 0.91 | OK |  |  |
| 232 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4950 | 143 | 0.92 | OK |  |  |
| 233 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5672 | 147 | 0.92 | OK |  |  |
| 234 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5495 | 146 | 0.92 | OK |  |  |
| 235 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4730 | 134 | 0.92 | OK |  |  |
| 236 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5066 | 150 | 0.93 | OK |  |  |
| 237 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5738 | 146 | 0.92 | OK |  |  |
| 238 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4336 | 141 | 0.93 | OK |  |  |
| 239 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4370 | 141 | 0.92 | OK |  |  |
| 240 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4428 | 137 | 0.92 | OK |  |  |
| 241 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3819 | 131 | 0.91 | OK |  |  |
| 242 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3764 | 137 | 0.90 | OK |  |  |
| 243 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4046 | 141 | 0.92 | OK |  |  |
| 244 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6088 | 144 | 0.93 | OK |  |  |
| 245 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4532 | 138 | 0.93 | OK |  |  |
| 246 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3581 | 147 | 0.93 | OK |  |  |
| 247 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5537 | 140 | 0.92 | OK |  |  |
| 248 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4131 | 139 | 0.92 | OK |  |  |
| 249 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4605 | 141 | 0.92 | OK |  |  |
| 250 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3899 | 133 | 0.92 | OK |  |  |
| 251 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4909 | 134 | 0.92 | OK |  |  |
| 252 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5000 | 136 | 0.93 | OK |  |  |
| 253 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6138 | 144 | 0.92 | OK |  |  |
| 254 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4045 | 144 | 0.93 | OK |  |  |
| 255 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4937 | 150 | 0.92 | OK |  |  |
| 256 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3706 | 135 | 0.92 | OK |  |  |
| 257 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5566 | 147 | 0.92 | OK |  |  |
| 258 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4058 | 136 | 0.92 | OK |  |  |
| 259 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4904 | 149 | 0.92 | OK |  |  |
| 260 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5849 | 146 | 0.92 | OK |  |  |
| 261 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4190 | 143 | 0.92 | OK |  |  |
| 262 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3351 | 147 | 0.92 | OK |  |  |
| 263 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4348 | 146 | 0.91 | OK |  |  |
| 264 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3242 | 138 | 0.90 | OK |  |  |
| 265 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4877 | 147 | 0.91 | OK |  |  |
| 266 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5463 | 141 | 0.91 | OK |  |  |
| 267 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5006 | 154 | 0.92 | OK |  |  |
| 268 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5654 | 152 | 0.92 | OK |  |  |
| 269 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4888 | 149 | 0.92 | OK |  |  |
| 270 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4030 | 140 | 0.92 | OK |  |  |
| 271 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3657 | 142 | 0.93 | OK |  |  |
| 272 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3526 | 147 | 0.92 | OK |  |  |
| 273 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3750 | 149 | 0.92 | OK |  |  |
| 274 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3292 | 147 | 0.92 | OK |  |  |
| 275 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5321 | 148 | 0.92 | OK |  |  |
| 276 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5132 | 153 | 0.92 | OK |  |  |
| 277 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4922 | 147 | 0.92 | OK |  |  |
| 278 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3317 | 158 | 0.92 | OK |  |  |
| 279 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3635 | 148 | 0.91 | OK |  |  |
| 280 | 17 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2418 | 145 | 0.92 | OK |  |  |
| 281 | 16 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2016 | 130 | 0.91 | OK |  |  |
| 282 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3564 | 143 | 0.92 | OK |  |  |
| 283 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3179 | 142 | 0.92 | OK |  |  |
| 284 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3918 | 143 | 0.92 | OK |  |  |
| 285 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4554 | 142 | 0.92 | OK |  |  |
| 286 | 19 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2771 | 145 | 0.92 | OK |  |  |
| 287 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4409 | 142 | 0.92 | OK |  |  |
| 288 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4006 | 139 | 0.92 | OK |  |  |
| 289 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5277 | 148 | 0.93 | OK |  |  |
| 290 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5342 | 150 | 0.92 | OK |  |  |
| 291 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4817 | 150 | 0.92 | OK |  |  |
| 292 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3847 | 138 | 0.92 | OK |  |  |
| 293 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3499 | 143 | 0.93 | OK |  |  |
| 294 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3965 | 134 | 0.92 | OK |  |  |
| 295 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3867 | 152 | 0.92 | OK |  |  |
| 296 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4384 | 142 | 0.93 | OK |  |  |
| 297 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4917 | 147 | 0.92 | OK |  |  |
| 298 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4297 | 148 | 0.92 | OK |  |  |
| 299 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4220 | 153 | 0.92 | OK |  |  |
| 300 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4800 | 143 | 0.93 | OK |  |  |
| 301 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5754 | 145 | 0.93 | OK |  |  |
| 302 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5547 | 147 | 0.92 | OK |  |  |
| 303 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5311 | 136 | 0.93 | OK |  |  |
| 304 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4487 | 137 | 0.91 | OK |  |  |
| 305 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3091 | 141 | 0.93 | OK |  |  |
| 306 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3161 | 135 | 0.92 | OK |  |  |
| 307 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3014 | 143 | 0.93 | OK |  |  |
| 308 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3997 | 144 | 0.92 | OK |  |  |
| 309 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3882 | 136 | 0.93 | OK |  |  |
| 310 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4101 | 139 | 0.92 | OK |  |  |
| 311 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4245 | 139 | 0.93 | OK |  |  |
| 312 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4792 | 152 | 0.93 | OK |  |  |
| 313 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5078 | 143 | 0.93 | OK |  |  |
| 314 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4192 | 146 | 0.93 | OK |  |  |
| 315 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3291 | 134 | 0.92 | OK |  |  |
| 316 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3018 | 143 | 0.92 | OK |  |  |
| 317 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3780 | 135 | 0.94 | OK |  |  |
| 318 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3398 | 133 | 0.93 | OK |  |  |
| 319 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3581 | 137 | 0.93 | OK |  |  |
| 320 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3759 | 141 | 0.93 | OK |  |  |
| 321 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3849 | 139 | 0.92 | OK |  |  |
| 322 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4357 | 142 | 0.92 | OK |  |  |
| 323 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3508 | 144 | 0.92 | OK |  |  |
| 324 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3440 | 139 | 0.92 | OK |  |  |
| 325 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4209 | 133 | 0.92 | OK |  |  |
| 326 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4650 | 145 | 0.93 | OK |  |  |
| 327 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3325 | 138 | 0.93 | OK |  |  |
| 328 | 20 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2722 | 138 | 0.93 | OK |  |  |
| 329 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3029 | 134 | 0.92 | OK |  |  |
| 330 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4168 | 139 | 0.93 | OK |  |  |
| 331 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3028 | 138 | 0.93 | OK |  |  |
| 332 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4417 | 142 | 0.93 | OK |  |  |
| 333 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4419 | 140 | 0.93 | OK |  |  |
| 334 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5118 | 145 | 0.93 | OK |  |  |
| 335 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5716 | 146 | 0.93 | OK |  |  |
| 336 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4526 | 148 | 0.91 | OK |  |  |
| 337 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4002 | 137 | 0.93 | OK |  |  |
| 338 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3715 | 142 | 0.93 | OK |  |  |
| 339 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3594 | 143 | 0.93 | OK |  |  |
| 340 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5018 | 141 | 0.92 | OK |  |  |
| 341 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3352 | 142 | 0.93 | OK |  |  |
| 342 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4907 | 141 | 0.92 | OK |  |  |
| 343 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4331 | 137 | 0.92 | OK |  |  |
| 344 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4228 | 144 | 0.93 | OK |  |  |
| 345 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5170 | 145 | 0.93 | OK |  |  |
| 346 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4008 | 140 | 0.92 | OK |  |  |
| 347 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3234 | 140 | 0.92 | OK |  |  |
| 348 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3400 | 142 | 0.92 | OK |  |  |
| 349 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3044 | 134 | 0.93 | OK |  |  |
| 350 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3530 | 141 | 0.92 | OK |  |  |
| 351 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3422 | 137 | 0.93 | OK |  |  |
| 352 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4116 | 140 | 0.93 | OK |  |  |
| 353 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3995 | 142 | 0.93 | OK |  |  |
| 354 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4991 | 144 | 0.93 | OK |  |  |
| 355 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3820 | 138 | 0.93 | OK |  |  |
| 356 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4462 | 143 | 0.93 | OK |  |  |
| 357 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4917 | 146 | 0.92 | OK |  |  |
| 358 | 20 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2781 | 138 | 0.92 | OK |  |  |
| 359 | 47 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6974 | 149 | 0.92 | OK |  |  |
| 360 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3633 | 146 | 0.92 | OK |  |  |
| 361 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4863 | 142 | 0.93 | OK |  |  |
| 362 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4597 | 151 | 0.93 | OK |  |  |
| 363 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5698 | 152 | 0.93 | OK |  |  |
| 364 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4148 | 141 | 0.93 | OK |  |  |
| 365 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3556 | 136 | 0.93 | OK |  |  |
| 366 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3654 | 141 | 0.92 | OK |  |  |
| 367 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5355 | 149 | 0.93 | OK |  |  |
| 368 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4469 | 141 | 0.92 | OK |  |  |
| 369 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4687 | 145 | 0.93 | OK |  |  |
| 370 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3984 | 135 | 0.93 | OK |  |  |
| 371 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4961 | 143 | 0.93 | OK |  |  |
| 372 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3481 | 141 | 0.92 | OK |  |  |
| 373 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3680 | 137 | 0.92 | OK |  |  |
| 374 | 73 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 8682 | 118 | 0.91 | OK |  |  |
| 375 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4386 | 144 | 0.93 | OK |  |  |
| 376 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4138 | 143 | 0.93 | OK |  |  |
| 377 | 20 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2902 | 147 | 0.93 | OK |  |  |
| 378 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4173 | 155 | 0.93 | OK |  |  |
| 379 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5666 | 149 | 0.93 | OK |  |  |
| 380 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3527 | 139 | 0.91 | OK |  |  |
| 381 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3719 | 136 | 0.92 | OK |  |  |
| 382 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4165 | 148 | 0.94 | OK |  |  |
| 383 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3375 | 143 | 0.93 | OK |  |  |
| 384 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3507 | 143 | 0.91 | OK |  |  |
| 385 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3665 | 141 | 0.92 | OK |  |  |
| 386 | 18 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2564 | 143 | 0.92 | OK |  |  |
| 387 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4260 | 147 | 0.93 | OK |  |  |
| 388 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2962 | 138 | 0.92 | OK |  |  |
| 389 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3025 | 134 | 0.93 | OK |  |  |
| 390 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3386 | 152 | 0.94 | OK |  |  |
| 391 | 50 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 7494 | 149 | 0.94 | OK |  |  |
| 392 | 56 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 7954 | 142 | 0.93 | OK |  |  |
| 393 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3199 | 142 | 0.93 | OK |  |  |
| 394 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3149 | 141 | 0.92 | OK |  |  |
| 395 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3760 | 145 | 0.93 | OK |  |  |
| 396 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4166 | 141 | 0.93 | OK |  |  |
| 397 | 18 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2477 | 136 | 0.93 | OK |  |  |
| 398 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4973 | 150 | 0.94 | OK |  |  |
| 399 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3518 | 142 | 0.94 | OK |  |  |
| 400 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3792 | 140 | 0.94 | OK |  |  |
| 401 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4029 | 146 | 0.94 | OK |  |  |
| 402 | 49 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 7393 | 152 | 0.94 | OK |  |  |
| 403 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4698 | 147 | 0.95 | OK |  |  |
| 404 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4852 | 148 | 0.94 | OK |  |  |
| 405 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4253 | 149 | 0.95 | OK |  |  |
| 406 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4451 | 145 | 0.94 | OK |  |  |
| 407 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3704 | 146 | 0.94 | OK |  |  |
| 408 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4566 | 148 | 0.94 | OK |  |  |
| 409 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4528 | 147 | 0.94 | OK |  |  |
| 410 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2898 | 140 | 0.94 | OK |  |  |
| 411 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4673 | 146 | 0.94 | OK |  |  |
| 412 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4348 | 141 | 0.94 | OK |  |  |
| 413 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3664 | 144 | 0.94 | OK |  |  |
| 414 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3668 | 147 | 0.94 | OK |  |  |
| 415 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4179 | 135 | 0.94 | OK |  |  |
| 416 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4245 | 138 | 0.94 | OK |  |  |
| 417 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4960 | 146 | 0.94 | OK |  |  |
| 418 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3971 | 138 | 0.94 | OK |  |  |
| 419 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3454 | 137 | 0.93 | OK |  |  |
| 420 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4283 | 145 | 0.94 | OK |  |  |
| 421 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3007 | 142 | 0.93 | OK |  |  |
| 422 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3890 | 136 | 0.94 | OK |  |  |
| 423 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5730 | 144 | 0.94 | OK |  |  |
| 424 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4618 | 146 | 0.93 | OK |  |  |
| 425 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3914 | 150 | 0.94 | OK |  |  |
| 426 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4725 | 152 | 0.94 | OK |  |  |
| 427 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3203 | 151 | 0.94 | OK |  |  |
| 428 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3199 | 148 | 0.94 | OK |  |  |
| 429 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5656 | 146 | 0.94 | OK |  |  |
| 430 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5822 | 149 | 0.94 | OK |  |  |
| 431 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4928 | 145 | 0.94 | OK |  |  |
| 432 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3857 | 148 | 0.94 | OK |  |  |
| 433 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4325 | 143 | 0.94 | OK |  |  |
| 434 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3839 | 145 | 0.94 | OK |  |  |
| 435 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4470 | 140 | 0.94 | OK |  |  |
| 436 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4976 | 149 | 0.94 | OK |  |  |
| 437 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3930 | 144 | 0.94 | OK |  |  |
| 438 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4832 | 144 | 0.93 | OK |  |  |
| 439 | 33 min |  | not recorded | not recorded | 4086 | 122 | 0.94 | FLAGGED: 1-word loop 7x at 32.5 min |  |  |
| 440 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3676 | 136 | 0.94 | OK |  |  |
| 441 | 19 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2681 | 139 | 0.93 | OK |  |  |
| 442 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3335 | 149 | 0.95 | OK |  |  |
| 443 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3993 | 141 | 0.93 | OK |  |  |
| 444 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2892 | 131 | 0.94 | OK |  |  |
| 445 | 19 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2652 | 143 | 0.93 | OK |  |  |
| 446 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3926 | 139 | 0.93 | OK |  |  |
| 447 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2930 | 138 | 0.93 | OK |  |  |
| 448 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4362 | 142 | 0.93 | OK |  |  |
| 449 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3543 | 147 | 0.93 | OK |  |  |
| 450 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3634 | 141 | 0.94 | OK |  |  |
| 451 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3344 | 143 | 0.94 | OK |  |  |
| 452 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3407 | 145 | 0.94 | OK |  |  |
| 453 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3477 | 144 | 0.93 | OK |  |  |
| 454 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4741 | 147 | 0.94 | OK |  |  |
| 455 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4501 | 147 | 0.94 | OK |  |  |
| 456 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3114 | 147 | 0.94 | OK |  |  |
| 457 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3266 | 141 | 0.93 | OK |  |  |
| 458 | 49 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 7120 | 145 | 0.94 | OK |  |  |
| 459 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5634 | 151 | 0.94 | OK |  |  |
| 460 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5279 | 145 | 0.93 | OK |  |  |
| 461 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4634 | 136 | 0.93 | OK |  |  |
| 462 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4453 | 137 | 0.93 | OK |  |  |
| 463 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5890 | 140 | 0.93 | OK |  |  |
| 464 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3800 | 142 | 0.94 | OK |  |  |
| 465 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4264 | 143 | 0.93 | OK |  |  |
| 466 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3926 | 139 | 0.94 | OK |  |  |
| 467 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3831 | 143 | 0.94 | OK |  |  |
| 468 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3899 | 147 | 0.94 | OK |  |  |
| 469 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3342 | 145 | 0.94 | OK |  |  |
| 470 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3207 | 149 | 0.94 | OK |  |  |
| 471 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4494 | 147 | 0.93 | OK |  |  |
| 472 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3590 | 146 | 0.93 | OK |  |  |
| 473 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3446 | 141 | 0.94 | OK |  |  |
| 474 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3165 | 141 | 0.93 | OK |  |  |
| 475 | 20 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2792 | 143 | 0.94 | OK |  |  |
| 476 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3621 | 141 | 0.93 | OK |  |  |
| 477 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3377 | 137 | 0.93 | OK |  |  |
| 478 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4284 | 138 | 0.93 | OK |  |  |
| 479 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4299 | 142 | 0.93 | OK |  |  |
| 480 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4249 | 147 | 0.94 | OK |  |  |
| 481 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3348 | 138 | 0.94 | OK |  |  |
| 482 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4848 | 144 | 0.94 | OK |  |  |
| 483 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4322 | 146 | 0.93 | OK |  |  |
| 484 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3736 | 140 | 0.93 | OK |  |  |
| 485 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5182 | 139 | 0.94 | OK |  |  |
| 486 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5854 | 153 | 0.94 | OK |  |  |
| 487 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4855 | 138 | 0.93 | OK |  |  |
| 488 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4380 | 147 | 0.93 | OK |  |  |
| 489 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5574 | 142 | 0.94 | OK |  |  |
| 490 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4640 | 152 | 0.94 | OK |  |  |
| 491 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5283 | 150 | 0.94 | OK |  |  |
| 492 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5427 | 141 | 0.93 | OK |  |  |
| 493 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4751 | 143 | 0.93 | OK |  |  |
| 494 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5151 | 138 | 0.93 | OK |  |  |
| 495 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5653 | 149 | 0.93 | OK |  |  |
| 496 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6104 | 151 | 0.93 | OK |  |  |
| 497 | 51 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 7657 | 149 | 0.94 | OK |  |  |
| 498 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5332 | 144 | 0.93 | OK |  |  |
| 499 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5309 | 139 | 0.93 | OK |  |  |
| 500 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4510 | 147 | 0.94 | OK |  |  |
| 501 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5147 | 152 | 0.94 | OK |  |  |
| 502 | 26 min |  | not recorded | not recorded | 4021 | 157 | 0.95 | OK |  |  |
| 503 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5682 | 145 | 0.94 | OK |  |  |
| 504 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6030 | 158 | 0.94 | OK |  |  |
| 505 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4311 | 151 | 0.94 | OK |  |  |
| 506 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5464 | 153 | 0.93 | OK |  |  |
| 507 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4604 | 155 | 0.93 | OK |  |  |
| 508 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3969 | 146 | 0.93 | OK |  |  |
| 509 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4243 | 152 | 0.93 | OK |  |  |
| 510 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5146 | 155 | 0.94 | OK |  |  |
| 511 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6517 | 152 | 0.93 | OK |  |  |
| 512 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5094 | 155 | 0.94 | OK |  |  |
| 513 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4276 | 151 | 0.94 | OK |  |  |
| 514 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4409 | 153 | 0.94 | OK |  |  |
| 515 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4439 | 152 | 0.94 | OK |  |  |
| 516 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4323 | 150 | 0.94 | OK |  |  |
| 517 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3155 | 151 | 0.93 | OK |  |  |
| 518 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3985 | 150 | 0.93 | OK |  |  |
| 519 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4575 | 157 | 0.94 | OK |  |  |
| 520 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4885 | 159 | 0.94 | OK |  |  |
| 521 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6295 | 157 | 0.94 | OK |  |  |
| 522 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5391 | 161 | 0.94 | OK |  |  |
| 523 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4409 | 159 | 0.94 | OK |  |  |
| 524 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4184 | 145 | 0.93 | OK |  |  |
| 525 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3737 | 151 | 0.94 | OK |  |  |
| 526 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4280 | 143 | 0.93 | OK |  |  |
| 527 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3692 | 151 | 0.94 | OK |  |  |
| 528 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4591 | 150 | 0.94 | OK |  |  |
| 529 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4915 | 153 | 0.93 | OK |  |  |
| 530 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3875 | 156 | 0.93 | OK |  |  |
| 531 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4719 | 153 | 0.92 | OK |  |  |
| 532 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5083 | 146 | 0.92 | OK |  |  |
| 533 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4165 | 156 | 0.93 | OK |  |  |
| 534 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5186 | 147 | 0.93 | OK |  |  |
| 535 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3861 | 149 | 0.93 | OK |  |  |
| 536 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4480 | 156 | 0.94 | OK |  |  |
| 537 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4706 | 148 | 0.93 | OK |  |  |
| 538 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3332 | 151 | 0.94 | OK |  |  |
| 539 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3607 | 160 | 0.93 | OK |  |  |
| 540 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5433 | 149 | 0.93 | OK |  |  |
| 541 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3707 | 156 | 0.93 | OK |  |  |
| 542 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4908 | 157 | 0.93 | OK |  |  |
| 543 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5211 | 157 | 0.93 | OK |  |  |
| 544 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4322 | 151 | 0.93 | OK |  |  |
| 545 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3277 | 148 | 0.93 | OK |  |  |
| 546 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3583 | 150 | 0.94 | OK |  |  |
| 547 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3668 | 142 | 0.93 | OK |  |  |
| 548 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4982 | 153 | 0.93 | OK |  |  |
| 549 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6424 | 153 | 0.94 | OK |  |  |
| 550 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5788 | 146 | 0.91 | OK |  |  |
| 551 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4200 | 147 | 0.93 | OK |  |  |
| 552 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4758 | 157 | 0.93 | OK |  |  |
| 553 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4759 | 158 | 0.93 | OK |  |  |
| 554 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3236 | 143 | 0.93 | OK |  |  |
| 555 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5159 | 153 | 0.93 | OK |  |  |
| 556 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5258 | 153 | 0.92 | OK |  |  |
| 557 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3344 | 154 | 0.94 | OK |  |  |
| 558 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3263 | 144 | 0.93 | OK |  |  |
| 559 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5126 | 149 | 0.93 | OK |  |  |
| 560 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4758 | 155 | 0.94 | OK |  |  |
| 561 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4871 | 155 | 0.94 | OK |  |  |
| 562 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3460 | 148 | 0.92 | OK |  |  |
| 563 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3946 | 155 | 0.93 | OK |  |  |
| 564 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3639 | 153 | 0.93 | OK |  |  |
| 565 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5013 | 157 | 0.93 | OK |  |  |
| 566 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5745 | 167 | 0.93 | OK |  |  |
| 567 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4556 | 144 | 0.91 | OK |  |  |
| 568 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5880 | 155 | 0.92 | OK |  |  |
| 569 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4605 | 148 | 0.92 | OK |  |  |
| 570 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4017 | 152 | 0.92 | OK |  |  |
| 571 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5452 | 160 | 0.94 | OK |  |  |
| 572 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4917 | 155 | 0.93 | OK |  |  |
| 573 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4544 | 153 | 0.92 | OK |  |  |
| 574 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5802 | 144 | 0.93 | OK |  |  |
| 575 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6095 | 149 | 0.93 | OK |  |  |
| 576 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6415 | 152 | 0.93 | OK |  |  |
| 577 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5087 | 151 | 0.92 | OK |  |  |
| 578 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4119 | 148 | 0.92 | OK |  |  |
| 579 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4237 | 154 | 0.93 | OK |  |  |
| 580 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5045 | 156 | 0.93 | OK |  |  |
| 581 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5277 | 150 | 0.94 | OK |  |  |
| 582 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4354 | 121 | 0.95 | OK |  |  |
| 583 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4410 | 148 | 0.93 | OK |  |  |
| 584 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5092 | 152 | 0.94 | OK |  |  |
| 585 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5245 | 147 | 0.93 | OK |  |  |
| 586 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4969 | 153 | 0.94 | OK |  |  |
| 587 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4897 | 150 | 0.93 | OK |  |  |
| 588 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3921 | 150 | 0.94 | OK |  |  |
| 589 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4336 | 149 | 0.93 | OK |  |  |
| 590 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3971 | 147 | 0.92 | OK |  |  |
| 591 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3129 | 143 | 0.94 | OK |  |  |
| 592 | 27 min |  | not recorded | not recorded | 4240 | 158 | 0.94 | OK |  |  |
| 593 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4347 | 153 | 0.94 | OK |  |  |
| 594 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4676 | 151 | 0.94 | OK |  |  |
| 595 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4154 | 155 | 0.93 | OK |  |  |
| 596 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4572 | 149 | 0.93 | OK |  |  |
| 597 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4290 | 141 | 0.94 | OK |  |  |
| 598 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4555 | 142 | 0.92 | OK |  |  |
| 599 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3033 | 144 | 0.92 | OK |  |  |
| 600 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4632 | 151 | 0.93 | OK |  |  |
| 601 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3858 | 146 | 0.93 | OK |  |  |
| 602 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4899 | 152 | 0.93 | OK |  |  |
| 603 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4355 | 150 | 0.92 | OK |  |  |
| 604 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4710 | 148 | 0.94 | OK |  |  |
| 605 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4547 | 153 | 0.93 | OK |  |  |
| 606 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4525 | 140 | 0.93 | OK |  |  |
| 607 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3979 | 144 | 0.94 | OK |  |  |
| 608 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4054 | 156 | 0.94 | OK |  |  |
| 609 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3127 | 147 | 0.94 | OK |  |  |
| 610 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4272 | 143 | 0.93 | OK |  |  |
| 611 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4210 | 147 | 0.93 | OK |  |  |
| 612 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4556 | 147 | 0.93 | OK |  |  |
| 613 | 47 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6889 | 145 | 0.92 | OK |  |  |
| 614 | 35 min |  | not recorded | not recorded | 5289 | 150 | 0.93 | OK |  |  |
| 615 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4161 | 149 | 0.92 | OK |  |  |
| 616 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3687 | 146 | 0.92 | OK |  |  |
| 617 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3619 | 143 | 0.93 | OK |  |  |
| 618 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4548 | 142 | 0.93 | OK |  |  |
| 619 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3169 | 145 | 0.92 | OK |  |  |
| 620 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3856 | 143 | 0.93 | OK |  |  |
| 621 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3444 | 149 | 0.93 | OK |  |  |
| 622 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3973 | 147 | 0.93 | OK |  |  |
| 623 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3844 | 152 | 0.94 | OK |  |  |
| 624 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3093 | 146 | 0.94 | OK |  |  |
| 625 | 20 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2987 | 152 | 0.94 | OK |  |  |
| 626 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4980 | 153 | 0.94 | OK |  |  |
| 627 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4171 | 144 | 0.94 | OK |  |  |
| 628 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5282 | 152 | 0.93 | OK |  |  |
| 629 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4632 | 148 | 0.93 | OK |  |  |
| 630 | 23 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3446 | 151 | 0.94 | OK |  |  |
| 631 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5920 | 157 | 0.94 | OK |  |  |
| 632 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4584 | 148 | 0.94 | OK |  |  |
| 633 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4982 | 145 | 0.94 | OK |  |  |
| 634 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4290 | 150 | 0.93 | OK |  |  |
| 635 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5407 | 149 | 0.93 | OK |  |  |
| 636 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4843 | 142 | 0.93 | OK |  |  |
| 637 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6823 | 160 | 0.94 | OK |  |  |
| 638 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3407 | 144 | 0.94 | OK |  |  |
| 639 | 19 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 2616 | 140 | 0.93 | OK |  |  |
| 640 | 42 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6102 | 146 | 0.93 | OK |  |  |
| 641 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4580 | 145 | 0.93 | OK |  |  |
| 642 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5232 | 156 | 0.94 | OK |  |  |
| 643 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4458 | 141 | 0.92 | OK |  |  |
| 644 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3877 | 153 | 0.92 | OK |  |  |
| 645 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4562 | 131 | 0.93 | OK |  |  |
| 646 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4080 | 144 | 0.94 | OK |  |  |
| 647 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5050 | 149 | 0.92 | OK |  |  |
| 648 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4740 | 149 | 0.93 | OK |  |  |
| 649 | 25 min |  | not recorded | not recorded | 3889 | 154 | 0.94 | OK |  |  |
| 650 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4885 | 146 | 0.93 | OK |  |  |
| 651 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4449 | 149 | 0.94 | OK |  |  |
| 652 | 34 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5089 | 149 | 0.93 | OK |  |  |
| 653 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6274 | 153 | 0.94 | OK |  |  |
| 654 | 37 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5648 | 152 | 0.94 | OK |  |  |
| 655 | 21 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3211 | 151 | 0.93 | OK |  |  |
| 656 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4755 | 147 | 0.93 | OK |  |  |
| 657 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4068 | 152 | 0.94 | OK |  |  |
| 658 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4420 | 151 | 0.92 | OK |  |  |
| 659 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5116 | 153 | 0.93 | OK |  |  |
| 660 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4192 | 150 | 0.94 | OK |  |  |
| 661 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4285 | 150 | 0.93 | OK |  |  |
| 662 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4601 | 148 | 0.94 | OK |  |  |
| 663 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4402 | 137 | 0.93 | OK |  |  |
| 664 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3589 | 150 | 0.94 | OK |  |  |
| 665 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5717 | 150 | 0.94 | OK |  |  |
| 666 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4142 | 145 | 0.93 | OK |  |  |
| 667 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3610 | 153 | 0.93 | OK |  |  |
| 668 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5034 | 156 | 0.94 | OK |  |  |
| 669 | 25 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3792 | 149 | 0.93 | OK |  |  |
| 670 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4428 | 149 | 0.93 | OK |  |  |
| 671 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5120 | 148 | 0.93 | OK |  |  |
| 672 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5166 | 147 | 0.93 | OK |  |  |
| 673 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4513 | 146 | 0.93 | OK |  |  |
| 674 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4547 | 148 | 0.93 | OK |  |  |
| 675 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5119 | 145 | 0.93 | OK |  |  |
| 676 | 32 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4978 | 158 | 0.93 | OK |  |  |
| 677 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3875 | 141 | 0.93 | OK |  |  |
| 678 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4248 | 142 | 0.92 | OK |  |  |
| 679 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5474 | 150 | 0.94 | OK |  |  |
| 680 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5474 | 150 | 0.94 | OK |  |  |
| 681 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4951 | 151 | 0.94 | OK |  |  |
| 682 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5486 | 153 | 0.94 | OK |  |  |
| 683 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4415 | 146 | 0.93 | OK |  |  |
| 684 | 22 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3412 | 153 | 0.93 | OK |  |  |
| 685 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4692 | 155 | 0.93 | OK |  |  |
| 686 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4683 | 155 | 0.94 | OK |  |  |
| 687 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4709 | 152 | 0.93 | OK |  |  |
| 688 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4816 | 145 | 0.94 | OK |  |  |
| 689 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6077 | 149 | 0.94 | OK |  |  |
| 690 | 33 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4518 | 138 | 0.93 | OK |  |  |
| 691 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5286 | 151 | 0.93 | OK |  |  |
| 692 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4061 | 147 | 0.93 | OK |  |  |
| 693 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4030 | 152 | 0.94 | OK |  |  |
| 694 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4940 | 140 | 0.94 | OK |  |  |
| 695 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4558 | 153 | 0.94 | OK |  |  |
| 696 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6078 | 149 | 0.93 | OK |  |  |
| 697 | 26 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3858 | 147 | 0.93 | OK |  |  |
| 698 | 43 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6668 | 153 | 0.92 | OK |  |  |
| 699 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4426 | 158 | 0.94 | OK |  |  |
| 700 | 31 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4592 | 149 | 0.93 | OK |  |  |
| 701 | 28 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4573 | 161 | 0.94 | OK |  |  |
| 702 | 27 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3853 | 143 | 0.93 | OK |  |  |
| 703 | 24 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 3611 | 148 | 0.93 | OK |  |  |
| 704 | 35 min |  | 2026-11-23, without VAD, kaggle-t4 (Cihan) | not recorded | 5227 | 150 | 0.93 | OK |  |  |
| 705 | 26 min |  | 2026-11-23, without VAD, kaggle-t4 (Cihan) | not recorded | 3767 | 143 | 0.94 | OK |  |  |
| 706 | 35 min |  | 2026-11-23, without VAD, kaggle-t4 (Cihan) | not recorded | 5333 | 151 | 0.93 | OK |  |  |
| 707 | 38 min |  | 2026-11-23, without VAD, kaggle-t4 (Cihan) | not recorded | 5418 | 141 | 0.93 | OK |  |  |
| 708 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5346 | 152 | 0.85 | OK |  |  |
| 709 | 37 min |  | 2026-11-23, without VAD, kaggle-t4 (Cihan) | not recorded | 5433 | 148 | 0.93 | OK |  |  |
| 710 | 30 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4460 | 147 | 0.87 | OK |  |  |
| 711 | 36 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5134 | 143 | 0.86 | OK |  |  |
| 712 | 29 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4218 | 146 | 0.87 | OK |  |  |
| 713 | 34 min |  | not recorded | not recorded | 5345 | 156 | 0.94 | OK |  |  |
| 714 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 6108 | 149 | 0.88 | OK |  |  |
| 715 | 33 min |  | 2026-11-23, without VAD, kaggle-t4 (Cihan) | not recorded | 4774 | 143 | 0.93 | OK |  |  |
| 716 | 38 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5191 | 138 | 0.88 | OK |  |  |
| 717 | 41 min |  | not recorded | not recorded | 6425 | 157 | 0.95 | OK |  |  |
| 718 | 43 min |  | 2026-11-23, without VAD, kaggle-t4 (Cihan) | not recorded | 6450 | 148 | 0.92 | OK |  |  |
| 719 | 39 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5583 | 143 | 0.87 | OK |  |  |
| 720 | 41 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5857 | 142 | 0.86 | OK |  |  |
| 721 | 35 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 4552 | 130 | 0.84 | OK |  |  |
| 722 | 40 min |  | 2026-11-22, without VAD, kaggle-t4 (Cihan) | not recorded | 5742 | 142 | 0.86 | OK |  |  |
| 723 | 40 min |  | 2026-11-23, without VAD, kaggle-t4 (Cihan) | not recorded | 6063 | 150 | 0.93 | OK |  |  |
| 724 | 35 min |  | 2026-11-23, without VAD, kaggle-t4 (Cihan) | not recorded | 5267 | 150 | 0.93 | OK |  |  |
| 725 | 42 min |  | 2026-12-12 22:26, without VAD | 8.5 min | 7441 | 178 | 0.59 | OK |  |  |
| 726 | 33 min |  | 2026-12-12 22:30, without VAD | 4.3 min | 4556 | 138 | 0.85 | OK |  |  |
| 727 | 32 min |  | 2026-12-12 22:35, without VAD | 5.0 min | 5278 | 166 | 0.60 | FLAGGED: 1-word loop 11x at 29.3 min |  |  |
| 728 | 34 min |  | 2026-12-12 22:41, without VAD | 6.2 min | 5652 | 167 | 0.60 | FLAGGED: 1-word loop 10x at 21.5 min |  |  |
<!-- TABLE END -->
