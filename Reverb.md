# A reverb made by HypnoMix

*hypnomix reverb · hall, plate and impulse-response engines, shimmer, freeze and ducking, rendered offline into a new file*

**The idea.** Sometimes a part wants a room that your own session does not have, or a tail that is exactly four beats long, or a pad held out of the last chord. `hypnomix reverb` reads one audio file (a part, a stem, a mix) and renders its reverb into a **new** file. Everything is made by rule from numbers: no model, no sample, no loop, nothing downloaded. It prints what it would make first and writes nothing until you add `--out DIR`.

Try it

```
$ hypnomix reverb vocal.wav                                    # the report: decay, tail, levels, peak. Nothing is written
$ hypnomix reverb vocal.wav --preset warm-hall --out takes     # takes/reverb-1/vocal-reverb-take1.wav, the reverb alone
$ hypnomix reverb vocal.wav --engine plate --decay 1.8 --mix 0.3 --out takes   # reverb and source together
$ hypnomix reverb pad.wav --sheet sheet.json --decay-bars 1 --predelay-beats 0.25 --out takes   # tied to the song's tempo
$ hypnomix reverb chords.wav --sheet sheet.json --freeze --freeze-at 9 --freeze-bars 4 --out takes   # hold bar 9's tail as a pad
```

**Three engines.**

- `--engine hall` is a feedback delay network: 8 or 16 delay lines of prime lengths, mixed back into each other by an energy-keeping matrix, with a damping filter in every loop so the highs die sooner than the mids, slowly moving line lengths, a diffuser in front and early reflections. `--size` runs from a small room (0) to a large hall (1). The decay is set from the length of every line, so the tail falls 60 dB in `--decay` seconds.
- `--engine plate` is a dense, bright reverb from two linked loops in a figure of eight, built from a published 1997 design and scaled to your sample rate. It is fed from a mono sum and gets its stereo from taps along the loops. A very short decay needs short loops, so on a short decay it makes `--size` smaller and says so.
- `--engine ir` builds an impulse response from shaped noise (three bands that decay at their own rates, plus early reflections from a box-shaped room) and convolves your audio with it. `--shape gated` holds full level for `--gate-hold` seconds, then cuts it in `--gate-fade` ms. `--shape reverse` is the true reverse reverb: the build-up arrives right up to each sound and ends where it begins (the file keeps the source's length, so a build-up before the very first sound is lost). `--shape swell` plays the tail backwards after each sound. `--write-ir` saves the impulse response as a WAV so you can load it into a convolution reverb of your own.

**The controls.** `--decay` in seconds, or `--decay-bars N`: the tail falls 60 dB in N bars of the song's tempo (the average tempo of the lead sheet, said in the report). `--predelay` in ms or `--predelay-beats`. `--damping` and `--damp-hz` (how much sooner the highs die, and where; on the ir engine the highs are fully damped from that frequency up), `--low-cut`, `--high-cut`, `--width` (0 mono to 1.5 wide), `--modulation`, `--diffusion`, `--early`, `--lines` and `--matrix` for the hall. `--mix` is 1 for the reverb alone (the default) down to 0 for the source; blends keep equal power, so a blend stays as loud as the source. `--level` moves the reverb up or down from the source's loudness.

**Shimmer, freeze and ducking.** `--shimmer` feeds the tail back through a pitch shift (an octave up by default, `--shimmer-semitones`), up to three passes, each quieter; its feedback gain is at most 0.55, so it cannot run away. `--freeze` holds the tail at one moment (`--freeze-at` a bar number, or the end of the source) for `--freeze-bars` bars or `--freeze-seconds` as a steady pad: it keeps the spectrum of the tail and gives it new random phases in every frame, with equal-power fades in and out. `--duck` pushes the reverb down by up to that many dB while the dry source plays and lets it back in the gaps.

**Starting points** (`--preset`, filling only what you left alone): `small-room`, `warm-hall`, `big-hall`, `bright-plate`, `soft-plate`, `gated-snare`, `reverse-swell`, `vocal-space`, `shimmer-pad`, `held-pad` and `ducked-tail`.

**What it checks, by measurement.** The report gives the decay measured on the engine's own impulse response (700 Hz to 1.4 kHz) next to the one you asked for; the engine is tuned until they agree, whatever the damping, and the report says plainly (with a note) when the decay ends more than 15 percent off. At strong damping on a short decay the damping filters cannot take the highs down that far without the low end ringing much longer than the middle, so the damping is made weaker and the report says so; the decay you asked for still holds in the middle band, and the low end below it can ring up to about a third longer. The reverb is matched to the source's integrated loudness; the true peak is at or under -1 dBTP (the report says if the limiter acted); the length is exactly the source plus the tail, which is said (the reverse shape adds none, the gated shape adds only its hold and fade); a source that runs well past the end of the lead sheet gets a note, because the sheet's tempo stops there; silence in gives silence out; the same seed gives the same file, byte for byte. `--takes N` makes N variants with different random details of the room, and `--lock 3,4` keeps those bars from the previous take written in `--out`.

**Not judged by ear.** These are measurements. Whether a hall suits your song, whether a shimmer is lovely or too much, whether the freeze sounds like a pad or like a machine: listen before you keep it. It is also not a copy of any other reverb; it is HypnoMix's own, close in kind and not identical.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#reverb](https://hypnomix.bradfieldenterprises.org/wiki/#reverb)
