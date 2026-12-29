# An experimental LMMS workflow update: live performance, MIDI, audio and song building

Hi LMMS community and developers,

I have spent many hours working with ChatGPT on an unofficial experimental version of LMMS. My goal was to make it easier to play ideas live, record them and build complete songs while keeping LMMS's familiar workflow.

The result is a set of new and improved features for live performance and hands-on song building: capture a performance made by muting tracks in a loop, recall mute scenes, add swing to a beat, record several MIDI or audio tracks, and control more of the workflow from a MIDI keyboard. There are also editing improvements and keyboard shortcuts intended to make everyday actions faster. I’ve tested parts of the Windows version along the way and would like to hear what other users and the developers think.

LMMS depends largely on volunteers, whose time is limited. I hope AI-assisted experimentation can help users test ideas and make requests more concrete, potentially reducing some initial implementation work. Reviewing, correcting, integrating and maintaining that work still takes effort; the LMMS team should decide what fits the project.

The test build reports **LMMS 1.3.0-alpha.2.65+4ea9cd4**. It is based on upstream commit `4ea9cd4cadc4ba71df57614bcf5ee3a44ec1ce44` (65 commits after the `v1.3.0-alpha.2` tag), with many additional local modifications. This is **not an official LMMS release**, a finished product or a submission that has already been reviewed by the LMMS team.

If any ideas fit LMMS, I would be happy to discuss making the changes available, either together or as separate pieces, according to the project's contribution and licensing requirements. AI helped explore, implement and initially test them, but its code is not automatically efficient, idiomatic or safe. I have started reviewing code quality, efficiency and real-time behavior; experienced LMMS developers would still need to assess the architecture, performance, tests and long-term maintenance. Honest feedback would be very welcome.

## The short version

- **Perform a song from a loop:** Start with a short loop, bring tracks in and out with their mute buttons, and capture the performance as a longer, editable arrangement with mute automation. An option can save the result as a separate song.
- **Recall mute scenes:** Save combinations of mutes and bring them back while playing. Scene changes can be queued, and changes made during a loop capture become part of the performance.
- **Play your mutes from the keyboard:** Use the number keys 0–9 (assigned in the order 1–9, then 0) and the Q–P keys for up to 20 tracks during a mute performance; hold Shift to queue a change for the end of the loop. Physical MIDI input remains available.
- **Give drums and MIDI parts some swing:** Adjust timing per pattern or per instrument/MIDI track without moving the stored notes. An optional setting also applies swing to recorded pitch bend and controller data.
- **Capture an idea after playing it:** Capture MIDI can recover recent playing, including Note Repeat, even if Record was not pressed first. A separate option can append captured loop passes after the song for review.
- **Record MIDI on multiple tracks:** Use the M button to choose which MIDI and instrument tracks receive live input and record together, with loop overdub. View and edit recorded pitch bend, multiple MIDI CCs and aftertouch in the Piano Roll.
- **Multitrack audio recording and recovery:** Record multiple armed audio tracks at the same time from separate interface inputs, with live waveforms, input gain and monitoring, and mixer or hardware-output routing. Completed takes get background recovery WAV copies after Stop. An initial two-track recording worked with my MOTU interface; the newer recovery workflow still needs a hands-on hardware test.
- **Edit and audition audio:** Preview a file before opening it; inspect and edit waveforms, reverse a clip or selected sections, adjust gain, normalize, time-stretch, and use fades and linked crossfades. Audio tracks can also load existing files.
- **Explore loops and slices:** Ask for a loop suggestion and adjust it by ear, or send an edited clip to SlicerT to play and export slices. Send a clip to AudioFileProcessor to play the sample at different pitches. Automatic loop and slice suggestions may need correction.
- **Control LMMS from your keyboard:** Assign Play, Stop and Record to MIDI controls and save the mappings as defaults. Record with or without a count-in; Note Repeat and Hold offer rates up to 1/64 for hands-on playing.
- **Build and edit faster:** Duplicate selected material, use the Song Editor eraser, select clips from the playhead with `Ctrl+Shift+End`, and let the view scroll while dragging a selection. Song markers and an Undo History window help navigate and review edits.
- **VST3 instruments and effects:** Use VST3 plugins directly in LMMS. Support is experimental and has been tested with a limited selection of plugins.
- **Explore more sounds and hardware:** Search plugin patches, control external MIDI devices from dedicated tracks, use the MIDI monitor, and try experimental MIDI Clock input/output.
- **Shape pattern arrangements:** Use pattern-specific row mutes to create variations from shared instruments, clear a pattern’s notes while keeping its instruments, and route active rows to a Mixer channel.

**This is a work in progress.** Some functions have been tested with my M-Audio Oxygen Pro Mini; others have only automated or simulated tests. Multitrack audio has had an initial two-track test with a MOTU Monitor 8, but needs further hardware testing. More detail and known limitations are at the end of each section and in the testing section.

> **Screenshot note:** These images show the working modified LMMS build, mostly in isolated test projects. The M-button menu is a working feature; its image is an AI-redrawn illustration based on a screenshot from my session, not a pixel-exact screenshot. Red outlines identify relevant controls and are not part of LMMS. Some images show only the relevant part of a window.

## 1. Song Editor and transport

![Song Editor with transport, capture controls and an audio track with MON](current-screenshots/01-song-editor-marked.png)

*The red outlines show the count-in, Capture MIDI and its buffer indicator, and mute-performance controls. The audio track includes AI, MON and AO; MON is disabled here because this isolated test uses a dummy audio device.*

![Current audio track with MON button](current-screenshots/27-audio-monitor.png)

*The current audio-track header includes AI, MON and AO. This close-up comes from an isolated test project with a simulated input.*

### Play, Stop, Record and controller defaults

**Why:** I wanted to control the transport from a MIDI keyboard without setting it up again for every song.

![Play controller connection settings with Save as default highlighted](current-screenshots/08-play-controller-marked.png)

*Example: right-click Play and choose “Connect to controller…” to open this dialog. The test image shows channel 1, CC 118 and the optional “Save as default” checkbox; the example was not saved to my real settings.*

- Play, Stop and Record can be assigned to MIDI controllers from their context menus.
- **Save as default** can store a transport assignment in LMMS’s general settings, so it is available in future sessions and new projects. Controller mappings can also be stored with a project.
- Some other global controls support defaults too; this is deliberately not offered for every track or plugin parameter, because projects can have different tracks and instruments.
- Pressing Stop a second time when already stopped returns to the start and sends MIDI sustain-off, all-notes-off and all-sound-off messages as a stuck-note safeguard.
- Ctrl+Home goes to the start of the song. Space has more consistent transport behavior; the waveform editor keeps its own audio-preview controls.

