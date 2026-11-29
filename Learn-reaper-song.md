# The song before you record

*teacher mode · REAPER · 7 lessons*

Tempo, key, sections, arrangement, MIDI and loops. 7 lessons, in REAPER. In the app, the **Teacher** tab teaches the same lessons, with audio examples and quizzes.

## Tempo, time signature and key

Three facts hold a song together: how fast it goes, how the beats are counted, and which notes it lives on. Settle them before you record, because every part you add is played against them.

**Tempo** is the speed, in beats per minute (**BPM**). To find it, tap your foot to the song for a few bars and let a **tap tempo** button average your taps: you tap, it shows the number. The **time signature** says how the beats are grouped. In 4/4 you count 1-2-3-4, the beat of most pop, rock and country. In 3/4 you count 1-2-3, a waltz. In 6/8 there are six short beats in a bar, felt as two big swings of three, a rolling, lilting feel.

The **key** is the home note of the song and the set of notes it mostly uses. A **major** key tends to sound bright and settled; a **minor** key tends to sound darker or sadder. To find a key by ear, hum or play notes until one feels like 'home', the note the song wants to end on. Or let a tool propose: `hypnomix key -h` says it finds a song's key (the tonic and major or minor) with a confidence, and when it is not sure it says so and lists candidates, so you decide.

Settle the key before you record vocals. Sing a part in one key, change the key later, and the singer has to start again. It is much easier to move a programmed instrument than a voice.

- **BPM**: beats per minute: how many beats fit into one minute. 60 BPM is one per second.
- **Tap tempo**: a button you tap in time with the music; the program works out the tempo from your taps.
- **Time signature**: how beats are grouped into a bar, written like 4/4, 3/4 or 6/8.
- **Bar (measure)**: one group of beats, counted 1-2-3-4 in 4/4. Bar lines divide the song into bars.
- **Key**: the home note of a song and the family of notes it mostly uses, such as C major or A minor.
- **Major**: a scale whose chords tend to sound bright and settled.
- **Minor**: a scale whose chords tend to sound darker or sadder.
- **Scale**: a set of notes in order that a song draws its melody and chords from.

| Control | Where to start | Why |
| --- | --- | --- |
| Tempo (BPM) | 70-90 slow, 90-120 medium, 120-140 upbeat | a rough guide only; the song's own feel decides |
| Taps for tap tempo | 8 or more taps, steady | the first few taps are rough; later ones average out |
| Time signature | 4/4 unless the song counts differently | most popular music is in four; use 3/4 or 6/8 only if the song truly swings in threes |
| Key for a singer | check the highest and lowest notes in a comfortable run | a key that suits the voice sounds easy; one that strains will not |

**In REAPER**

1. Double-click the tempo number in the transport bar and type the BPM, or click the **BPM** button in the transport in time with the music to tap the tempo.
2. For a time signature other than 4/4, use Insert → Tempo/time signature change marker on the ruler and set the signature there.

> **Listen:** Play the song and tap along. If your taps keep drifting early or late you have the wrong tempo, or half or double the real one. Hum the home note: if it sounds finished, you have the key.

**Common mistakes**

- Taking half or double the real tempo (70 instead of 140): if it feels busy at one number, try half; if it feels dragging, try double.
- Leaving the time signature on 4/4 for a song in 3/4 or 6/8: the bar lines then fall in the wrong place and every later edit is harder.
- Choosing the key last, after the vocal is recorded: then the singer, not the song, decides what you can change.
- Trusting a key finder blindly: it proposes, you decide. Check it against your ear.

**Try it:** Choose a song you know. Tap its tempo on your DAW's tap button for 8 or more taps and write the BPM. Then hum the note it feels like it ends on, and find that note on a keyboard or a tuner. *You'll know it worked when: You have a BPM you can say aloud, a note you called home, and you can say whether the song feels major (bright) or minor (darker).*

<details>
<summary>Check yourself: A song is counted 1-2-3, 1-2-3 like a waltz. Which time signature is it?</summary>

- a) 4/4
- b) 3/4
- c) 6/8

