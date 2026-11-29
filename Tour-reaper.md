# Guided tour: HypnoMix in REAPER

*teacher mode · the devices, the song card, A/B, the mastering chain*

For people who already record and mix: HypnoMix with REAPER, its devices, and the loop from scan to master. In the app, the **Teacher** tab walks you through the same steps, and can do the hands-on ones for you (it asks first).

## HypnoMix in REAPER

*the app, the devices, and the loop: scan, hear, decide, apply*

### How HypnoMix works

HypnoMix is a second engineer that never touches your original. Every job follows one loop: **preferences → scan → review → apply → listen**. The scan is read-only; the review lists each finding with a proposed fix and, where it can, a before and after to hear; you approve or skip; Apply writes only what you approved into a **new** set or project (or new audio files) next to yours.

Taste stays yours. It finds technical things (clicks at edits, level jumps between takes, flat notes, masking, hum, loudness and true peak) and proposes gentle, partial fixes. Timing and tuning keep the human feel: nothing is quantised or hard-tuned, and a protected track is never changed without asking again.

**In REAPER**

1. Answer the Preferences tab once (targets, protected tracks, how much to explain): every proposal starts from it.
2. In REAPER, each track's HypnoMix Probe also has a Protect switch. It is saved in the project and the app's review of what it heard lists the track as protected, but `scan` and Apply on a REAPER project do not read it yet: to keep Apply off a track, add it to the protected tracks in the Preferences tab.

**Common mistakes**

- Expecting HypnoMix to change your original. It never does: Apply writes a new set, project or files next to yours.
- Skipping the Preferences tab. Every proposal starts from it, so answer it once and honestly.

**Try it:** Open the Preferences tab and answer it. Say out loud, in order, the five words of the loop. *You'll know it worked when: You can say: preferences, scan, review, apply, listen, and you know the scan changes nothing.*

<details>
<summary>Check yourself: Which part of the loop writes anything?</summary>

- a) Scan
- b) Apply, and only what you approved
- c) Review

Answer: Apply, and only what you approved. The scan is read-only and the review only lists findings. Apply writes the approved fixes into a new set, project or files.

</details>

**Read next:** [The first pass: scan and review](Learn-reaper-hypnomix) · [Apply, history and undo](Learn-reaper-hypnomix)

### Connect HypnoMix to REAPER

The **bridge** is a script that runs inside the open REAPER: nothing is installed and no setting changes, and every change it makes is one undo step named "hypnomix: …". The **JSFX** (HypnoMix Probe and HypnoMix Main) measure inside REAPER and carry the song card and the mastering chain buttons.

**In REAPER**

1. `hypnomix reaper start` (or Setup → REAPER) runs the bridge, opening REAPER if it's closed.
2. `hypnomix reaper probes install` copies the JSFX into REAPER's Effects/hypnomix (the button below does it).
3. Keep the HypnoMix app open while you work: the probes and Main talk to it through the bridge. `hypnomix reaper status` shows what the bridge sees (REAPER's version, the open project, its tempo and tracks); `hypnomix reaper stop` stops it, and it also stops when REAPER quits.

**Common mistakes**

- Thinking the bridge installs something in REAPER. It is a script that runs inside the open REAPER; nothing is installed and no setting changes.
- Forgetting to install the JSFX. `hypnomix reaper probes install` copies them into REAPER's Effects/hypnomix.

**Try it:** Start the bridge with `hypnomix reaper start` (or Setup → REAPER). Then make a small change through HypnoMix and look at REAPER's Undo menu. *You'll know it worked when: The change shows as a single undo step named "hypnomix: …".*

<details>
<summary>Check yourself: How does an action made by the bridge appear in REAPER's undo history?</summary>

- a) It can't be undone
- b) As one undo step named "hypnomix: …"
- c) As many small steps

Answer: As one undo step named "hypnomix: …". Every change the bridge makes is one undo step named "hypnomix: …".

</details>

**Read next:** [The JSFX in REAPER](Learn-reaper-hypnomix)

### The JSFX in REAPER

Two pass-through REAPER effects (JSFX: the audio is untouched), in the FX browser under JS → hypnomix:

