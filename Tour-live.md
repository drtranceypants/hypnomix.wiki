# Guided tour: HypnoMix in Ableton Live

*teacher mode · the devices, the song card, A/B, the mastering chain*

For people who already record and mix: HypnoMix with Ableton Live, its devices, and the loop from scan to master. In the app, the **Teacher** tab walks you through the same steps, and can do the hands-on ones for you (it asks first).

## HypnoMix in Ableton Live

*the app, the devices, and the loop: scan, hear, decide, apply*

### How HypnoMix works

HypnoMix is a second engineer that never touches your original. Every job follows one loop: **preferences → scan → review → apply → listen**. The scan is read-only; the review lists each finding with a proposed fix and, where it can, a before and after to hear; you approve or skip; Apply writes only what you approved into a **new** set or project (or new audio files) next to yours.

Taste stays yours. It finds technical things (clicks at edits, level jumps between takes, flat notes, masking, hum, loudness and true peak) and proposes gentle, partial fixes. Timing and tuning keep the human feel: nothing is quantised or hard-tuned, and a protected track is never changed without asking again.

**In Ableton Live**

1. Answer the Preferences tab once (targets, protected tracks, how much to explain): every proposal starts from it.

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

**Read next:** [The first pass: scan and review](Learn-live-hypnomix) · [Apply, history and undo](Learn-live-hypnomix)

### Connect HypnoMix to Live

Two links, both optional for scanning a saved set. **AbletonOSC** (a control surface script) lets HypnoMix drive the open set: arm and route tracks, punch-record, load Live's own devices, play bars. The **Max for Live devices** measure inside Live and follow the review; they need Max for Live (Suite, or the add-on) and the app running.

**In Ableton Live**

1. Setup → Ableton Live copies the AbletonOSC script into your User Library (or `hypnomix install`). Restart Live.
2. Open Live's settings window (called Settings in Live 12 and Preferences in Live 11; it is in the Live menu on a Mac and the Options menu on Windows), go to the tab for Link, Tempo and MIDI, and under Control Surface choose **AbletonOSC**.
3. Keep the HypnoMix app open while you work: the devices talk to it.

**Common mistakes**

- Forgetting to restart Live after the AbletonOSC script is copied.
- Closing the HypnoMix app while the devices are open: the devices talk to it, so keep it open while you work.

**Try it:** Open Live's settings window, go to the Link, Tempo and MIDI tab and look at the Control Surface list. *You'll know it worked when: AbletonOSC is chosen as a control surface, and you know the Max for Live devices need Max for Live.*

<details>
<summary>Check yourself: Which of the two links is needed to scan a saved set?</summary>

- a) Neither: both are optional
- b) AbletonOSC
- c) The Max for Live devices

Answer: Neither: both are optional. The step says both links are optional for scanning a saved set. They add driving the open set and measuring inside Live.

</details>

**Read next:** [The devices in Live](Learn-live-hypnomix)

### The devices in Live

Three pass-through Max for Live devices (audio untouched), under User Library → Presets → Audio Effects → Max Audio Effect → Hypnomix:

**HypnomixProbe**, last on every track, return and group: measures the track after all its plug-ins (loudness, peak, 8 bands, width), and holds what the track is, its priority (focus / background) and Protect. **HypnomixMain**, on Main: the mix meter, the **song card** (genre, key, scale, chords, target LUFS, ceiling, limiter character, amount), the mastering chain, and Record and review before export. **Hypnomix**, on any track: follows the app's review, jumps Live to each finding, Approve / Skip, and A / B / Blind in an A/B set.

**Hypnomix Align** aligns a vocal stack (timing, optionally pitch and formant) to a guide track from inside Live, writing warp markers into a new set. It's the newest device: keep your original and listen.

**In Ableton Live**

1. Tick Live devices when you start the first pass (or run `hypnomix probe insert "Song.als"`): it writes "Song (hypnomix devices).als" with a probe on every track, group and return, and the review device and HypnomixMain on Main. No dragging.
2. Set each probe's What it is (or leave auto), Priority and Protect; fill in the song card on HypnomixMain. They're Live parameters, so they're saved in the set and `scan` reads them.
3. The app's Live tab shows every probe while Live plays; Record → play → Stop makes a review from what was heard (frequency fights, the lead against the band, mono low end, loudness).

**Common mistakes**

- Dragging the devices by hand on every track. Tick Live devices at the first pass (or run `hypnomix probe insert`) and it writes a new set with them already in place.
- Leaving each track's What it is, Priority and Protect unset and then wondering why proposals differ from what you want. Set them, or leave What it is on auto.

**Try it:** Run the first pass with Live devices ticked on a copy of a song, and open "Song (hypnomix devices).als". *You'll know it worked when: Each track, group and return has a probe at the end, and HypnomixMain is on Main.*

<details>
<summary>Check yourself: Where does HypnomixProbe sit on a track?</summary>

- a) First, before the plug-ins
- b) Last, after all its plug-ins
- c) Only on Main

Answer: Last, after all its plug-ins. It is last on every track, return and group, so it measures what the track sounds like after all its plug-ins.

</details>

