# Song Batch

**A faster rough-mix workflow for an entire concert or live act, built around song markers.**

Work through a complete live recording in one place: identify the songs, preview the mix, adjust each song’s output level and batch-export stereo rough mixes. Use your own markers or use **Quick detection** on a reference audio track or **Full mix detection** on the Main mix to propose song boundaries for review.

Once you have listened and decided which songs deserve further work, select **one, several or all songs**. Keep them as named session versions in the original LUNA package, or split the selection into independent song sessions, each starting at **0:00**. You do not have to split the whole concert just to develop a few chosen songs.

**Saved analysis, in a dedicated window.** Song Batch automatically saves the waveform, edited song names and boundaries, reference track, detection settings and Reviewed checks locally. Resume the same concert later with **Restore saved analysis**. A resizable window gives the waveform, mixer and transition checks room to work; changed session material is flagged before restoration.

**Reusable exports and song-by-song loudness checks.** Choose MP3/320 Listening copy or WAV/24-bit Rough mix, or save your own format, filename and destination preset. Measure LUFS-I and True Peak for selected songs or the actual exported WAV/MP3 files; measured exports include a CSV report. Song levels stay under your control.


## Export presets and loudness measurement

**Listening copy** selects MP3 at 320 kbit/s; **Rough mix** selects 24-bit WAV. Both use 44.1 kHz and numbered marker names. Custom presets store format/quality, real-time rendering, filename options, an optional destination folder and the measure-after-export checkbox. Choose a custom name and **Save preset**; selecting it again restores those settings. Saving the same selected custom name updates it; a different name creates a new preset. Built-ins cannot be overwritten or deleted. Presets never change saved Song levels.

Leave the destination blank to use LUNA’s export folder, or enter/choose another absolute path. A fresh timestamped Song Batch subfolder is created for each export. Custom presets are local to this Mac under `~/Library/Application Support/trinidub/Song Batch/export-presets.json`, separate from the helper folder.

**Measure selected songs** renders the selected marker ranges through the native Main mix with each saved Song level, then measures integrated **LUFS-I**, **True Peak (dBTP)** and loudness range with FFmpeg. It creates no listening exports and removes its temporary render directory. This takes render and analysis time; Quick Detection is not used as a substitute for measuring the mix.

Alternatively, enable **Measure LUFS-I and True Peak after export**. This measures the final WAV or MP3 file, including conversion/codec effects, and writes **Loudness Report.csv** beside the exports. The song list identifies whether a result is from a Main render or exported file and the Song level used. Measurement reports are snapshots: changing that level or marker range flags them for remeasurement; mixer/plug-in changes require you to remeasure explicitly. In-app results last for the helper run; exported CSV reports remain on disk.