**Testing and limits:** I confirmed Play and Stop with the Oxygen Pro Mini, and confirmed that default assignments were retained. Different devices and controller modes should still be tested. The MIDI panic messages cannot guarantee that every external instrument will respond identically.

### Count-in and record modes

**Why:** When recording from a keyboard, a one-bar lead-in helps prepare for the first note.

- A count-in button enables or disables a one-bar metronome lead-in before recording.
- The Song Editor has recording actions for recording alone and recording with accompaniment. Recording begins at the current song position.
- A controller assigned to Record starts Song Editor recording with accompaniment, so existing notes continue to play. The same saved assignment can be managed from either Song Editor Record button. The two on-screen buttons still offer recording with or without accompaniment.
- Recording tracks show an indicator, and the Song Editor can display MIDI notes and audio waveforms while recording.

**Testing and limits:** Count-in and the transition to the metronome were tested during development. Timing and the first recorded note deserve further tests with different devices and audio buffer sizes.

## 2. MIDI tracks, input and simultaneous recording

**Why:** I wanted to arm several tracks and play or record them at the same time, without opening each Piano Roll separately.

![AI-redrawn illustration of the M-button menu with Oxygen Pro Mini MIDI input choices](current-screenshots/09-midi-oxygen-menu.png)

*AI-redrawn illustration based on my actual session. Right-clicking the circled M button opens this menu. The expanded submenu shows the Oxygen Pro Mini input ports and the option to rescan devices. The main menu also offers output devices, an input-channel filter and numbered output-channel choices; the list continues below the cropped edge.*

- The new **MIDI+ track option** creates a track intended for external MIDI devices. Internally it is an instrument track containing the MIDI-output instrument; it is not a separate audio engine track class.
- Each instrument track has an **M** button. Enabling several M buttons allows their selected MIDI inputs to be played and recorded simultaneously.
- The number on the button shows the MIDI **output** channel, for example `M1`; it is not the selected input channel. `M–` indicates the original output channel behavior.
- Right-clicking the M button provides input and output device/channel choices. A default MIDI input can be configured and applied to tracks.
- The Song Editor Record action records to enabled M tracks. It can continue beyond existing clip boundaries; in a loop, new notes are overdubbed and earlier passes can be heard while recording continues.
- Newly played MIDI notes also appear in the Piano Roll while Song Editor recording continues. Double-clicking a visible recording preview opens the appropriate Piano Roll without creating an empty clip. If no clip exists yet, LMMS shows a read-only live preview and opens the recorded clip after Stop; with an existing clip, newly recorded notes are overlaid until they are committed. The newly recorded notes become editable after Stop.
- Notes are displayed while recording; Stop completes notes that are still held. Sustain and pitch bend are handled by the recording path.
- Muting a track suppresses its sequenced notes while allowing live playing on the enabled M input. The M button controls whether the track receives live input.
- External MIDI tracks can store a program number and optional bank-select values for devices that support them.

**Testing and limits:** I tested playing several tracks and recording pitch bend. Simulated tests cover multiple tracks, Stop and loop overdub, but dense controller data and long recordings still need more stress testing. The external instrument must support the relevant bank/program messages; device-specific patch names are not automatically guaranteed.

## 3. Capture MIDI and Note Repeat

![Piano Roll toolbar with Capture MIDI, Repeat and Hold outlined](current-screenshots/02-piano-toolbar-marked.png)

*Close-up: Capture MIDI sits next to Repeat and Hold in the Piano Roll.*

### Capture MIDI

**Why:** Sometimes a good idea happens before pressing Record.

- Capture MIDI retrieves recent playing from enabled M tracks, including notes played with the computer keyboard or on-screen piano, and creates or updates MIDI clips.
- It includes notes and supported controller events such as pitch bend and CC. When the song is looping, it uses the last fully completed loop pass.
- The same Capture MIDI action is available in both the Song Editor and the Piano Roll, next to the Note Repeat controls.
- Captured data can include notes generated by Note Repeat. Capture can be used again for newly played material.
- In the Song Editor, the Capture MIDI menu shows **Capture last complete loop / recent MIDI** and **Capture all loop passes after the song**. The main button still captures the last complete pass when looping. The all-passes option appends played passes as linear, editable MIDI on the enabled M tracks, so earlier ideas can be inspected. The existing loop and arrangement are preserved; switch looping off to hear the appended material. This adds the captured MIDI, not a duplicate of the backing arrangement.
- A buffer indicator beside Capture MIDI shows the highest occupancy among enabled M tracks, including Note Repeat and MIDI played while stopped. It turns orange from 80%, red from 95%, and displays **MIDI overflow** when data loss is detected. Hover for details. It is an indicator of buffer capacity, not a guarantee that history survives transport or track changes.

**Example: collecting several takes from a short loop**

1. Enable the M buttons on the tracks you want to play. Start the song loop and play a few ideas; you can begin after the loop has already repeated several times.
2. Choose **Capture all loop passes after the song** from the Capture MIDI menu. LMMS places the captured MIDI passes, including any current partial pass, in editable clips after the end of the existing arrangement. Empty leading loop rounds are skipped where applicable. The backing arrangement is not copied, and the original loop remains enabled.
3. Stop and press Play again, then keep experimenting. Choose the same capture menu option again before restarting playback once more. The next captured passage is appended after the furthest existing clip across the arrangement, rounded up to a bar boundary, so there may be a gap. Previously created capture clips remain in place; cloning the track is not required.
4. Turn the loop off to hear the captures outside it. Use Undo/Redo for the grouped linear capture operation. Capture can also be performed after Stop, provided it is done before the next Play.

**Important:** this example refers to the menu option, not the main Capture MIDI button, which normally uses the last completed loop. Already created clips remain in the song, but uncaptured loop history can be replaced when Song playback is started again. Playing while stopped has a separate capture buffer. Disabling an M button clears that track's capture history. The buffers are finite, so capture worthwhile material before they fill.

**Testing and limits:** Automated tests cover computer-keyboard capture while stopped and in a song loop, multiple enabled tracks, disabled tracks, pitch bend, multiple CCs, Note Repeat, the last completed loop and linear capture across several loop passes, including sustain and undo/redo. The buffer is finite; if a capture is incomplete, conflicts with clip boundaries, or the playback position/loop changes in an unsupported way, LMMS reports this instead of silently inserting a partial result. Capturing is unavailable during recording and while playing a non-song clip. Further long-running and physical-controller testing is welcome.

### Note Repeat and Hold

![Instrument functions tab with Repeat, Hold and rate outlined](current-screenshots/22-note-repeat-track-marked.png)

*The red outline shows the Note Repeat controls in the instrument functions tab; the same controls are also available in the Piano Roll.*

**Why:** A quick MPC-style repeat is more direct for this use than configuring the arpeggiator every time.

