# Make a sound breathe with your drums

*pulse · gate, pump or chop a pad, a texture or a drone on the song's own kick, snare and hats*

**The idea.** A gated pad or a pumping texture is only as good as its timing. If the pulse sits on a grid but your drummer sits a few milliseconds behind it, the two never quite lock. `hypnomix pulse` takes its timing from the hits themselves: each kick, snare or hat of the lead sheet is used at the time it was **played** (its grid position plus its own measured offset), so the pulse is as late, as early and as loose as your drums are. It reads a sound, shapes only its level, and writes the result as a **new** file. It prints what it would make first (the pattern bar by bar) and writes nothing until you add `--out DIR`. Everything is made by rule: no model, no sample, no loop.

Try it

```
$ hypnomix pulse pad.wav --sheet sheet.json                               # gate on the kick: print the pattern, write nothing
$ hypnomix pulse pad.wav --sheet sheet.json --out takes                     # write takes/pulse-1/pad-pulse-take1.wav and its pattern
$ hypnomix pulse pad.wav --sheet sheet.json --preset pump-pad --out takes   # duck on every kick, swell back before the next
$ hypnomix pulse pad.wav --sheet sheet.json --trigger snare --every 2 --out takes
$ hypnomix pulse texture.wav --sheet sheet.json --mode chop --rate 1/8 --out takes   # a tremolo-chop on the song's own swing
$ hypnomix pulse --sheet sheet.json --feed-notes --out takes                # no file: a drone in the key, gated by the kick, plus the pattern as MIDI
$ hypnomix pulse pad.wav --drums drums.wav --bpm 96 --out takes            # no lead sheet: the hits are found in a drum recording
```

**Three modes.** **Gate** (the default) keeps the sound shut except around the chosen hits: each hit opens it over `--attack`, holds it for `--hold` and closes it over `--release`. `--depth 1` means silence between hits, `--depth 0.5` only a drop by half. **Pump** plays the sound all the time and ducks it on each hit by `--depth`, then lets it come back over `--release`. With `--fit-release` (on by default) a recovery that would run into the next hit is shortened so the sound is back at full level before every hit; the report says how many were shortened and checks, from the curve itself, how far each one had recovered. **Chop** is a tremolo-chop on the song's grid: one pulse every `--rate` (`1/8`, `1/16`, `1/8t`), each `--duty` of the step long. The steps use the swing your own drums were measured to play (`--swing 0`, the default, takes it from the lead sheet; give a number to override), the timing habit of the hat (or `--follow` kick, snare, other) at each position of the beat, and a little white jitter that is never more than the song's own looseness (`--loose` says how much of it, 0 to 1). Where nothing was measured the grid is straight and the report says so.

**Times.** `--attack`, `--hold` and `--release` are milliseconds (`80ms`, `0.2s`) or note values (`1/16`, `1/8d` dotted, `1/8t` triplet). A note value goes through the song's tempo map at each hit, so on a song whose tempo wanders the pulse keeps its musical length. Left empty, each mode has its own. No ramp is shorter than half a millisecond, so nothing clicks, and `--lead` lets the pulse open a few milliseconds before the hit if you want the sound to be up on it.

**Which hits.** `--trigger kick` (the default), `snare`, `hat`, `other`, a list like `kick,snare`, or `all`. `--every 2` uses every second hit (`--every-from` says which one to start with), `--bars 5-8,13` only the hits in those bars, `--min-strength` skips soft ones, and `--refractory` treats a kick and a hat played together as one trigger. `--probability` uses each hit by chance, with one seeded stream per bar so a locked bar keeps its pattern. `--follow-strength` lets each hit's own strength set how far the gate opens or the pump ducks (1: a soft hit does less; 0: all equal).

**The sound.** Give it any audio file: a pad, a granulated texture, a stem. It is read from the start of the song, so it must line up with the song the way your session's stems do. Leave the file out and `pulse` makes a **drone** instead: the key's root and its fifth (or the chord roots, with `--drone-follow chords`), built from partials that are exact octaves of the root and of the fifth, so the only notes in it are the root and the fifth. It moves slowly, with a few steady sine curves with seeded phases changing its brightness and letting two slightly detuned copies beat (never more than 5 cents); there is no random drift. Without a lead sheet give it `--key "A minor"` and a `--length`.

**Without a lead sheet.** `--drums FILE` finds the hits in a drum recording (`--drums-is-mix` for a full mix, which is rougher). The file is read in seconds, so a tempo (`--bpm`, with `--start` for the second the first beat falls on) is needed only for note values, bars, the chop and MIDI.

**As MIDI.** `--feed-notes` also writes the same pattern as a MIDI file: a note on every trigger, at the time it was played, as long as the pulse is open, with the velocity following the hit. In pump mode the sound is up almost all the time, so the notes mark where it **ducks**, each as long as the duck (down and back up). `--feed-pitch root` puts each note on the root of the chord at that moment (the key's tonic when there is no chord), or give a note name like `C2`, `key`, or a MIDI number. An instrument in your DAW then plays the pattern in sync with the drums.

**Starting points** (`--preset`): `gated-pad`, `snare-stabs`, `hat-flutter`, `pump-pad`, `deep-pump`, `chop-eighths`, `chop-sixteenths` and `triplet-chop`. A starting point only fills what you left alone.

**What it writes.** For each take: the audio (24-bit stereo, or `--bits`), `.pattern.json` (every trigger with its time, beat, bar, level and drum), the MIDI with `--feed-notes`, and with `--envelope-file` the control curve itself as an audio file (1 is open) that you can use as a control in your DAW. Each file has a `.prov.json` beside it, and the folder has a `manifest.json`. A file that exists is never written over and your source is never touched. The result is exactly as long as the source (or the drone's length), its true peak is at or under -1 dBTP, and it is **not** loudness-matched, because gating and pumping change the loudness on purpose; `--match-level` brings it back to the source's, `--level` moves it. A drone is made to peak at -9 dBFS before the gate, and with `--depth 0` (which leaves the sound untouched and needs no hits) you get the plain drone. `--takes N` makes variants where something is left to chance (`--probability` under 1, the drone's slow movement, the chop's jitter); with nothing random one take is written and the report says so. `--lock 3,4` keeps those bars from the previous take written in `--out`; in those bars the pattern in the report and in the pattern file is that earlier take's own, which is what you hear there.

**What it tells you.** The report lists the pattern bar by bar. A row uses a sixteenth for each step unless the bar needs a finer or a triplet row, and the row then says what its step is (`1/8 of a beat` for a 1/32 chop, `a third of a beat` for triplets); where swing puts a trigger between steps it is drawn at the nearest one and marked approximate. An option the mode or the source does not use (`--trigger` in chop mode, `--rate` in gate mode, `--key` or `--length` with a source file) is named in the Notes and ignored. With `--depth 0` the report says the sound is untouched and prints no timing it did not measure. When a source file is much shorter than the song, or no trigger falls inside it, the Notes say so, and the pattern file marks each trigger as inside the file or not.

**Not judged by ear.** It measures where each pulse opens against its hit, how much of the file is shut, how far a pump had recovered before the next hit, the level and the peak. Whether the pulse suits the song is for your ears: listen before you keep a take.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#pulse](https://hypnomix.bradfieldenterprises.org/wiki/#pulse)