**Read next:** [The first pass: scan and review](Learn-live-hypnomix) · [live](Live)

### The first pass: scan and review

On the **Songs** tab choose the saved set, project or session (or a folder of stems from any DAW), add a bounce of the mix if you have one (loudness, release checks, the key) and press Start the first pass. Every check runs in parallel and nothing changes. **Deep scan** also renders every track for frequency fights and mic phase.

The review lists the fixes you can hear first, by severity. **Approve**, **Skip** or **Change** (with a note) each, with the mouse or the keys (j and k move, a, s and c decide, space plays, b switches A and B, ? lists them all); \*Approve all low\* shows you a list of the small, safe ones to confirm (never tuning or other taste calls). Checks that didn't run are listed at the top: no finding there means nothing.

**In Ableton Live**

1. Save the set first: the scan reads the saved .als.
2. Give the key on the Songs tab or the song card before any vocal tuning is applied.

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

**Read next:** [first-pass](First-pass) · [Hear each fix in your DAW](Learn-live-hypnomix)

### Hear each fix in your DAW

The review's players are quick renders. To hear a fix with every plug-in playing, **Build A/B set** (`hypnomix abset`) writes one new set or project where each fix sits beside what you have, switched off: a copy of the changed device, or a muted copy of the track with the fix.

Switch **A · now** and **B · fix** instantly, turn **Match** on so B plays at A's loudness, or go **Blind** (X and Y in random order; your picks are kept and shown in the review). The A/B set is only for listening: Apply always writes from your original.

**In Ableton Live**

1. In the review: Build A/B set for Live. Close the original, open "Song (A-B).als", put the Hypnomix device on any track.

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

**Read next:** [Apply, history and undo](Learn-live-hypnomix)

### Apply, history and undo

**Apply** writes only the approved fixes: a new set or project next to the original (close it in the DAW first), or repaired copies in the scan's fixed folder for audio. Every applied version is kept; undo writes another new version, it never deletes. Teach it as you go: what you skip and change shapes the next proposals.

**In Ableton Live**

1. Close the set in Live, Apply, then open "Song (fixed).als".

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

**Read next:** [The first pass: scan and review](Learn-live-hypnomix)

### Tracking helpers

Before you record, `hypnomix soundcheck` listens to an interface input and tells you which way to turn the gain (peaks -12 to -6 dBFS in 24-bit), and flags noise, hum and DC. After recording, `takes` ranks whole takes and lists the best one per section, `vocalign` lines doubles and harmonies up with each other, gently: with two or more parts it first asks what they should line up to (the group's average timing, where every part is nudged, or one lead that is never moved), then only the words clearly off move most of the way and the rest barely move, and `clipmatch` evens out takes recorded on different days.

**In Ableton Live**

1. `hypnomix live arm`, `live input`, `live record 17 8 3` punch-record through AbletonOSC (three passes = three take lanes).
2. Live's take lanes (Live 11 and 12) + `takes` for the comp; Hypnomix Align for stacks.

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

**Read next:** [Mixing helpers](Learn-live-hypnomix)

### Mixing helpers

`stems` shows what each part contributes and its role; `masking` finds parts fighting over the same frequencies (your priority wins); `prep` and `automix` make many moves at once, so run them with `--plan` and review each move. `chain strips` (in Live or REAPER) loads your DAW's own EQ, compressor and utility with the recipe's settings, and, in a Live set, `motion` offers effect moves for repetitive sections, learned from your own automation.

**In Ableton Live**

1. `hypnomix chain strips recipe.json --dry-run` shows the plan; drop --dry-run to load EQ Eight, Compressor and Utility on each track.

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

**Read next:** [The mastering chain](Learn-live-hypnomix)

### The mastering chain

On the master device, **Build chain** puts your DAW's own plug-ins before it: Tone (EQ, low cut 25 Hz, everything else at 0 dB), Glue (2:1, slow attack, never more than 3 dB), Tame and Warmth (switched off until needed), Width (bass mono below 120 Hz) and the Limiter (ceiling from the song card). In Live, play the loudest part yourself, then press **Match target**: it turns the limiter until the master hits the card's target LUFS (in REAPER it starts playback itself and stops what it started). **Save** keeps any chain, yours included, as a template.

Offline, `hypnomix master mix.wav --plan` turns each stage into a finding to approve, with test AAC and MP3 copies to keep the true peak safe.

**In Ableton Live**

1. HypnomixMain → Mastering chain → Build chain (needs Live 12.3+): an Audio Effect Rack called HypnoMix Master, editable.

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

**Read next:** [mastering](Mastering) · [Review before export](Learn-live-hypnomix)

### Review before export

The last check: **Record and review before export** on the master device plays the song while every probe listens, then reviews the master against the song card: loudness and true peak, `qc`, `translate` (phone, mono, codecs) and `master --plan`. Fix any FAIL before you deliver.

**In Ableton Live**

1. HypnomixMain → Record and review before export. Live's own Export makes the final file.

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

**Read next:** [How HypnoMix works](Learn-live-hypnomix)

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#tour-live](https://hypnomix.bradfieldenterprises.org/wiki/#tour-live)