- **Repeat** repeatedly plays a held note at the selected musical division, with rates through **1/64**.
- **Hold** can keep the repeat going after releasing the key. Controls are available in the Piano Roll and instrument/arpeggiator-related window.
- Repeated notes can be recorded and can also be included in Capture MIDI.

**Testing and limits:** I have tested the feature with both the laptop keyboard and the Oxygen. Earlier keyboard-focus and accumulated-sound problems were addressed and subsequently reported as working. Other instruments, MIDI routing setups and sustained use should still be tested.

## 4. MIDI controller data in the Piano Roll

**Why:** I wanted to see and correct pitch bend and movements of multiple hardware sliders after recording.

- Pitch bend, MIDI CC and aftertouch can be recorded and shown in controller lanes beneath the notes.
- Different recorded CCs can be selected for display. Controller data can be edited; the existing erase tool, selection followed by Delete, and a context-menu clear action provide ways to remove data.
- Undo/redo is available for supported edits. CC messages can also be sent through to external MIDI devices.

**Testing and limits:** More than one CC, loop recording and sustain have automated coverage; I tested simultaneous cutoff and resonance controls with a synth. MIDI has additional message types and device-specific behavior, so this should not be read as a claim that every possible MIDI message is recorded or editable.

## 5. MIDI monitor, reconnect and MIDI Clock

### MIDI monitor and device rescan

- A MIDI Monitor shows incoming messages and can display clock information, which helps identify what a keyboard or controller actually sends.
- Windows MIDI menus include a **Rescan devices** action. A previously selected device can be reconnected after it becomes available again.

**Why and limits:** This helps diagnose a disconnected controller or an unexpected CC. I had to unplug/reconnect my Oxygen and rescan once; automatic reconnection is not presented as universally reliable. Device names and availability depend on the backend and driver.

### MIDI Clock input and output — experimental

**Why:** I wanted LMMS to synchronize with hardware in either direction.

![External MIDI Clock input dialog with the follow and wait-for-Play options outlined](current-screenshots/03-midi-clock-input-marked.png)

*The input dialog includes the follow option and the optional wait-for-Play behavior.*

- The experimental output sends MIDI Clock and transport information to a chosen MIDI output.
- The experimental input can follow an external clock and transport. The interface displays the external tempo while following; the saved project tempo is kept separately.
- **Wait for Play when recording from stop** is intended for devices such as my Oxygen Pro Mini, where pressing Record alone did not start the needed clock in my setup. With the option on, Record prepares the recording and asks for Play; playback starts recording when a usable clock is received. Stop cancels the pending operation. With the option off, an already usable clock can allow recording without that extra prompt.
- Local and external transport behavior depends on the selected mode and incoming messages; this prototype does not claim to behave exactly like another DAW’s slave mode.

**Testing and limits:** I tested the Oxygen’s arpeggiator following LMMS MIDI Clock output and tested several external-input/Record/Stop scenarios. There were intermittent device and follow-state issues during development, so reconnection, dropout recovery and the checkbox states need continued testing. A timing-sensitive clock test failed in one full test run and passed both individually and in a repeated full run; the cause remains unconfirmed. If MIDI messages are lost because the bounded input queue overflows or is heavily contended, follow switches off to avoid continuing with an unreliable clock; the dialog now explains how to retry. Clock accuracy, jitter and phase over long sessions have not been comprehensively measured; loop position, audio recordings and tempo-synchronized plugins need more hardware testing. The feature remains experimental.

## 6. Audio tracks and multitrack recording

![Audio track showing AI, MON and AO controls](current-screenshots/27-audio-monitor.png)

*The current audio-track controls provide input selection and recording (AI), live input monitoring (MON), and output routing (AO). This image uses a simulated input in an isolated test project.*

**Why:** I wanted to record several inputs at once and optionally route tracks to physical outputs or an external mixer.

- The former **Sample track** is now labelled **Audio track**, because it can be used to record audio as well as import and play audio files. This is a broader name for the existing track type, not a second, incompatible track type.
- **AI** enables recording and selects an input channel or pair. **AO** selects the LMMS mixer, an individual mono hardware output or a stereo output pair. A mono output averages the track's left and right signals; opposite-phase stereo material may partly cancel. Direct hardware outputs bypass the LMMS mixer. Device selection is made in the audio settings; the track control chooses the channel within the device. For PortAudio, the menus use the channel counts of the active stream, which may differ from newly saved settings until the audio engine restarts. Output choices are stored in the project; older projects without a mono setting retain their stereo routing.
- **Instrument audio outputs:** Instrument and VST tracks in the Song Editor also have an AO control, with the same mixer, mono and stereo choices. Track effects are processed before direct output; direct hardware routing bypasses the LMMS mixer. The selection is saved with the song, can be undone and is not included in instrument presets. It controls audio, independently of the MIDI output device. Existing tracks default to the LMMS mixer. Automated tests cover routing, effects, project persistence and undo/redo; physical output routing still needs hardware verification.
- **Missing-interface fallback:** If the preferred output cannot be opened, this build can temporarily use the system-default output via SDL without replacing the saved device, backend or channel settings. It also attempts to open the explicitly selected input when SDL finds exactly one device with the same name; otherwise capture remains unavailable rather than silently using another microphone. During fallback SDL supports up to two input channels, and its active sample rate and buffer can differ from the preferred settings. A status message and the AO control identify fallback and unavailable routes; saved routes are not automatically reassigned. Reconnect the interface and restart LMMS to retry the preferred configuration. If no fallback output can be opened, LMMS still reports an audio setup failure. Automated tests cover a matched input, missing input, missing devices and fallback failure, including retention of 24-channel preferences. An isolated Windows test opened the selected Realtek input and default output; it did not verify recorded audio or audible playback.
- Recording settings include mono/stereo and WAV formats including 16-bit, 24-bit and 32-bit float. A 48 kHz / 24-bit preset is available for new configurations/tracks; the engine’s sample rate is configured globally.
- **Input monitoring:** The opt-in **MON** button on each audio track routes its selected input through the track while stopped, playing or recording, including the track's volume, effects and output selection. It is off by default, is not saved with the project and stops feeding live input during export. The input selection is held constant during a take. Enabling hardware and software monitoring together can double the signal or cause feedback.
- **Input gain:** Each audio track has a separate input-gain control from −24 to +24 dB in the AI menu and audio-track window. It changes the recorded and monitored input, while the existing track volume controls playback. The default is 0 dB; the setting is saved in the project and supports undo/redo. Gain changes are smoothed over the audio block. Software gain cannot undo clipping that already happened at the interface, and integer WAV recordings can clip if amplified too far.
- **Recognizable recorded files:** On a normal project save, recorded clips are written as WAV files to a `<project name>_audio` folder next to the project. New filenames start with the project name, recording date and track name at save time, followed by a content-derived unique code. Renaming a track after recording and before saving makes the saved filename easier to recognize. Keep the project and its associated audio folder together when moving them.
- **Automatic recovery after Stop:** Once each recorded take is finalized, an independent WAV recovery copy is written in the background to `audio-recording-recovery` inside the LMMS working directory. A save failure is reported. This folder is separate from the existing `recover_audio` folder used by project autosave. Recovery WAVs can be imported, but do not by themselves restore the arrangement or track positions.
- **Review and clean up recovery copies:** **Tools → Manage audio recording recovery** lists these copies. Select one to preview it, or open the recovery folder; select one or more to move them to the recycle bin after confirmation. No copies are automatically deleted, including after saving. An imported recovery file may still be used by another project, so review it before removing it. Preview stops on selection change or when the window closes; decoding is done in the background and is limited to 256 MiB of decoded audio.
- A live waveform can be displayed during recording, and completed audio clips display their waveform.
- The audio-file chooser has **Preview** and **Stop** buttons, so a selected file can be auditioned before opening it. Preview stops on file change or when the dialog closes. I confirmed that preview worked in an interactive listening test; automated tests also cover the controls and cleanup.