Answer: 3/4. 3/4 has three beats in a bar. 4/4 has four, and 6/8 has six short beats felt as two groups of three.

</details>

<details>
<summary>Check yourself: Which sound is a minor key most likely to give you?</summary>

- a) Darker, sadder
- b) Brighter, more settled
- c) Faster

Answer: Darker, sadder. Major tends to sound bright and settled; minor tends to sound darker. It is a tendency, not a rule.

</details>

<details>
<summary>Check yourself: Why settle the key before you record the vocals?</summary>

- a) It makes the vocal louder
- b) The singer would have to start again if the key changes later
- c) Keys cannot be changed on MIDI

Answer: The singer would have to start again if the key changes later. A recorded voice is hard to move to another key without losing its sound. Programmed parts can change at any time.

</details>

**Read next:** [Choose a tempo](Learn-reaper-record) · `hypnomix key` · [tempo](Tempo)

## Song sections and markers

Most songs are built from a few repeating blocks. The **intro** sets the scene. The **verse** tells the story, with new words each time. The **pre-chorus** is a short rise that leads into the **chorus**, the part that returns with the same words and the main hook. The **bridge** is a change of scene, usually once, late in the song. The **outro** ends it.

Sections are counted in **bars**, and most are 4, 8 or 16 bars long. Counting in these lengths keeps the song predictable to a listener, who feels the change coming even without knowing why. A verse of 16 bars and a chorus of 8 is a common shape. A song does not have to use them all: many skip the pre-chorus or the bridge.

Put **markers** (some DAWs call them **locators**) at the start of each section and name them: Verse 1, Chorus, Bridge. Then you can jump straight to the chorus to work on it, loop it, or copy it, instead of scrolling and guessing.

- **Intro**: the opening section, before the first verse.
- **Verse**: a section that tells the story; the words change each time it returns.
- **Pre-chorus**: a short section that builds toward the chorus.
- **Chorus**: the main, returning section with the hook, usually the biggest part of the song.
- **Bridge**: a contrasting section, usually once, usually after the second chorus.
- **Outro**: the closing section.
- **Marker (locator)**: a named flag on the timeline that you can jump to.

| Control | Where to start | Why |
| --- | --- | --- |
| Intro | 2-8 bars | long enough to set the groove, short enough to keep the listener |
| Verse | 8 or 16 bars | gives the story room |
| Pre-chorus | 2-4 bars, or skip | a short lift into the chorus |
| Chorus | 8 bars | short enough to stay a hook, long enough to sing along |
| Bridge | 4-8 bars | a short change of scene before the last chorus |

**In REAPER**

1. Move the edit cursor to the start of a section and press **M** to add a marker (or Insert → Marker).
2. Double-click the marker in the ruler, type its name, and click OK.
3. For a whole section, drag across it in the ruler to select its time and use Insert → Region from time selection; double-click the region to name it. View → Region/Marker Manager lists them all.

> **Listen:** Play from one marker to the next. Each section should feel like one idea, and the jump into the next should feel like a change.

**Common mistakes**

- Placing markers by eye so they sit between bars: put each one on a bar line so loops and copies fit.
- Leaving the markers as 'Marker 1', 'Marker 2': name them right away, or you lose the point of having them.
- Making every section the same length: it sounds mechanical. Use 8 and 16, but let the song set the length.

**Try it:** Play a song you know and write down where each section starts, counted in bars. Then add and name a marker for each in your DAW, on the bar lines. *You'll know it worked when: Clicking a marker's name jumps to the start of that section, and you can say how many bars each one lasts.*

<details>
<summary>Check yourself: Which section usually comes back with the same words and the main hook?</summary>

- a) Verse
- b) Bridge
- c) Chorus

Answer: Chorus. The chorus repeats with the same words. Verses change their words, and the bridge is a one-off contrast.

</details>

<details>
<summary>Check yourself: Why name your markers?</summary>

- a) So you can jump to a section and work on it
- b) So the song plays louder
- c) So the key is found automatically

Answer: So you can jump to a section and work on it. A named marker is a bookmark: jump, loop or copy that section without scrolling for it.

