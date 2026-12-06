# How your players sit on the beat

*feel · the push, the lay-back and the swing of your own drummer, measured in milliseconds*

Every player has a place in the beat. A snare that sits a hair behind, hats that lean forward, an eighth note that is swung a little. That place is what makes a part sound played rather than typed in, and it is what the other Workshop tools borrow when they make something new for your song. `feel` measures it, from your own recording, in milliseconds.

```
$ hypnomix feel --sheet sheet.json --drums drums.wav          # print the report, write nothing
$ hypnomix feel --sheet sheet.json --drums drums.wav --out feel # write feel.json and a new sheet.json with the feel in it
$ hypnomix feel played.mid --sheet sheet.json                    # notes you played into a MIDI file: measured exactly
$ hypnomix feel --sheet sheet.json --stem kick=k.wav --stem snare=s.wav --stem hat=h.wav
```

It prints a few plain sentences first, then the numbers behind them.

For example: *the snare sits 9 ms behind, the hats push 6 ms, swing 54 percent.* "Behind" means later than the grid, "push" means ahead of it, and swing is where the off-beat eighth falls inside the beat: 50 percent is straight, about 67 percent is a triplet feel.

- **Hits, sorted by where their energy is.** A low thump is a kick, a mid crack with some top end is a snare, a high tick with nothing much below it is a hat, and anything that fits none of these (a tom, a cymbal, a shaker) is "other". Each hit carries a confidence: how clearly its energy sits in one place. A kick and a hat that land on the same beat are timed apart, each in its own frequency band. A hit has to come up fast and stand clear of the tail it sits in, so the ripples in a little room's reverb are not counted as hits.
- **Per slot of the beat.** For each instrument, the median offset in milliseconds at each sixteenth (or at the triplet slots, in a bar the sheet marks as triplet), with its spread and how many hits it comes from. A slot with too few hits is not trusted and is filled in smoothly from its neighbours.
- **The accent pattern.** How hard each instrument plays on each slot and on each beat of the bar, and how the playing gets harder in the louder sections. From audio this is the loudness of each hit; from MIDI it is the real velocity. Also the share of ghost notes: hits well under the instrument's usual strength.
- **How loose.** What is left of the timing after the habits are taken out is white scatter, in milliseconds. A tight player is under 2 ms; a loose one is 8 or more.

**The grid is not fitted to the hits.** Offsets are measured against the bar lines and tempo map of the lead sheet (`--sheet`), or, for a MIDI file, against the file's own tempo. If the grid had been fitted to the same hits, every offset would come out as zero. The audio you give has to start at the same moment as the recording the sheet was read from. If the whole kit sits 12 ms or more off the grid, that is usually a recording delay or bar lines read a little late, not the players. By default (`--anchor auto`) `feel` takes that shift out, says how much it was, and writes the sheet without it, so it never becomes a habit that `humanise` would copy. `--anchor grid` keeps the shift exactly as measured; `--anchor kick` (or `all`) measures the instruments against the kick (or the whole kit) instead.

**Audio is checked before it is believed.**

- The hits of one instrument must sit in clusters at its slots. An instrument whose hits mostly fall between the slots is a room's tail or bleed rather than a player: it is left out and the report says why.
- The song's swing is the one the most hits agree on, not a plain median of the instruments. An instrument that disagrees with it from few or scattered hits borrows it, and instruments that disagree are named.
- A kick or snare spread over many slots, or with a big share of soft hits, gets a note. Extra soft copies of every hit are what a room looks like, and the count would be too high.
- From a full mix, hits on beats and slots where the instrument never plays (a kick's body read as a snare) are left out of the habits and the hit list. The hit lists written for a mix are marked `from_mix` and never replace a list read from a stem or a MIDI file.

**Pitched instruments.** `--stem bass=bass.wav` (or keys, pad, voice) finds a note by its rise in loudness after a dip and times it at the foot of that rise, not at half height, so a slow attack is not read late. A note that joins the one before with no dip cannot be seen, so the count is a floor, and the offsets are good to a few milliseconds. Every instrument found is named in the report, drums or not.

**What it writes.** With no `--out`, nothing: it prints. With `--out DIR` it makes a new folder `DIR/feel-1/` holding `feel.json` (the feel and the hit lists), `sheet.json` (a copy of your sheet with the feel and the kick, snare, hat and other hit lists written in; your own sheet file is never touched), `feel.txt` (the report), a `.prov.json` beside each, and `manifest.json`. `humanise` and the other Workshop tools read the feel from that sheet. It makes one measurement, so `--takes` and `--lock` are refused: there is nothing to choose between.

**Where it is rough, it says so.**

- From a **drum stem or a drum bounce** the result is the most reliable. From a **full mix** the drums are pulled out first and the sorting is rougher: a bass note looks like a kick. An instrument found in a mix is kept only when its scatter, confidence and fit to the grid are good enough, and the report says which were left out. A drum stem answers it properly.
- A hat that lands within about 12 ms of a snare or a kick cannot be told from it, and is counted with it. A very soft hat under a loud snare's tail can be missed. A low tom with no top end can be sorted as a kick; its confidence is lower.
- Rolls, flams and fills sit between slots: they are kept in the hit list and left out of the habits.
- Where an instrument has fewer than 8 hits on the grid, nothing is measured for it, and the Workshop tools use small stated defaults there (every offset 0, the song's swing, 3 ms of jitter) and say so. The song's swing is the one this measurement records for the whole kit, so an instrument nobody measured still swings with the drums.

It takes about a fifth of a second for 30 seconds of drums (a few seconds for a full mix, which has to be separated first). **Measured, not heard:** every number here is arithmetic on the audio or the notes, checked against synthetic drums with known offsets. Whether the measured feel is the feel you like is for your ears.

See also `humanise` (applies the measured feel to a part made by rule), `leadsheet` (the sheet this reads), and the overview of the Workshop tools.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#feel](https://hypnomix.bradfieldenterprises.org/wiki/#feel)
