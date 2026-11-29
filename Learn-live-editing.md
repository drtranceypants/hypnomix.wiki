# Editing

*teacher mode · Ableton Live · 7 lessons*

Takes, cuts and fades, clip gain, timing, tuning and tidying. 7 lessons, in Ableton Live. In the app, the **Teacher** tab teaches the same lessons, with audio examples and quizzes.

## Choosing takes and comping

A performer rarely plays the perfect version in one pass. So you record several **takes** and build one best performance out of them. This is called **comping**: you listen to every take, pick the best phrase of each, and join the picks into one new line.

Work in small sections, a line or a phrase at a time. Listen to the same line on every take, one after another, and choose by feel first: which one sounds like the song? Then check the details: pitch, timing, a noise, a clipped word.

Keep the joins where nothing important is happening: in a breath, a gap or the start of a word. Never join in the middle of a held note. And keep the unused takes: a take you rejected today may be the one you need tomorrow.

`hypnomix takes` can help you shortlist. Give it the exported takes and it ranks them and writes a comp list: which take for each section. It proposes and you decide: it reads your take files, and the comping itself is done by you in your DAW.

- **Comp list**: a list of which take you use for each section of a part.
- **Take lane**: a row under a track that holds one take, so all takes can be seen and compared.
- **Section (of a comp)**: the stretch you choose one take for: usually a line or a phrase.

| Control | Where to start | Why |
| --- | --- | --- |
| Section length | one line or phrase (a bar or two to a few bars) | short enough to compare in one listen, long enough to keep the performance's flow |
| Join position | in a breath, a gap or just before a word | a join inside a held note or a word can be heard |
| Takes to compare | 3 to 6 | fewer and you have no choice; more and you lose the thread |

**In Ableton Live**

1. Right-click the track's name → **Show Take Lanes** (in a version that has take lanes). Each recorded pass sits in its own lane.
2. Click and drag across a stretch of a take lane to select it, then press Enter to copy it into the main lane: that is your comp. Click a take lane's speaker button to hear that take on its own. Listen by soloing the track and looping the section.
3. Keep the other lanes; they cost nothing.

> **Listen:** Loop one line and play each take in turn without looking at the screen. Choose by feel, then check the join by playing across it twice.

**Common mistakes**

- Comping every word from a different take: the line loses its flow. Prefer the longest good phrase you can get.
- Joining in the middle of a note or a word, where the change in tone can be heard. Move the join to a gap or a breath.
- Throwing away the other takes. Keep them (muted or in lanes) until the song is finished.

**Try it:** Record a short line three times. Make a comp from the best half of take 1 and the best half of take 2, joining in a gap between words. Play across the join five times. *You'll know it worked when: You can't hear where the two takes meet.*

<details>
<summary>Check yourself: Where is the best place to join two takes?</summary>

- a) In the middle of a held note
- b) In a gap, a breath or just before a word
- c) Exactly on the beat, wherever that falls

Answer: In a gap, a breath or just before a word. A held note or a word shows a change of tone or pitch at the join. A gap or breath hides it.

</details>

<details>
<summary>Check yourself: What does `hypnomix takes` produce?</summary>

- a) A ranking of the takes and a comp list you decide on
- b) A finished comp, written into your project
- c) A single tuned recording

Answer: A ranking of the takes and a comp list you decide on. It scores the takes (clipping, noise, pitch, timing, level) and proposes which take to use for each section. You decide, and you do the comping in your DAW.

</details>

**Read next:** [Record a take](Learn-live-record) · [Let HypnoMix help with the takes](Learn-live-record) · `hypnomix takes`

## Cuts, fades and crossfades: why cuts click

Sound is a wave that moves up and down. If you cut a clip in the middle of that movement, the wave jumps from one value to another in an instant. Your speaker follows the jump and you hear a **click**.

There are two cures. Cut where the wave crosses the middle line, called a **zero crossing**, so there is no jump. Or fade the clip's start and end over a few milliseconds, which hides the jump. A fade of about 2 to 10 ms is too short to hear as a fade, and long enough to stop the click.

A **crossfade** does the same at a join between two clips: the first fades out while the second fades in. DAWs put tiny default fades on clips for this reason, but not always, and not on every edit.