</details>

**Read next:** [Arrangement: every part has a job](Learn-reaper-song) · [Choose a tempo](Learn-reaper-record)

## Arrangement: every part has a job

A busy song is not a good arrangement. In a good one each part has a job, and no part is there by accident. The **groove** (drums and bass) keeps the time. The **harmony** (guitar, keys, pads) fills in the chords. The **hook** (the vocal, a lead line) is the part people hum. If two parts do the same job by accident, one of them is probably not needed; a layer you add on purpose to make a part fuller is the exception.

Leave **space**. Silence and sparse bars make the next loud bar feel loud. Think in **build and release**: strip a part away before the chorus, then let everything back in on the first beat. The chorus should feel bigger than the verse, and the way to do that is to add parts, an extra layer, a wider sound, a harmony vocal, and not only to turn the fader up.

To find what you do not need, **mute** parts one at a time while the song plays. If you do not miss it, leave it out. Contrast between sections is what keeps a song moving: if the verse and chorus use the same parts at the same level, they sound the same. Less is more.

- **Arrangement**: which parts play where in the song, and how they build and release.
- **Groove**: the drums and bass together: the rhythmic floor of the song.
- **Harmony**: the chords, played by guitar, keys, pads or strings.
- **Hook**: the catchy part people remember: a vocal line or a short instrumental riff.
- **Layer**: an extra part playing the same job to make it fuller.
- **Build and release**: adding parts to raise tension, then dropping them to let it go.

| Control | Where to start | Why |
| --- | --- | --- |
| Parts in a verse | 3-5 | leaves room for the voice and the story |
| Parts in a chorus | one or two more than the verse | the lift comes from what you add, not only the level |
| Strip-out before the chorus | 1-2 beats to a bar of space | makes the chorus land |
| Mute test | mute each part for one section | if you do not miss it, it was not doing a job |

> **Listen:** Play the verse, then the chorus, at the same volume. The chorus should still feel bigger: more parts, more width, more energy, with no change in level.

**Common mistakes**

- Adding more and more parts to fix a dull section: first mute things, then see what the song really needs.
- Making the chorus bigger only by raising its level: the lift should come from added parts, and it should still work at the same volume.
- Giving every part the busiest line all the time: parts should take turns, with one in front and the others under it.

**Try it:** Take a song you are working on or know well. Play one section and mute one part at a time. Write down the parts you do not miss. *You'll know it worked when: You have a list of at least one part that the section does not need, and you can name the job of each part that remains.*

<details>
<summary>Check yourself: Which of these is a good way to make a chorus feel bigger than a verse?</summary>

- a) Add parts and width, and drop parts just before it
- b) Only raise the volume
- c) Remove the vocal

Answer: Add parts and width, and drop parts just before it. Added layers and a short strip-out before the chorus make it lift. Level alone just makes the song louder.

</details>

<details>
<summary>Check yourself: What does the groove usually mean?</summary>

- a) The vocal melody
- b) The drums and bass together
- c) The reverb

Answer: The drums and bass together. Drums and bass set the time and the rhythmic feel the rest of the song sits on.

</details>

<details>
<summary>Check yourself: You mute a part and the song does not suffer. What does that suggest?</summary>

- a) Mute the track forever and try again later
- b) It may not be needed
- c) The mix is too quiet

Answer: It may not be needed. A part nobody misses is a candidate to leave out. A leaner arrangement is usually clearer.

</details>

**Read next:** [Song sections and markers](Learn-reaper-song) · [A drum beat to play over (optional)](Learn-reaper-record)

## MIDI basics: notes, velocity and virtual instruments

**MIDI** is a set of instructions, not a recording of sound. Each note says which pitch, when it starts, how long it lasts and how hard it was played (its **velocity**). A **virtual instrument**, a piano or a drum kit or a synthesiser made of software, reads those instructions and makes the sound. A **controller** is a MIDI message for a moving value, such as a pedal press or a knob. A keyboard can send MIDI, or you can click the notes in.

