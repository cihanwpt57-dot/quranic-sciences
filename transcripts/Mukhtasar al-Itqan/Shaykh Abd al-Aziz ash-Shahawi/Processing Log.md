# Processing Log: Mukhtasar al-Itqan fi 'Ulum al-Qur'an

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup
- Recordings: YouTube videos listed in the Telegram channel @shhawe (index post 1031), downloaded with yt-dlp as mp3 on 2026-12-06. They lie in Proton Drive `#Durūs\'Ulum al-Qur'an\Mukhtasar al-Itqan\Shaykh Abd al-Aziz ash-Shahawi`.
- First run: faster-whisper 1.2.1, model large-v3, language ar, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords; modal.com Tesla T4, float16.
- Second run of the lessons validate.py flagged (1, 3, 5): local GTX 1070 Ti, int8, same settings; merged word by word with the first run (merge_whisper.py, the more confident word wins) and made the lesson's transcript by consolidate_whisper.py. Replaced passages in `Whisper\Raw Data\*.merge.json` (OneDrive), first-run raw data in `Whisper (original)\Raw Data`. For these lessons the table shows the Whisper run as "not recorded", because the merged file has no single run.
- Times local (UTC+1).

## Timeline
- 2026-12-08 20:15 (local): Whisper on modal.com (Tesla T4, float16, large-v3, no VAD), lessons 1-8: all imported.
- 2026-12-09 10:01 (local): 2026-12-09: second Whisper runs (local GTX 1070 Ti, int8, no VAD) of the flagged lessons 1 3 5, merged word by word with the Modal first run (merge_whisper.py) and consolidated: 7 OK, 1 flagged.
- 2026-12-10 (local): topics taken from the YouTube titles (each names the two chapters a lesson spans); files renamed to `NNN - <topic>` with rename_lessons.py (video ids kept in `youtube_ids`, mapping in renames.json). shrink_mp3.py 64 --apply: all recordings already at or below 64 kbps, nothing converted.

## Problems and Findings
- Lesson 3 stays FLAGGED after the merge: a gap of 1.6 min without words. Not listened to; it may be a real pause or lost speech.
- Not checked: no lesson was listened to; topics come from the YouTube titles, not compared with the transcripts.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8): 3 lessons, 2026-12-09 to 2026-12-09, mean runtime 13.2 min
- Whisper on **modal-t4** (float16): 5 lessons, 2026-12-08 to 2026-12-08, mean runtime 8.5 min
- Model large-v3; language setting ar; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 8 transcripts in the text folder, 11 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 3 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (second run)`: 0 transcripts in the text folder, 3 raw data files in OneDrive (`Transcripts\Whisper (second run)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 97 min |  | not recorded | not recorded | 6421 | 66 | 0.81 | OK |  |  |
| 2 | 90 min |  | 2026-12-08 19:03, without VAD, modal-t4 | 7.0 min | 5755 | 64 | 0.76 | OK |  |  |
| 3 | 115 min |  | not recorded | not recorded | 7785 | 68 | 0.86 | FLAGGED: gap of 1.6 min |  |  |
| 4 | 105 min |  | 2026-12-08 19:04, without VAD, modal-t4 | 8.0 min | 7171 | 68 | 0.85 | OK |  |  |
| 5 | 113 min |  | not recorded | not recorded | 7745 | 69 | 0.81 | OK |  |  |
| 6 | 110 min |  | 2026-12-08 19:15, without VAD, modal-t4 | 10.5 min | 8515 | 77 | 0.80 | OK |  |  |
| 7 | 94 min |  | 2026-12-08 19:12, without VAD, modal-t4 | 7.9 min | 6501 | 69 | 0.81 | OK |  |  |
| 8 | 102 min |  | 2026-12-08 19:15, without VAD, modal-t4 | 9.2 min | 7521 | 73 | 0.82 | OK |  |  |
<!-- TABLE END -->
