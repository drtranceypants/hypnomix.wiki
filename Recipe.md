# Ready-made starting points for whole sounds

*hypnomix recipe · a choir from one voice, a drone that follows the kick, a worn loop, a glitch of your own drums: short chains of the Workshop tools*

**The idea.** A sound is rarely one tool. A choir that follows your chords is a stack of voices and then a long hall; a drone that only speaks with the kick is a generated tone, a gate and a reverb; a worn loop is a slowed print and then cassette wear. The `recipe` command (`hypnomix recipe`) writes those chains down once, as plain data, so you can start from a whole sound instead of a blank page. A recipe is not audio and not a preset of a plug-in: it is an ordered list of steps, each one a Workshop tool with a starting point and a few numbers, and everything is made by rule inside HypnoMix, with no model and no sample or loop that it did not make.

**There is no single right answer for a sound like this.** The numbers in a recipe are a place to start. They have not been judged by ear: the tools measure lengths, levels and peaks, and what they measure is checked, but whether a choir or a drone suits *your* song is for you to hear. Every recipe shows its knobs, and every setting of every step can be changed.

Try it

```
$ hypnomix recipe list                                              # every recipe, what to give it, its steps
$ hypnomix recipe carrier-choir                                    # the steps and every setting, no song needed
$ hypnomix recipe check                                             # every recipe's settings against its tools' own tables
$ hypnomix recipe carrier-choir vocal.wav --sheet sheet.json         # the plan for this file. Nothing is written
$ hypnomix recipe carrier-choir vocal.wav --sheet sheet.json --out takes
$ hypnomix recipe carrier-choir vocal.wav --sheet sheet.json --set choir.voices=7 --set hall.decay=5 --out takes
$ hypnomix recipe worn-loop mix.wav --sheet sheet.json --bars 5-8 --out takes   # wear only bars 5 to 8
```

**Report first.** With no `--out` it prints the plan: which tools, in which order, with which starting point and numbers, what each step does in plain words, about how long a take will take, and the files it would write. Nothing is written and your file is never touched. With `--out DIR` it runs the chain through the tools' own commands and writes into `DIR/recipe-1/` (then `-2` and so on; never over a file).

**Every step is kept.** For each take there is one folder per step (`take1-step1-choir/`, `take1-step2-hall/`), holding exactly what that tool wrote, with its own report, audio, MIDI and a `.prov.json` beside each file. If you like the choir before the hall, the choir is there. Next to them are a text report for each step, the result (`vocal-carrier-choir-take1.wav`), `take1-plan.json` (every step, its settings and what was measured on its output) and `manifest.json`.

**Changing a recipe.** `--set STEP.SETTING=VALUE` changes one setting of one step, as often as you like. STEP is the step's name in the plan (`choir`, `hall`) or its tool when only one step uses that tool. SETTING is any option of that tool, exactly as on its own command line, or `preset` to start from another of that tool's starting points. A value out of range is clipped and said, never ignored; a setting that does not exist is one plain sentence. Settings that are text (a note value like `1/8d`, a note name, a run of bars) are read with the tool's own reader when the plan is made, so a value the run would refuse is refused by the plan, before any step runs. The two loop recipes cannot be set to a cycle under two steps, which would turn the loop off. `--bars A-B` works on part of the song, for the recipes that can (the plan says which); the result keeps the song's clock, so a step keyed to the lead sheet, like an echo after the vocal's phrases, still lands where it should. `--fit source` cuts the result at the length of the input (or the song) with a short fade, so tails do not run past the end. `--takes N` makes N versions of the whole chain: take 1 uses `--seed` itself, so it equals a plain run; the others use seeds made from it.

The sixteen recipes. Each says what to give it.