You see and edit the notes in a **piano roll**: a grid with pitch up the side and time along the bottom. Each note is a bar. Drag it up to change its pitch, drag its end to change its length, and drag it sideways to move it in time.

That is why MIDI is easy to fix. A wrong note is one drag. A sound you do not like is changed by swapping the instrument, and the notes stay the same. The tempo can change without the pitch changing. Audio recorded from a microphone cannot do any of that so easily.

You do not need to buy anything. Live has the **Drum Rack** and **Simpler**, and **Wavetable** if your edition has it. REAPER has **ReaSynth** and **ReaSamplOmatic5000**. HypnoMix Studio has **ACE Fluid Synth**, which plays a free soundfont (a soundfont file) you download.

- **MIDI**: a set of instructions (notes, timing, velocity) that tells an instrument what to play. It is not sound.
- **Note**: one instruction: a pitch that starts at a time and lasts a length.
- **Velocity**: how hard a note is played, from 1 to 127. Usually harder is louder and brighter.
- **Controller (CC)**: a MIDI message that moves a value over time, such as a sustain pedal or a mod wheel.
- **Virtual instrument**: software that turns MIDI notes into sound: a piano, a drum kit, a synth.
- **Piano roll**: the grid where you see and edit MIDI notes, pitch up the side and time along the bottom.
- **Soundfont**: a file of recorded instrument sounds that a synth such as ACE Fluid Synth can play.

| Control | Where to start | Why |
| --- | --- | --- |
| Note length | short for staccato, held for a pad | the same note sounds very different short or long |
| Velocity | 60-110 for most parts | lets you shape loud and soft; 127 on everything sounds flat and fake |
| Instrument for a first try | a piano or a drum kit | you hear at once whether the notes are right |

**In REAPER**

1. Insert → Virtual instrument on new track, and choose **ReaSynth** or **ReaSamplOmatic5000**.
2. To play it from a keyboard, arm the track and right-click its record button: Input: MIDI → All MIDI inputs → All channels.
3. Insert → New MIDI item on that track, then double-click it to open the piano roll (the MIDI editor). Click in the grid to draw a note; the lane at the bottom shows each note's velocity.

> **Listen:** Play the same notes through two different instruments. The notes do not change, only the sound does.

**Common mistakes**

- Leaving every velocity the same: the part sounds like a machine. Vary them a little.
- Thinking the notes ARE the sound: with no instrument on the track you hear nothing.
- Drawing notes with no regard to the song's key: check the key you settled on first.

**Try it:** Make a MIDI track, add any virtual instrument, and draw four notes of a simple line. Play it, then change the instrument without touching the notes. Finally drag one note up a step. *You'll know it worked when: You heard the same four notes through two different sounds and changed a single note by dragging it.*

<details>
<summary>Check yourself: What is MIDI?</summary>

- a) A recording of sound
- b) Instructions about notes that an instrument turns into sound
- c) A kind of microphone

Answer: Instructions about notes that an instrument turns into sound. MIDI carries note, timing and velocity. The virtual instrument makes the sound.

</details>

<details>
<summary>Check yourself: What does velocity usually control?</summary>

- a) How long the note lasts
- b) How hard the note is played, so how loud and bright
- c) The song's tempo

Answer: How hard the note is played, so how loud and bright. Velocity runs from 1 to 127 and shapes how loud, and often how bright, a note sounds.

</details>

<details>
<summary>Check yourself: Why is a mistake in a MIDI part easier to fix than one in a recorded part?</summary>

- a) You can move the note, change the sound or change the tempo
- b) MIDI never has mistakes
- c) MIDI is always louder

Answer: You can move the note, change the sound or change the tempo. MIDI is editable data: each note can be moved, and the instrument or tempo can change afterward.

</details>

**Read next:** [A drum beat to play over (optional)](Learn-reaper-record) · [Programming a drum part that breathes](Learn-reaper-song)

## Programming a drum part that breathes

A programmed drum part should sound like someone played it. Start from the usual grid in 4/4: the **kick** on beats 1 and 3, the **snare** on 2 and 4, and the **hi-hat** on every eighth note. That is the skeleton of most pop and rock.