**HypnoMix Probe** (last on each track) measures the track after all its plug-ins (loudness, peak, 8 bands, width) and holds what the track is, its priority (focus / background) and Protect. **HypnoMix Main** (on the master) is the mix meter and holds the song card (genre, key, scale, limiter character, target, ceiling, amount), **Record and review before export**, and three buttons for the mastering chain: **Build chain** puts REAPER's own plug-ins just before Main, each renamed "HypnoMix · ..."; **Match target** plays and turns ReaLimit until the master lands on the card's target; **Save chain** keeps everything before Main as an FX chain file you can build again. These buttons need the bridge running, not the app.

Two panels open in windows of their own inside REAPER (they are not plug-ins, so they are not in the FX list). The **HypnoMix Review panel** (`hypnomix reaper review`) steps through the app's review inside REAPER: Prev / Next jump to each finding, **A · now** and **B · fix** switch instantly in an A/B project, **Match** plays B at A's loudness, **Blind** plays X and Y in random order and records which you liked, and Approve / Skip record your decision. The **HypnoMix Align panel** (`hypnomix reaper align`) aligns a vocal stack to a guide track (timing, optionally pitch and formant) and writes the result into a new project, "Song (aligned).rpp": your own project is never written. It's the newest part: keep your original and listen.

**In REAPER**

1. `hypnomix reaper probes insert "Song.rpp"` writes "Song (probes).rpp" with a probe on every track and Main on the master (or open the track's FX window, press Add, type Hypnomix in the search box and pick HypnoMix Probe).
2. To open a plug-in's window, click the track's **FX** button and select it in the list. The settings are chips and menus inside each plug-in's own window (not REAPER's slider rows): set each probe's What it is (or leave auto), Priority and Protect, and fill in the song card on HypnoMix Main (click the master's **FX** button; View → Master track shows the master if it is hidden). Click a chip: Protect switches on and off, the others open a menu. They are saved in the project and the app uses them while you play (the review of what it heard, Record and review, the mastering chain); `scan` does not read them yet.
3. With the bridge running and the app open, the app's Live tab shows every probe while REAPER plays; Record → play → Stop makes a review from what was heard.
4. For the HypnoMix Review panel, build an A/B project (`hypnomix abset` on the scan folder), open it in REAPER, open the song's review in the app, then run `hypnomix reaper review`. Moving to another finding puts the last one back to A, and stopping `hypnomix reaper review` (or closing the panel) leaves the whole project on A. While the panel is in front, space plays and stops, and Esc closes the guide, or the panel when no guide is showing. Other keys do nothing there: click REAPER's own window first for its shortcuts.
5. For the Align panel, save the project first (Align reads the saved .rpp), keep the app open and run `hypnomix reaper align`: select the guide track and press Guide ←, select the other parts and press + Part, then Align. Open project opens the aligned copy in a new tab.
6. When the bridge starts it gives each probe a slot number, so REAPER may ask to save once. If a panel isn't the window in front, the first click only brings it forward.

**Common mistakes**

- Adding HypnoMix Probe in the middle of a chain. It goes last on each track, so it measures after all the effects.
- Being surprised when REAPER asks to save once: the bridge gives each probe a slot number when it starts.

**Try it:** Run `hypnomix reaper probes insert "Song.rpp"` on a copy of a project and open the new "Song (probes).rpp". *You'll know it worked when: Every track has a probe and the master has HypnoMix Main.*

<details>
<summary>Check yourself: What does `hypnomix reaper probes insert` write?</summary>

- a) Changes to your original .rpp
- b) A new "Song (probes).rpp"
- c) Nothing, it only reports

Answer: A new "Song (probes).rpp". It writes "Song (probes).rpp" with a probe on every track and Main on the master. Your original is not changed.

</details>

<details>
<summary>Check yourself: Which of these needs the bridge running but not the app?</summary>

- a) The HypnoMix Align panel
- b) Build chain, Match target and Save chain on HypnoMix Main
- c) Record and review before export

Answer: Build chain, Match target and Save chain on HypnoMix Main. The mastering chain buttons are done by the bridge alone. The panels and Record and review work with the app's review, so they need the app open too.

</details>