![Audio file chooser with the Preview button outlined in red](current-screenshots/31-audio-file-preview-marked.png)

*The file chooser shown with a temporary example WAV. The red outline marks Preview, which starts playback only when requested.*

![Audio recording recovery manager with selected file and preview controls](current-screenshots/33-audio-recording-recovery.png)

*The recovery manager uses example files from an isolated test. A selected recording can be previewed, and selected recovery copies can be moved to the recycle bin after confirmation.*

![PortAudio settings configured for the MOTU Monitor 8](current-screenshots/28-motu-portaudio-settings.png)

*My MOTU settings during testing: the PortAudio/WASAPI input and output were each configured for 24 channels, at 48 kHz. Track menus select channels within the active stream; they currently offer up to 16 inputs and the available mono or stereo output choices. Channel availability depends on the active device and configuration.*

**Testing and limits:** With a MOTU Monitor 8, I recorded two tracks for about 1 minute 16 seconds, tested input/output selection and the earlier recording-only monitoring mode. I also recorded with the laptop's Realtek microphone using WASAPI. The newer MON button worked in an initial hands-on test and has automated coverage; more devices and transport states need testing.

Dummy-backend tests recorded eight mono tracks for 30 seconds, sixteen mono tracks for 10 seconds and eight stereo pairs for 10 seconds at 48 kHz. They saved and reopened projects and checked each track's start, middle and end. Other tests cover mono summing, separate mono/stereo routes, project restoration and undo/redo. None establishes physical MOTU socket routing, real-device timing or dropouts. More hardware tests are needed for routing, input combinations, synchronization, playback accuracy and long recordings. Recording buffers audio in memory until Stop, so long or many tracks can use substantial RAM and cause dropouts. Device support and channel counts vary; avoid relying on this prototype for important recordings.

**Recovery limits:** The new recovery WAV is written only after a take finishes, so a crash during recording or before its background write completes can still lose the take. Automated tests cover recovery copies for multiple simulated inputs, WAV formats, names, project save/reload, preview audio and stopping, and moving a selected temporary copy to the Windows recycle bin. The new recovery flow has not yet been verified with the MOTU or tested for long-duration writes, disk-full conditions and sudden shutdowns.

**Engineering note:** The file write runs on a worker, but preparing and submitting a recovery job occurs as an audio-recording handle is finalized and can involve allocation and locking. This path still needs real-time review and testing under load; the background write alone does not establish real-time safety.

## 7. Audio clip editing, fades and crossfades

![Audio waveform editor with editing controls outlined](current-screenshots/04-audio-editor-marked.png)

*The current waveform editor, shown with example audio and a selection. Red outlines identify the loop suggestion, SlicerT and AudioFileProcessor, selection, reverse, gain, normalize, undo/redo, clipboard and time-stretch controls.*

**Why:** After recording, I wanted to inspect and edit the audio without leaving LMMS.

- The waveform editor provides selection, zoom, horizontal scrolling, a timeline and a resizable/maximizable window.
- Play, Pause and Stop preview the opened clip. Space controls the preview; Home/End and Ctrl+plus/minus provide navigation and zoom.
- Select and remove regions, keep the region between loop markers, or copy/cut/paste audio. **Keep selection** removes the audio outside the selected sections and joins the retained sections. **Set loop to selection** moves the preview-loop markers to one contiguous selection; it does not change the audio or automatically enable looping. Both actions support undo/redo while the editor is open. Paste inserts at the chosen position and shifts the rest of the edited clip.
- **Reverse clip** reverses the entire opened clip. **Reverse selection** independently reverses each selected range within the opened clip, leaving the rest unchanged. Both support undo/redo and require playback to be stopped. I tested whole-clip reverse interactively. Multiple selected ranges, already-reversed and trimmed clips, and preservation of gain and fades have automated coverage; interactive listening and edge-case testing for selection reverse are still needed.
- **Suggest loop** compares repeated rhythmic energy patterns and proposes preview-loop boundaries when it finds a sufficiently strong match. The suggestion can be undone and adjusted manually. It does not change the Song Editor loop or automatically enable preview looping.
- **Open in SlicerT** creates a new instrument track with an embedded copy of the edited audio, including clip gain, reverse and fades, at its original sample rate. SlicerT suggests slices, which can be adjusted and played via MIDI. The new track supports undo/redo and survives saving and reopening the project. Track effects and the adjacent side of a crossfade are not included in this single-clip copy.
- **Open in AudioFileProcessor** creates an instrument track containing the edited clip, so it can be played at different pitches with a MIDI or computer keyboard. The audio is embedded at its original sample rate; gain, reverse and clip fades are included. The source clip's name is shown on the instrument track and in AudioFileProcessor; an unnamed recording gets a label based on its source track and song position. Like the SlicerT copy, it excludes track effects and the other clip of a crossfade. I confirmed that playing it with my keyboard works. Undo/redo and project reload have automated coverage; more instruments, keyboard setups and listening tests remain useful.
- SlicerT's **Export slices** menu saves separate 32-bit float WAV files in a newly created folder. It can also add the files as rows in the Pattern Editor or as separate audio tracks at the start of the song. Pattern rows are shared across patterns. Undo/redo applies to added tracks, not to the exported files; keep the folder with the project when moving it.

![SlicerT with the new Export slices button outlined](current-screenshots/32-slicert-audio.png)

