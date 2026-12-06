# Making new parts and textures

*the Workshop tools · a lead sheet of your song, report first, new files only*

Most of HypnoMix finds problems. The **Workshop** tools do the other half: they make something new for a song you already have, or for one you are starting from a few chords, **from the song itself**. A drum take that sits where your own drummer sits. A bass line that moves with your chords and locks to your kick. A vocal turned into a choir, a room for a dry part, a tape-worn copy of a loop. Each one gives you several takes to choose from, as plain files you can drag into your own session and edit.

There are 18 Workshop commands. In a terminal each one is its own command, for example `hypnomix drums`, and `hypnomix -h` lists them under the Workshop group (the code still calls them the Create tools: `hypnomix/create/`). This page is the overview, and [the guide](Making-new-parts) walks through two songs, one from nothing and one you have, with every command run. The [Workshop tab](Create-tab) in the app does the same by clicking.

Every Workshop tool follows the same few rules, so you can try any of them without risk.

- **Report first.** With no `--out` a Workshop command prints what it would make (a bar-by-bar chart, counts, the settings it used) and writes nothing. Add `--out DIR` to write the files.
- **New files only.** Results go into `DIR/<command>-1/`, then `-2` and so on. Nothing is written over a file, and your session and recordings are never changed.
- **Made by rule.** There is no AI model, no downloaded loop or sample, nothing leaves your computer. The same seed gives the same bytes, file for file. Audio is written as 24-bit WAV (smaller), or as 32-bit float with `--float`. Every output has a `NAME.prov.json` beside it saying how it was made, with the seed and the settings, and a `manifest.json` lists the takes.
- **Takes and locks.** `--takes N` makes N variants (4 for a part, a texture or a choir, 1 for most effects) and `--seed` chooses which. Keep the bars you like with `--lock 3,4,9-12`: those bars stay as they were in the previous take, and the others are made again. A bar the song does not have is refused with one plain sentence. So is any option a command has no use for (`--takes` on a command that makes one result, say): the same one sentence on every command.
- **Your feel, not a machine's.** Timing and velocity habits come only from what was measured in your own recording, plus a little random jitter that never exceeds how loose your players already are. Parts you played are never quantised, and no slow timing drift is made. Where nothing was measured, small stated defaults are used and the report says so.
- **Safe audio.** The true peak of everything it writes is at or under -1 dBTP, the loudness is matched to the source unless loudness is the point, every length is exact to the sample, every cut has a short fade, and no feedback loop can grow.

**The lead sheet.** All the tools stand on one small file, `sheet.json`: the song's real bar lines and tempo map, the key of each part, the chords of each bar (each with how sure the reader was), the sections and how hard each one plays, how your players sit against the grid, where the drums hit, and where the vocal rests. For a song you have recorded, `leadsheet` reads it from the recording and asks you numbered questions about what it was unsure of; you answer them and approve the sheet. Until you do, a tool refuses to build on chords it was unsure of, unless you add `--draft` and the report says so. A sheet with no chords at all is refused whatever you add, because there is nothing to build on. For a new song it is made from a few typed lines (tempo, key, chords like `Am F C G`, a form like `intro 4, verse 8, chorus 8`), and what you typed is taken as right. Every tool takes it with `--sheet`.

```
$ hypnomix leadsheet mix.wav --drums drums.wav --vocal vocal.wav --out lead      # read the song: a chart and numbered questions
$ hypnomix drums --sheet lead/leadsheet-1/sheet.json                           # print the chart and the settings, write nothing
$ hypnomix drums --sheet lead/leadsheet-1/sheet.json --out takes                # write takes/drums-1/take-1.mid ... take-4.mid
$ hypnomix drums --sheet lead/leadsheet-1/sheet.json --out takes --lock 5-8 --seed 2   # keep bars 5 to 8, make the rest again
```

**Chords must be checked.** A chord in the wrong bar is wrong however clearly it sounds, so the bar lines come first: play the click (`leadsheet --click`) over your song. Reading chords from a full mix is about 80 percent right on clean pop harmony, and less for sevenths, slash chords and dense mixes. On synthetic songs with known chords the reader got about 90 percent of the bars right; it has not been measured on real recordings. Treat the chart as a first draft to correct.

