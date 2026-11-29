# Groove pool

*hypnomix groove · extract a 1- or 2-bar groove from MIDI or audio and apply it gently in Live, REAPER or HypnoMix Studio*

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

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#groove](https://hypnomix.bradfieldenterprises.org/wiki/#groove)
