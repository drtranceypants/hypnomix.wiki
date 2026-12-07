# Auto Scenes: the song's sections as Session scenes

*HypnoMix Studio listens to your song, finds its distinct sections and fills the Session view with one scene per section, every clip the same length*

Auto Scenes turns a finished arrangement into a Session view you can perform from. One click finds the song's distinct sections, cuts every track at the same bar lines, and puts each section on its own scene row, so a scene launch plays the vocals and the instruments of that section together and in time.

## How to use it

1. Open the song in HypnoMix Studio and **save it** (⌘S). Auto Scenes reads the saved session file, so edits you have not saved are not in the slices; when the session has unsaved changes the message at the end says so.
2. Press **Tab** (or click **Session**) and click **✦ Auto Scenes** in the Session toolbar.
3. If any clip slots are already filled, it asks first: **Replace** clears those slots and fills new scenes, **Cancel** leaves everything as it is. Your Arrangement and its recordings are never changed.
4. The button shows its progress (**Listening…**, then **Filling 12/136…**). A four-minute song with 25 tracks takes about half a minute; a second run on the same saved session is quicker, because the slices are kept.
5. Click a scene to launch it (keys `1`–`8` for the first eight). The transport starts if it was stopped, and the scene starts on the next bar.

## What it listens to

Every audio track you can hear (not muted, not under a muted folder) is rendered once from its regions and measured bar by bar:

| Measure | What it tells |
| --- | --- |
| Each track's level per bar | Which parts play where: the drums coming in, the strings dropping out |
| Chords (12-note chroma of the instruments) | Whether two sections share the same progression |
| The vocal's syllable rhythm (16th-note grid) | Whether two sections share the same lyric phrasing, so a Verse and a Chorus over the same chords stay apart |
| Where many regions start on the same bar, and where the singing starts or stops | Likely section boundaries |
| Your session's timeline markers | Section boundaries and the names given to those scenes |

Sections that repeat (Chorus 1, Chorus 2, …) become **one** scene. When your song has timeline markers (such as **Intro**, **Build**, **Drop**, **Breakdown**, or **Guitar Solo**), Auto Scenes uses those marker names to label the matching scenes (system markers like session range, Loop, and Punch are ignored, and repeated names across distinct sections are numbered cleanly). Any section without a marker is named from where it falls and how it sounds: **Intro**, **Verse 1**, **Pre-Chorus**, **Chorus**, **Post-Chorus**, **Bridge**, **Outro**, with its length in bars, for example **Chorus (8b)**. A section that repeats with a different ending gets its own scene (**Chorus (End)**). Up to 12 scenes are made.

A track named like a vocal (Vox, Lead, Harmony, BGV, Choir…) counts as the singing, unless it plays through the whole song (a pad or drone with a vocal name) or its name says it is an instrument (Strings inside a Vocals folder stays an instrument).

## What goes in the slots

- **Audio tracks:** one new WAV per track per scene, cut at the exact sample where the section starts. Every clip of a scene has exactly the same length (bars × beats per bar at the song's tempo), so all the parts stay locked together however long the scene loops. Each clip gets a 5 ms fade at both edges so it does not click. A track that is silent in a section is left out of that scene.
- **MIDI tracks:** the track's own region that best covers the section goes in (short regions only: a region longer than 16 bars is left out, as the engine's clip player cannot hold it).
- Each clip loops (**Again** follow action) and launches on the bar.

The audio is **not** moved, stretched or quantised: the slices are your takes exactly as they play in the Arrangement, with every push and pull of the performance kept. Only the start and end of each clip are placed on the section's bar lines.

The slices are written to `auto_scenes/` inside the session folder, next to the session file (`scene_01/`, `scene_02/`, … plus a `manifest.json`). A new run replaces the slices of the previous run, and only those. Save the session to keep the clips in their slots.

## Auto-Switch: play the song from the scenes

Auto Scenes also remembers the song's order: every section in playback order, pointing at the scene it repeats (Intro, Verse 1, Chorus, Verse 2, Chorus, Bridge, Chorus, Outro…). Click **⇢ Auto-Switch** beside Auto Scenes and the Session view plays the scenes in that order, launching each next scene one beat before the current one ends so it lands on the bar. The button shows where you are (**Auto 4/24 · Pre-Chorus (8b)**); the playing scene is lit green and the next one pulses.

- Launch any scene by hand while Auto-Switch is on and it carries on from there.
- With the transport loop on, it starts again from the first section at the end; otherwise it stops after the last one.
- **■ Stop All** (or clicking Auto-Switch again) stops it. Stopping the transport keeps its place; play again continues from that section.
- Without Auto Scenes run first, Auto-Switch plays the filled scenes from top to bottom.

## When it cannot slice

If the session has never been saved, or its audio cannot be read, Auto Scenes says why and falls back to the Arrangement's own regions: it finds the sections from the region layout and puts the region that best covers each section into each scene (these clips keep their region lengths, so they are not all the same length). In Demo mode (no engine) it builds scenes from the demo song the same way.

A Mastering Scan (**Review**) also stores the song's sections with the scan; this fallback uses that map while it is newer than the saved session, instead of listening again.

## Limits

- One tempo and one time signature for the whole song (the session's first); a song with tempo changes is cut on the first tempo's grid.
- MIDI tracks are not rendered, so their clips are regions, not exact-length slices.
- Plug-ins and automation are not in the slices: they are the regions' audio, and the track's own plug-ins play on top as usual.
- It is checked on the engine's silent test backend; how the scenes sound has not been checked by ear.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#auto-scenes](https://hypnomix.bradfieldenterprises.org/wiki/#auto-scenes)