*The red outline marks the new Export slices menu. The MIDI button, which copies a note pattern to the clipboard, was already available in SlicerT.*
- Clip gain and normalization are available. Undo/redo buttons and keyboard shortcuts are provided for supported edits.
- An audio clip can be split from its context menu. Fade-in and fade-out handles on the Song Editor clips can be adjusted, including their curve shape.
- Overlapping clips can be crossfaded; the two sides can be adjusted as one linked transition.

**Testing and limits:** The source audio is preserved by the editing approach. Region operations use song-tick boundaries rather than providing full sample-accurate editing. Some operations have size, sample-rate, overlap or fade-boundary restrictions; the editor reports unsupported cases. Copy/paste uses an internal clipboard, and a large edit can use substantial memory. I have tried the crossfade interactively, but more listening and edge-case tests are needed.

If a fade prevents **Keep selection** from removing the surrounding audio, the editor reports the restriction and retains the original selection and clip. An automated GUI test covers this case.

**Testing and limits for slicing and loop suggestions:** I opened audio in SlicerT and confirmed that its MIDI button copies notes into the Piano Roll. I also obtained and played a loop suggestion from a rhythmic recording; other recordings, including spoken words, did not yield a proposal. The proposal is based on approximate rhythmic repetition, with periods between roughly half a second and eight seconds; it needs at least two matching repetitions and may suggest a musically unsuitable period. It does not reliably identify every loop or find sample-perfect, click-free boundaries. Audio prepared for SlicerT is currently limited to 32 MiB of sample data and is embedded in the project. SlicerT's automatic slices can need manual correction. Its analysis now handles silence and opposite-polarity stereo without cancellation. Automated GUI tests cover synthetic repeated rhythms, silence, opposite polarity, non-overwriting WAV exports, loading into both destinations, undo/redo and project reload. More real-world material, audio listening, unusual file paths, long samples and performance tests are needed.

A broader GUI regression run after these changes passed 95 tests, with six optional tests skipped. A further focused test passed with SlicerT itself inside the Pattern Editor. These are automated checks, not a substitute for an interactive listening test.

## 8. Time stretching and loop tempo

**Why:** Imported loops and recordings are often at a different tempo from the song.

![Time stretch settings with original and target BPM](current-screenshots/23-timestretch-bpm.png)

*The BPM tab lets you enter the original audio tempo and the desired target tempo.*

![Time stretch settings with a target length in bars](current-screenshots/24-timestretch-length.png)

*The length tab lets you set a new duration in bars. Both examples come from an isolated test project.*

- An offline, pitch-preserving stretch is available from the audio workflow and for supported samples in the Pattern Editor. It can use source and target BPM or a target length.
- For suitable imported loops, the prototype attempts to identify tempo using available metadata, a BPM in the filename or audio analysis; a source tempo can also be corrected manually.
- Sample-browser preview can attempt to follow song tempo. The user can control whether imported loops are synchronized.

**Testing and limits:** Tempo detection is an estimate and can be wrong, including half/double-tempo results. Not all files have usable metadata or enough rhythmic information. One-shot/short/unknown audio may stay unchanged; preview stretching has duration limits. Stretching uses SoundTouch, is not a full real-time warp engine, and has a limited ratio per operation. Tempo changes can require a background re-render, so a clip may temporarily play the previous render; the original source may be needed for later adjustments. Real-world samples and audible quality need more testing.

## 9. Build a song from a loop

**Why:** I like looping a few bars and building a longer track by muting and unmuting parts live.

### Capture loop mute automation

> ![Active loop capture with mute-scene controls and numbered track keys outlined](current-screenshots/25-mute-scenes-track-keys.png)

*During this isolated test capture, the red outlines highlight the mute-scene controls and track keys. The amber 2 indicates a mute change queued for the loop boundary.*

![Song Editor toolbar showing the mute automation and loop capture buttons](current-screenshots/01-song-editor-marked.png)

*The overview shows the mute automation, Capture loop and new-song controls, as well as an audio track with AI, MON and AO.*

- While a song loop plays, mute changes can be captured as a performance.
- On Stop, the captured material can be turned into a longer editable arrangement with mute automation. An additional option can create a **separate song** from the capture.
- A duration display helps show how long the performance has been running. In the Song Editor, number keys and the Q–P letter row can toggle the first 20 eligible tracks while the mute performance is running. Hold Shift to queue a toggle for the end of the current loop; the track's key indicator turns amber while waiting. Press the same Shift-key again to cancel it. A loop must be enabled. Hardware MIDI input remains available.
- On Windows, a native-input workaround handles number-row shortcuts when a layout produces symbols or dead keys, while leaving text fields and AltGr alone. Simulated Windows messages, repeat handling, a dead-number key and an AZERTY key passed tests; physical keyboards, other layouts and operating systems still need testing.
- An earlier physical Shift+6 test crashed because the Windows event dispatcher supplied a null result pointer. The handler now checks it, and an automated dead-key regression passes through Qt's event queue without crashing. The corrected build still needs a physical-keyboard retest.

**Testing and limits:** I tested captures lasting several minutes and confirmed that the automation extended to the end of the resulting track. The result remains editable; it is not a rendered audio file. Some multi-track operations cannot necessarily be reversed in one Undo, so save a copy before experimenting. Separate-song save/error handling and complex projects need further review.

### Mute automation and duplicate selection

- A separate **Mute automation** action prepares automation tracks for eligible track mutes, useful when building a linear song manually.
- **Duplicate selection** copies material directly after the selection, making it easier to extend a loop into a longer arrangement. A rectangle selects and duplicates whole clips; a selection made on the timeline preserves its exact time range, including any gaps. The loop points and loop playback setting are preserved; switch looping off when you want to hear the full arrangement.
- If the destination is occupied, LMMS warns before copying and explains that deleting a long clip removes the whole clip. If clearing the destination also clears the original selection, Duplicate now asks the user to select the source clips again instead of silently doing nothing.
- **Select from the playhead:** In the Song Editor, `Ctrl+Shift+End` selects clips across tracks starting at or after the song playhead, including clips beyond the visible area. Clips that start before the playhead are not split or selected by this shortcut.
- **Automatic scrolling while selecting:** When dragging a selection near the left or right edge of the Song Editor, the timeline scrolls in that direction. This makes it possible to extend a selection across a long arrangement without zooming out excessively.

**User test:** I tested both `Ctrl+Shift+End` and horizontal scrolling while dragging a selection; both worked in the test version.

**Limits:** Duplication and automation setup have conflict and undo limitations; the destination may need to be empty. Capture and ordinary mute automation serve different workflows, so both remain available.

**Known issue:** One project became unresponsive after repeated Duplicate attempts. A later test with 420 simple MIDI clips passed, but the original cause remains unknown.

## 10. Pattern Editor changes

**Why:** I wanted to clone a beat and use its hi-hat, clap and snare in different pattern tracks without the mute choices changing every clone.