Then make it breathe. Vary the **velocity**: a hi-hat has a stronger hit on the beat and a softer one in between. Add a few very quiet **ghost notes** on the snare. Vary the **fills**, the short busy bars before a change, so each is a little different. Before a change, leave out the kick (or stop all the drums) for the last beat or two of the bar, so the first beat of the next section hits harder.

Never copy and paste a single bar 16 times with nothing changed: the ear hears it. Change a note or two every few bars. The beat HypnoMix writes in `step:drums` is built like this: kick, snare on 2 and 4, eighth-note hi-hats, with small differences in how hard each hit lands.

Humanise with **velocity**, not by moving every note off the grid. Random timing shifts on everything sound sloppy, not human.

- **Kick**: the bass drum: the low thump, usually on beats 1 and 3.
- **Snare**: the sharp crack, usually on beats 2 and 4, called the backbeat.
- **Hi-hat**: the small pair of cymbals that keeps a steady pulse, often in eighth notes.
- **Ghost note**: a very quiet extra hit, often on the snare, that adds feel without being heard as a beat.
- **Fill**: a short, busier bar of drums that leads into a new section.
- **Humanise**: make a programmed part feel played, by small differences in velocity and a little in timing.

| Control | Where to start | Why |
| --- | --- | --- |
| Kick | beats 1 and 3, velocity 100-120 | the solid base of the groove |
| Snare | beats 2 and 4, velocity 100-120 | the backbeat that people clap on |
| Hi-hat | every eighth note, velocity 60-100, accents on the beat | the accent pattern gives it life |
| Ghost notes | velocity 20-45 | heard as feel, not as notes |
| Change every | 2-4 bars | stops the loop sounding copy-and-pasted |

**In REAPER**

1. Add a drum instrument on a MIDI track, open the MIDI item, and draw the notes in the piano roll.
2. Change velocities in the velocity lane at the bottom of the MIDI editor.

> **Listen:** Play four bars. Close your eyes: does the hi-hat sound like a tick-tick machine, or does it lean on some beats? Compare it with a bar where every velocity is the same.

**Common mistakes**

- Setting all velocities to 100 or 127: it sounds like a typewriter. Use a range of at least 30 points on the hats.
- Copy-pasting one bar for the whole song: change something every few bars.
- Moving every note randomly off the grid to humanise it: change velocity first. The timing should stay tight on the kick and snare.

**Try it:** Program a two-bar loop: kick on 1 and 3, snare on 2 and 4, eighth-note hi-hats. Then change the hat velocities so the on-beat hits are louder, and add one very quiet snare ghost note. *You'll know it worked when: The same pattern now sounds played, not typed, and you can hear the difference when you set all the hat velocities back to the same value.*

<details>
<summary>Check yourself: Which is the usual starting point for a rock or pop drum part in 4/4?</summary>

- a) Snare on 1 and 3, kick on 2 and 4
- b) Kick on 1 and 3, snare on 2 and 4
- c) Kick and snare on every beat

Answer: Kick on 1 and 3, snare on 2 and 4. Kick on 1 and 3 with the snare backbeat on 2 and 4 is the standard skeleton.

</details>

<details>
<summary>Check yourself: What is the best first way to make a programmed drum part sound human?</summary>

- a) Vary the velocities
- b) Move every note a random distance
- c) Raise the tempo

Answer: Vary the velocities. Velocity differences give feel without destroying the timing. Random shifts on all notes sound sloppy.

</details>

<details>
<summary>Check yourself: Why avoid copy-pasting one bar 16 times unchanged?</summary>

- a) It makes the song too loud
- b) The ear hears the repeat and the part feels lifeless
- c) It changes the key

Answer: The ear hears the repeat and the part feels lifeless. Tiny changes every few bars keep a part alive.

</details>

**Read next:** [A drum beat to play over (optional)](Learn-reaper-record) · [MIDI basics: notes, velocity and virtual instruments](Learn-reaper-song) · [Quantise, and why not to overdo it](Learn-reaper-song)

