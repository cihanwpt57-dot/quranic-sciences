# Processing Log: The Issue of the Pronunciation of Ḍād: The Rakhwa Problem (lecture)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

- Source: single YouTube video qu35j6Nj-Pk (channel Tulaib Zafir, 2022-11-02, 2:11:51), downloaded 2026-12-11 with yt-dlp as mp3 (quality 5), file name set by hand from the YouTube title (the title's letter ض was lost in the console encoding and written as 'Dad').
- Whisper: faster-whisper 1.2.1, large-v3, beam 5, word timestamps, condition_on_previous_text off, no VAD, no hotwords, language auto, local GTX 1070 Ti int8_float32.

## Timeline

- 2026-12-11 00:11-00:27 (local): download, Whisper (15.6 min runtime, 18,243 words), validate.py: 1 OK.

## Problems and Findings

- The opening khutba and du'a (0:00-1:19) are Arabic and came out in Arabic script; the lecture itself is English with Arabic terms in Latin letters, the letter name is written dad, daad or laud. Recited examples were not checked.
- Not checked: nothing was listened to.

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 1 lessons, 2026-12-11 to 2026-12-11, mean runtime 15.6 min
- Model large-v3; language setting auto; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 1 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 132 min |  | 2026-12-11 00:27, without VAD | 15.6 min | 18243 | 138 | 0.93 | OK |  |  |
<!-- TABLE END -->
