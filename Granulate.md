# Grain textures from your own audio

*granulate · slow blooms, frozen moments, dust on the kick, from a piece of your own song*

A grain is a short slice of sound, from a few milliseconds to a couple of seconds, with a soft fade in and out. Play thousands of them overlapped and you stop hearing slices and hear a **texture**. `granulate` makes that texture from audio you already have: a pad from your own mix, a held chord, a vocal, a drum stem. Nothing else goes in. There is no AI model and no downloaded sample, and your file is never touched.

```
$ hypnomix granulate MIX.wav --preset bloom                       # print what it would make, write nothing
$ hypnomix granulate MIX.wav --sheet sheet.json --bars 5-8 --preset freeze --length-bars 4 --out takes
$ hypnomix granulate DRUMS.wav --sheet sheet.json --preset dust --out takes   # grains fired by the song's own kick
```

Like every Workshop tool it prints first. With `--out DIR` it writes `take-1.wav` to `take-4.wav` (four different draws of the same settings; `--seed` picks which) into `DIR/granulate-1/`, each with a `.prov.json` beside it. Nothing is written over a file.

**Ten starting points**, named by what they do. Pick one with `--preset`; anything you set yourself wins over it.

- **bloom**: a slow bloom of one chord. Long soft grains drifting very slowly through the source.
- **freeze**: a frozen moment held. The reading point stops and every grain re-reads that one spot (give it `--position` to choose the moment, `--length-bars` for how long to hold it).
- **cloud**: a soft cloud of the whole source, wide in the stereo field.
- **octave-up**: a shimmer an octave up, slow grains lifted twelve semitones.
- **dust**: dust on the kick. A short spray of tiny grains fires on every kick hit the lead sheet read.
- **swells**: reverse swells into each bar. Backwards grains build up and stop on every bar line.
- **stretch**: a stretched pad at one tenth speed, without a change of pitch.
- **sparkle**: a few tiny bright grains, high, kept in key, scattered across the stereo field.
- **drone**: a low drone an octave down, locked to the chord that is playing.
- **stutter**: evenly spaced grains on a sixteenth note, some backwards.

The controls

- **Size.** `--grain-ms` (5 to 2000), or a note value that follows the song's tempo: `--grain-note 1/16`, `1/8t` for a triplet, `1/4d` for a dotted note. `--size-spray` makes the sizes differ.
- **Density.** `--overlap` is how many grains sound at once, on average; `--density` is grains per second and wins when it is above 0. `--scatter` goes from evenly spaced (0) to random inside each slot (1).
- **Position and scan.** `--position` is where in the source reading starts, as a fraction of the part of it that **has sound**: a vocal that opens with nine seconds of rest is read from its first note, and the report says how much silence it skipped. `--scan` is how fast the reading point moves: 1 is the source's own speed, 0.1 is a tenth of it, **0 freezes**, a negative number reads **backwards**. `--spray-ms` lets each grain stray from the reading point.
- **Pitch.** `--pitch` in semitones, and `--pitch-spray` to give every grain its own pitch within a range.
- **Key lock.** `--key-lock scale` moves each grain so that what the source plays lands on the notes of the song's scale at that bar. `--key-lock chord` uses the notes of the chord playing at that moment instead. What the source plays is, in order: the note you give with `--root`; one steady pitch HypnoMix finds in the audio (a sung or played note: it is moved onto the nearest allowed note and retuned exactly, so every grain is a chord tone); otherwise, for a pad, a chord or a mix, the source's own pitch content, measured where each grain reads, and the whole-semitone shift that puts most of it on the allowed notes is chosen. Where that content is unclear (drums, noise, silence) the chord root there stands in. **The limit:** a chord moves as one block, so it lands on the target chord only as far as its own shape allows (a minor chord over a major chord keeps one note off), overtones count against every sound, and on a full mix the lock is weak. The report measures each take afterwards, and says how much of its pitch content sits on the chord or scale notes, what chance would give, and what the source itself reaches on its own chords. On the test pad moved over the chords, the share on chord tones went from 39% to 50% (the pad on its own chords reaches 52%); do not expect every grain of a pad or a mix to be a chord tone.
- **Space and shape.** `--pan-spread`, `--level-spray`, `--window` (hann, tukey, triangle, gauss, rise, decay) and `--reverse`, the chance that a grain plays backwards. Every grain also gets a short equal-power fade, so none can click.
- **Length.** `--length` in seconds or `--length-bars` in bars of the song. The output is exactly that long, to the sample. `--bars 5-8` uses only those bars of the file.
- **Trigger.** `--trigger kick` (or `snare`, `hat`, `bar`) fires grains in bursts on the song's own hits, including how far each one was played from the grid, so the texture sits where your drummer sits. `--burst-ms` or `--burst-note` sets the length of a burst, `--burst-at end` builds it up to the hit instead of starting on it, and `--burst-shape` makes it swell or die away.

**Keep what you like.** `--lock 2-3`, with `--out` pointing at the folder of the earlier run, keeps those bars of the earlier take exactly as they were and makes the rest again. A few milliseconds just outside a locked bar are blended so its neighbours do not click.

**Level and safety.** The loudness is matched to the part of the source you used (for a trigger, the loudness of the bursts, so the gaps stay quiet) and the true peak is held at or under -1 dBTP. If that needs the take turned down, it is turned down by one gain (no limiter, no clipping) and the report says by how many dB, so a spiky texture such as **sparkle** may come out quieter than its source and you are told so. If the loudness match runs into its own limit, the report says that too. The first and last 8 ms of a take fade in and out, so it can be dropped in at a bar line without a click. A source that is silent (or silent in the `--bars` you chose) is refused, with one sentence saying so. A take that still comes out silent (the reading point sits in a rest, or no kick falls in the part covered) is never written and never given a level; when every take is silent nothing is written and one sentence says why.

**Typos and out-of-range values.** A value outside its range is changed and listed at the top of the report, not only at the bottom. A negative `--length` is an error instead of quietly meaning the whole source. A note name that cannot be read in `--root` is an error even when key lock is off, and a `--root` given without key lock is said to be unused.

**Speed.** On an ordinary laptop 30 seconds of stereo output takes about a third of a second at the default four grains at once, and about a second for a wall of 32 at once. It uses only numpy.

**Measured, not heard.** What is checked is the grain count and sizes in the output, that a frozen cloud holds a steady spectrum, that a key-locked sine lands on scale tones, that a burst starts within a millisecond of its hit, the exact length and the true peak. Whether a texture is beautiful is for your ears. See also `sampler` and `chop`.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#granulate](https://hypnomix.bradfieldenterprises.org/wiki/#granulate)