## Quantise, and why not to overdo it

**Quantise** snaps notes to a grid of beats, such as every eighth or sixteenth note. It is useful for programmed parts that you clicked in by hand, or a sloppy MIDI part that should sit on the beat.

It is dangerous for a part someone played. A human is never exactly on the grid, and the small pushes and drags are the **feel**. Quantise at 100% and that feel is gone: the part is correct and lifeless. The imperfection is the performance.

So go partway. Use a **strength** (also called amount) of about 50 to 75%: each note moves part of the way toward the grid, not all of it. Or leave the part alone and fix only the notes that are clearly off. **Swing** pushes every second note a little late, to give a shuffle: it is a feel, not an error.

HypnoMix's `tighten` works this way for a recorded take. Its help (`hypnomix tighten -h`) describes it as pulling a take's hits part of the way toward the click, in place, keeping the player's feel: it moves each hit by a share of its error (default half way), and leaves hits already close to their slot where they are. It writes a new set, so your original stays. HypnoMix proposes, you decide.

- **Quantise**: move notes onto a grid of beats.
- **Grid**: the evenly spaced beat positions notes can snap to: quarters, eighths, sixteenths.
- **Strength (amount)**: how far toward the grid each note moves: 100% is all the way, 50% is halfway.
- **Swing**: pushing every second note a little late, to give a shuffling feel.
- **Feel**: the small, human timing differences that make a part sound played.

| Control | Where to start | Why |
| --- | --- | --- |
| Strength | 50-75% for a played part | keeps part of the feel while tightening the loosest hits |
| Strength for a clicked-in part | 100% | the notes were never played, so there is no feel to lose |
| Grid | eighths for a straight pop/rock part; sixteenths only if the part has sixteenth-note hits | a grid finer than the part moves notes to the wrong place |
| Swing | start small and listen | too much sounds like a different style |

**In REAPER**

1. In the MIDI editor, select the notes and press **Q** to open the quantise dialog (it is also in the MIDI editor's Edit menu); choose the grid and set the **strength** below 100%.
2. Start around 50%: the notes move part of the way, so the playing keeps its feel. Undo (Ctrl+Z / Cmd+Z) if the groove goes stiff.

> **Listen:** A/B the original and the quantised part. Listen for the push and the lag: if the quantised version sounds stiffer or more mechanical, back off the strength.

**Hear it** in the app's Teacher tab: Tight, loose and rigidly on the grid. Tight is human and steady. Loose is scattered by random amounts and starts to sound careless. The grid has every hit exactly on the beat: tidy, and a little machine-like.

**Common mistakes**

- Quantising a played performance at 100%: the feel goes. Use 50-75%, or fix single notes.
- Quantising to a grid finer or coarser than the part: notes land on the wrong slot. Match the grid to the shortest note.
- Quantising everything because 'it is the rule': tighten the parts that carry the pulse (kick, bass) and leave the others looser.

**Try it:** Play four bars of a simple part on a MIDI keyboard or tap them in by hand. Quantise a copy at 100%, another at 60%, and keep the original. Listen to all three. *You'll know it worked when: You can hear which version has the most feel, and you have chosen a strength you would use on a played part.*

<details>
<summary>Check yourself: What does quantise do?</summary>

- a) Moves notes onto a grid of beats
- b) Changes the song's key
- c) Raises the volume

Answer: Moves notes onto a grid of beats. It snaps notes to the nearest slot of the chosen grid, fully or by a chosen amount.

</details>

<details>
<summary>Check yourself: You have a guitar part played by a person. What is the safest quantise approach?</summary>

- a) 100% strength on everything
- b) 50-75% strength, or fix only the clearly off notes
- c) Never listen after quantising

Answer: 50-75% strength, or fix only the clearly off notes. Part strength keeps the feel while tightening the worst notes. 100% turns a performance into a grid.

</details>

<details>
<summary>Check yourself: Which can you quantise at 100% with little loss?</summary>

- a) A drummer's played fills
- b) A part you clicked in by hand with the mouse
- c) A live vocal