Measurement never normalizes audio or writes new Song levels. Adjust levels manually and render/measure again to check the result; a gain change before nonlinear plug-ins is not necessarily a matching change at the output. Silence/below-gate audio is distinguished from valid numeric LUFS. A true peak of 0 dBTP or higher is highlighted. Measurement uses FFmpeg’s input-analysis values; processed filter output is discarded. See [FFmpeg loudnorm documentation](https://ffmpeg.org/ffmpeg-filters.html#loudnorm).

## A practical live-recording workflow

1. Open the full concert or live-act session.
2. Use existing markers, or analyze a reference track with Quick detection to propose song boundaries.
3. Check transitions, edit boundaries and mark them Reviewed. Save your analysis to continue later. Preview songs and adjust their individual output levels.
4. Export the selected stereo rough mixes in a batch for listening or review.
5. Choose which songs to develop further and create their session versions or separate sessions.

## 1. Choose your songs using markers

Each marker starts a song. The next marker in the session marks its end. Select which songs to process; you do not have to export or create projects for the whole set.

For example, a song starting at 12:30 and ending at the next marker at 17:45 has a duration of 5:15. Skipping another song does not extend this range: the end is always the next marker, even when that marker is not selected. Optionally include the final marker through the end of the session, or use it only as an end boundary.

Your marker names become the basis for song names, exported filenames and project names.

### No markers yet? Detect songs and review the results

**Quick detection** reads the selected reference track directly and looks for pauses below your chosen level threshold. **Full mix detection** instead renders the Main stereo mix to a temporary analysis file. Set the silence threshold, minimum pause length and minimum song length. Analysis does not create or delete markers by itself.

Review the proposed song names and start positions, edit them if needed, and use **Preview / pause** to check a boundary. Then choose how to handle existing markers:

- **Keep existing markers · add missing boundaries** (default): existing marker identities, names, colors, comments and positions are preserved. Suggestions within one second of an existing marker are skipped. Existing boundaries may still subdivide a detected song.
- **Replace existing markers with reviewed boundaries:** create a new marker layout from the reviewed proposal, including a final **End** marker. Replacing an existing layout requires typing **REPLACE**. Original markers and their saved song levels are backed up before the change.

Press **Create reviewed markers** to apply the result. The successful edit is grouped into one LUNA undo transaction. The app checks for marker, tempo or material changes since analysis and refuses stale proposals. Marker backups are kept in **marker-backups** under the helper runtime directory (in the portable package: **Song Batch Helper/runtime/marker-backups**). The final End marker is treated as a boundary: after creation, Song Batch switches off “Include the last marker through the session end” to avoid exporting an extra tail as a song. Temporary analysis audio is removed after the operation.

This is pause/level detection, not musical identification or title recognition. Initial names are **Song 01**, **Song 02**, and so on. Applause, quiet musical sections and seamless transitions can produce missed or incorrect boundaries. Always review the proposal, and leave the session unchanged while analysis is running.

## 2. Preview and adjust individual song levels

Play or pause a song and use its seek slider to check a particular passage. The channel mixer opens beneath the selected song, with buses and Main shown by default. It provides volume, pan, mute, solo, live meters and a resettable clip indicator. You can select Main and multiple buses for preview; stereo exports use the Main mix.

The dedicated **Song level** control saves an individual adjustment for each song, from **−24 to +12 dB**. The same adjustment is used for preview and audio export. It is applied through additional Main trim, with the original trim restored afterwards. The Main fader and its automation are unchanged by this adjustment.

Song level is manual gain adjustment, not automatic loudness normalization or limiting. Positive gain may clip. Ordinary channel-mixer controls change the actual session mix and are not saved separately per song.

## 3. Batch-export stereo files

Export one stereo file for each selected marker range, using LUNA’s native render process followed by FFmpeg conversion.

- **WAV:** 16-bit, 24-bit or 32-bit float.
- **MP3:** 128, 192, 256 or 320 kbit/s.
- **Sample rate:** WAV at 44.1, 48, 88.2, 96, 176.4 or 192 kHz; MP3 at 44.1 or 48 kHz. LUNA renders at the engine rate and FFmpeg converts when needed. Upsampling adds no detail.
- **Filenames:** use marker names, optional text before or after the name, custom text and numbering.
- **Original renders:** retained in a **LUNA Originals** subfolder.

Use this when you want listening copies or stereo mix files. To continue editing each song as a LUNA project, use **Song projects** instead.

## 4. Create song projects: versions or separate sessions

Both choices create an editable song project from the selected marker range. The material outside that song range is removed from the resulting timeline, and the retained material is shifted so that the song begins at **0:00**. Supported playlists, automation and clip-gain envelopes are processed with the song. Source media files on disk remain untrimmed.

### Option A — LUNA session versions: keep the songs in one session package

Choose **LUNA versions · in this session** to create a named session version for each selected song inside the existing LUNA session package.

For example, a session called **Friday Live** with markers **Opening Song**, **Slow Jam** and **Finale** gains three song versions with those names. Opening the **Slow Jam** version gives you that song’s retained material starting at 0:00. The full recording remains available through the saved full-session checkpoint.

These are **versions of the entire session**, not V1/V2 track takes or alternate playlists on an individual channel. They do not create a separate project package for each song. Choose this option when you want to keep the full set and its individual song projects together, and switch between them through LUNA’s session Versions controls.

### Option B — Separate sessions: give each song its own project package

Choose **Separate sessions · one per song** to create an independent LUNA session package for each selected song. You can choose a destination folder. Each result is named from its marker and contains that song’s timeline starting at 0:00.

In the same example, **Opening Song**, **Slow Jam** and **Finale** become separate LUNA sessions that you open individually. Choose this option when you want to organize and continue working on each song as its own project.

Separate sessions may take substantial disk space because source media is not shortened to the song’s duration. When moving a song session to another computer, check that its required media, plug-ins and authorizations are available; creating a separate session is not a guarantee of a self-contained transfer package.

| Your aim | Choose |
| --- | --- |
| Listening copies or finished stereo mix files | Audio export |
| Individual song projects kept within the existing session package | LUNA session versions |
| One independent LUNA project package per song | Separate sessions |

### What happens to the full recording?

Before project creation, Song Batch saves a **Song Batch – Full session** checkpoint. After processing, it reopens and verifies that checkpoint, returning you to the full recording. The new song versions or sessions remain available to open afterwards.

Only selected songs are created. Existing version-name conflicts are rejected rather than silently overwritten. If creation is cancelled, Song Batch finishes the current song before returning to the full session. Recovery information is retained if the process is interrupted. Keep independent backups and leave the session unchanged while a batch is running.

## 5. Choose the level used in new projects

The **Level in new projects** selector applies to both session versions and separate sessions:

- **Keep original mix · retain Song Batch adjustment:** the new project keeps the original native Main trim. Its saved Song level is carried to the new start marker and is applied when you preview or export through Song Batch. Ordinary LUNA playback keeps the original mix level.
- **Apply Song level permanently to Main trim:** the song’s adjustment is added to the new project’s native Main trim before saving. It then affects ordinary LUNA playback too. The new marker’s Song level is reset to **0 dB** to avoid applying the same adjustment twice. The Main fader is unchanged.

Example: with an original Main trim of 0 dB and a Song level of −3 dB, the first option keeps Main trim at 0 dB and stores −3 dB in Song Batch. The second saves Main trim at −3 dB and stores 0 dB in Song Batch. The full-session checkpoint restores the original session’s mix and stored adjustments afterwards.

## 6. Installation and requirements

**macOS only · LUNA 3.1.2+ · Node.js 22+ · FFmpeg and FFprobe**

Download both the **.lunaaddon** and the **macOS Helper ZIP** from the [latest release](https://github.com/alexd0001/song-batch-downloads/releases/latest). Install the required external tools separately. Extract the helper onto your Mac’s internal drive, run **Start Song Batch.command** and keep its Terminal window open while using Song Batch. Import the .lunaaddon into LUNA and open the Add On with a session loaded.

The helper is required; importing the Add On alone does not start it. No development checkout or npm install is needed for the prepared download. This portable helper does not install a login service. Do not close it during an export or project-creation job.

## Current limitations

Song projects inherit the tempo at their start marker, preserve internal tempo changes and crop/rebase the chord ruler. Actual time-signature/key changes, frozen channels and lyrics/section tracks remain unsupported. New song projects keep the session’s original sample rate; audio exports use the selected output sample rate.

Nonzero song-level adjustments require Main automation in Read or Off, no Main-trim automation and sufficient available trim range. Unsupported settings are rejected before applying the adjustment.


## Planned enhancements

[Next steps](NEXT-STEPS.md) include song-boundary controls and tails, loudness analysis, a project review screen, export presets, multiple output formats and batch reports. These are planned features, not part of the current release.

An independent LUNA Add On by **trinidub** · **alex@trinidub.de**.

## Short description for Discover

Build rough mixes from a complete concert or live recording using song markers. Use existing markers or detect and review suggested boundaries, preview songs, adjust their levels and batch-export stereo WAV or MP3 files. Create named session versions within the original session package, or independent LUNA sessions for individual songs, each starting at 0:00. A full-session checkpoint is saved before project creation and reopened afterwards. macOS only; companion helper required.



### Quick detection — skip the Main render

**Quick detection · audio track** is the default analysis method. Choose a full-length reference audio track, ideally a stereo recording containing the entire concert, then press **Detect songs**. Song Batch reads the visible audio pieces directly from their source files, including source offsets, cuts and timeline gaps. It does not bounce the Main mix or run channel/bus plug-ins. Track faders, clip gain and fades are not modeled, so the selected reference waveform may differ from the audible Main mix.

The graphical review, boundary editing and marker Keep/Replace options remain the same. Audition still plays the current Main mix in LUNA. A sparse instrument track can suggest false pauses; choose a suitable recording and review the result. If source audio is unavailable or a clip cannot be mapped directly, choose **Full mix detection · render Main**. Quick detection never silently starts a full render.

### Review boundaries on the waveform

The **Main mix overview** displays real peak data from the selected reference track or analyzed Main render. Gold lines mark proposed song starts and the final End; gray dashed lines show existing markers. Drag a proposed boundary to adjust it, or enter its time in seconds. Adjacent starts define the song ranges, and boundaries cannot cross.

Zoom from **1× to 16×** with **+ / −**, **Fit all**, the zoom menu or **Ctrl/⌘ + mouse wheel**, then scroll horizontally and click the waveform to audition that position in LUNA. The active song is highlighted with **Playing** and **Pause preview**; a paused song shows **Resume preview**. Stop clears the selection. Play/pause, Stop and the moving cursor help check transitions before creating markers. Arrow keys move the focused boundary by one second; Shift uses ten seconds and Alt uses 0.1 seconds. This is a coarse peak overview rather than a sample-level editor. Existing markers remain unchanged until you apply the reviewed proposal.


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