**Sketches, not instruments.** To audition a take, the tools render a plain synthesised sketch of it (made by HypnoMix) and `hear` lays it under your own mix at a matched level. It is labelled a sketch on purpose: it shows you the notes and the timing, and you put them on a real instrument.

The commands

**The song on one page**

- `leadsheet`: the whole song on one page, read from a recording, a Live set, a REAPER project or a HypnoMix Studio session, or made from typed lines, for you to correct and approve. `--show` prints the chart and the questions, `--set` and `--answer` correct into a new sheet, `--approve` says you checked it, `--click` plays the bar lines and chord roots over your song.
- [`chords`](Chords): read the chords of the song bar by bar, each with how sure it is, as the first page of a lead sheet.
- [`feel`](Feel): measure how your own players sit against the grid, per instrument and slot, with swing and velocity habits.
- [`humanise`](Humanise): give a part made elsewhere the feel measured from your song; never moves a part you played.

**Parts that play along (MIDI takes and sketches)**

- [`drums`](Drums): a drum part that fits the grid, feel and sections, or only what your own drums leave free.
- [`part`](Part): a bass, pad, chord, arpeggio, counter-melody or hook that follows the chords and keys; the bass locks to your kick.
- [`pulse`](Pulse): a rhythmic gate, pump or chop that follows the song's own drum hits, or a drone from the key.

**Textures and new sounds from your own audio**

- [`chop`](Chop): re-cut a recording on its own hits into a new arrangement that keeps the song's skeleton.
- [`granulate`](Granulate): turn a recording into clouds of tiny grains for texture.
- [`sampler`](Sampler): play a clip of yours as an instrument: a MIDI part and a rendered take.
- [`stack`](Stack): a choir that follows the chords, or harmonies and doubles, built from one vocal take; the lead is never touched.
- [`loopbox`](Loopbox): a local shelf of your own loops, fitted to the song's tempo and key, plus a starter pack and loops cut from your own song.

**Space and wear**

- [`reverb`](Reverb): a reverb made by HypnoMix, rendered offline: rooms, plates and halls.
- [`echo`](Echo): a feedback delay with darker, moving repeats, in time with the song's tempo map.
- [`degrade`](Degrade): worn-tape and lo-fi wear: wobble, noise, dropouts, lost highs and bit depth.

**Chains, hearing and keeping**

- [`recipe`](Recipe): run several Workshop steps in order as one named recipe.
- [`hear`](Hear): audition a part in your song as a labelled sketch, level-matched, with a click and a bar-by-bar chart. Always before `land`.
- [`land`](Land): place a chosen take into a new copy of your session as a switched-off track, or as plain files. The Live path has not been opened in Live.

**Also.** You can [ask the Assistant for a part in plain words](Askpart): a model chooses and tunes the settings, and the rules write every note. Three of the textures also run as [real-time effects in REAPER](Realtime). Agents follow the `create-parts` skill, and [`docs/CREATE.md`](Create-doc) is the reference for people who change the code.

Which tool for which job

- **part, drums or pulse.** `part` writes pitched notes that follow the chords; `drums` writes drum notes; `pulse` shapes the level of a sound with your own drum hits.
- **chop, granulate or sampler.** `chop` re-orders slices on the groove; `granulate` dissolves a recording into grains; `sampler` plays a clip as an instrument from MIDI.
- **reverb and echo, or the stock devices.** `reverb` and `echo` render a space as a new file in time with the song; `chain` and `automix` set your DAW's own devices up in a session.
- **stack, voices or vocalign.** `stack` makes new voices from one take; `voices` balances harmonies you recorded; `vocalign` times them.
- **loopbox or loops.** `loopbox` is a shelf of your own loops; `loops` looks inside a take played without a click.
- **leadsheet, key or sections.** `leadsheet` makes the sheet to build on; `key` and `sections` report on a mix and write no sheet.

**Measured, not heard.** What a Workshop tool checks, it checks by measurement: the notes are where the chart says, the level matches your mix, the true peak is at or under -1 dBTP, a locked bar is unchanged, the same seed gives the same file. All of it was checked on synthetic songs with known chords, timing and rests; no tool has been run on a real song yet, and nothing was judged by ear. Whether a take sounds good is for your ears alone: listen, keep what you like, and ignore the rest.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#create](https://hypnomix.bradfieldenterprises.org/wiki/#create)
