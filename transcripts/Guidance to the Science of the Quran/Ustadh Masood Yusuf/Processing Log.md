# Processing Log: Guidance to the Science of the Qur'an

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

## Timeline
- 2026-12-02 08:00 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-2.
- 2026-12-02 08:00 (local): Validated: 2 OK, 0 flagged. Topics and titles from lesson_topics.py (DeepSeek on OpenRouter); files renamed to 'NNN - <English topic>' with rename_lessons.py, YouTube titles in renames.json. Not checked by listening.

## Problems and Findings

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 2 lessons, 2026-12-02 to 2026-12-02, mean runtime 8.6 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 2 transcripts in the text folder, 2 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (repaired)`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Whisper (repaired)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 80 min |  | 2026-12-02 07:52, without VAD | 9.3 min | 10751 | 134 | 0.94 | OK |  |  |
| 2 | 71 min |  | 2026-12-02 08:00, without VAD | 7.8 min | 9220 | 131 | 0.94 | OK |  |  |
<!-- TABLE END -->
