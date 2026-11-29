# Guided tour: HypnoMix Studio

*teacher mode · the devices, the song card, A/B, the mastering chain*

For people who already record and mix: HypnoMix Studio, its devices, and the loop from scan to master. In the app, the **Teacher** tab walks you through the same steps, and can do the hands-on ones for you (it asks first). [What HypnoMix Studio is, and where to get it](HypnoMix-DAW).

## HypnoMix Studio

*the app, the devices, and the loop: scan, hear, decide, apply*

### How HypnoMix works

HypnoMix is a second engineer that never touches your original. Every job follows one loop: **preferences → scan → review → apply → listen**. The scan is read-only; the review lists each finding with a proposed fix and, where it can, a before and after to hear; you approve or skip; Apply writes only what you approved into a **new** set or project (or new audio files) next to yours.

Taste stays yours. It finds technical things (clicks at edits, level jumps between takes, flat notes, masking, hum, loudness and true peak) and proposes gentle, partial fixes. Timing and tuning keep the human feel: nothing is quantised or hard-tuned, and a protected track is never changed without asking again.

**In HypnoMix Studio**

1. Answer the Preferences tab once: every proposal starts from it.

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

**Read next:** [The first pass: scan and review](Learn-HypnoMix-DAW-hypnomix) · [Apply, history and undo](Learn-HypnoMix-DAW-hypnomix)

### Connect HypnoMix to HypnoMix Studio

HypnoMix reads HypnoMix Studio sessions (`.ardour`: tracks, buses, regions with their layering, fades, gain envelopes, plug-ins, automation), renders each track itself, and runs the same first-pass checks. Apply writes one new snapshot next to your session, inside its folder, with the fades, region gain, volume dips and fader, pan and mute moves you approved. Track names and order, vocal stacks, timing and sidechain stay a list for you to make by hand, and audio fixes (tuning, de-hiss, de-ess) come back as repaired files to bring in. In these lessons it does not click in the open DAW for you: you make each change yourself.

The reader and the new snapshot haven't been tried in the running DAW yet: open the snapshot, and if anything looks or sounds different from what HypnoMix listed, say so.

**In HypnoMix Studio**

1. Save the session. On the Songs tab, choose the session folder (or its `.ardour` file) and press Start the first pass.
2. HypnoMix Studio can stay open while you scan: a scan writes nothing next to your session. Apply writes a new snapshot beside it: open that one in HypnoMix Studio when it is done.

**Common mistakes**

- Expecting HypnoMix to change everything in a HypnoMix Studio session, or, in these lessons, to click in the open DAW for you. It writes a new snapshot for fades, region gain, dips and fader, pan and mute moves only. Names, order, stacks, timing and sidechain come back as a list for you to make by hand.
- Forgetting to save the session before you scan it.

**Try it:** Save your session, choose the session folder on the Songs tab and press Start the first pass. *You'll know it worked when: You get a review, your session is unchanged, and any audio fixes arrive as repaired files to import.*

<details>
<summary>Check yourself: How do fixes come back for HypnoMix Studio?</summary>

- a) Everything is written into your own session file
- b) Fades, gain, dips and fader, pan and mute moves go into a new snapshot; the rest is a list to do by hand, and audio fixes are repaired files
- c) They don't

Answer: Fades, gain, dips and fader, pan and mute moves go into a new snapshot; the rest is a list to do by hand, and audio fixes are repaired files. Apply writes a new snapshot beside your session for fades, region gain, dips and fader, pan and mute moves. Track names and order, stacks, timing and sidechain stay a list for you, and audio fixes (tuning, de-hiss, de-ess) are repaired files to bring in. Your own session file is never changed.

</details>

**Read next:** [The first pass: scan and review](Learn-HypnoMix-DAW-hypnomix)

### The first pass: scan and review

On the **Songs** tab choose the saved set, project or session (or a folder of stems from any DAW), add a bounce of the mix if you have one (loudness, release checks, the key) and press Start the first pass. Every check runs in parallel and nothing changes. **Deep scan** also renders every track for frequency fights and mic phase.

