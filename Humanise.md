# Giving a made part your players' feel

*humanise · swing, habit and a little jitter taken from your own song, never a quantise*

A part made by a rule sits exactly on the grid, and that is what makes it sound made by a rule. `humanise` moves it, a little, the way your own players move: the snare a few milliseconds behind, the hats ahead, the off-beat eighths swung to the song's swing, the downbeat a touch harder than the weak beats. Everything it uses was measured from your recording by `feel`.

```
$ hypnomix humanise part.mid --sheet sheet.json                   # print what would change, write nothing
$ hypnomix humanise part.mid --sheet sheet.json --out takes --takes 4
$ hypnomix humanise drums.mid --profile feel.json --feel 1 --seed 3
$ hypnomix humanise bass.mid --sheet sheet.json --role keys       # use the keys' feel for this bass part
```

For every note it adds three small things to the start, and each one is a number you can read in the log.

1. **Swing.** The notes are pulled onto the song's swing (where its off-beat eighth falls), by the amount you ask. An instrument with a measured swing of its own keeps it; one nobody measured takes the song's swing (the one the sheet's feel holds), so a part made for a song whose drums swing is not left straight; its habit and its jitter stay at the stated defaults. A part already swung should be given `--swing 0`.
2. **The habit.** The measured offset of that instrument at that slot of the beat, times the amount you ask.
3. **A little white jitter.** Independent random draws, one per start (the notes of a chord start together and move together, so a chord is not smeared into a strum), with a standard deviation that is a share of how loose that instrument really was in the song, and never more than 8 ms. It is white on purpose: no slow wander, no drift, nothing that follows the note before. The same seed gives the same notes; a different seed or take gives different jitter.

Velocities keep your part's own level and accents. Each note is scaled by the measured accent of its slot (the instrument's velocity there over its own average, so a ghost note stays a ghost note and a backbeat stays a backbeat) and by how hard the section plays (the sheet's energy for that bar, against the part's own average), with a little spread. Where a slot was never measured the note keeps its own velocity, and a loudness read from audio is used only for its shape, never as a MIDI velocity. Note lengths are kept; a pitched note that now runs into the next one of its pitch is cut where that one starts. A drum part is split by the drum note (kick, snare, hat, other); a pitched part uses its own role (bass, keys, pad, lead, voice), or `--role`.

- `--feel X` is the master amount, from 0 to 1.5 (default 0.7). **0 changes nothing at all.** 1 is the song's measured feel. Above 1 the swing and the habit are exaggerated further; the jitter and the velocity change stop growing at 1.
- `--swing X` (0 to 1.5, default 1) how much of the song's swing to put on top of that (0 leaves the notes straight, 1 puts the off-beat eighth where the song's is, times `--feel`; never past a swing of 0.8); `--jitter X` (0 to 1, default 0.6) what share of the song's own scatter to add; `--velocity X` (0 to 1, default 1) how far velocities move to the pattern.
- `--preset gentle`, `measured` or `loose` sets those together; anything you type yourself wins.
- `--verbose` prints every note's move in the report as well (the list `--out` writes to the change log).
- `--takes N` (default 1) makes N takes with different jitter; `--lock 3,4` keeps those bars from the previous run in the same `--out` folder.

**Where nothing was measured** for an instrument (the sheet has no feel for it, or you gave none), small stated defaults are used: every offset 0, the song's swing (straight when the sheet holds none), 3 ms of jitter, a velocity spread of 8. The report says so for each instrument, so you are never told a feel was applied when it was not.

**What it writes.** With no `--out`, nothing: it prints a summary per instrument and the largest moves. With `--out DIR` it makes `DIR/humanise-1/` with `take-1.mid` (and `take-2.mid` ...), `take-1-changes.txt` (every note: its bar and beat, what the swing, the habit and the jitter each moved it by, and its velocity before and after), a `.prov.json` beside each, and `manifest.json`. Your input file is never changed. A note at the very start cannot move earlier than bar 1, beat 1, and the log says when that happens. Notes past the sheet's last bar are given the last bar's energy, and the report says how many there are and from which bar.

**Your own playing is not touched.** Parts you recorded are never quantised and never pulled onto a grid; `humanise` is for the parts the Workshop tools make, and it adds feel, it does not remove any. It takes less than a hundredth of a second for 32 bars of a full arrangement.

**Measured, not heard:** the log shows the arithmetic: the mean offset of the notes equals the measured habit, the jitter is within the song's own, the same seed gives the same notes. Whether it feels right is for your ears: try the takes against your own drums and keep what you like. See also `feel`, which measures what this applies.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#humanise](https://hypnomix.bradfieldenterprises.org/wiki/#humanise)
