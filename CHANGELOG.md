# Song Batch release notes

## 0.12.2 — 2026-12-16

Turn a full concert into individual song exports with per-song levels, then split your chosen songs into LUNA versions or separate sessions.

## What’s new in 0.12.2

- **Choose your export sample rate:** WAV at 44.1, 48, 88.2, 96, 176.4 or 192 kHz, with 16-bit, 24-bit or 32-bit float encoding. MP3 supports 44.1 or 48 kHz.
- **Save rates in custom export presets.** Existing Listening copy and Rough mix presets retain their 44.1 kHz defaults. Switching a higher-rate WAV setting to MP3 selects 48 kHz and explains the adjustment.
- **Carry the song tempo into versions and separate sessions.** The tempo in effect at the selected marker becomes the tempo at 0:00. Changes inside the song are shifted with it; changes at the next marker are excluded. The resulting map is read back and checked.
- **Keep the chord progression with the song.** The chord in effect at the start and subsequent chords inside the selected range are transferred to the new timeline.
- **Accept repeated identical time signatures.** Extra 4/4 entries no longer trigger the old “constant tempo, time signature and key” error.
- **Check audio offsets across tempo changes** using elapsed time rather than assuming a constant tick-to-time ratio.

## Install or update

Download **both** `Song-Batch-0.12.2.lunaaddon` and `Song-Batch-macOS-Helper-0.12.2.zip`. Finish current jobs and wait for saved analyses before stopping the old helper. Extract the full helper ZIP onto your Mac, start the helper, import the Add On into LUNA and reopen Song Batch. A custom background-service installation must use the updated helper runtime; do not start a second helper on the same port.

Requires macOS, LUNA 3.1.2+, Node.js 22+, FFmpeg and FFprobe. Dependencies are installed separately. Native renders remain in LUNA Originals. LUNA renders at its engine rate; FFmpeg converts to the chosen final output rate. Session/interface rates are unchanged; upsampling does not recover source detail.

## Known limitations

Song-project creation still requires a constant time signature and key; actual changes are not transferred yet. Frozen channels and lyrics/section tracks remain unsupported. LUNA must accept the requested tempo edits; refused or mismatched edits abort the job and use the existing full-session recovery checkpoint. Separate sessions keep untrimmed source media and can use substantial disk space.

## Validation

80 automated tests passed, including real FFmpeg file generation and FFprobe checks across the offered WAV rates/bit depths and MP3 rates, preset persistence and model-engine tempo/chord transfer. Read-only project preflight passed against LUNA 3.1.3.4723.

By trinidub · alex@trinidub.de