The review lists the fixes you can hear first, by severity. **Approve**, **Skip** or **Change** (with a note) each, with the mouse or the keys (j and k move, a, s and c decide, space plays, b switches A and B, ? lists them all); \*Approve all low\* shows you a list of the small, safe ones to confirm (never tuning or other taste calls). Checks that didn't run are listed at the top: no finding there means nothing.

**In HypnoMix Studio**

1. Save the session, then scan its folder.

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

**Read next:** [first-pass](First-pass)

### Apply, history and undo

**Apply** writes only the approved fixes: a new set or project next to the original (close it in the DAW first), or repaired copies in the scan's fixed folder for audio. Every applied version is kept; undo writes another new version, it never deletes. Teach it as you go: what you skip and change shapes the next proposals.

**In HypnoMix Studio**

1. Close the session in HypnoMix Studio, Apply, then open the new snapshot (`Song (fixed).ardour`) from the same session folder. It holds the fades, gain, dips and fader, pan and mute moves you approved; names, order, stacks and timing come back as a list to do by hand, and repaired audio lands in the scan's fixed folder.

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

**Read next:** [The first pass: scan and review](Learn-HypnoMix-DAW-hypnomix)

### Tracking helpers

Before you record, `hypnomix soundcheck` listens to an interface input and tells you which way to turn the gain (peaks -12 to -6 dBFS in 24-bit), and flags noise, hum and DC. After recording, `takes` ranks whole takes and lists the best one per section, `vocalign` lines doubles and harmonies up with each other, gently: with two or more parts it first asks what they should line up to (the group's average timing, where every part is nudged, or one lead that is never moved), then only the words clearly off move most of the way and the rest barely move, and `clipmatch` evens out takes recorded on different days.

**In HypnoMix Studio**

1. Export the takes from the same start and run `hypnomix takes`; `vocalign` makes aligned copies to import.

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

**Read next:** [Mixing helpers](Learn-HypnoMix-DAW-hypnomix)

### Mixing helpers

`stems` shows what each part contributes and its role; `masking` finds parts fighting over the same frequencies (your priority wins); `prep` and `automix` make many moves at once, so run them with `--plan` and review each move. `chain strips` (in Live or REAPER) loads your DAW's own EQ, compressor and utility with the recipe's settings, and, in a Live set, `motion` offers effect moves for repetitive sections, learned from your own automation.

**In HypnoMix Studio**

1. Run `stems`, `masking`, `prep` and `automix` on exported stems; set the moves by hand in HypnoMix Studio (`motion` needs a Live set, and `chain strips` needs Live or REAPER).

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

**Read next:** [The mastering chain](Learn-HypnoMix-DAW-hypnomix)

### The mastering chain

On the master device, **Build chain** puts your DAW's own plug-ins before it: Tone (EQ, low cut 25 Hz, everything else at 0 dB), Glue (2:1, slow attack, never more than 3 dB), Tame and Warmth (switched off until needed), Width (bass mono below 120 Hz) and the Limiter (ceiling from the song card). In Live, play the loudest part yourself, then press **Match target**: it turns the limiter until the master hits the card's target LUFS (in REAPER it starts playback itself and stops what it started). **Save** keeps any chain, yours included, as a template.

Offline, `hypnomix master mix.wav --plan` turns each stage into a finding to approve, with test AAC and MP3 copies to keep the true peak safe.

**In HypnoMix Studio**

1. Export the mix and run `hypnomix master mix.wav --plan` (Tools tab → master).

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

**Read next:** [mastering](Mastering) · [Review before export](Learn-HypnoMix-DAW-hypnomix)

### Review before export

The last check: **Record and review before export** on the master device plays the song while every probe listens, then reviews the master against the song card: loudness and true peak, `qc`, `translate` (phone, mono, codecs) and `master --plan`. Fix any FAIL before you deliver.

**In HypnoMix Studio**

1. Export the master, then run `qc` and `translate` on it from the Tools tab.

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

**Read next:** [How HypnoMix works](Learn-HypnoMix-DAW-hypnomix)

> HypnoMix Studio gets the short version for now: HypnoMix can read and sca HypnoMix Studio sessions (`.ardour`), but the Teacher can't do the hands-on steps there yet, so every step here is done by hand.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#tour-ardour](https://hypnomix.bradfieldenterprises.org/wiki/#tour-ardour)
