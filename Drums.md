# Drums that fit your song

*drums · a drum part from nothing, or only what your own drums leave free · MIDI takes to choose from*

A drum part is easy to want and hard to get right: it has to fit the bars, rise and fall with the song, and sit on the beat the way your own players do. `drums` makes that part for you, as several takes to choose from, and gives you the notes as MIDI so you can change anything. It works in two ways: from nothing, or around the drums your song already has.

```
$ hypnomix drums --styles                                         # the sixteen styles and what each one is
$ hypnomix drums --style "half-time" --bpm 84 --bars 16          # from nothing; prints a chart, writes nothing
$ hypnomix drums --sheet sheet.json --out takes                 # follow your song; write takes/drums-1/take-1.mid ... take-4.mid
$ hypnomix drums --sheet sheet.json --around --out takes        # only what your own drums leave free
```

From nothing

A style is not one fixed pattern. It is a set of weights for each piece (kick, snare, hats, open hat, ride, shaker and so on) on the grid of twelve steps to the beat. A top weight is always played, the backbone of the style; the lower weights are played now and then. So every take is a different draw from the same style, and a bar is never copied note for note. The styles are written as plain data by hand, described by how they feel: straight rock, half-time, four on the floor, boom bap, shuffle, funk sixteenths, train beat, ballad, waltz in three, six-eight, five-four, seven-eight, a slow twelve-eight, a brushes-style sparse beat, claps and a shaker, and driving eighths. `--style auto` picks the first one that fits your song's bar length, so a song in three gets a waltz and a song in seven gets seven-eight.

Give it your lead sheet and it follows the song: the real bar lines and tempo map, and the energy of each section. A quiet intro drops to the hats; a chorus opens up with the open hat or a ride and a crash on its first bar. `--follow 0` ignores the sections. Without a sheet, `--bpm`, `--bars`, `--meter` and `--form` (like `intro 4, verse 8, chorus 8`) make a plain one to try a style.

- **Density** (`--density`, 0 to 1): how busy. The always-played backbone stays at 0; the other weights turn into chances that rise with the number.
- **Syncopation** (`--syncopation`): 0.5 plays the style as written, lower straightens it, higher pushes the extra notes onto the off-beats.
- **Ghost notes** (`--ghosts`): quiet extra snare notes between the backbeats, never on a snare that is played.
- **Fills** (`--fills` none, sections, every4 or every8; `--fill-length` in beats): a run of snare and toms in the last beats of the bar before a section change, and a crash on the new section's first bar when it is a loud one. A kit without a snare, clap, rim or toms to fill with says so in the report and plans no fills.
- **Variation** (`--vary N`): inside a section the groove repeats, and every Nth bar is drawn again so it breathes. 0 loops it.
- **Swing** (`--swing`): `auto` takes the swing your own players showed, else the style's; or a number from 0.5 (straight) to 0.75. Styles built on triplets or on six or twelve eighths keep their own grid.
- **Kit** (`--kit kick,snare,hat,toms,crash`): which pieces play. Ask for a piece the style does not write and it is made from the style's backbeat or hat pattern.
- **Even spreads** (`--euclid "kick=3,8; hat=7,16"`): for the pieces you name, K hits spread as evenly as possible over N steps of the bar (a third number turns it), instead of the style. The other pieces stay the style's.

Three presets set several of these at once: `sparse`, `steady` (a plain loop, no fills) and `busy`. Anything you set yourself wins over a preset.

Around your drums

With `--around` the tool reads the drum hits in the lead sheet and adds only what the song leaves free: a shaker or tambourine layer, claps on the backbeat, ghost notes between the song's own snares, and fills into the section changes. It never doubles a hit: a note that would land within 30 ms of any hit the song already has is dropped, and the report counts what was left out and why. That is strict on purpose. Claps on the backbeat appear only where the song has nothing on it, and a shaker on a song whose hats play every sixteenth finds little room. `--layers shaker,tambourine,clap,ghosts,fills` chooses the layers. The take holds only the added notes, so it sits beside your own drums.

Your feel, not a machine's

Where the lead sheet measured your players, each piece takes their slot-by-slot timing habit, their swing and their velocity habit, and then a little white random jitter: a share (60 percent, the same as `humanise`) of how loose the song already is, and never more than 8 ms of scatter however loose the recording was. The timing comes from the same feel layer `humanise` uses, so the two agree. A kick that your drummer plays a few milliseconds early is played early; a tight song gets no extra looseness, and a very loose one is reported as held to the ceiling. Where nothing was measured the report says so and uses small stated defaults (every offset 0, 3 ms of white jitter, of which 60 percent is added). Nothing is quantised, and no slow drifting of time is added.

What you get

With `--out DIR`, each take is `take-N.mid` (General MIDI drum notes on channel 10, any DAW can edit it) and `take-N-sketch.wav`, a plain synthesised sketch of it made by HypnoMix, level-safe at or under -1 dBTP and exactly as long as the song; the MIDI file is as long as the song too, even when the last bars are empty. Each file has a `.prov.json` beside it and a `manifest.json` lists the takes. Nothing is written without `--out`: you get a bar-by-bar chart of every take (X hard, x medium, o soft) and the counts per piece. The usual Workshop options apply: `--seed` (the same seed gives the same file), `--takes`, `--json`, and `--lock 3,4,9-12` to keep bars of the previous take while the others are drawn again. The sketch is a way to hear the notes and the timing; put the MIDI on a real kit. Hear it in your song with `hear`, and put a chosen take into a copy of your session with `land`.

So a bass can sit on these kicks

The lead sheet only knows the song's kicks once they have been measured: a sheet made from nothing has none, and a bass from `part --role bass` then plays rhythm cells instead of locking to a kick. To give the sheet the kicks of a take you chose, run `hypnomix feel take-N.mid --sheet SHEET --out DIR` and use the new `sheet.json` it writes (for a recording, `feel DRUMS.wav --sheet SHEET`, or `leadsheet SONG`, which finds them itself). A drums run that starts from nothing ends its report with this line.

**Measured, not heard.** What `drums` checks, it checks by measurement: the note counts follow the density, the backbeat is where the style puts it, fills sit in the bars before a section change, odd meters have the right bar length, an added note is never within 30 ms of a hit of the song, a locked bar is unchanged and the same seed gives the same file. Whether a take sounds good, or feels right on your song, is for your ears alone.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#drums](https://hypnomix.bradfieldenterprises.org/wiki/#drums)
