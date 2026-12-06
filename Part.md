# Add one instrument that plays along

*part · a bass, pad, chords, arpeggio, counter-melody or hook that follows your chords, your kick and your singer · MIDI takes to choose from*

The lead sheet already knows what a musician would write down about your song: where the bars fall, which key each part is in, what the chords are, how hard each section plays, where the kick lands and where the singer rests. `part` uses all of it to add one more instrument. It makes several takes of the same part, as MIDI you can edit in any program, and each take has a plain synthesised sketch so you can hear the notes before you put them on a real instrument. One role per run, so a band is built one instrument at a time.

```
$ hypnomix part --sheet sheet.json --role bass                    # print what it would play, write nothing
$ hypnomix part --sheet sheet.json --role bass --out takes         # write takes/part-1/take-1.mid ... take-4.mid and a sketch of each
$ hypnomix part --sheet sheet.json --role pad --voicing open --sections chorus --out takes
$ hypnomix part --sheet sheet.json --role counter --bars 9-16 --out takes
$ hypnomix part --sheet sheet.json --role hook --motif-seed 7 --takes 6 --out takes
$ hypnomix part --cells                                                # the rhythm cells each role can use
```

The six roles

- **bass** (E1 to G3): roots, fifths, octave pops and a step into the next chord, one note at a time. The rhythm is locked to the kick hits in your lead sheet: each kick gets a note, and `--follow-kick` is the share of the bass's notes that sit on a kick (the rest are pick-ups and off-beats; the share cannot fall far below what the kicks it plays and the room in each bar allow, and when a take cannot reach a low value the report says how low it went). A bar with no kick, or a song with no drums, plays one of the written rhythm cells instead. **The sheet has to hold the kicks for the lock to happen**: a sheet made from nothing has none. Give it the song's kicks with `hypnomix feel DRUMS --sheet SHEET --out DIR` (DRUMS is a drum stem or bounce, or a MIDI file of the drums, such as a `drums` take) and use the new `sheet.json` it writes, or read the song with `leadsheet`, which finds the kicks itself when the recording has drums. The report says "the sheet holds no kick hits" and repeats this where you need it. Beats 1 and 3 are always chord tones, the first note of every chord is its root (the named bass note of a slash chord, when it has one), and the step into the next chord is a scale step, never a half step, unless you ask with `--chromatic`.
- **pad**: sustained chord voicings around middle C. For each chord it considers every way to voice it in the register and picks the sequence that moves the voices least from chord to chord. `--voicing close`, `open` or `drop2` spreads them, `--voices` sets how many. Every note is a tone of its chord, never doubled at one pitch: if your `--range` is too narrow for the voices or the spread you asked, the chord is voiced closer together, then with fewer voices, and the report counts those chords. A note that stays between two chords is held, not struck again, and the pad is struck again only when the chord changes, or as `--strike` asks (every bar, every beat, or on the kick).
- **comp**: rhythmic chords from the written rhythm cells, busier where the section's energy is higher, with the same voice leading as the pad.
- **arp**: the chord's tones one after another. `--pattern` up, down, updown or random (a random walk), `--rate` as a note value (1/4, 1/8, 1/16, or a triplet like 1/8t), `--octaves` and `--gate`. A bar your sheet marks as triplet gets triplet steps, never straight sixteenths against it.
- **counter**: a counter-melody that moves mostly by step in the key, lands on chord tones on strong beats, ends each phrase on a chord tone, and sings only in the gaps in the vocal. A leap over a fourth is followed by a step back the other way.
- **hook**: a motif of one or two bars built from the key's pentatonic scale and the chord tones, repeated and varied through a section (the same tune moved, turned upside down, shifted an eighth, cut short), and coming back at the start of each section of the same kind with the same rhythm and shape, fitted to the chord and key it finds there (so the same notes where the chords are the same, and the same tune moved to the new chord where they are not). `--motif-seed` keeps the motif and re-rolls only its variation.

The controls they share

`--bars 9-16,25-32` or `--sections chorus` choose where it plays. `--density` sets how busy it is, and the section's energy moves it (`--follow-energy`): a quiet intro plays less, a chorus more. `--range E1-G3` and `--octave` set the register. `--avoid-vocal` is the share of notes that would land on the singer that are left out (1 leaves them all out, with `--margin` beats of room either side); for a pad, chords and an arpeggio it is how hard the notes stay three semitones away from the singer's range, and the report counts the notes that still sit that close. Chords often cannot stay clear on their usual register, because it overlaps the singer's: the report then says so and names the `--octave` that leaves more room. `--complexity` adds passing notes, pick-ups and syncopation. An option a role does not use is named in the report's Notes and ignored. Three presets, `sparse`, `plain` and `busy`, set several at once; anything you set yourself wins.

Chords you are not sure of

A sheet that has not been approved and holds chords the reader was not sure of is refused unless you add `--draft`; a sheet with no chords at all is always refused. With a doubtful chord (under 35 percent sure) the part plays safe, roots and fifths only; `--unsure rest` leaves it out and `--unsure trust` plays it as written. The report counts them.

Your feel, not a machine's

Every take goes through the same feel layer as `humanise`. A bass note on a kick takes the kick's own timing habit at that place in the beat, so the bass sits with the kick; every other note takes its instrument's measured habit and swing, plus a little white jitter no larger than your players' own and never more than 8 ms. Where the song measured nothing for an instrument, small stated defaults are used (every offset 0, 3 ms of jitter) and the report says so. Nothing is quantised and no timing drift is made. If the song already has a part of that kind, the report names it: this is a second one, written beside yours, never in place of it.

What you get

With `--out DIR`, each take is `take-N.mid` and `take-N-sketch.wav`, a plain synthesised sketch made by HypnoMix, level-safe at or under -1 dBTP and as long as the song (its last few milliseconds fade out, so a note still sounding at the end does not click), each with a `.prov.json` beside it, and a `manifest.json`. The report shows the notes against the chord row, bar by bar. `--lock 3,4,9-12` keeps those bars from the previous take written in the same folder and makes the rest again. The bars come from the newest earlier run of the same role in that folder (a bass take is never kept inside a pad, and with no run of that role it stops and says so), and the report names a locked bar that lies outside the bars played now or that the earlier take never played. `hear` plays any take against your own mix. Nothing is written without `--out`, and nothing is ever written over a file.

**Measured, not heard.** For each take the report counts: the notes on beats 1 and 3 that are chord tones, the notes in the key's scale, the register, the bass notes that sit on a kick, the counter-melody's notes that fall wholly in a vocal gap, the share of its moves that are steps, and how many semitones the voices move per chord change against plain root-position chords. A different key partway through the song is followed bar by bar. These are arithmetic on the notes. Whether a take sounds good, or feels right on your song, is for your ears alone.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#part](https://hypnomix.bradfieldenterprises.org/wiki/#part)