The risk goes the other way too. A fade-in that is too long eats the first consonant of a word, and a comp edit placed late loses the "s" or "b" that starts it. Short fades keep the word whole. `hypnomix smooth` finds clicks, level jumps at cuts and spikes on clips in a Live set. `hypnomix edges` finds clip edges and fades that cut into a word. Both only propose: with `--apply` they write a new set and the original is never touched.

- **Click**: a short tick caused by the sound jumping from one value to another, often at a cut.
- **Zero crossing**: the moment the wave crosses its middle line. Cutting there avoids a jump.
- **Fade**: a gradual change of level at the start or end of a clip.
- **Crossfade**: one clip fading out while the next fades in, so a join is smooth.
- **Consonant**: the short, sharp start of a word, like the 'b' in 'baby' or the 's' in 'sorrow'. Easily cut off by a fade.

| Control | Where to start | Why |
| --- | --- | --- |
| Fade at a cut | 2-10 ms | long enough to stop a click, too short to be heard as a fade |
| Crossfade at a comp join | 10-50 ms, shorter on a word's start | smooths a change of tone; too long hurts the word |
| Fade-in before a word | keep under 10-20 ms | the first consonant is only a few tens of ms long |
| Fade-out at a clip's end | 5-30 ms; longer for a deliberate tail | a clean stop; a long fade-out on a note's tail is a taste choice |

**In Ableton Live**

1. In the Arrangement, hover near the top-left or top-right corner of a clip and drag the small fade handle to set the fade length.
2. For a join between two clips, select a range of time that covers the join and choose Create > Create Crossfade, or drag the fade handle of one clip over the edge of the clip next to it.
3. Zoom in until you see the waveform to check that a start or end doesn't sit on a loud sample.

> **Listen:** Play the cut at a normal level, then again with a fade added. A click or tick should vanish and nothing else should change. Listen to the first sound of the word after a join: is it still there?

**Hear it** in the app's Teacher tab: A cut that clicks, and one with a fade. Listen for the little tick at each join in A. In B the same joins have a tiny fade and the ticks are gone.

**Common mistakes**

- Cutting on a loud part of the wave and hoping nobody hears it. Fade a few ms, or cut at a zero crossing.
- A long fade-in on a vocal clip: it ducks the start of the word. Shorten it to 10 ms or so.
- Trusting default fades blindly: check the edits you made by ear, especially the joins of a comp.
- Fixing a click with a long fade that makes the sound weak. Fix the cut first.

**Try it:** Cut a loud sustained note in two and delete the gap, so the halves join. Play it, then put a 5 ms fade on each side of the join and play again. *You'll know it worked when: You hear a tick without the fade and a clean join with it.*

<details>
<summary>Check yourself: Why does a cut in the middle of a waveform click?</summary>

- a) The clip gets quieter
- b) The wave jumps from one value to another instantly
- c) The DAW lowers the sample rate

Answer: The wave jumps from one value to another instantly. The speaker follows the jump, and an instant jump is a broad burst you hear as a tick.

</details>

<details>
<summary>Check yourself: What is a good length for a fade that only stops a click?</summary>

- a) 2-10 ms
- b) About half a second
- c) As long as the clip

Answer: 2-10 ms. A few milliseconds is enough to hide the jump and too short to hear as a fade.

</details>

<details>
<summary>Check yourself: What goes wrong with a long fade-in on a word?</summary>

- a) It adds a click
- b) It ducks the first consonant of the word
- c) It makes the clip louder

Answer: It ducks the first consonant of the word. The start of a word is a short burst. A long fade lowers it, so the word seems to begin late or lose its first sound.

</details>

**Read next:** [Automation: the mix moves](Learn-live-mix) · `hypnomix smooth` · `hypnomix edges`

## Clip gain before any effect

**Clip gain** turns the level of one clip up or down, before it reaches the track's effects. It is the first level change in the chain, so it changes what every later effect sees.

That matters most before a compressor. Say a vocal has a whisper in one line and a shout in the next. A compressor set for the shout does nothing to the whisper; set for the whisper it squashes the shout. If you first bring the loud and quiet words closer together with clip gain, the compressor works on a steady signal and can do a gentler job.

So the order is: fix the big differences by hand with clip gain, then let the compressor handle the small ones. Do it clip by clip, or word by word (split the clip around the word you want to change).

`hypnomix cliplevel` proposes clip-gain raises for single harmony clips sitting well under the rest of their track, and `hypnomix clipmatch` evens out clips on one track that were recorded at different gains. Read each one's result first: you approve what you want.

