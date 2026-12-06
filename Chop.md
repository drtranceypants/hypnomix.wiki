# Re-cut a recording on its own hits

*chop · slices played in a new order, on your song's own groove*

A chop is a recording cut into pieces and played again in a different order. `chop` does it the careful way: the loop is exactly as long as the bars you chose, every piece lands where one of the song's own hits already sat (so the groove, including how your drummer pushes and drags, is not disturbed), and one control, **chaos**, says how much changes. At 0 you get your recording back, sample for sample.

```
$ hypnomix chop drums.wav --sheet sheet.json                        # print what it would make, write nothing
$ hypnomix chop drums.wav --sheet sheet.json --chaos 45 --out chops   # write chops/chop-1/chop-take-1.wav ... take-4
$ hypnomix chop drums.wav --sheet sheet.json --bars 9-12 --preset glitch --out chops
$ hypnomix chop vocal.wav --sheet sheet.json --preset vocal --out chops   # sung syllables, re-pitched to the chords
```

What goes in

A recording of the song's own time line (a drum stem, a vocal or the whole mix, starting where the lead sheet's clock starts) and the lead sheet from `leadsheet`. The bars come from `--bars 9-12`, or the whole song. The loop is exactly the length of those bars, taking the real length of each one from the sheet's tempo map, so a song that speeds up or breathes still comes out to the sample.

How it is cut

- **hits** (the default): cut at the audio's own hits. Each slice starts a hair before its hit so the front of the hit is never clipped.
- **grid**: cut on the sheet's grid, `--grid 1/4`, `1/8`, `1/16`, `1/32` or the triplets `1/8t` and `1/16t`, with the song's own measured swing. A cell is cut a little earlier (up to 20 ms) by how early your players were measured to hit at that place, so a hat played ahead of the grid is whole in its own cell and not split across two. A slice that moves to another place takes that place's measured timing from the sheet (a snare that moves onto a hat's place sits where the hats sit). Where nothing was measured, no timing is added and the report says so.
- **syllables**: for a sung part, cut where a new sound starts: a rise in the sound's own spectrum, a change of sung pitch that is held for 50 ms, or a voice coming in. Each slice has a 15 ms lead-in so a consonant is not cut off.

Chaos

`--chaos 0` to `100` is the main control. Low values keep the **downbeat and the backbeat** slices where they were and only vary what is in between. The changes are quiet at the start of a phrase and busiest at its end (`--phrase-bars`, `--phrase-shape`), the way a drummer builds a fill. By 100 almost everything may move, and even the downbeat can go (`--keep-anchors always` keeps them whatever chaos says, `never` frees them at any level).

Under that one control sit the individual moves, each a share from 0 to 1 of what chaos touches:

