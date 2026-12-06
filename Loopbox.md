# A shelf of your own loops

*loopbox · find your loops, fit them to your song's tempo and key, start from loops made for it, cut loops out of your own song*

Most people who make music with loops have far more of them than they can search. `loopbox` is a small shelf that knows your own folders: it reads each file once, writes down what it found, and then lets you ask for a loop by what it is (a bass loop, around 100 BPM, in A minor) or by how well it would fit the song you are working on. It never downloads anything and ships with no sounds of its own. Everything it makes, it makes by rule from your song.

```
$ hypnomix loopbox index ~/Music/Loops ~/Samples/Drums             # look at your folders and remember what is in them
$ hypnomix loopbox search --role bass --bpm-min 90 --bpm-max 110
$ hypnomix loopbox search --fits sheet.json                      # rank every loop for this song, with the reasons
$ hypnomix loopbox fit bass_a.wav --sheet sheet.json --bars 9-16 --out fitted
$ hypnomix loopbox make --sheet sheet.json --out starter           # no loops at all? make some from the song's chords
$ hypnomix loopbox from mix.wav --sheet sheet.json --out cuts     # loops from your own song, where its bars repeat
```

Index: what it works out for each file

For every audio file in the folders (and the folders inside them) `index` measures how long it is, whether it is a **loop** or a **one-shot**, the ways its length can be a whole number of bars, its key or "no pitch", its role, its loudness, and a small fingerprint used to say which loops sound alike.

- **Bars and tempo, with the ambiguity said out loud.** A length alone cannot tell a 4-bar loop at 100 BPM from a 2-bar loop at 50 or an 8-bar loop at 200, so the shelf keeps every reading that lands between 50 and 210 BPM, each with how likely it looks. The likelihood comes from the usual range of tempos, from the onsets in the audio (a tempo estimate and how much hit energy sits on the beats), and from a tempo written in the file's name such as `120bpm` when the length agrees. The most likely reading is shown first and the others are listed beside it, so a double-time or half-time reading is a choice you can make, not a hidden guess. Exported loops often end in a ring-out after the last whole bar, which hides the true tempo from the length: when the onsets sit on a steady grid at a tempo no whole-bar reading gives, the shelf also offers "N whole bars and then a tail" at that tempo, says so under the file in the index report, and `fit` uses the whole bars and leaves the tail out. A file name that states a tempo its length does not support is mentioned the same way.
- **Loop or one-shot.** A single hit that dies away, or anything shorter than a bar could be at any tempo, is a one-shot; the words "loop" or "one shot" in the name decide it when they are there. A file longer than 90 seconds is a song, not a loop, and is left out with a note.
- **Key.** Found from the pitches in the audio with the same key finder as `key`, with how sure it is. It also keeps the major scale that holds the same notes (A minor and C major are the same scale), which is what moving a loop into a song's key really needs, and any other scale that fits nearly as well. Drums and noise have "no pitch" and go in any key.
- **Role.** Drums, bass, chords, melody, voice or texture, by a plain rule on measurements HypnoMix already takes of every track: sharp hits with little steady tone are drums; no steady pitch is texture; most of the energy under 150 Hz is bass, unless chords sit over that low end (then it is chords, or "mix" when drums and hits are in it too, and its key is read from the notes above the bass range); several notes at once are chords; a single line that moves between vowels is voice; any other single line is a melody. A very busy pattern of hits counts as drums even when its onsets are not peaky. The rule is printed with the result of every file, so a wrong call is easy to see.

Run it again whenever you add loops. Files that have not changed are skipped; a file you moved is found again by its content, without being measured again; a file that has gone stays on the shelf marked as missing until you ask `--prune` to forget it. A search leaves out loops whose file is not where it was, and says which. The shelf is one small file inside the HypnoMix home folder, written whole or not at all, and nothing is ever written next to your loops. `--dry-run` looks without remembering.

Search, and what "fits" means

The filters are `--role`, `--kind`, `--bpm-min` and `--bpm-max` (a loop matches when any of its tempo readings does), `--key "A minor"` (that key, its relative key and loops with no pitch; `--pitched-only` leaves out the last), `--bars 4` or `--bars 2-4`, and `--name` words. `--like LOOP` ranks by how much each loop sounds like one you name. Every line shows the loop's id, and when two loops on the shelf share a file name the folder is shown too; to name one of them to `fit`, give its full path (or the end of it, such as `folder/kick.wav`).

With `--fits SHEET` every loop gets a score out of 100 and the reasons in plain words. Tempo: the reading of the loop's length nearest the song's tempo, scored by how big a stretch it would take (no stretch is full marks; a quarter faster or slower is about half). Key: the number of semitones the loop would be moved (none for the same scale or for a loop with no pitch). Role: a loop whose role the song already has, say a second drum loop, is marked down rather than left out, because you may want it. A loop whose key is only a guess is scored cautiously and says so. A one-shot has no tempo to fit, so only loops are ranked.

Fit: into the song's tempo, key and bar lines