- **Clip gain**: the level of one clip, set before the track's effects and fader.
- **Dynamic range (of a part)**: the distance between its loudest and quietest parts.
- **Level ride**: turning a level up or down by hand through a part, with automation, a fader or clip gain.

| Control | Where to start | Why |
| --- | --- | --- |
| Loud words vs the average | bring peaks within about 3-6 dB of each other | the compressor only has to do the small changes |
| Whispers and quiet endings | raise 2-6 dB, listen for the noise coming up | raising also raises the room noise in the clip |
| Changes per word | a few dB at a time, then listen | large jumps cause a different problem; keep them natural |

**In Ableton Live**

1. Click the clip. In the Clip View, find the clip's **Gain** slider, next to the Transpose control (in the Audio tab in Live 11, in the Audio Utilities panel in Live 12).
2. Drag the clip's **Gain** slider. Set it per clip, or split the clip to change a single word.

> **Listen:** Play the part with the compressor on, before and after your clip-gain work. The after version should need less compression and the words should sound evenly present without being squashed.

**Common mistakes**

- Compressing harder to even out a vocal that needed clip gain first. Fix the loud and quiet words by hand, then compress gently.
- Raising quiet words so far that the room noise rises with them. Raise a little and check the noise.
- Using the track fader for what is a clip problem: the fader moves every clip together.

**Try it:** Pick a vocal line with one loud word and one quiet word. Split the clip around each, set clip gain so they sit within a few dB of each other, then add a compressor and set it gently. *You'll know it worked when: The compressor's meter moves a little instead of a lot, and neither word jumps out.*

<details>
<summary>Check yourself: Why use clip gain before a compressor?</summary>

- a) It makes the compressor louder
- b) The compressor then works on an more even signal and can be gentler
- c) It removes the need for a fader

Answer: The compressor then works on an more even signal and can be gentler. Clip gain comes before the effects. Bringing the loud and quiet words closer leaves the compressor only the small differences to deal with.

</details>

<details>
<summary>Check yourself: You raise a whispered word by 8 dB and hear hiss. What is the likely cause?</summary>

- a) The compressor is too slow
- b) The fade is too short
- c) The raise lifted the clip's noise along with the word

Answer: The raise lifted the clip's noise along with the word. Clip gain lifts everything in the clip, noise included. Use a smaller raise or clean the noise first.

</details>

**Read next:** [Compression: even out the loud and quiet](Learn-live-mix) · [Automation: the mix moves](Learn-live-mix) · `hypnomix cliplevel` · `hypnomix clipmatch`

## Timing: nudging and stretching without losing the feel

Music is never exactly on the grid, and that is a good thing. The small pushes and lay-backs are the **feel**. A note is only "out of time" when it bothers you: it lands clearly apart from the band, or a flam appears where two parts should hit together.

So fix only what really bothers you. Compare to the drums, because the drums set the pulse. Nudge one note or phrase by a few milliseconds, or stretch the audio between two points so the note lands where you want and everything else stays put.

Never snap everything to the grid. A song where every hit is rigidly on the grid sounds stiff and loses its life. The feel lives between the beats, so move the outliers and leave the rest.

`hypnomix timing` finds hits that are out of time with the band and nudges only those, using warp markers in a new set. `hypnomix tighten` is for a take that really is loose: it pulls only the hits that are well away from the click (more than 8 ms by default), and only part of the way (half by default), and leaves hits that are already close exactly where they are. It is optional: listen before you keep it. Both write a new set with `--apply`, and the original stays as it was.

- **Feel**: the small, human timing pushes and lay-backs that make a performance groove.
- **Nudge**: moving a note or clip a very small amount in time.
- **Warp marker**: a pin on a clip's waveform that fixes one moment to a position in time, so the audio between pins stretches.
- **Time-stretch**: making audio longer or shorter without changing its pitch.
- **Quantise**: moving notes onto a grid. Used fully, it removes the feel.
- **Flam**: two hits that should land together but arrive a hair apart.

| Control | Where to start | Why |
| --- | --- | --- |
| Typical nudge | 1-20 ms | enough to fix a flam; more starts to change the feel |
| Which hits to fix | only the ones that bother you on the first listen | the others are part of the feel |
| Compare against | the kick and snare or the click | they set the pulse; everyone else lines up to them |

**In Ableton Live**