![Pattern Editor showing pattern-specific P mute buttons](current-screenshots/34-pattern-editor-p-mutes.png)

*The red outlines mark the P buttons. In this example, Clap and Snare are muted only in the current pattern, while Hi-hat remains active. The speaker button to the left mutes the shared row in all patterns.*

- Pattern rows have two distinct mute concepts: **Mute in all pattern tracks** and **Mute in this pattern track only**. This allows different pattern variants to share instruments but use different row mutes.
- A clear-pattern action clears the notes/steps and MIDI controller events of the current pattern across its rows while keeping instruments and samples loaded. Undo/redo is supported. The same action is available from the Pattern track's right-click name menu and gear menu, targeting that track even if another pattern is open in the Pattern Editor.
- A time-stretch action is available for supported sample instruments from the pattern workflow.
- The Pattern-track operations menu can route unmuted instrument/sample rows with content to an existing or new Mixer channel. Before changing routing, a confirmation lists the current channels and other patterns using the same rows. The routing applies to the shared instrument rows, including live input, rather than independently to only that Pattern-track. The routing changes support grouped undo/redo; if the action creates a new Mixer channel, Undo leaves that channel in place. Changing a P mute later does not automatically change routing.
- A Pattern-track volume knob controls the shared Mixer-channel fader when all active rows route to the same non-master channel. Its right-click menu includes the same row-routing options and the normal control actions. If the rows have mixed destinations, no active content or only the master destination, the knob cannot change the volume; use the routing menu to select a channel first. Moving the knob changes that entire Mixer channel, including other patterns or tracks that use it.

**Limits:** Pattern tracks share the Pattern Editor’s instrument rows; a local pattern mute is different from muting that shared instrument everywhere. The new knob is linked to a Mixer channel and is **not an independent per-pattern audio stream**. It follows current active rows, so muting a row can change whether there is a single shared destination.

## 11. VST3 support — work in progress

![Instrument browser with several VST3 instruments, including VirtualJV](current-screenshots/07-vst3-instruments.png)

*The VST3 instrument browser showing installed instruments, including VirtualJV and ro-mono-303.*

**Why:** Native VST3 hosting makes more instruments and effects accessible without always inserting an intermediate host.

**Why it is still a work in progress:** VST3 support has only been tested with a limited number of plugins so far. More testing is needed across different instruments and effects, operating systems, project configurations and extended sessions before broader compatibility can be assessed.

- The prototype has a VST3 scanner, instrument and effect integration, and plugin browsing/loading. The screenshot above is the instrument browser; effects are selected through the effects workflow.
- Plugins exercised so far include **VirtualJV, Dexed, Surge XT and ro-mono-303** as instruments, and **ValhallaSupermassive and FB Delay** as effects. The depth and type of testing differs for each plugin; see the details below.
- Where a plugin exposes a program list, its patch selector can be searched and connected to a MIDI controller. Search results update while typing; the arrow keys select matching patches immediately. The search applies to the selected bank. External MIDI-output tracks also provide program change and optional bank settings for devices that support them.

| Patch search and selector | Searching for “bass” |
| :---: | :---: |
| ![VirtualJV panel with search and patch selector highlighted](current-screenshots/21-vst3-patch-search-marked.png) | ![VirtualJV patch search showing bass results](current-screenshots/26-vst3-patch-search-results.png) |

*The left image highlights the search field and selector in an isolated test project. The right image shows actual search results from my LMMS session.*

- A patch-controller assignment can be saved as a shared default for new VST3 instruments, VeSTige/VST2 instruments and external MIDI-output tracks. A project-specific assignment takes priority, and disabling M blocks that track's patch-controller input. The default does not cover LMMS's file-based built-in instrument presets. A host such as Element may expose a different preset list from an instrument loaded inside it.
- The search and LMMS's program selector show what the plugin actually exposes to the host. A plugin's own preset browser may contain additional banks or names that are not exposed as VST3 programs. A plugin may also react to the same MIDI CC itself, independently of a host assignment.
- VST3 defines a way for plugins to expose program lists and related information to a host. This implementation uses exposed program information where supported; it cannot assume that every instrument exposes its internal preset browser, ROMs or banks through that mechanism. The TyrellN6 folder preparation below is a plugin-specific workaround, not a universal discovery mechanism for all VST instruments.
- The host passes tempo information to plugins, allowing tempo-dependent behavior where supported.
- An isolated Windows test of the installed **ro-mono-303** VST3 covered loading, note output, sustain, three instances, parameter save/restore and reconfiguration. Its native editor attached and detached twice in a hidden test window. The host received no standard program list; the plugin may still have its own presets. A hands-on interface and audio-routing test is still needed.

**TyrellN6 example:** TyrellN6 showed generic `Program 0`–`Program 127` entries to the host while its own browser showed factory presets and its `MIDI Programs` folder was empty. A separate experimental copy arranges all 669 installed presets into ten MIDI-program banks, exposes their names by category and lets a mapped controller step across banks. It waits for bank changes, checks names against the plugin and briefly silences loading transitions. I confirmed patch selection in the test version; automated tests checked all names and positions, two instances, rapid controller changes and saving during a transition. The original installation is untouched and the separate VST3 must be loaded explicitly. Search covers the selected category. Physical Oxygen use across banks, other installations and audio backends, and long-term compatibility still need testing. Earlier direct preset-file loading was unreliable and is not included.

**Testing and limits:**

- I heard VirtualJV, opened its interface, and tested Dexed and a VST3 effect. Isolated tests also used Dexed, Surge XT and ValhallaSupermassive. Dexed and VirtualJV patch selection responded to simulated MIDI and survived project reload. FB Delay followed simulated tempos of 100 and 200 BPM in an impulse test, not a physical MIDI Clock test.
- In seven accelerated ro-mono-303 starts inside the sandbox, two produced silence; six later runs with access to the plugin's normal environment produced output. The cause and relevance to normal use remain unknown.
- In a fast offline test with ROM access, both the original and my modified VirtualJV produced a silent first note but an audible second. Both exposed preset names, and previous and current LMMS host interfaces behaved alike. I have not noticed this in normal use. Earlier Pedalboard tests also showed first-note silence under some startup conditions; its cause and relevance to real-time playback are unknown.
- An Element/VST2 → VirtualJV/VST3 export test was silent when configured and export sample rates differed, in both regular and modified LMMS; matching rates produced audio. The cause and applicability to other plugins are unverified.
- Plugin program and bank exposure varies; VirtualJV ROMs may appear as a flat list. Earlier GUI hangs need investigation. The scanner runs separately, but loaded plugin processing and interfaces are not fully isolated. Compatibility, threading, offline export and cross-platform behavior need developer review.

