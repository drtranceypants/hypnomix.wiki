# A delay that follows the song's tempo

*hypnomix echo · repeats on the beat through your tempo map, swing, ping-pong, worn tape, ducking, multi-tap and throws*

**The idea.** A delay set in milliseconds lands on the beat only at one tempo. A song played without a click wanders. `hypnomix echo` sets the delay as a **note value** and works it out through the song's real tempo map, so a repeat of a sound at beat 12 lands at beat 12 plus the note value, wherever that falls in seconds. It reads one audio file and writes the repeats as a **new** file; it prints what it would make first and writes nothing until you add `--out DIR`. Everything is made by rule: no model, no sample, no loop.

Try it

```
$ hypnomix echo guitar.wav --sheet sheet.json                       # the delay time bar by bar. Nothing is written
$ hypnomix echo guitar.wav --sheet sheet.json --preset dotted-eighth --out takes
$ hypnomix echo guitar.wav --sheet sheet.json --time 1/8t --pingpong 1 --feedback 0.5 --out takes
$ hypnomix echo vocal.wav --sheet sheet.json --preset vocal-throw --out takes   # repeats only on each phrase's last word
$ hypnomix echo loop.wav --bpm 92 --time 350ms --out takes                 # no lead sheet: a steady tempo, or plain ms
```

**The time.** `--time` takes `1/4`, `1/8`, `1/16`, `3/16`, `1/8d` (dotted), `1/8t` (triplet) and so on, milliseconds like `350ms`, or `auto` (dotted eighths in straight bars, triplet eighths in bars the lead sheet marks as triplet). The delay time follows the exact beat-locked time to within 0.3 ms, in steps. A small step is a slow glide of one delay (a raised cosine over up to 120 ms, centred on the step, so it crosses the exact time there): the repeat is the same sound, so a held note keeps its level, and the pitch of the repeats moves by only a few cents while it glides (the report gives the largest figure). A big jump, such as a tempo change in the song, is a 12 ms crossfade between two readers. Nothing clicks. Very high notes (8 kHz and above) can vary a little in level as the delay glides, because the delay is read with a cubic interpolation; the loop's high cut hides this at its default. The report lists the time of every bar (with several taps, the loop time), and `NAME.taps.txt` keeps the full list, with each tap's own times under the loop time. A source that runs well past the end of the lead sheet gets a note, because the tempo after the last bar is carried on at the last tempo.

**Swing.** `--swing 0.667` puts the repeats of eighths and sixteenths on a swung grid (the delay alternates long and short). `--swing-from-feel` uses the swing measured from your own drums in the lead sheet; if nothing was measured it says so and stays straight.

**Feedback and character.** `--feedback` sends the repeats round again (at most 0.95, below 1 by design, with a soft limiter as a second guard). Every pass goes through `--low-cut` and `--high-cut`, so each repeat is darker than the last, and an optional soft saturation (`--drive`). `--pingpong 1` sends the repeats left, right, left. `--wow` and `--flutter` (with `--wow-hz` and `--flutter-hz`) move the delay time like worn tape: a few steady sines with seeded phases, with no random drift. The report says how far the timing moves, in ms and in cents of pitch. `--duck` pushes the repeats down while the dry sound plays and lets them back in the gaps.

**Multi-tap.** `--taps "3/16:1, 1/4:0.7:-0.5"` is a first pass of several taps, each `time:level:pan` (pan -1 left, 1 right). The feedback then recirculates the whole pattern every `--loop-time`, by default the longest tap.

**Throw.** `--throw phrase` opens the send only on the last `--throw-beats` of each vocal phrase in the lead sheet (the last word); `--throw-bars 5,9-12` opens it for those bars. What was let in rings out as usual; nothing is repeated before the first window opens. A lead sheet without a vocal needs `--throw-bars`.

**Starting points** (`--preset`): `dotted-eighth`, `ping-pong-quarters`, `triplet-bounce`, `slap-back`, `worn-tape`, `vocal-throw`, `ducked-trail`, `swung-eighths`, `three-tap-cascade` and `long-fade`. A starting point only fills what you left alone.

**Levels and safety.** The repeats keep their natural level (the first repeat is the source, times `--level`), because a delay's level against its source is the point; `--match-level` matches them to the source's loudness anyway. `--mix` is 1 for the repeats alone (the default) down to 0 for the source, with equal power. The true peak is at or under -1 dBTP, and the report says if the limiter acted. The length is exactly the source plus the tail (said in the report; `--tail` sets it). Silence in gives silence out. The same seed gives the same file, byte for byte. `--takes N` makes N variants (they differ only in the phases of the tape wobble, so with no `--wow` or `--flutter` they would be identical: then one take is written and the report says so) and `--lock 3,4` keeps those bars from the previous take written in `--out`.

**Not judged by ear.** It checks delay times, levels, lengths and the peak by measurement. Whether the echo suits the song is for your ears: listen before you keep it.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#echo](https://hypnomix.bradfieldenterprises.org/wiki/#echo)