- **carrier-choir**: a choir that follows the chords, from one voice. Give it a solo sung line; `stack` holds it on one pitch and copies it onto the chord tones, then a long hall under it. Knobs: `choir.voices`, `choir.tones`, `choir.glide_ms`, `hall.decay`, `hall.mix`.
- **wall-of-doubles**: a wall of close doubles of one voice. A soft or high sung line; eight copies each a little different in pitch, vowel and timing, then a small room. Knobs: `wall.voices`, `wall.detune_cents`, `wall.timing_ms`, `wall.formant`.
- **chopped-hook**: a chopped vocal hook in key with a dotted echo thrown after it. A sung line; cut on syllables, re-ordered, about half moved onto chord tones, then dotted-eighth repeats that open only on the last beat of each phrase.
- **worn-loop**: a loop played back from worn tape. Any loop, section or mix; a slowed print returned to pitch, then cassette wear. `--bars` wears only some bars and leaves the rest clean.
- **kick-drone**: a low drone that only speaks with the kick. No input needed: `pulse` makes a drone on the song's chord roots and fifths and opens it only on the kick hits in the lead sheet, at the time each was actually played, then a hall. Give it a pad instead and the kick opens that.
- **dark-pad**: a dark ensemble pad from any sustained instrument. Stretched into slow grains an octave down, then dimmed and worn.
- **glitch-percussion**: glitch percussion from the song's own drums. A hat or snare stem, re-cut on its own hits at high chaos with a gate on part of it and a short slap echo.
- **swell-into-chorus**: a frozen swell that builds into each chorus. For every chorus the bar before it is held in a reverb, played backwards and raised in level as it goes (`swell.build_db`, 18 dB by default; 0 leaves the pad as the reverb made it) so it builds into the downbeat; the result is silent except for the swells.
- **ghost-voice**: a pitched-up ghost voice playing a hook. Give it a short sung note; `part` writes a one-bar hook on the key's notes and chord tones that rests while the singer sings, your note is played as the instrument an octave up so the vowel colour moves with the pitch, and a soft plate sits behind it. A last step sets its loudness to that of your sung note (`level.offset_db` sits it above or below). If HypnoMix finds no steady pitch in your note, the report says so: tell it the note with `--set ghost.root=A3`.
- **keys-bed**: a worn piano-like bed from any chords. No input needed: `part` plays the chords of the sheet as struck chords (a sketch made by HypnoMix, with your players' measured feel), then they are worn and put in a small room.
- **stutter-intro**: a stuttering intro from the first bar. The first bars cut up with stutters, beat repeats and rolls; the result is only those bars.
- **five-step-loop** and **seven-step-loop**: a drum loop re-cut so five (or seven) of its own slices play in turn at the places where the drums already hit, drifting against the bar line.
- **tape-stop-fills**: the end of each four-bar phrase winds down like a stopping tape, rolls or drops to half speed, with cassette wear over it.
- **last-word-echo**: an echo of only the last word of each phrase: dotted-eighth repeats on the end of each vocal phrase with a soft plate behind, to sit under the dry vocal.
- **slow-bloom**: a slow bloom of one chord into a long hall. Long soft grains drifting very slowly through a held sound, kept on the chord that is playing.

**What it needs.** The lead sheet (`--sheet`) is needed for a plan on a file and for a run, because the tools read the bar lines, tempo map, key, chords, kick hits and vocal rests from it. A recipe that builds on chords (a choir, a hook, a drone, a keys bed) needs chords in the sheet; one that works on rhythm does not. The input must start where the song starts, like every Workshop tool's. Three steps are made inside `recipe` itself because no command of their own fits them: the swell (a reverb freeze played backwards, rising), the silence put in front of a result that starts at a later bar, and a level step (`match`) that sets a result to the loudness of your input. They write the same kind of files with the same `.prov.json`, and take `--set` in the same way. Everything else is another Workshop command run for you: `stack`, `chop`, `pulse`, `part`, `sampler`, `granulate`, `degrade`, `reverb` and `echo`.

**Safety.** Each step is run through the tool's own command, so each keeps its own rules: new files only, true peak at or under -1 dBTP, loudness matched to its source, feedback loops below 1, exact lengths. After every step the recipe measures the file (length, true peak, loudness, silence) and says so; a result that measures far quieter than the input gets a note, because a sparse or soft sound reads low. What each tool says about its own step (a clip with no steady pitch, notes that did not fit, a part with no room) is said again in the recipe's own Notes, with the step it came from and how to change it with `--set`. A silent input stops the command with one sentence before any step is made. A tool that cannot be loaded is named: the steps before it are kept and the command ends with one plain sentence.

**Measured, not heard.** The recipe checks that every setting exists and is in range for the tool it names, that each chain runs and gives finite, non-silent audio at or under -1 dBTP, and that the same seed gives the same file, byte for byte (the plan, the step reports and the manifest are the same too; the only things that can differ are inside the `chop-source.wav` header of a chop step, a time stamp written by the audio library). It does not judge how anything sounds. Listen against your song, keep the step you like, and change the numbers until it fits. See also `stack`, `chop`, `granulate`, `sampler`, `reverb`, `echo` and `degrade`, the tools every recipe is made of.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#recipe](https://hypnomix.bradfieldenterprises.org/wiki/#recipe)