**HostChecker:** In isolated Windows tests, Steinberg's VST3 Host Checker exercised discovery, processing, MIDI notes, state restoration, reconfiguration and hidden editor attachment. It identified a missing optional interface-reporting interface; after the host was updated to report its interfaces, that diagnostic disappeared. A warning remains for the direct component/controller connection, which the SDK permits. In a follow-up with a separate processing thread, hidden editor and three load/cleanup cycles, messages reached the controller and no thread errors were reported. Failed or partial connections are now detected and rolled back, retaining the existing instrument if replacement fails. These checks are not a compatibility certification or proof of thread safety; the instrumented diagnostic copy performs file I/O and cannot measure real-time performance.

The VST3 host is imported/adapted from `Rolandjg/lmms-but-better` at commit `e3fe0a8d9579310b26cfd2fd6ecce89d47ed3ae5`; its provenance and third-party licenses need review before any upstream contribution.

## 12. Usability improvements

- The Song Editor and Piano Roll default layouts were widened to make room for the extra controls. Existing projects may retain their stored window geometry.
- A Song Editor eraser uses the same icon as the Piano Roll: click a clip to remove it, or use Undo to restore it. Clicking empty space in this mode does not create a clip.
- A recording indicator shows which tracks are actively recording.
- Audio input/output controls and MIDI controls were aligned and given clearer device/channel menus.
- Keyboard transport/navigation and audio-editor focus behavior were improved; manual scrolling while a song is playing was also addressed.
- **Help → Preview features and help** describes the added workflows, selected keyboard shortcuts and their limitations. The About dialog and window title identify this as an unofficial preview; the upstream LMMS version remains visible.
- **View → Undo History** opens a project-history window with the current position and Undo/Redo buttons. LMMS currently stores object snapshots rather than descriptive action names, so entries identify the affected objects; unavailable objects may be skipped. Some editors, including the waveform editor, have separate undo histories. The view does not yet jump directly to a selected step.

![Undo History showing a selected change and the current position](current-screenshots/26-undo-history.png)

*This isolated test project shows four audio-track changes. The selected row and current position use separate high-contrast backgrounds.*

Small screens, accessibility, translations, keyboard focus and layout across operating systems still need review.

## Keyboard shortcuts used in the updated workflows

These are the relevant additions, changes and existing shortcuts used with the features above; this is not a complete list of all LMMS shortcuts. Actions depend on the active editor and keyboard focus.

| Shortcut | Where | Action |
| --- | --- | --- |
| `Space` | Song, Pattern and Piano Roll editors | Toggle the active editor’s playback. Text-entry fields and file-browser controls keep their normal behavior. |
| `Ctrl+Home` | Main LMMS interface | Move the song playhead to the start. Plain `Home` keeps its editor-specific behavior. |
| `Ctrl+Shift+End` | Song Editor | Select clips starting at or after the song playhead across tracks, including clips outside the visible area. |
| `1`–`9`, `0`, then `QWERTYUIOP` | Song Editor during an active mute-performance workflow | Toggle up to 20 eligible tracks. Hold Shift to queue the toggle until the loop ends; press the same Shift-key again to cancel. Text entry and Ctrl/Alt/Meta shortcuts are excluded. |
| `Ctrl+A`, `Ctrl+C`, `Ctrl+V` | Song Editor | Select clips, copy the selection and paste relative to the song playhead, subject to track and destination validity. |
| `Delete` or `Backspace` | Piano Roll | Delete selected notes; when controller data is selected, clear that selection. |
| `Space` | Audio waveform editor | Play or pause the opened clip’s preview. |
| `Home` / `End` | Audio waveform editor | Seek the preview to the beginning / end. |
| `Ctrl++` or `Ctrl+=` / `Ctrl+-` | Audio waveform editor | Zoom in / out. |
| `Ctrl+C`, `Ctrl+X`, `Ctrl+V` | Audio waveform with focus | Copy or cut a selection, or insert copied audio at the preview playhead. Cut closes the gap in the edited clip. |
| `Delete` | Audio waveform with focus | Remove the selected audio and close the gap in the edited clip. |
| `Ctrl+Z` / `Ctrl+Y` | Project and supported editors | Undo / redo supported project edits; audio-editor buttons provide the same actions. Text-entry controls retain their own editing behavior. |

## Swing, mute scenes and song markers

![Song Editor with the eraser, mute-scene buttons and song markers](current-screenshots/12-mute-scenes-markers.png)

*The Song Editor toolbar includes the eraser. The second toolbar shows the prototype mute-scene and marker controls; the yellow labels mark song positions. The audio track shows MON disabled because this isolated test uses a dummy audio device.*

![Active loop capture with scene buttons and track keys](current-screenshots/25-mute-scenes-track-keys.png)

*During loop capture, scene controls and track keys are outlined. The audio track remains visible with AI, MON and AO.*

### Pattern swing

![Pattern Editor showing swing amount and subdivision](current-screenshots/19-pattern-swing-toolbar.png)

**Why:** Give drum patterns a less rigid feel without moving or rewriting their notes.

- A per-pattern Swing control changes note timing during playback, with a choice of eighth, sixteenth or thirty-second subdivisions. Notes played between grid points receive an interpolated shift rather than being quantized. Zero keeps the original timing; changing the setting does not alter the stored notes.
- Pattern clones can have independent settings; the value is stored with the project and supports undo/redo. An approximate MPC-style timing comparison is available in the swing control tooltip (50% straight to 75% maximum), while clip-note playback is scheduled at sample offsets instead of only whole MIDI ticks.
- **User test:** I have tested note swing in the Pattern Editor with controller and pitch-bend swing disabled; that worked for me. This does not confirm the controller or external-MIDI paths.
- **Current limits:** audio clips, groove templates and MIDI-file export do not yet apply this swing. MIDI export retains the original note timing; the sound and timing also depend on the instrument and output backend.

### Swing on individual MIDI and instrument tracks

![Track swing controls outlined in the instrument functions tab](current-screenshots/20-track-swing-marked.png)

*The red outline shows the track swing amount, subdivision and optional CC+Bend control.*

- Individual Song Editor instrument and external MIDI tracks have a track-swing amount and a choice of 1/8, 1/16 or 1/32 in the instrument functions tab. Existing projects default to zero, and settings are saved with the project.
- Swing changes the playback timing of clip notes without moving the stored notes; live MIDI remains direct. Pattern Editor instrument tracks continue using the pattern's swing rather than combining two settings. Changing an instrument preset preserves the track setting.
- An optional CC+Bend switch, off by default, applies a monotonic time mapping to recorded pitch bend, MIDI CC and aftertouch during playback. Sustain releases that would otherwise move past a clip or active loop boundary are kept inside it. Original events and live MIDI remain unchanged. The setting is saved in the project and supports undo/redo.