**Read next:** [Connect HypnoMix to REAPER](Learn-reaper-hypnomix) · [The HypnoMix plug-ins' built-in guide](Learn-reaper-hypnomix) · [reaper](Reaper)

### The HypnoMix plug-ins' built-in guide

HypnoMix Probe, HypnoMix Main, the HypnoMix Review panel and the HypnoMix Align panel each have a **?** button in the top-right corner of their window. It starts a step-by-step guide to that window's controls, one control at a time, with what each one does: **Next** and **Back** move through it, **Done** closes it at the end, and **Skip guide** closes it early.

The guide shows by itself the first time each one is opened, so you meet every control once. With the bridge running, REAPER remembers that you have seen it, so it shows once on your computer. Without the bridge, Probe and Main forget it when REAPER restarts (a plug-in that has already shown it stays quiet). After that it stays out of the way until you press **?** again.

**In REAPER**

1. Open HypnoMix Main's window (click the master's **FX** button and select HypnoMix Main) and press **?** in the top-right corner.
2. Step through with **Next** and **Back**, and press **Done** at the end (or **Skip guide** to close it early).
3. Do the same on a track's HypnoMix Probe, in the HypnoMix Review panel (`hypnomix reaper review`) and in the HypnoMix Align panel (`hypnomix reaper align`).

**Common mistakes**

- Skipping the guide the first time and then hunting for a control. Press **?** in the plug-in's top-right corner to start it again.
- Looking for the guide in REAPER's own menus. It belongs to each HypnoMix window: HypnoMix Probe, HypnoMix Main, the HypnoMix Review panel and the HypnoMix Align panel.

**Try it:** Open HypnoMix Main's window on the master, press ? and step through the guide with Next and Back to the end. *You'll know it worked when: You can say what each control on Main does, and you know how to bring the guide back.*

<details>
<summary>Check yourself: How do you start a HypnoMix plug-in's guide again?</summary>

- a) Reinstall the plug-in
- b) Press the ? button in the window's top-right corner
- c) It only ever shows once

Answer: Press the ? button in the window's top-right corner. The guide shows by itself the first time; after that the ? button in the top-right corner starts it whenever you want.

</details>

**Read next:** [The JSFX in REAPER](Learn-reaper-hypnomix)

### The first pass: scan and review

On the **Songs** tab choose the saved set, project or session (or a folder of stems from any DAW), add a bounce of the mix if you have one (loudness, release checks, the key) and press Start the first pass. Every check runs in parallel and nothing changes. **Deep scan** also renders every track for frequency fights and mic phase.

The review lists the fixes you can hear first, by severity. **Approve**, **Skip** or **Change** (with a note) each, with the mouse or the keys (j and k move, a, s and c decide, space plays, b switches A and B, ? lists them all); \*Approve all low\* shows you a list of the small, safe ones to confirm (never tuning or other taste calls). Checks that didn't run are listed at the top: no finding there means nothing.

**In REAPER**

1. Save the project first (File → Save, Ctrl+S / Cmd+S): the scan reads the saved .rpp and finds files the way REAPER does.
2. Give the key on the Songs tab before any vocal tuning is applied: the scan of a REAPER project does not read HypnoMix Main's key chip yet.

**Common mistakes**

- Scanning without saving the set: the scan reads the saved file, so unsaved changes are not in it.
- Reading an empty review as a clean bill of health. Checks that didn't run are listed at the top: no finding there means nothing.
- Giving the key only after vocal tuning has been applied. Give it first.

**Try it:** Run the first pass on a saved song, then open the review and approve one small finding, skip one, and leave the rest. *You'll know it worked when: Nothing in your song changed, and you know which checks ran and which didn't.*

<details>
<summary>Check yourself: What does the scan change in your song?</summary>

- a) Nothing: it only reads
- b) Only the small findings
- c) Levels, if you approve

Answer: Nothing: it only reads. Every check runs in parallel and nothing changes. Only Apply writes, and only what you approved.

</details>

**Read next:** [first-pass](First-pass) · [Hear each fix in your DAW](Learn-reaper-hypnomix)

### Hear each fix in your DAW

The review's players are quick renders. To hear a fix with every plug-in playing, **Build A/B set** (`hypnomix abset`) writes one new set or project where each fix sits beside what you have, switched off: a copy of the changed device, or a muted copy of the track with the fix.

Switch **A · now** and **B · fix** instantly, turn **Match** on so B plays at A's loudness, or go **Blind** (X and Y in random order; your picks are kept and shown in the review). The A/B set is only for listening: Apply always writes from your original.

**In REAPER**

1. `hypnomix abset "hypnomix-out/scan/Song"` (the folder the scan wrote; the app's Songs tab shows where yours is), open "Song (A-B).rpp", then `hypnomix reaper review` for the HypnoMix Review panel.

**Common mistakes**

- Judging a fix without Match on: a louder B often sounds better only because it is louder. Turn Match on so B plays at A's loudness.
- Thinking the A/B set is the fixed version. It is only for listening: Apply always writes from your original.

**Try it:** Build an A/B set for a song, switch A and B on one finding, then try Blind. *You'll know it worked when: You can say which of X and Y you preferred before you saw which was which, and your picks show in the review.*

<details>
<summary>Check yourself: What does Match do?</summary>

- a) Makes B play at A's loudness
- b) Applies the fix
- c) Lines up the timing

