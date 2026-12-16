# Song Batch — Next steps

Ideas for future versions, not features shipped in the current release. Implementation order and LUNA API support still need validation.

## Song boundaries and tails

Adjust each song's start and end independently of its session markers. Add optional pre-roll, an end tail and short fades. Preview the exact resulting range and make overlaps explicit before export or project creation.

## Loudness analysis per song

Integrated LUFS and True Peak measurement and CSV reports are already included. Next: compare the selected songs and suggest individual Song-level adjustments. Apply suggestions only after the user's choice. Define the measurement point and headroom policy clearly; manual gain adjustment alone is not loudness normalization or limiting.

## Review and open song projects

Show a preflight summary with each selected name, range, duration, destination, level mode and naming conflict. Offer direct opening of a completed LUNA version or separate session after the full session has been restored. Preserve recovery and unsaved-work safeguards when switching projects.

## Export presets

Named export presets are already included. Since 0.12.2 they also store the selectable output sample rate. Future work could add preset import/export and sharing.

## Multiple formats in one batch

Create WAV and MP3 for each selected song from a shared native render where possible. Track conversion progress and failures separately, preserve originals and avoid overwriting existing output.

## Batch report and targeted retry

Summarize completed files, project versions, ranges, level adjustments and failures. Save a report and retry selected failed entries after checking that the source session, markers and settings still match.

## Implemented in 0.6.5

Song-project creation can retain the original native mix with a saved Song Batch adjustment, or apply the selected Song level permanently to the new project's Main trim. Permanent mode clears the new marker adjustment to 0 dB, avoiding double gain. This choice is available for both LUNA versions and separate song sessions.

## Implemented in 0.7.0

Reviewed automatic song-marker proposals from Main-mix pause/level analysis, with adjustable threshold, pause and minimum-song lengths. Existing markers can be preserved or explicitly replaced; proposal review, preview, marker backup and transaction verification are included. This does not implement musical-title recognition or the independent per-song boundary/tail controls planned above.

## Implemented in 0.12.2

Selectable WAV output rates through 192 kHz and MP3 at 44.1/48 kHz; song-project tempo and chord transfer; repeated identical time signatures no longer block project creation. Actual time-signature/key-change transfer remains a future enhancement.