1. Make sure the clip is warped (the **Warp** button in the Clip View is on).
2. In the Clip View's waveform, double-click a transient to add a warp marker; drag the marker to move that moment. Add one marker before and one after, so only a small stretch is affected.
3. To move a whole clip a tiny amount, drag it with snap off (hold Cmd on Mac, Alt on Windows, while dragging).

> **Listen:** Loop the section with the drums and flip between the original and the fixed take. The fix should make the part sit better without making it sound stiff.

**Hear it** in the app's Teacher tab: Tight, loose and rigidly on the grid. Tight is human and steady. Loose is scattered by random amounts and starts to sound careless. The grid has every hit exactly on the beat: tidy, and a little machine-like.

**Common mistakes**

- Quantising everything: the groove goes. Fix the clear outliers only.
- Moving a part to the grid when the band is consistently a little behind: line up to the band, not the grid.
- A big time-stretch that makes the sound watery: stretch a short stretch, or play it again.

**Try it:** Choose one bass or guitar note that lands clearly apart from the kick. Nudge or stretch just that note into place and leave all the others alone. *You'll know it worked when: The flam is gone and the part still sounds human, not machine-tight.*

<details>
<summary>Check yourself: What is the best approach to timing?</summary>

- a) Snap every note to the grid
- b) Leave everything, whatever it sounds like
- c) Fix only the notes that really bother you, and keep the feel

Answer: Fix only the notes that really bother you, and keep the feel. Small pushes and lay-backs are the groove. Move only the outliers that clearly pull away from the band.

</details>

<details>
<summary>Check yourself: What does `hypnomix timing` do?</summary>

- a) Quantises the whole song
- b) Finds hits out of time with the band and nudges only those with warp markers, in a new set
- c) Changes the tempo of the song

Answer: Finds hits out of time with the band and nudges only those with warp markers, in a new set. Its help describes it as finding instrument hits out of time with the band and nudging only those, keeping the feel; it writes a new set.

</details>

**Read next:** [Choose a tempo](Learn-live-record) · [Record to a click](Learn-live-record) · `hypnomix timing` · `hypnomix tighten`

## Tuning a voice gently

Almost every singer is slightly off pitch in places, and a little is fine. A voice that is perfectly in tune on every note can sound lifeless. Tune a voice only where a note is really out, and then only part of the way.

Start by knowing the **key**. Tuning a note to the wrong note makes a mistake worse. `hypnomix key` finds the key and says how sure it is; when it is unsure, ask your ears. Then correct by ear, note by note.

Keep the slides, scoops and vibrato: they are the singer. A fully hard-tuned, stepped sound is a style, a choice, not a repair. If you want it, use it on purpose.

`hypnomix tune` is built for the gentle repair. It moves each note's centre toward the song's tuning and leaves vibrato, slides and scoops as they were sung. Its default pulls each note 0.35 of the way, and it only touches notes more than 20 cents off, never more than 25 cents. It writes a new audio file; HypnoMix proposes and you decide whether to use it.

- **Cent**: a hundredth of a semitone. 100 cents is one piano key. A note 20 cents off is quite subtle.
- **Pitch correction**: moving a sung note toward the nearest right note.
- **Key**: the set of notes a song is built on, and its home note.
- **Vibrato**: a small, regular wobble in pitch on a held note.

