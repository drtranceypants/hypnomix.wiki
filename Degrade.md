# Make clean audio sound worn

*degrade · wobble, hiss, dropouts, lost highs and bit depth, level-matched, into new files*

Clean digital audio is sometimes too clean for a song. `degrade` takes one audio file (a part, a stem, a whole mix) and makes a worn copy of it, with fine controls and starting points named by what they do. Nothing is downloaded or modelled: every sound it adds is made by a small rule inside HypnoMix, and the same seed gives the same file, byte for byte.

```
$ hypnomix degrade guitar.wav                                      # print what it would do, write nothing
$ hypnomix degrade guitar.wav --preset blown-tape --out worn      # worn/degrade-1/guitar-degraded-take1.wav
$ hypnomix degrade mix.wav --preset slowed-print --slow-cents 40 --out worn
$ hypnomix degrade vox.wav --wow-cents 14 --no-dropouts --hiss-db -48 --amount 0.6 --wet 0.8 --out worn
```

Six starting points, named by what they do. A preset only fills the options you left alone.

- **worn-cassette** (also the default): a little saturation, slow wobble, a dull top end, hiss and now and then a short dropout.
- **blown-tape**: hard saturation, pumping, a heavy wobble, a dark top end, many dropouts, a narrower image.
- **dusty-record**: a slow warp at the speed of a 33 rpm record, a soft top end, surface hiss and a steady crackle of clicks.
- **thin-radio**: a narrow band with a honk, some push, a little hiss, in mono.
- **crushed-low-bit**: 8 bits at a low sample rate with the aliasing left in.
- **slowed-print**: slow the audio by 25 cents, wear it lightly, and return it to pitch.

The stages, in signal-flow order. Each has a switch (`--no-wobble`, `--no-hiss`, ...) and a few numbers.

- **print**: `--slow-cents` (or `--slow-percent`) slows the audio, wears it at that slower speed, then returns it to pitch and to its own length. The wear that was added while it was slow comes back a little higher, as it does on a real machine. `--keep-slow` leaves it lower in pitch and longer, and the report says the new length. `--keep-length` leaves it lower in pitch but stretches it back to the original length (Rubber Band if it is installed).
- **pump**: compression pumping. The loudest parts push the level down by `--pump-db` and it swells back over `--pump-release-ms`.
- **saturation**: a soft tape-style curve, `--drive` 0 to 1, run at twice the sample rate so its harmonics do not fold back as aliasing.
- **wobble**: wow (slow, `--wow-cents` at `--wow-hz`) and flutter (fast, `--flutter-cents` at `--flutter-hz`) from a moving fractional delay. The wobble is a few steady sine components with seeded phases, centred so the timing goes earlier as often as later; the report says by how many milliseconds at most. There is no random drift in it, so a part never wanders off the beat.
- **tone**: the top end rolls off at 12 dB per octave from `--hf-loss-hz` (3 dB down there), a head bump (`--head-bump-db` at `--bump-hz`) and a low cut.
- **band-limit**: a steep band, `--band-low-hz` to `--band-high-hz`, with an optional mid honk.
- **dropouts**: random short level dips with a duller tone inside: `--dropout-rate` a minute, `--dropout-ms` long, `--dropout-db` deep. They are random on purpose; a dropout on the grid sounds programmed. They never overlap.
- **crush**: bit depth (`--crush-bits`) and sample-rate reduction (`--crush-rate-hz`) with the aliasing left in. With `--crush-smooth` the audio is band-limited first and the bits are dithered, so the damage is softness and a steady noise instead. `--crush-jitter` wobbles the sample clock.
- **narrow**: a narrower stereo image, `--width` 1 untouched, 0 mono.
- **hiss, hum, crackle**: beds made by HypnoMix and added after the stages above. Hiss is set by its RMS level in dBFS (`--hiss-db`), hum by its mains frequency and level, crackle by clicks a second and the peak of a typical click.

**One knob for all of it.** `--amount` from 0 to 1 scales every stage together: wobble depth, drive, dropout rate and depth, how far the top end is cut, how far the bits fall, the level of each bed, how long the print is. 0 changes nothing, 1 is the numbers as written. `--wet` blends the worn result with the untouched source, a parallel blend. The beds count as part of the worn result, so `--wet` lowers them too: `--hiss-db -50` with `--wet 0.5` puts the hiss at -56 dBFS in the file, and the report says both numbers.

**What it keeps.** The result has exactly the length of the source (only `--keep-slow` changes it, and says so), the source's sample rate and channels, the source's integrated loudness (`--no-match` to leave the level alone), and a true peak at or under -1 dBTP. Silence in gives only the beds, or silence when the beds are off. The source is never touched and a file is never written over.

**Bars and takes.** `--takes N` makes N variants with different wobble phases, dropout places and noise. With the song's lead sheet (`--sheet`), `--protect 3,4,9-12` keeps those bars clean (the source itself, with short equal-power fades at the edges) and `--lock 3,4` keeps those bars from the previous take written in `--out`. Both read the bar lines from the sheet, so the audio has to start at the song's start. The loudness match and the peak guard are done with the kept bars in place, and a dropout that would have fallen wholly inside them is left out of the report and the `.events.json` (the report says how many), because the source was put back over it.

With `--out DIR` each take is a 24-bit WAV, with an `.events.json` that lists where every dropout fell, how many clicks were placed and what was measured, a `.prov.json` beside each file and a `manifest.json`. It works on files up to 10 minutes (it keeps the whole file in memory, roughly half a gigabyte for every minute of stereo audio); 30 seconds of stereo audio takes a couple of seconds.

**Measured, not heard.** The stages are checked by measurement: the pitch swing and its rate, the roll-off, the noise floor that was added, how many dropouts and how deep, the effective bit depth, the aliasing, the speed of the print, the length, the loudness and the peak. Whether the wear sounds good is for your ears. Listen against the source and use `--amount` or `--wet` to find the point where it helps the song. See also `echo`, `reverb` and `granulate`.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#degrade](https://hypnomix.bradfieldenterprises.org/wiki/#degrade)
