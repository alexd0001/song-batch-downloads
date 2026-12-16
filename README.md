# Song Batch

Turn a full concert into individual song exports with per-song levels, then split your chosen songs into LUNA versions or separate sessions. Use existing markers or detect song boundaries automatically, preview and refine them on a waveform, and prepare stereo rough mixes in one batch.

By **trinidub** · alex@trinidub.de · macOS only

## From a live recording to your next mix

Work through an entire concert or live act in one dedicated window: audition songs, adjust their individual output levels and export listening copies before deciding which songs to develop further. Create named LUNA session versions within the original session package, or independent song sessions, with each selected song starting at 0:00.

**Saved analysis, in a dedicated window.** Song Batch automatically saves the waveform, edited song names and boundaries, reference track, detection settings and Reviewed checks locally. Resume the same concert later with **Restore saved analysis**. A resizable window gives the waveform, mixer and transition checks room to work; changed session material is flagged before restoration.

**Reusable exports and song-by-song loudness checks.** Choose MP3/320 Listening copy or WAV/24-bit Rough mix, or save your own format, filename and destination preset. Measure LUFS-I and True Peak for selected songs or the actual exported WAV/MP3 files; measured exports include a CSV report. Song levels stay under your control.


## Export presets and loudness measurement

**Listening copy** selects MP3 at 320 kbit/s; **Rough mix** selects 24-bit WAV. Both use 44.1 kHz and numbered marker names. Custom presets store format/quality, real-time rendering, filename options, an optional destination folder and the measure-after-export checkbox. Choose a custom name and **Save preset**; selecting it again restores those settings. Saving the same selected custom name updates it; a different name creates a new preset. Built-ins cannot be overwritten or deleted. Presets never change saved Song levels.

Leave the destination blank to use LUNA’s export folder, or enter/choose another absolute path. A fresh timestamped Song Batch subfolder is created for each export. Custom presets are local to this Mac under `~/Library/Application Support/trinidub/Song Batch/export-presets.json`, separate from the helper folder.

**Measure selected songs** renders the selected marker ranges through the native Main mix with each saved Song level, then measures integrated **LUFS-I**, **True Peak (dBTP)** and loudness range with FFmpeg. It creates no listening exports and removes its temporary render directory. This takes render and analysis time; Quick Detection is not used as a substitute for measuring the mix.

Alternatively, enable **Measure LUFS-I and True Peak after export**. This measures the final WAV or MP3 file, including conversion/codec effects, and writes **Loudness Report.csv** beside the exports. The song list identifies whether a result is from a Main render or exported file and the Song level used. Measurement reports are snapshots: changing that level or marker range flags them for remeasurement; mixer/plug-in changes require you to remeasure explicitly. In-app results last for the helper run; exported CSV reports remain on disk.