Answer: A part you clicked in by hand with the mouse. Notes you clicked in have no human timing to preserve.

</details>

**Read next:** `hypnomix tighten` · [Programming a drum part that breathes](Learn-reaper-song) · [timing-tempo-motion](Timing-tempo-motion)

## Loops and samples, and checking you may use them

A **loop** is a short piece of audio or MIDI built to repeat: a drum groove, a bass line, a chord pattern. A **sample** is any recorded sound you reuse, from a single piano note to a whole phrase. A **one-shot** is a single sound that plays once, such as a kick, a clap or a vocal shout.

To use a loop, match it to the song. Set the project to the loop's **tempo** (or let the DAW stretch it to match), and match its **key** if it has notes: a loop in the wrong key sounds wrong against your chords. Many free **royalty-free** loop packs and free sound libraries exist, with sounds made to be used in songs.

Before you use a loop in a release, check its **licence**. Some free packs forbid commercial use, some need you to credit the maker, and some limit how you may share the files. Read the licence text that came with the pack and keep a copy. Never lift a recording by someone else from a song or a video without clearance: using it without permission can be infringement, even if it is only a second or two.

This is not legal advice. For anything you are unsure about, ask a qualified person. The later lesson `step:rel-copyright` covers it in more detail.

- **Loop**: a short piece of audio or MIDI made to repeat.
- **Sample**: a recorded sound you reuse in a new piece of music.
- **One-shot**: a single sound that plays once when triggered, such as a kick or a clap.
- **Royalty-free**: you do not pay each time it is used. It does not always mean 'free of any conditions'.
- **Licence**: the written rules for how you may use something.
- **Clearance**: permission, from the owners of a recording and its song, to use it.

| Control | Where to start | Why |
| --- | --- | --- |
| Tempo match | within a few BPM of the song, or stretched to match | a big stretch makes the sound smeared |
| Key match | transpose by up to a few semitones | a large pitch shift changes the character of the sound |
| Licence check | before the release, not after | fixing it later can mean replacing a part |

**In REAPER**

1. Drag the loop file into the arrange view.
2. Right-click the item → Item properties, and use the options for playback rate and pitch if the tempo or key needs matching.

> **Listen:** Play the loop against your chords. If a note sounds sour against the chord, the loop is in the wrong key, or has not been matched.

**Common mistakes**

- Assuming 'free to download' means 'free to release': read the licence for commercial use and credit.
- Using a snippet of someone else's song because it is short: length does not make it safe.
- Dropping in a loop without matching key and tempo: it fights the rest of the song.

**Try it:** Find a free loop or one-shot pack. Find its licence text. Write down three things: may it be used commercially, does it need credit, and may you share the files. Then drop one loop into a project and match its tempo. *You'll know it worked when: You have a short note of the licence terms, and a loop playing at your song's tempo.*

<details>
<summary>Check yourself: A free loop pack says 'personal use only'. Can you put the loop in a song you sell?</summary>

- a) Yes, it was free
- b) No, check the licence: this wording forbids commercial use
- c) Yes, if it is under 10 seconds

Answer: No, check the licence: this wording forbids commercial use. 'Personal use only' normally rules out commercial release. Read and follow the pack's licence.

</details>

<details>
<summary>Check yourself: What is a one-shot?</summary>

- a) A single sound that plays once, like a kick
- b) A loop that repeats once
- c) A song with one chord

Answer: A single sound that plays once, like a kick. A one-shot is not made to repeat, unlike a loop.

</details>

<details>
<summary>Check yourself: You like a two-second piece of another artist's recording. What should you do?</summary>

- a) Use it, it is short
- b) Get clearance, or use something else
- c) Pitch it up so no one notices

Answer: Get clearance, or use something else. Use of someone else's recording needs permission, whatever its length. This is not legal advice: ask a qualified person.

</details>

**Read next:** [Copyright, splits and samples](Learn-reaper-release) · [Tempo, time signature and key](Learn-reaper-song)

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#learn-reaper-song](https://hypnomix.bradfieldenterprises.org/wiki/#learn-reaper-song)