Answer: Makes B play at A's loudness. With Match on, B plays at A's loudness, so you compare the change and not the volume.

</details>

**Read next:** [Apply, history and undo](Learn-reaper-hypnomix)

### Apply, history and undo

**Apply** writes only the approved fixes: a new set or project next to the original (close it in the DAW first), or repaired copies in the scan's fixed folder for audio. Every applied version is kept; undo writes another new version, it never deletes. Teach it as you go: what you skip and change shapes the next proposals.

**In REAPER**

1. Close the project tab, Apply, then open the new .rpp (tuned vocals arrive as new takes).

**Common mistakes**

- Applying while the set is open in the DAW. Close it first.
- Looking for the change in your original. Apply writes a new set or project next to it, and repaired audio goes in the scan's fixed folder.

**Try it:** Approve one fix and Apply, then open the new set or project beside the original. *You'll know it worked when: The original is untouched and the new version holds only the approved fix.*

<details>
<summary>Check yourself: What does undo do in the history?</summary>

- a) Deletes the latest version
- b) Writes another new version
- c) Restores the original file over the top

Answer: Writes another new version. Every applied version is kept, and undo writes another new version. It never deletes.

</details>

**Read next:** [The first pass: scan and review](Learn-reaper-hypnomix)

### Tracking helpers

Before you record, `hypnomix soundcheck` listens to an interface input and tells you which way to turn the gain (peaks -12 to -6 dBFS in 24-bit), and flags noise, hum and DC. After recording, `takes` ranks whole takes and lists the best one per section, `vocalign` lines doubles and harmonies up with each other, gently: with two or more parts it first asks what they should line up to (the group's average timing, where every part is nudged, or one lead that is never moved), then only the words clearly off move most of the way and the rest barely move, and `clipmatch` evens out takes recorded on different days.

**In REAPER**

1. Before you record, the level check below (or `hypnomix soundcheck`) tells you which way to turn the interface's gain.
2. Record takes as usual: each pass over the same spot becomes a take inside the item. Export them from the same start and run `hypnomix takes` to rank them.
3. For doubles and harmonies, the HypnoMix Align panel (`hypnomix reaper align`) lines a stack up into a new project.

**Common mistakes**

- Setting gain by feel. `hypnomix soundcheck` listens to an input and tells you which way to turn the gain (peaks -12 to -6 dBFS in 24-bit).
- Forcing doubles and harmonies onto the lead. With two or more parts, `vocalign` is gentle by default: only words clearly off the group are moved most of the way, the rest barely at all.

**Try it:** Run `hypnomix soundcheck` on an interface input while you sing or play your loudest. *You'll know it worked when: It tells you whether to raise or lower the gain, and your peaks sit between -12 and -6 dBFS.*

<details>
<summary>Check yourself: Which command ranks whole takes and lists the best one per section?</summary>

- a) takes
- b) clipmatch
- c) soundcheck