Measurement never normalizes audio or writes new Song levels. Adjust levels manually and render/measure again to check the result; a gain change before nonlinear plug-ins is not necessarily a matching change at the output. Silence/below-gate audio is distinguished from valid numeric LUFS. A true peak of 0 dBTP or higher is highlighted. Measurement uses FFmpeg’s input-analysis values; processed filter output is discarded. See [FFmpeg loudnorm documentation](https://ffmpeg.org/ffmpeg-filters.html#loudnorm).

## Detect songs and create markers

Use existing markers or choose **Detect songs** to analyze a reference audio track directly, or render the full Main mix for pause detection. Set the silence threshold, minimum pause and minimum song length, then review and preview the proposed names and start positions.



### Quick detection — skip the Main render

**Quick detection · audio track** is the default analysis method. Choose a full-length reference audio track, ideally a stereo recording containing the entire concert, then press **Detect songs**. Song Batch reads the visible audio pieces directly from their source files, including source offsets, cuts and timeline gaps. It does not bounce the Main mix or run channel/bus plug-ins. Track faders, clip gain and fades are not modeled, so the selected reference waveform may differ from the audible Main mix.

The graphical review, boundary editing and marker Keep/Replace options remain the same. Audition still plays the current Main mix in LUNA. A sparse instrument track can suggest false pauses; choose a suitable recording and review the result. If source audio is unavailable or a clip cannot be mapped directly, choose **Full mix detection · render Main**. Quick detection never silently starts a full render.

### Review boundaries on the waveform

The **Main mix overview** displays real peak data from the selected reference track or analyzed Main render. Gold lines mark proposed song starts and the final End; gray dashed lines show existing markers. Drag a proposed boundary to adjust it, or enter its time in seconds. Adjacent starts define the song ranges, and boundaries cannot cross.

Zoom from **1× to 16×** with **+ / −**, **Fit all**, the zoom menu or **Ctrl/⌘ + mouse wheel**, then scroll horizontally and click the waveform to audition that position in LUNA. The active song is highlighted with **Playing** and **Pause preview**; a paused song shows **Resume preview**. Stop clears the selection. Play/pause, Stop and the moving cursor help check transitions before creating markers. Arrow keys move the focused boundary by one second; Shift uses ten seconds and Alt uses 0.1 seconds. This is a coarse peak overview rather than a sample-level editor. Existing markers remain unchanged until you apply the reviewed proposal.

**Keep existing markers** adds missing boundaries while preserving your layout. **Replace existing markers** requires typing **REPLACE** and backs up the original layout first. Markers are only written after you press **Create reviewed markers**. Analysis alone leaves them unchanged. This is pause/level detection, not song-title recognition; applause, quiet passages and seamless transitions need manual checking.

Work through the full concert or live act, adjust per-song levels and export selected stereo rough mixes. After listening, choose one, several or all songs to develop further. Split only that selection into session versions or independent sessions starting at 0:00; the full concert does not have to become separate projects.


### Check transitions before creating markers

After detection, use **Check transitions** below the waveform to work through the proposed boundaries. **Previous**, **Next** and the boundary menu select a song start or the final End. The selected boundary is outlined in the waveform; navigation recenters the zoomed view without starting playback.

Choose **2, 5 or 10 seconds** before and after the boundary, then press **Check transition** to hear the Main mix across it. The preview stops at the end of that short window. Pause and Resume let you inspect the same transition again. At the start or end of the recording the listening window is shortened to fit.

While a proposal preview is playing or paused, **Set boundary at playhead** places the selected boundary at that preview position, rounded to 0.01 seconds. It stops the preview and updates the waveform and numeric field. A position that crosses another boundary is rejected. This edits the proposal only; markers in LUNA change when you use **Create reviewed markers**.

Tick **Reviewed** when a boundary is ready. The menu and counter show your progress. Moving that boundary clears its check; renaming a song keeps it. Checks are optional and are saved with the analysis. They are a review aid, not a requirement for marker creation.


### Save and resume an analysis

Song Batch opens in its own resizable LUNA window, initially **1440 × 920**. Open it from LUNA’s **Add Ons → Windows → Song Batch** menu. It no longer uses the App page/sidebar.

A successful analysis is saved locally, including its waveform, reference track and detection settings. Valid edits to song names and boundaries, the selected transition, marker Keep/Replace mode and Reviewed checks are saved automatically. **Save now** saves pending valid changes immediately. Wait for **Saved locally** before quitting the helper; invalid names/ranges leave the previous valid save intact. The destructive REPLACE confirmation is never saved.

After reopening the session or restarting the helper, choose **Restore saved analysis** to continue without reanalyzing. Song Batch compares the session’s clips, marker layout, tempo map, active playlists and source-file paths, sizes and modification times. A changed result is flagged as out of date and cannot be restored; run detection again. Full-mix saves do not detect every plug-in or mixer change, so rerun full-mix analysis after changing the mix.

Saved data is stored per session package on this Mac under `~/Library/Application Support/trinidub/Song Batch/analyses`. It contains analysis/review data, not copies of the recordings. It survives replacing the helper folder, but is not embedded in the LUNA session or automatically transferred to another Mac. No upload or account is required.

**Discard proposal** or **Forget saved analysis** removes that saved analysis. Successful marker creation also removes the completed proposal. Keep independent session backups; analysis storage is not a session backup.

## Export with individual song levels

Select the marker ranges to export. Set each song’s saved **Song level** from −24 to +12 dB; the same additional Main trim is applied during preview and native rendering, then its baseline is restored. This is manual gain adjustment, not loudness normalization or limiting. Positive gain can clip. Ordinary channel-mixer adjustments affect the actual session mix.

Export the Main stereo mix through LUNA, followed by FFmpeg conversion to **WAV (16/24-bit or 32-bit float)** or **MP3 (128/192/256/320 kbit/s)**, at **44.1, 48, 88.2, 96, 176.4 or 192 kHz for WAV**, or **44.1/48 kHz for MP3**. Filenames can use marker names, custom text and numbering. Native renders are retained in a LUNA Originals subfolder. LUNA renders at the engine rate; FFmpeg converts to the selected final output rate when needed. This does not change the session or interface rate, and upsampling does not add audio detail. Custom presets remember the selected rate; the built-in presets retain their 44.1 kHz default. Switching a higher-rate WAV setting to MP3 selects 48 kHz and explains the change beside the field.

## Song projects: versions or independent sessions

Want to continue mixing each song instead of exporting audio only? Select its marker in **Song projects**. Both project modes retain the selected marker range, shift the song to **0:00** and use its marker name. Supported playlists, automation and clip gain are processed with it.

### LUNA session versions — all songs in the same session package

Choose **LUNA versions · in this session** to save each song as a named version of the entire session inside the original LUNA session package. Open a song through LUNA’s session Versions controls to work on that song at 0:00.

For example, your **Friday Live** session can hold a full-session checkpoint plus song versions called **Opening Song**, **Slow Jam** and **Finale**. They stay together in one session package. These are session versions, not V1/V2 takes on individual tracks.

### Separate sessions — one project package per song

Choose **Separate sessions · one per song** to create independent LUNA session packages, with an optional destination folder. In the same example, **Opening Song**, **Slow Jam** and **Finale** become separate sessions that you open and organize individually.

The song inherits its starting tempo at 0:00, with internal tempo changes shifted by the same marker offset. The chord in effect at the song start and later chords inside the range are retained. The next song’s tempo/chord events are excluded. Both project modes use this transfer, and the written tempo map is checked before the result is saved.

Source media remains untrimmed, so these sessions can take substantial disk space. Check required media and plug-ins before moving them to another computer.

| What you want | Use |
| --- | --- |
| One stereo listening or mix file per song | Audio export |
| Song projects kept in the original session package | LUNA session versions |
| Independently organized song project packages | Separate sessions |

### Full-session checkpoint and song levels

Before project creation, Song Batch saves a **Song Batch – Full session** checkpoint. It reopens and verifies that checkpoint afterwards, returning to the full recording. The created results remain available to open separately.

For either project type, **Level in new projects** offers two choices:

- **Keep original mix · retain Song Batch adjustment:** native Main trim stays unchanged; the song’s adjustment remains available for Song Batch preview and export.
- **Apply Song level permanently to Main trim:** the adjustment becomes part of the new project’s native mix, including ordinary LUNA playback. The new marker’s Song level is reset to **0 dB** to prevent double gain. The Main fader is unchanged.

The full-session checkpoint restores the original mix and saved song adjustments. Keep independent backups and leave the session unchanged during processing.

[Read the detailed user description, with an example and operating instructions](PRODUCT-DESCRIPTION.md).

## Download and install

[What’s new in 0.12.2](CHANGELOG.md)


Get both files from the [latest release](https://github.com/alexd0001/song-batch-downloads/releases/latest):

1. **Song-Batch-0.12.2.lunaaddon**
2. **Song-Batch-macOS-Helper-0.12.2.zip**

Requirements: **macOS, LUNA 3.1.2+, Node.js 22+, FFmpeg and FFprobe**. Install these separately; they are not bundled. No developer checkout or npm install is needed.

Extract the helper ZIP onto your Mac’s internal drive. Open **Song Batch Helper**, double-click **Start Song Batch.command**, and keep its Terminal window open. Import the .lunaaddon file into LUNA and open Song Batch from Add Ons. Open a session to work with markers. The dashboard is also available at http://localhost:8791/.

This portable helper does not register a login service. Do not close its Terminal or change the session, markers or mix while an export or project-creation job is running. See the helper README for operating instructions. If port 8791 is already in use, use your existing Song Batch helper rather than starting a second one.

## Updating to 0.12.2

Update **both** the Add On and the helper ZIP. Finish active exports/projects, wait for **Saved locally**, then stop the old helper before starting the new one. Import the new `.lunaaddon` and reopen Song Batch. If you run a custom background service, update its helper runtime/path rather than starting a second helper on port 8791. Existing session Song levels, local presets and saved analyses remain in their normal storage locations.

## Current limitations

Song projects preserve the tempo at the start marker and tempo changes inside the song, and crop/rebase the chord ruler. Actual time-signature and key changes are still unsupported; repeated identical signatures are accepted. Frozen channels and lyrics or section tracks are not supported. Source media remains untrimmed, so separate sessions may use substantial disk space. Song sessions keep their original sample rate; audio exports use the selected output sample rate. Main automation must be compatible and Main trim must not be automated for per-song level adjustment.

Sessions, audio, credentials and plug-in authorizations are not included.

## License and source

This repository distributes application downloads and documentation. Development source remains private. See [LICENSE](LICENSE) for limited evaluation permission and [third-party notices](THIRD-PARTY-NOTICES.md) for SDK terms. Delivered JavaScript remains inspectable. Independent utility; not an official Universal Audio product.

## Next steps

[Planned enhancements](NEXT-STEPS.md): song boundaries and tails, loudness adjustment suggestions, project review, multiple formats and extended batch reports. Named export presets and LUFS/True Peak measurement are already included.

## Download statistics

[View download counts by version and file](stats/README.md). Updated daily, with downloadable CSV data and saved daily snapshots. These are aggregate GitHub downloads, not installations or unique users; repeat downloads and verification downloads are included. No tracking is added to the apps.