- **Current limits:** controller data is channel-wide and is time-warped, not attached to individual notes; its timing is calculated below tick resolution and passed with sample offsets where supported; an automated VST3 fixture confirms pitch bend and CC reach that test plugin at the requested offsets. Actual precision depends on the instrument and output backend. Freely played off-grid notes now receive an interpolated timing shift without quantization. Existing clips with swing can therefore sound different from previous test versions. The external MIDI backend and hardware can add timing imprecision. MIDI-file export keeps the original event timing. Physical external MIDI equipment and additional plugins still need testing.

### Mute scenes

> ![Mute scenes and numbered track keys during loop capture](current-screenshots/25-mute-scenes-track-keys.png)

*In this example, two named scenes—“Intro” and “Break”—appear in the Song Editor. The scene buttons and the numbered track keys can both be used during a loop capture.*

![Song Editor overview with the mute-capture toolbar actions](current-screenshots/01-song-editor-marked.png)

*The overview shows the same scene buttons, the marker controls and an audio track with AI, MON and AO.*

**Why:** Save combinations of track mutes and recall them while building an arrangement from a loop.

- Save and name scenes from the Song Editor; for example, create an **Intro** scene and a **Break** scene with different combinations of muted tracks. Recall either scene immediately or schedule a change for the next bar or loop boundary. The waiting scene shows an indicator.
- Right-click a scene to update, rename, delete or assign its recall to a MIDI controller. Scenes refer to stable track IDs, so track reordering or cloning does not silently retarget them. Settings and assignments are stored in the project.
- Mute changes made by a scene during Capture loop are recorded as part of the performance. Undo/redo is available for scene edits; capture continues to use its existing arrangement and undo behavior.
- **Needs further testing:** real MIDI devices and rapid controller presses, larger projects, and interaction with existing mute automation or separate mute controllers.

### Song markers

**Why:** Quickly return to named places such as an intro, break or drop.

- Add a marker at the song playhead or by right-clicking the timeline; name, navigate between, rename, move and delete markers. They are saved with the song and support undo/redo.
- Marker navigation is blocked during an active loop capture to avoid unexpectedly seeking while recording the performance.
- **Needs further testing:** crowded timelines, different display sizes and project compatibility with older builds.

## Design choices and larger changes left for later

- **Pattern mutes and volume:** Per-pattern P mutes are implemented, while instrument and sample rows remain shared between patterns. The Pattern-track volume control can adjust a shared Mixer channel; it is not an independent volume for each pattern. Independent pattern audio streams would require a wider design change involving instruments, effects, live MIDI, automation, routing and existing projects, with potential CPU and memory costs. I chose the more limited shared-channel approach for the prototype and would welcome feedback on a better long-term design.
- **Audio recording:** Recordings are currently kept in memory until stopped. Streaming safely to disk during recording would need a more extensive real-time-safe design, including error handling and recovery; this has not been implemented.
- **Time stretching:** The current stretch is an offline operation, with optional tempo detection for suitable loops. It is not a complete real-time warping system; such a system would need further design and testing.
- **Capture MIDI:** Preserving uncaptured loop history across a new Song Play remains unfinished. The finite buffer and other capture limits are described above.

## Testing, code quality and remaining questions

An initial code review identified areas that would benefit from further developer review before upstream use: recording currently buffers audio in memory, and parts of the VST3 processing path use a mutex and may allocate. These are engineering risks identified by inspecting the code, not measured claims about how often dropouts occur. The prototype now indexes playback events for MIDI loops up to a bounded size, falling back to the original scan for longer loops, and its VST3 event sort preserves equal-time ordering without `stable_sort`'s temporary allocation. A small preview optimization also avoids copying controller and pitch-bend data when preparing a note-only live preview. These improvements do not make the entire audio path allocation-free or prove real-time safety. I would welcome advice on performance, architecture, project compatibility and how best to split the work into reviewable contributions.

**Automated testing so far:**

- An earlier full run passed **23 CTest groups**. Later GUI runs passed 88 tests with seven skips and, after slicing changes, 95 tests with six optional skips. Three optional screenshot checks and six focused MIDI, GUI and VST3 groups also passed. More recent preview, reverse and recovery changes have focused coverage; a new complete multi-group run has not yet been performed.
- Isolated tests covered duplicate-conflict recovery and two successive duplications of 420 simple MIDI clips. Pattern-volume tests covered shared rows, routing, mixer-channel moves and deletions, and knob interaction; they were not physical listening tests. Additional Tyrell and VirtualJV patch tests ran separately. Dexed produced audio with its first two programs, and FB Delay responded to simulated tempo changes.
- The queued Shift-mute test covered loop boundaries, cancellation, automation, text-field isolation and simulated MIDI, but failed in an earlier timed-out run before passing later; its reliability still needs investigation. An external-clock GUI timing test also failed once and passed later, without proving the intermittent issue resolved. Logs are retained for investigation.
- Offscreen tests could not reliably verify existing Piano Roll shortcut activation, although the isolation test confirmed that the Song Editor did not consume the key. GUI and screenshot tests use temporary settings and dummy backends, so they do not establish physical-device behavior. The wider default Piano Roll still needs visual checks on different screens and with saved project geometry.

**Known unfinished work:** The Pattern-track knob controls a shared Mixer channel, not independent per-pattern audio. Keeping uncaptured MIDI loop history across a new Song Play has not been implemented. MIDI capture buffers are finite, and switching off a track's M input clears its capture history. Plugin-specific startup behavior observed in some isolated offline tests still needs investigation. Hardware multitrack audio has had an initial two-track test, but needs broader testing; long-duration clock synchronization remains unverified.

Areas that especially need review or testing:

1. **Real multichannel audio:** simultaneous hardware inputs, output pairs, latency, drift, extended recordings and memory use.
2. **Real-time safety:** recording buffers, large audio edits, high-density MIDI data, plugin parameter handling and audio-thread allocations/locking.
3. **MIDI connection lifetime and timing:** the Windows WinMM callback/subscription handling was revised and has focused tests, but physical reconnects, concurrent track removal, clock timing and other operating systems need independent testing.
4. **MIDI Clock:** long-term jitter and synchronization of recording, loops, audio clips and tempo-synchronized plugins with different devices.
5. **VST3:** plugin compatibility, program/bank conventions, state restoration, UI stability, offline rendering, third-party code provenance and licenses.
6. **Project and undo safety:** older project compatibility, missing audio files/plugins, save-as/bundles, error recovery, and compound operations that do not yet undo in one step.
7. **UI and maintenance:** small displays, localization/accessibility, splitting large changes into reviewable components, and clearer documentation.

I would particularly appreciate feedback on which ideas are useful, which need a different design, and which might be suitable for separate issues or small pull requests. No code has been submitted upstream yet.