Answer: takes. \`takes\` does this after recording. \`soundcheck\` sets the gain before, and \`clipmatch\` evens out takes recorded on different days.

</details>

**Read next:** [Mixing helpers](Learn-reaper-hypnomix)

### Mixing helpers

`stems` shows what each part contributes and its role; `masking` finds parts fighting over the same frequencies (your priority wins); `prep` and `automix` make many moves at once, so run them with `--plan` and review each move. `chain strips` (in Live or REAPER) loads your DAW's own EQ, compressor and utility with the recipe's settings, and, in a Live set, `motion` offers effect moves for repetitive sections, learned from your own automation.

**In REAPER**

1. `hypnomix chain strips recipe.json --reaper --dry-run` shows the plan; without --dry-run it builds the same strips in the open REAPER from ReaEQ and ReaComp. recipe.json is written by `hypnomix automix`.

**Common mistakes**

- Running `prep` or `automix` without `--plan`. They make many moves at once, so review each one first.
- Letting a masking finding choose for you. It finds parts fighting over the same frequencies, and your priority wins.

**Try it:** Run `hypnomix automix` on a folder of stems (it writes new files, including recipe.json, and leaves your stems alone), then run `hypnomix chain strips recipe.json --dry-run` (add --reaper in REAPER) on a copy of your project and read the plan before loading anything. *You'll know it worked when: You can read which devices would go on each track, and nothing was loaded.*

<details>
<summary>Check yourself: What does `--dry-run` do on `chain strips`?</summary>

- a) Loads the devices quietly
- b) Shows the plan without loading
- c) Removes the devices

Answer: Shows the plan without loading. It shows the plan. Drop --dry-run to load the DAW's own EQ, compressor and utility on each track.

</details>

**Read next:** [The mastering chain](Learn-reaper-hypnomix)

### The mastering chain

On the master device, **Build chain** puts your DAW's own plug-ins before it: Tone (EQ, low cut 25 Hz, everything else at 0 dB), Glue (2:1, slow attack, never more than 3 dB), Tame and Warmth (switched off until needed), Width (bass mono below 120 Hz) and the Limiter (ceiling from the song card). In Live, play the loudest part yourself, then press **Match target**: it turns the limiter until the master hits the card's target LUFS (in REAPER it starts playback itself and stops what it started). **Save** keeps any chain, yours included, as a template.

Offline, `hypnomix master mix.wav --plan` turns each stage into a finding to approve, with test AAC and MP3 copies to keep the true peak safe.

**In REAPER**

1. HypnoMix Main's window → Build chain / Match target / Save chain (needs the bridge), or `hypnomix reaper chain build`.

**Common mistakes**

- Guessing at the limiter gain instead of measuring. Play the loudest part and press Match target (or watch a loudness meter): it turns the limiter until the master meets the card's target LUFS.
- Leaving the song card empty: the chain's ceiling and target come from it.

**Try it:** Fill in the song card, then Build chain, then Match target on a copy of a song. *You'll know it worked when: The chain sits before the master device, each stage can be edited, and the master meets the card's target.*

<details>
<summary>Check yourself: What does the Glue stage of the chain use?</summary>

- a) 2:1, slow attack, never more than 3 dB
- b) 10:1, fast attack
- c) No compression

Answer: 2:1, slow attack, never more than 3 dB. Glue is set to 2:1, slow attack, and never more than 3 dB of reduction.

</details>

**Read next:** [mastering](Mastering) · [Review before export](Learn-reaper-hypnomix)

### Review before export

The last check: **Record and review before export** on the master device plays the song while every probe listens, then reviews the master against the song card: loudness and true peak, `qc`, `translate` (phone, mono, codecs) and `master --plan`. Fix any FAIL before you deliver.

**In REAPER**

1. HypnoMix Main → Record and review before export (or `hypnomix reaper record`): REAPER renders exactly what played and the app reviews it.

**Common mistakes**

- Delivering with a FAIL still in the review. Fix any FAIL first.
- Skipping the review because the master sounded fine at your desk. It also checks true peak, phone, mono and codec behaviour.

**Try it:** Run Record and review before export on a finished master, and read the result. *You'll know it worked when: You know which checks passed and which, if any, need fixing before you deliver.*

<details>
<summary>Check yourself: When should you fix a FAIL in the final review?</summary>

- a) Before you deliver
- b) After you deliver
- c) Never

Answer: Before you deliver. The review is the last check, so fix every FAIL before you deliver the file.

</details>

**Read next:** [mastering](Mastering)

### Working with an AI (optional)

Everything above works with no AI. If you'd like one: the **Assistant** tab runs the same loop by chat with your own key from an AI service (some have a free tier) or a model on your computer, and asks before anything writes. A desktop AI coding assistant works through whole songs from the AI agent folder, with the first-pass, mix, mastering and tracking skills. Setup → How you work switches between them.

**Common mistakes**

- Thinking you need an AI to use HypnoMix. Everything works with none.
- Letting an assistant write without checking. It asks before anything writes: read what it asks.

**Try it:** Open the Assistant tab and ask it to explain one finding in a review, without applying anything. *You'll know it worked when: You get an explanation and nothing in your song or set changed.*

<details>
<summary>Check yourself: Is an AI required to use HypnoMix?</summary>

- a) No: everything works without one
- b) Yes, for the review
- c) Yes, for Apply

Answer: No: everything works without one. The step says everything works with no AI. An AI assistant is optional and asks before anything writes.

</details>

**Read next:** [How HypnoMix works](Learn-reaper-hypnomix)

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#tour-reaper](https://hypnomix.bradfieldenterprises.org/wiki/#tour-reaper)