| Control | Where to start | Why |
| --- | --- | --- |
| Correction amount | about 35% (0.35 in \`hypnomix tune\`, the default) | a nudge, not a fix: the note stays human |
| Notes to touch | only those more than about 20 cents off | smaller errors sound natural |
| Largest move | about 25 cents | no note becomes a different note |
| Vibrato and slides | leave as sung | they are the expression |

**In Ableton Live**

1. Live 12.1 and later include **Auto Shift** (Audio Effects → **Auto Shift**, if your edition has it) for real-time pitch correction (set the scale and keep the **Strength** gentle). Without it, or in earlier Live versions, there is no stock pitch corrector; use `hypnomix tune`, which makes a new file, and drag that into the set.
2. Use the **Tuner** device to read a note's pitch, though it doesn't correct anything.

> **Listen:** Play the tuned and original takes at the same loudness inside the full mix. The tuned one should sound a touch more settled, not like a different singer.

**Hear it** in the app's Teacher tab: An interval in tune and 30 cents out. In A the two notes sit together and sound settled. In B the top note is 30 cents sharp: the pair rubs, sounds rough and out of tune. 30 cents is less than a third of a semitone.

**Common mistakes**

- Tuning to the wrong key. Check the key first with `hypnomix key`, and ask the singer if unsure.
- Fully correcting every note: the voice loses its life. Start light and add only where needed.
- Tuning in solo only: a note that seems out alone is often fine against the chord. Check in the mix.
- Tuning over the original file: keep the untuned take and work on a copy.

**Try it:** Find one sung note that sounds a little sharp or flat in the mix. Measure the song's key with `hypnomix key`, then run `hypnomix tune` on that vocal and find the note in the notes file it writes (or tune just that note by hand), and compare with the original. *You'll know it worked when: You hear the note settle but still hear the singer, not a machine.*

<details>
<summary>Check yourself: Which part of a sung note does gentle tuning deliberately leave as it was sung?</summary>

- a) The vibrato, slides and scoops
- b) The note's centre pitch
- c) Any note that is 20 cents or more off

Answer: The vibrato, slides and scoops. Gentle tuning moves each note's centre and keeps the movement inside the note, which is the expression.

</details>

<details>
<summary>Check yourself: Which is the right first step before tuning?</summary>

- a) Hard-tune the whole take
- b) Add reverb
- c) Find the song's key

Answer: Find the song's key. A note can only be tuned to the right place if you know the key. \`hypnomix key\` finds it and says when it is unsure.

</details>

**Read next:** [De-essing: soften the S's](Learn-live-mix) · `hypnomix key` · `hypnomix tune`

## Breaths, noise and the silence between phrases

A **breath** between phrases is part of a voice. Take every breath out and the singer sounds like a machine, and the phrases bump into each other. So turn a loud breath down a few dB, don't remove it.

**Noise** between phrases (hiss, hum, a fan) is different: it adds nothing. You can cut it with a gate, or edit the silence between phrases. But don't gate so hard that the room tone switches on and off. The room has a sound, and the sound should not jump when the singer stops.

Fix noise before it reaches the mix if you can: a quieter room, a mic closer to the voice, and a healthy recording level (loudest peaks around -12 to -6 dBFS). Editing only helps what is left.

`hypnomix breaths` turns breaths down, not off: it finds them, reports first, and each breath is turned down 8 dB by default with short fades so it still sounds human. It writes a new file and never overwrites. `hypnomix dehiss` reduces steady hiss on one track and adds a gentle gate; use `--gate 0` on parts that must keep their room tone. For a rough demo with hum or steady background noise, `hypnomix cleanup` is the rescue tool.

- **Breath**: the sound of a singer breathing in between phrases.
- **Room tone**: the quiet sound of a room when nobody is playing.
- **Hiss**: a steady, high-frequency noise from electronics or a tape-like source.
- **Hum**: a steady low tone, often 50 or 60 Hz and its multiples, from electrical interference.
- **Noise floor**: the level of the constant background noise in a recording.

| Control | Where to start | Why |
| --- | --- | --- |
| Breath reduction | 6-10 dB (\`hypnomix breaths\` default is 8) | still there, but no longer in front of the voice |
| Gate depth between phrases | about 10-18 dB of reduction, not full silence | keeps some room tone so the track doesn't pump |
| Gate release | 100-300 ms | lets tails and room tone die away naturally |
| Noise reduction | as little as does the job | heavy reduction adds a watery, underwater sound |

**In Ableton Live**

1. Lower a breath by hand: split the clip around it and turn that clip's **Gain** slider (in the Clip View) down a few dB.
2. A **Gate** (Audio Effects → Gate) set gently will close between phrases; keep its **Floor** or release soft so the room doesn't chop.

> **Listen:** Listen to the gaps between phrases with the whole mix playing. The breath should be a human touch, not a gust, and the noise should not seem to switch on and off.

**Hear it** in the app's Teacher tab: A quiet recording turned up. Both end up as loud as each other. In B the hiss that was always there came up with the voice. Record at a good level and you never need to.

**Common mistakes**

- Cutting every breath out. Turn it down 6-10 dB instead.
- A gate set too tight: the room tone jumps on and off and each phrase starts with a click. Use less reduction and a longer release.
- Heavy noise reduction on a quiet voice: it sounds watery. Use less, or fix the noise at the source.
- Editing noise in solo: listen with the mix, where much of it is masked anyway.

**Try it:** Find one phrase with a loud breath before it. Turn only the breath down by about 8 dB (by clip gain or with `hypnomix breaths`), and listen in the mix. *You'll know it worked when: The breath is still there, now sitting under the voice instead of in front of it.*

<details>
<summary>Check yourself: What should you do with a loud breath?</summary>

- a) Turn it down a few dB
- b) Remove it completely
- c) Turn it up so it sounds natural

Answer: Turn it down a few dB. Breaths are part of a voice. Turning one down keeps it human without making it a distraction.

</details>

<details>
<summary>Check yourself: What happens if a gate is set to close fully between phrases?</summary>

- a) The mix gets wider
- b) The room tone switches on and off and can sound chopped
- c) The vocal gets louder

Answer: The room tone switches on and off and can sound chopped. Room tone is always there. If a gate cuts it to nothing, it jumps whenever the singer starts or stops.

</details>

**Read next:** [De-essing: soften the S's](Learn-live-mix) · `hypnomix breaths` · `hypnomix dehiss` · `hypnomix cleanup`

## Tidying, consolidating and grouping tracks

A messy project slows you down. Old takes, tracks named "Audio 7", and one guitar spread over four tracks all make it hard to see what is going on. A few minutes of tidying is worth it before you mix.

Put one instrument on one track when its parts don't overlap, so one fader and one set of effects serve it. Group similar tracks (like all the drums, or a vocal stack) so you can move them together. Name and order the tracks the same way every song, so you always know where the vocal is.

Remove unused tracks only after you have saved an archive copy of the whole project. Nothing is lost then, and the clean project is easier to work in.

Three HypnoMix commands help with a Live set. `hypnomix name` proposes a name for every track by how it sounds. `hypnomix order` puts tracks in working order (drums, bass, keys and guitar, vocals, other) and puts vocal-stack clips on the track for their pitch. `hypnomix tidy` retires switched-off tracks, after writing an archive copy, and puts clips of one instrument on one track. Each of `order` and `tidy` writes a new set; the original stays as it was. `hypnomix name` only prints names unless you add `--apply`, which renames in the open set (and `--undo` puts them back).

- **Consolidate**: put the clips of one instrument onto a single track when they don't overlap.
- **Group (of tracks)**: tracks gathered under one parent track, so they can be moved, soloed or faded together.
- **Archive copy**: a full copy of a project kept before you delete anything from the working version.
- **Track order**: the top-to-bottom sequence of tracks: for example drums, bass, keys, vocals.

| Control | Where to start | Why |
| --- | --- | --- |
| Order | drums, bass, keys and guitar, vocals, then others | the same every song, so you know where to look |
| Names | what it is (Lead Vocal, Harmony 1, Kick), not Audio 7 | you can see the song at a glance |
| Removal | only after an archive copy | nothing is lost for good |

**In Ableton Live**

1. Rename a track: select it and press Cmd+R (Mac) or Ctrl+R (Windows).
2. Group tracks: select them and press Cmd+G (Mac) or Ctrl+G (Windows).
3. Save a copy first: File → **Save Live Set As…**, then delete the unused tracks in the working version.

> **Listen:** Play the song before and after tidying with your eyes closed. It should sound the same: tidying changes order and names, never the sound.

**Common mistakes**

- Deleting old takes without an archive copy. Save a copy first.
- Merging two tracks that carry different effects or levels: they stop sounding the same. Merge only when they match.
- Tidying in the middle of a mix: it changes what you're looking at. Tidy first, then mix.

**Try it:** Save a copy of one of your projects. In the working copy, name every track, put them in the order drums, bass, keys and guitar, vocals, and group the drums. *You'll know it worked when: You can find any part in two seconds, and the song still sounds the same.*

<details>
<summary>Check yourself: When is it safe to remove old, unused tracks?</summary>

- a) Straight away
- b) Never
- c) After saving an archive copy of the project

Answer: After saving an archive copy of the project. With an archive copy nothing is lost, so the working project can be clean.

</details>

<details>
<summary>Check yourself: What is the tidy rule for putting clips of one instrument on one track?</summary>

- a) Only when their parts don't overlap
- b) Always, even when they overlap
- c) Never

Answer: Only when their parts don't overlap. Clips that overlap would hide each other. When they don't overlap, one track is simpler: one fader, one set of effects.

</details>

**Read next:** [Groups: mix the drums as one](Learn-live-mix) · `hypnomix name` · `hypnomix order` · `hypnomix tidy`

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#learn-live-editing](https://hypnomix.bradfieldenterprises.org/wiki/#learn-live-editing)