`fit` takes a loop (a file, or the name of one on the shelf) and a lead sheet. It reads the loop at the bar count and tempo you give with `--loop-bars` and `--loop-bpm`, or at the reading nearest the song's tempo, and says which. It moves the loop into the song's key by the fewest semitones (`--no-pitch` leaves it, `--loop-key` corrects the key the shelf found, `--max-shift` sets how far it may go; a key the shelf is not sure of is not acted on without your word). Then each repeat is stretched to exactly the length of its bars in the song, so a song whose tempo moves still gets repeats that land on every bar line, and the loop is cut to whole bars when the range you give is not a whole number of repeats. The loop is brought back to its own loudness after the stretch, and the true peak is held at or under -1 dBTP; where the second would undo part of the first on a peaky loop, the report says how many dB were taken off again, so the number printed is the true one. `fit` does not put its files on the shelf (they are placed in one song); a silent loop is said to be silent.

It writes two files with `--out`: `NAME-fit.wav`, one repeat that is exactly the length of its bars in the song, and `NAME-placed.wav`, the repeats laid on the bar lines over the bars you chose (`--bars 9-16`; without it, the first section), silent before them and aligned sample for sample with your mix. The second is the file `hear` plays, and `--hear` makes that audition set at once, with the song alone, the song with the loop, the loop alone and a version with a click. The stretch and the pitch move use Rubber Band when it is installed; when it is not, a lower-quality built-in method is used and the report says so.

Make: a starter pack when you have no loops

`make` builds loops for the tempo, key and chords of the bars you name (the first four by default) with HypnoMix's own sketch synth: drum loops in several of the written drum styles that suit the tempo, three bass lines, three chord loops (sustained, stabs, steady comping) and three arpeggios. Each is a whole number of bars, wraps without a seam (what rings over the end is folded back onto the start), sits at about the same level so they can be tried together, and comes with its notes as a MIDI file to edit or put on a real instrument. They are plain starting points, not finished sounds. Where your lead sheet measured how your own players sit on the beat, the loops use that habit; where it did not, the report says it used small stated defaults. `--kinds drums,bass` and `--styles N` choose what is made, and `--takes N` makes more variants of each: a take is a different pattern (another rhythm, voicing or order of notes, another octave) chosen from the seed and still inside the chord under it, never just a different shake of the timing. A take that comes out as the same sound as an earlier one is not written again.

From: loops out of your own song

`from` looks for runs of whole bars in your song whose audio comes round again somewhere else, section by section, and cuts the clean instance on the bar lines (the one with the least singing over it). The test is how alike two spans of bars sound over their length, not how alike their chords are, and `--similarity` sets how strict it is. A repeat has to be its own span inside one section: it does not overlap another repeat, or run across a section line, and a loop is named for the section its bars were cut from. A section with nothing that repeats gets no loop, and says so; a song that is silent is refused with a sentence saying so. When the lead sheet names the song's stems, each stem is cut as a loop of its own, so you get the drums and the bass on their own. Every cut carries its bar count and tempo, so it goes on the shelf ready to fit.

What it will not do

**The shelf is the one file Workshop keeps outside `--out`.** It is a small index of paths and measurements, `loopbox/shelf.json` under the HypnoMix home, or the file you name with `--shelf PATH`. Only two things write it: the `index` verb (that is what it is for; `--dry-run` writes nothing at all; loopbox never keeps a measurement cache under the home, the shelf is its only memory), and `make` or `from` when they write files with `--out` (they put the loops they wrote on the shelf; `--no-remember` keeps them off). With no `--out` and no `index`, nothing is written anywhere. The shelf is only a memory: delete it and you lose the index and nothing else.

**Meters.** `make` works in every meter the drum generator knows: 4/4, 3/4, 6/8, 5/4, 7/8 and 12/8 (a 7/8 bar is 3.5 beats, and BPM counts quarter notes). In another meter, such as 9/8 or 2/4, it makes the bass, chord and arpeggio loops and says plainly that there is no drum style for that bar length. The timing of the made loops uses 60 percent of the song's own looseness (never more than 8 ms), the same as `part`.

Options can come before, between or after the loop and folder names (`hypnomix loopbox fit --sheet sheet.json bass_a.wav` works), and one an action does not use is named in the notes. It does not download loops, bundle sounds, call a model or change your files. Without `--out`, `fit`, `make` and `from` only print what they would write; with it they write new files into `DIR/loopbox-1/` (then `-2` and so on), each with a `.prov.json` and a `manifest.json`, never over a file. The same seed gives the same files.

**Measured, not heard.** What `loopbox` checks, it checks by measurement: lengths to the sample, bar and tempo candidates against loops of known tempo, keys, the placement of a fitted loop on its bar line, the repeats it finds, loudness and true peak. Whether a loop sounds good, or belongs in your song, is for your ears alone. See also `hear`, `drums` and `key`.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#loopbox](https://hypnomix.bradfieldenterprises.org/wiki/#loopbox)
