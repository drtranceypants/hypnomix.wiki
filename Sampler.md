# Play a clip as an instrument

*sampler · a sung note, a pluck or a hit becomes an instrument that plays a MIDI part in time with the song*

A part made by `part` or `drums` is only notes. `sampler` plays those notes with a sound of your own: a single sung note, a plucked string, a chord from your session, a drum hit. The only sound in the result is your clip. Nothing is downloaded and no model is used, and neither the clip nor the MIDI file is changed.

```
$ hypnomix sampler NOTE.wav                                        # what it found in the clip; writes nothing
$ hypnomix sampler NOTE.wav --midi take-1.mid --sheet sheet.json    # what it would play
$ hypnomix sampler NOTE.wav --midi take-1.mid --sheet sheet.json --out takes
$ hypnomix sampler HIT.wav --clip-kind hit --midi drums.mid --only-pitch 36 --out takes   # a kick part, the hit as it is
```

In the app it has a **Sampler** card on the Workshop tab (Create): choose the recording to make the instrument from (the song's own, a part you kept as a sketch, or an audio file) and the part to play on it (one of your kept Drums, Bass, Pad and other parts, or a .mid file). The app chooses the files itself and writes the takes into its own folder; until a part is chosen the card says so and has no Make button.

What it does with the clip, in order, and what it tells you about each step before it writes anything.

- **Finds the pitch.** It tracks the clip's pitch with HypnoMix's own tracker and then refines it on the audio itself. A clip with one steady pitch is "pitched"; a chord, noise or a drum hit is not, and plays from middle C unless you say what note it is with `--root` (a note name such as A3 or a MIDI number). Every note is then made at its exact pitch (A = 440 Hz, moved by `--tuning-cents` if your song sits off it), so a clip that was a little flat plays in tune.
- **Finds something to hold.** For a held sound it looks for the steadiest stretch (the level and the tone hardly move), cuts a loop that is a whole number of periods long, and joins its ends with a crossfade, so a note can last as long as the part says without a click. A pluck or a hit has no such stretch and plays once through. `--mode sustain` or `oneshot` overrules the choice.
- **Re-pitches each note.** Within `--resample-max` semitones of the clip (3 by default) it simply plays the clip faster or slower, like tape. Farther away, with `--clip-kind voice`, it first makes a copy shifted with Rubber Band, keeping the vowel colour, then moves the last few semitones by playing it faster or slower. Without Rubber Band installed it uses a built-in method that is rougher, and the report says so.
- **Shapes each note.** `--attack-ms` and `--release-ms` make the envelope, with at least 1.5 ms of fade always in place so nothing clicks. Velocity sets the level: velocity 127 is full, velocity 1 is `--vel-range-db` quieter (18 dB by default).
- **Round robin.** `--round-robin 3` starts a repeated note a few milliseconds into the clip, a different amount each time and never the same twice in a row, so a repeated note does not sound like a copy. It is random but fixed by `--seed`. Leave it at 1 for a pluck or a hit, whose first milliseconds matter.

The part and where it lands

- `--midi FILE.mid` is the part, from `part`, `drums` or any other source. `--track` picks one track by number or name; the default is all of them. `--transpose` moves it, `--only-pitch 36` plays only the notes of one pitch (handy for one drum of a kit), and `--no-repitch` plays the clip as it is on every note.
- **A drum part is played as it is.** The note numbers of a drum part say *which drum*, not which pitch, so when every track of the part is a drum track (as `drums` writes it) the notes are not re-pitched and the clip plays once through, whatever the note length. The report says so. `--repitch` or `--mode sustain` turn the old behaviour back on, and the report warns that a kick will then play far down and long. A part with several drum pitches plays the one clip for all of them, so use `--only-pitch` to pick a drum. A hit clip on a melodic part still re-pitches, like a tape, and the report says so once.
- With `--sheet`, notes are placed through the song's own tempo map, so they land on its bars even when the tempo moves; without it, through the tempo in the MIDI file. Notes are never moved: whatever feel the part has, it keeps.
- The output starts at the song's second 0, like every part hypnomix renders, so it lines up sample for sample with the mix. It is as long as the part plus the last release; `--length` makes it exact and `--to-song-end` makes it as long as the song.

**What it writes** (with `--out DIR`, into `DIR/sampler-1/`, never over a file): `take-1.wav` (the rendered part), `take-1.mid` (the notes as they were played), `instrument.json` (what it found in the clip), and a `.prov.json` for each. `--lock 3-4` keeps those bars of an earlier take exactly and renders the rest again.

**Level and safety.** If the whole rendering would pass -1 dBTP it is turned down by one gain, with no limiter and no clipping, and the report says by how much. A note cut off by the end of the output gets a short fade.

**What counts as played.** Only the notes that *start inside* the output are counted, rendered and written to `take-1.mid`. If `--length` is shorter than the part, the report says how many notes start after the end and are not played, and a take with no note in it at all is flagged as silent instead of being written without a word. A value outside its range is changed and listed at the top of the report.

**Speed.** A part of 128 notes over 32 bars (about a minute of audio) renders in a second or two on an ordinary laptop. A voice with far-away notes also needs a Rubber Band pass for each shifted copy, a fraction of a second each.

**Measured, not heard.** What is checked is that notes play at their pitch to within 10 cents (in practice well under 1 cent for a clean clip), that each note starts at the time the tempo map gives, that the loop join adds no click, the exact length and the true peak. Whether the instrument sounds like something you want is for your ears. See also `granulate` and `hear`.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#sampler](https://hypnomix.bradfieldenterprises.org/wiki/#sampler)
