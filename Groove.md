# Groove pool and Groove Drummer

*hypnomix groove & Groove Drummer · extract and apply pocket feel, or build a humanized full-song drum performance in Studio and Live*

**What a groove is.** A groove is a 1- or 2-bar template on a 16th-note grid: how far each 16th slot sits ahead of or behind the straight grid (in beats) and how loudly it is accented relative to the clip's mean velocity. Saved grooves live as small JSON files in your HypnoMix folder (`~/.hypnomix/grooves/`, or `$HYPNOMIX_HOME/grooves/`). A groove saved under a name that is taken gets a number (`swing-16-2`), so an earlier groove is never replaced.

**Extract a groove.** Read from a MIDI clip in a Live set (`.als`), a REAPER project (`.rpp`), a HypnoMix Studio region (`--region ID`), or an audio file (onsets measured with librosa, pass `--bpm`):

```
hypnomix groove extract "Drums.als" --track Drums --name swing-16
hypnomix groove extract "Drums.rpp" --track Drums --bars 2 --name pocket-2bar
hypnomix groove extract "Loop.wav" --bpm 120 --name audio-pocket
hypnomix groove extract --region 42 --name studio-groove
```

**Apply a groove.** Defaults are gentle (`--timing 0.5`, `--velocity 0.5`, `--random 0.0`) so the player's own feel stays and notes are never hard-quantised unless you ask for `--timing 1.0`. Project files are only read and written to a NEW file; originals and earlier outputs are never overwritten (an `--out` name that exists is refused). In a REAPER item, muted notes, CCs and text events stay where they are; only the playing notes move.

```
hypnomix groove apply "Keys.als" --groove swing-16 --timing 0.5 --out "Keys (grooved).als"
hypnomix groove apply "Keys.rpp" --groove swing-16 --timing 0.5 --out "Keys (grooved).rpp"
hypnomix groove apply --region 45 --groove swing-16 --timing 0.5
```

**Inspect saved grooves.** List or print the per-16th offsets and velocity multipliers:

```
hypnomix groove list
hypnomix groove show swing-16
```

**HypnoMix Studio undo.** All note moves for a region go to the open HypnoMix Studio engine in one `midi_note_edit` call, so one undo step puts them all back.

## Groove Drummer (HypnoMix Studio & Ableton Live)

Click **Groove Drummer** in HypnoMix Studio's Arrangement or Session toolbar (or open **Create ▾ → Groove Drummer**) to launch the virtual session drummer, Seed Groove DNA extractor, and audio-to-kit slicer. In Ableton Live, `python -m hypnomix.app.groovedrummerdevice` builds the matching **HypnoMix Groove Drummer** Max for Live MIDI effect.

- **12 studio styles & 4 song structures:** pick from *Indie Studio Pocket*, *Neo-Soul / Laid-Back*, *Golden-Era Boom Bap*, *70s Funk & Clyde Pocket*, *Deep / Classic House*, *Hypnotic Motorik / Kraut*, *Lo-Fi Chillhop*, *Modern Pop / Funk-Pop*, *Amen / Breakbeat Roller*, *Half-Time / Bounce*, *60s Soul / Tambourine*, and *Intimate Slow Ballad* across editable **Full Song (64b)**, **Jam Sketch (48b)**, **Short Hook (24b)**, or **Endless Pocket (32b)** section layouts.
- **Human feel & 4-limb realism:** shape the performance on the 2D **Complexity × Energy** X-Y pad with **Swing**, **Laid-Back Pocket (ms)** (anchoring beat 1 while laying the backbeat into the pocket), **Humanize**, and section-end **Turnaround Fills**, with automatic 4-limb and open-to-closed hi-hat choke rules plus instant browser audition.
- **Seed Groove DNA & Audio-to-Kit Slicer:** seed the drummer from any MIDI clip or recorded audio drum loop in your session (extracting kick, snare, and hi-hat Groove DNA), then choose **Pull Samples From Audio** (slicing one-shot WAV hits into an `.sfz` / `.sf2` kit inside the session's `Samples/GrooveDrummer_…/` folder), **New Kit** (5 built-in multi-velocity SFZ/SF2 kits: *Studio Acoustic*, *Tight Indie Dry*, *Dusty Boom-Bap*, *Warm Club*, and *Vintage 70s*), or **Keep Current Kit**, laying out named section MIDI clips and markers in one undo step.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#groove](https://hypnomix.bradfieldenterprises.org/wiki/#groove)