- **Re-ordering.** `--shuffle` within the bar, `--swap` of neighbours, `--chain` (the slices are grouped by sound, and which sound tends to follow which is counted from the original's own order, so a re-ordering follows how the part already moves; it only takes a slice from the same phrase, `--phrase-bars` bars, so a chorus hat does not turn up in the intro), and `--cycle 5` (an odd-length loop: 5, or 3, or 7 slices are picked from the source's own plain bar, the one with the most kinds of sound, spread across it so the kick and the snare are in the loop and not only the first hats, and they play in turn at the hits' places, started on the first downbeat, so the loop drifts against the bar lines. It steps through the places the hits already have; it does not make new ones, so for steps of an even grid use `--slices grid`).
- **Repeats.** `--repeat` shares a slot between repeats of the front of its slice on a grid (`--repeat-grid`, at most `--repeat-count`), each `--repeat-decay` dB quieter and optionally `--repeat-pitch` semitones lower. `--stutter` is an even stutter. `--roll` speeds up or slows down (`--roll-dir`, `--roll-accel`) and swells or fades. The parts always add up to their slot exactly, and none is shorter than 3 ms.
- **Play it backwards, or not at all.** `--reverse` plays a slice backwards from its slot, `--dropout` leaves a slot silent.
- **Pitch.** `--pitch` re-pitches slices to a note of the song's scale, or to a tone of the chord there with `--pitch-to chord`. A sung slice keeps its vowel colour and length (Rubber Band does the shifting; without it a plainer built-in method is used, which does not keep vowel colour, and the report says so). A hat or a snare has no pitch of its own, so it moves by a step of the key and is sped up or slowed down like tape.
- **Bar-wide moves**, busiest at the end of a phrase: `--halftime` plays the bar at half speed (`--halftime-mode held` keeps the pitch), `--tapestop` winds the last beat down to a stop at the bar line, and `--gate` is a rhythmic gate with smooth edges; the downbeat and backbeat hits that are being kept pass through it. Half-time is not used on a bar whose downbeat is pinned.

Presets set several at once and anything you give yourself wins: `gentle`, `glitch`, `polymeter`, `vocal` and `fill`. `--smear` lets a long slice ring over the next place; by default it is cut there with a short fade.

What comes out

With `--out DIR`, in a new folder `DIR/chop-1/` (then `-2`, never over a file), each with a `.prov.json` and a `manifest.json` for the run:

- **chop-take-N.wav**: the take, exactly as long as the chosen bars, loudness-matched to the source (`--no-match` turns that off), true peak at or under -1 dBTP. A take that came out the same as the source is written as a 32-bit file so that it is the same sample for sample.
- **chop-take-N.map.json**: which source slice plays where. It is enough to make the audio again from the source: the output sample of every slice, the part of the source it reads, its speed, direction and gain, and every bar-wide move.
- **chop-take-N.mid**: one note per slice played, for a sampler, placed on the slice's hit in the song and as long as the slice sounds. The note is `--base-note` plus the slice's number, so a take of 92 slices or fewer is one track. A longer one (a whole song of hits has hundreds) goes into **banks** of 92 slices, one track per bank, so a note never means two slices; the report says so, `chop-slices.json` gives every slice's bank and note, and `--bars` chooses fewer bars and so fewer slices. Half-time, tape-stop and gate bars move and drop their notes the way they do the sound. A reversed or re-pitched slice is not changed in the notes (the note's tag says so), and the slice's level is the velocity.
- **chop-slices.json** and **chop-source.wav** (once per run): every slice (start, end, hit, bar, beat, timing against the grid, kind, level, and the MIDI bank and note it plays on) and the chosen bars as cut, to load in the sampler so the notes mean the same slices.

`--takes N` makes N variants (4 by default) and `--seed` chooses which; the same seed always gives the same files. `--lock 3,4` keeps the plays of those bars as the previous run in `--out` had them (made from the same recording, bars and slicing) and makes the others again; give another `--seed` or the others come out the same as before. The loudness match is made again over the whole take, so a kept bar is the same plays at a level that may differ by a fraction of a decibel, not the same samples.

**Sung parts and the chords.** When a sung part is re-ordered, the report counts the moved slices that have a clear pitch and are not a tone of the chord where they now sit. Nothing is changed for you: `--pitch-to chord` with a higher `--pitch` re-pitches sung slices onto the chord. **The report** lists only the settings you or a preset changed; everything else is at its default (see `--help`). A recording that is silent in the chosen bars is refused with a sentence, and a take that needed more than 3 dB of loudness match, or could not reach the source's loudness without passing -1 dBTP, says so.

**Your timing stays.** Nothing is quantised and no random timing is added. A slice moved to another hit's place lands on that hit's own sample, so the groove is the song's own. Where a slice's own hit sat a few milliseconds off the grid, that stays.

**Measured, not heard.** What `chop` checks, it checks by measurement: chaos 0 gives the source back sample for sample; the downbeat and backbeat slices stay where they were at low chaos; the output length is exact, on a moving tempo too; on a steady test tone the joins carry no jump beyond the tone's own slope; the map made again from the source gives the same audio; the same seed gives the same bytes; the true peak is at or under -1 dBTP. Nobody has listened to what it makes. Listen to each take against the original (`hear` lays a take over your mix at a matched level), keep what you like and ignore the rest. See also `sampler`, `pulse` and `drums`.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#chop](https://hypnomix.bradfieldenterprises.org/wiki/#chop)
