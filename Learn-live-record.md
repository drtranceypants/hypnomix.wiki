# Your first recording

*teacher mode · Ableton Live · 16 lessons*

Tempo, the click, a beat to play over, a track that's ready, the right level. 16 lessons, in Ableton Live. In the app, the **Teacher** tab teaches the same lessons, with audio examples and quizzes.

## Choose a tempo

Before you record, give the song a tempo. Tap your foot to the song and count: most songs sit between 70 and 130 BPM. The tempo sets the click and the bar lines, so a part recorded to it lines up with everything else.

Not sure? Pick something close; you can change the tempo before you record, not easily after.

**In Ableton Live**

1. Click the tempo field at the top left (it says 120.00) and type a number, or click **TAP** in time with your foot.

**Common mistakes**

- Guessing the tempo and then fighting the click: tap along to the song first and use the number it gives.
- Choosing a tempo that is comfortable for the drummer in your head, not the singer: sing the chorus at it before you record.
- Changing the tempo after recording: parts recorded to the old one will no longer line up with the bar lines.

**Try it:** Play or hum your song and tap the tempo box or the TAP button in time with it. Then play the click at that tempo. *You'll know it worked when: The click ticks in time with your foot, and you can sing the chorus at that speed without rushing or dragging.*

<details>
<summary>Check yourself: What does the tempo set?</summary>

- a) The speed of the click and the position of the bar lines
- b) The loudness of the song
- c) The key of the song

Answer: The speed of the click and the position of the bar lines. Tempo in BPM (beats per minute) decides how quickly the click ticks and where the bars fall.

</details>

<details>
<summary>Check yourself: Why choose the tempo before you record?</summary>

- a) It is required by every DAW
- b) Changing it afterwards is awkward, because recorded parts keep their own timing
- c) It makes the recording louder

Answer: Changing it afterwards is awkward, because recorded parts keep their own timing. A recording does not speed up or slow down with the project unless you stretch it, which can change its sound.

</details>

**Read next:** [Record to a click](Learn-live-record)

## Record to a click

The **click** (metronome) ticks on every beat while you play. Recording to it keeps the bar lines meaningful, so later you can copy a chorus, drop in drums or fix one word without everything drifting.

It doesn't make you a machine. Play with it, not \*at\* it: being a little ahead or behind is the feel of the song, and HypnoMix never forces your playing onto the grid. Give yourself a **count-in** (one or two bars of click before recording starts) so you come in on time.

In your headphones, not the speakers: a click in the room ends up on the vocal mic.

**In Ableton Live**

1. Click the metronome icon (the two circles next to the tempo) so it lights up.
2. Its little arrow menu: set **Count-In** to 1 Bar.
3. The click goes to your headphones through Live's Cue output (open Live's Preferences, called Settings in Live 12, then Audio, and use the Mixer's Cue Out).

**Common mistakes**

- Click in the room speakers: it ends up on the vocal mic. Send it to your headphones only.
- Playing \*on top\* of the click like a machine: lean into it, and let the feel breathe a little.
- No count-in, so the first bar is always rushed: set one or two bars.

**Try it:** Turn on the click and a 1-bar count-in, record eight bars of any simple part (clapping will do), then listen back. *You'll know it worked when: Your part sits near the click, a little ahead or behind in places, and the count-in gave you a clean start.*

<details>
<summary>Check yourself: What is a count-in?</summary>

- a) Bars of click before recording begins
- b) A counter that numbers each take
- c) A way to speed the song up

Answer: Bars of click before recording begins. It gives you a bar or two to feel the tempo before you play.

</details>

<details>
<summary>Check yourself: Where should the click be heard?</summary>

- a) In the room, loud
- b) In the headphones only
- c) Only in the final mix

Answer: In the headphones only. A click in the room is picked up by the mic and stays on your recording.

</details>

**Read next:** [The headphone mix](Learn-live-record) · [Choose a tempo](Learn-live-record)

## A drum beat to play over (optional)

A click is honest but dull. A simple drum beat on a **MIDI track** is nicer to play to, and you can replace it with real drums or a better beat later.

MIDI is notes, not sound: each note says \*which drum, when, how hard\*. The drum kit on the track turns those notes into sound, so you can change the kit, the tempo or a single hit at any time.

HypnoMix can add a four-bar beat: kick, snare on 2 and 4, eighth-note hi-hats, with small differences in how hard each hit lands so it doesn't sound like a typewriter.

- **MIDI track**: a track that holds notes and plays an instrument (here a drum kit) instead of holding a recording.
- **Velocity**: how hard a note is played, 1 to 127.
- **Loop**: a clip or region that repeats.

**In Ableton Live**

1. Cmd+Shift+T (Ctrl+Shift+T) makes a MIDI track.
2. In the Browser, open **Drums** and drag a kit (any Kit-…) onto it.
3. Double-click an empty slot (Session View) or drag in the Arrangement to make a clip, then click notes in with the pencil (B).

**Common mistakes**

- A beat that is too busy to sing over: start simple, kick, snare and a steady hat.
- Treating the beat as final: it is a guide, and you can swap the kit later without re-recording.
- Leaving every hit at the same velocity: it sounds like a machine.

**Try it:** Add a four-bar beat, loop it, and play or sing along over it for a minute. Then change the kit or the velocity of one hit. *You'll know it worked when: You can follow the beat easily, and you've seen that a MIDI part changes without re-recording.*

<details>
<summary>Check yourself: What does a MIDI track hold?</summary>

- a) Recorded sound
- b) Only the tempo
- c) Notes that an instrument turns into sound

Answer: Notes that an instrument turns into sound. MIDI says which note, when and how hard; the instrument on the track makes the sound, so you can change it any time.

</details>

<details>
<summary>Check yourself: What is velocity?</summary>

- a) How fast the song is
- b) How hard a note is played
- c) How long a note lasts

Answer: How hard a note is played. Velocity is the strength of a note, from 1 to 127. Small differences make a beat feel human.

</details>

**Read next:** [Record to a click](Learn-live-record)

## Monitoring and latency

While you record, you need to hear yourself. There are two ways. With **direct monitoring** your interface sends what comes in straight back to your headphones, inside the box, with no delay. With **software monitoring** the sound travels into the computer, through the DAW, and back out, so it arrives a little late.

That lateness is **latency**, and it depends on the **buffer size** you set for the audio driver. A big buffer is safe for the computer but late for you; a small one is quick but asks more of the computer. Singing against your own voice a few hundredths of a second late is off-putting, and players start to rush or drag to compensate. Aim for a round trip of roughly 10 ms or less, and lower the buffer while you record (you can raise it again for mixing).

Use one path or the other, not both. If you hear a doubled, slightly echoing voice, you are hearing the interface and the DAW at once: turn one of them off.

- **Latency**: the delay between a sound going in and coming back out of your headphones. Smaller is better while recording.
- **Software monitoring**: you hear the input after it has gone through the DAW: you can hear effects, but with a small delay.

| Control | Where to start | Why |
| --- | --- | --- |
| Buffer size while recording | 64 to 128 samples at 44.1 or 48 kHz | small enough that the delay is hardly noticeable; raise it if the audio crackles |
| Buffer size while mixing | 256 to 1024 samples | latency no longer matters, and plug-ins run more safely |
| Round trip | about 10 ms or less | beyond this most players feel the delay |

**In Ableton Live**

1. On the track, find the **Monitor** buttons in its I/O section: **In** always lets the input through, **Auto** lets it through while the track is armed, **Off** never does.
2. With the interface's own direct monitoring on, set the track to **Off** so you don't hear yourself twice. Otherwise use **Auto**.
3. To change the buffer: open Live's Preferences (called Settings in Live 12), go to Audio, and change the buffer size there.

> **Listen:** Say a few words and clap into the mic with the headphones on. If you hear a short echo of yourself, your delay is too long or two monitoring paths are on. A single, immediate sound is what you want.

**Common mistakes**

- Direct monitoring on the interface and software monitoring in the DAW both on: you hear a doubled, phasey voice. Turn one off.
- Recording with a big buffer left over from mixing, then fighting the delay. Lower it before you arm.
- Raising the buffer to stop crackles and forgetting to say so when something sounds 'late': know which setting you changed.

**Try it:** Plug in your headphones, arm a track, and speak into the mic. Switch between your interface's direct monitoring and the DAW's monitoring, one at a time, and note which you prefer. *You'll know it worked when: You hear yourself clearly with no echo, and you know which of the two ways your setup uses.*

<details>
<summary>Check yourself: You hear your voice with a slight echo while recording. What is the likeliest cause?</summary>

- a) The microphone is too close
- b) Direct and software monitoring are both on
- c) The tempo is too slow

Answer: Direct and software monitoring are both on. The same voice reaches your ears twice, once straight from the interface and once, a little later, through the DAW. Turn one off.

</details>

<details>
<summary>Check yourself: Which setting do you lower to make software monitoring feel quicker?</summary>

- a) The buffer size
- b) The track's fader
- c) The sample rate to 22 kHz

Answer: The buffer size. A smaller buffer shortens the delay. If the audio starts to crackle, raise it a step.

</details>

**Read next:** [Buffer size and latency](Learn-live-digital) · [Make a track and arm it](Learn-live-record) · [Set the input gain](Learn-live-record)

## The headphone mix

The performer hears only what you put in their headphones, and it decides how well they play and sing. A thin, harsh or too-quiet mix makes people force, go sharp or lose the beat. A good headphone mix makes them want to perform.

Give them enough of **themselves**, enough of the **click or the track**, and a little reverb on the voice, so it sounds like a room rather than a head in a box. Keep the level comfortable, never loud: loud headphones leak into the mic and tire the ears. Use **closed-back** headphones for recording; open ones leak sound that the mic picks up.

Many DAWs and interfaces can send a different mix to the performer than the one you hear in the speakers. That separate mix is the **cue mix** (or headphone mix). It lets you turn the vocal down in the room while the singer hears it clearly.

- **Cue mix**: a separate mix sent to the performer's headphones, different from the one in your speakers.
- **Aux send**: a control on a track that sends a copy of it to another channel, with its own level: the usual way to build a cue mix.

| Control | Where to start | Why |
| --- | --- | --- |
| The performer's own voice or instrument | close to the level of the backing, just a little higher if they struggle to pitch | if they can't hear themselves they push; too loud and they under-sing |
| Click | just loud enough to follow, no louder | a click that is too loud tires the ears and bleeds into the mic |
| Reverb on the voice | a little, in the headphones only | a touch of room feels better to sing into |
| Overall headphone level | comfortable and well below pain, never loud | loud headphones leak into the mic and damage hearing |

**In Ableton Live**

1. Make a **return track** with the voice effects you want, and use the track's **Sends** to feed it.
2. The cue mix goes to the performer through a separate output pair (your interface's headphone output). Switch that pair on in Live's Preferences (called Settings in Live 12) → Audio → Output Config, then set the return track's **Audio To** to that pair.

> **Listen:** Put the headphones on yourself and sing a line. Do you hear the beat, your own pitch and a bit of the track without having to strain? If you are leaning toward one part, turn it up.

**Common mistakes**

- Mixing for yourself, not the singer: the vocal turned down because it sounds good in the speakers, and the singer can't hear themselves.
- Too much reverb in the performer's ears, so they sing late. Use a short, quiet one.
- Open-back headphones that leak the click and the track into the vocal mic. Use closed-back.

**Try it:** Ask a friend to put on your headphones (or do it yourself) and set the click, the backing and the voice so you can sing along comfortably. Then add a very small touch of reverb to the voice. *You'll know it worked when: You can sing a whole verse without pushing, and the click is audible but not harsh.*

<details>
<summary>Check yourself: Why use closed-back headphones to record?</summary>

- a) They sound brighter
- b) They are always cheaper
- c) They stop the track leaking into the microphone

Answer: They stop the track leaking into the microphone. Open-back headphones let sound out. A mic near the performer picks up that leak, and you cannot remove it later.

</details>

<details>
<summary>Check yourself: The singer says they can't hear themselves. What should you do first?</summary>

- a) Turn the whole track up
- b) Turn their own voice up in their headphone mix
- c) Move the mic closer

Answer: Turn their own voice up in their headphone mix. The cue mix is theirs alone: raise the voice there, and the room mix can stay as it is.

</details>

**Read next:** [Monitoring and latency](Learn-live-record) · [Record to a click](Learn-live-record)

## Tune up first

Tune every guitar and bass at the start of each session, and again between takes. Strings drift as the room warms and as you play, and a string that was in tune ten minutes ago may not be now.

This matters more than almost anything, because a pitch problem is hard to fix later. A guitar that is slightly flat can be nudged by software, but only so far, and it sounds odd. An interval that is 30 **cents** out sounds sour, and several instruments each a little out together make the whole song uneasy.

Use a **tuner**, not the ear alone. Your DAW has a tuner of its own (see below), or a tuner app will do. Tune from below the note up to it, so the string settles. **Intonation** is whether the instrument plays in tune up the neck, not only on open strings: check a note at the 12th fret against the open string, and have a technician set the instrument if it is far off.

- **Tuner**: a device or plug-in that shows which note you're playing and how far above or below it you are.
- **Cent**: one hundredth of a semitone. 100 cents make a semitone.
- **Intonation**: whether an instrument plays in tune along its whole range, not only on the open strings.

| Control | Where to start | Why |
| --- | --- | --- |
| Reference pitch | A = 440 Hz | the standard unless the whole band has agreed on another |
| How close to be | within about 5 cents on every string | a few cents is hard to hear; about 30 cents sounds sour |
| Re-tune | at the start of each session and between takes | strings drift as they warm, and bends move them |

**In Ableton Live**

1. Audio Effects → **Tuner**: drag it onto the guitar track (if your edition has it), arm the track, and play one string at a time.

> **Listen:** Tune one string, then play two strings together as a chord or a fifth. A tuner can say 'in tune' and the pair can still beat or sound sour; listen as well as looking.

**Hear it** in the app's Teacher tab: An interval in tune and 30 cents out. In A the two notes sit together and sound settled. In B the top note is 30 cents sharp: the pair rubs, sounds rough and out of tune. 30 cents is less than a third of a semitone.

**Common mistakes**

- Tuning once at the start and never again: guitars drift within a song or two. Tune between takes.
- Tuning to the ear in a noisy room. Use a tuner, and mute the strings you're not tuning.
- Trusting open-string tuning and ignoring that the guitar plays out of tune at the 12th fret: check the intonation.

**Try it:** Tune your guitar or bass, play for ten minutes, then check it again. Notice which strings moved. *You'll know it worked when: You can see which strings drift, and you know that re-tuning is a habit, not a fix.*

<details>
<summary>Check yourself: About how far out does an interval start to sound sour?</summary>

- a) 1 cent
- b) A whole semitone, 100 cents
- c) Around 30 cents

Answer: Around 30 cents. Singers and players start to hear it at somewhere around 20 to 30 cents. A semitone is far too much, it is a different note.

</details>

<details>
<summary>Check yourself: When should you check the tuning of your guitar?</summary>

- a) Once, when you buy it
- b) At the start of each session and between takes
- c) Only when it sounds bad

Answer: At the start of each session and between takes. Strings drift with temperature and playing. A quick check between takes avoids unfixable pitch problems.

</details>

**Read next:** [Recording guitar and bass: DI and amp](Learn-live-record) · [Recording a voice well](Learn-live-record)

## Make a track and arm it

Make one **audio track** for what you're about to record, name it after the instrument ("Vocal", "Guitar"), and tell it which **input** of your interface to listen to: the socket your mic or guitar is plugged into.

Then **arm** it: the red record button on the track. Only armed tracks record. **Monitoring** decides whether you hear yourself through the DAW: on (or Auto) while you record, so you hear the effects and the backing; if your interface has its own "direct monitor" knob, use that instead and turn the DAW's off, so you don't hear yourself twice.

- **Arm**: make a track ready to record.
- **Monitoring**: hearing the input through the track while you play.
- **Mono / stereo**: one mic or one guitar is mono (one input). A keyboard's left and right outputs are stereo (two).

**In Ableton Live**

1. Cmd+T (Ctrl+T) makes an audio track; double-click its name to call it Vocal.
2. In its I/O section: **Audio From → Ext. In**, and below it the input number your mic is on (1, 2…).
3. Monitor: **Auto**. Click the track's **Arm** button (the circle) so it turns red.

**Common mistakes**

- Recording on the wrong input: the track records silence. Play something and check that its meter moves.
- Forgetting to arm: only armed tracks record. Check for the red light.
- Leaving two tracks armed: both record the same input. Arm only the one you need.

**Try it:** Make an audio track, name it, set its input to the socket your mic or guitar is on, arm it and make a noise. *You'll know it worked when: The track's meter moves when you play or sing, and you hear yourself once, not twice.*

<details>
<summary>Check yourself: Which tracks record when you press record?</summary>

- a) All tracks
- b) Only armed tracks
- c) Only the selected track

Answer: Only armed tracks. A track must be armed to take in a recording. This stops you from recording over something by accident.

</details>

<details>
<summary>Check yourself: What does monitoring let you do?</summary>

- a) Hear the input while you play
- b) Make the file smaller
- c) Fix pitch

Answer: Hear the input while you play. Monitoring plays the input through the track so you can hear yourself with the backing.

</details>

**Read next:** [Monitoring and latency](Learn-live-record) · [Set the input gain](Learn-live-record)

## Set the input gain

**Input gain** is the knob on your audio interface for each input, not a fader in the DAW. It sets how strongly the mic or guitar is recorded, and it's the one level you can't fix later: too hot and it distorts for good, too quiet and you turn up the hiss with it.

Sing or play the **loudest** part of the song and turn the knob until the track's meter peaks around **-12 to -6 dB**, about two-thirds of the way up, never in the red. That leaves room for the moment you sing louder than you did in the soundcheck. Recording quieter than you'd think is normal in 24-bit: there's no need to record hot.

HypnoMix can listen to your input for about 15 seconds while you sing or play your loudest part (`hypnomix soundcheck`), and tell you which way to turn the knob.

| Control | Where to start | Why |
| --- | --- | --- |
| Peaks while you play your loudest | -12 to -6 dBFS | room for a louder take; never touches 0 |
| Recording format | 24-bit, 44.1 or 48 kHz | 24-bit keeps quiet parts clean at sensible levels |
| Mic distance (vocal) | a hand's width, with a pop filter | closer is boomier, further is roomier |

**In Ableton Live**

1. Arm the track and watch its meter in the Mixer while you sing the loudest line.
2. Turn the interface's gain knob, not Live's fader (the fader doesn't change what's recorded).

**Common mistakes**

- Setting the gain while talking or singing softly, then recording the loud chorus: it clips. Set it on the loudest part.
- Turning the DAW's fader to change what is recorded: the fader does not change the recording. Use the interface knob.
- Recording hot to be safe: in 24-bit there is no need, and clipped peaks can't be repaired.

**Try it:** Arm the track, sing or play the loudest part of your song, and turn the interface's gain knob until the peaks sit around -12 to -6 dB. *You'll know it worked when: Peaks land in that range, and nothing reaches the red or touches 0.*

<details>
<summary>Check yourself: Why can't you fix a clipped recording later?</summary>

- a) The file is locked
- b) The DAW refuses to open it
- c) The peaks are cut off for good, and the lost shape can't be restored

Answer: The peaks are cut off for good, and the lost shape can't be restored. Clipping flattens the top of the wave. That information is gone and can only be disguised, not restored.

</details>

<details>
<summary>Check yourself: Where do you set the level for recording?</summary>

- a) On the interface's gain knob
- b) On the track's fader
- c) On the master fader

Answer: On the interface's gain knob. The interface's gain sets what is recorded. The DAW's faders only change what you hear afterwards.

</details>

**Read next:** [Cables and levels: mic, instrument and line](Learn-live-gear) · [Recording a voice well](Learn-live-record) · `hypnomix soundcheck`

## Recording a voice well

A voice recorded well needs far less repair. Most of what makes it good is how you stand and sing, not what you buy.

Keep the **distance and angle** the same for every take: about a hand's width from the mic, with a pop filter between your mouth and the mic, and the mic a little above or to the side so the 'p' and 'b' breaths miss the capsule. Moving closer makes you boomier; moving away makes you roomier. If you need to sing louder, step back a little rather than turning your head away. Stay in the same spot all session.

**Warm up** for ten minutes or so with easy humming and scales. Sip **room-temperature water**; don't strain or force. Read the lyric as if you were telling it to someone, and sing it to a person, not to a microphone: the emotion shows up in the sound. **Track in sections** (a verse, then a chorus), and record several whole takes, with a break between. Leave a little breathing room before each line, and don't chop the ends of words.

Watch the level: it should peak around -12 to -6 dBFS on your loudest line, and your singing should stay consistent from take to take so the takes join together well.

| Control | Where to start | Why |
| --- | --- | --- |
| Peaks at your loudest line | -12 to -6 dBFS | room for a louder take; never touching 0 |
| Distance from the mic | about a hand's width (10 to 20 cm), kept the same | closer is boomier, further is roomier; changing it between takes makes takes hard to join |
| Takes per section | three to five | enough to choose from without tiring the voice |
| Warm-up | about ten minutes, easy and quiet | a cold voice strains; a warm one is steadier |

**In Ableton Live**

1. Arm the track, set the interface's gain while you sing the loudest line, and record whole takes in the Arrangement.

> **Listen:** Play the take back and listen to the first word of each line and the ends of words. Are they all there? Is the voice at the same distance throughout? Does it sound like someone telling you something?

**Common mistakes**

- Moving around the room or turning the head between takes: the takes then sound like different singers. Mark the spot with tape.
- Singing until the voice is tired before recording. Warm up, record, then rest.
- Singing to the microphone, not to anyone. Pick a person and sing to them.
- Setting the gain on the quiet verse. Set it on the loudest line, and leave room.

**Try it:** Record the same line three times: once at your normal distance, once much closer, once much further. Listen to all three without changing the gain. *You'll know it worked when: You can hear how distance changes the tone and the level, and you know why you stay in one spot.*

<details>
<summary>Check yourself: Why keep the same distance from the mic on every take?</summary>

- a) So the takes match in tone and level when you join them
- b) Because the mic breaks if you move
- c) It makes the voice louder

Answer: So the takes match in tone and level when you join them. Distance changes tone and level. Takes recorded at the same distance can be mixed together without sounding like different singers.

</details>

<details>
<summary>Check yourself: What is a good drink while recording vocals?</summary>

- a) Cold water straight from the fridge
- b) Sip room-temperature water
- c) Fizzy water, in gulps

Answer: Sip room-temperature water. Room-temperature water is gentle on the voice. Don't push or strain; if it hurts, stop.

</details>

**Read next:** [Set the input gain](Learn-live-record) · [Doubling a part](Learn-live-record) · [vocal-production](Vocal-production)

## Recording guitar and bass: DI and amp

There are two ways to record an electric guitar or bass. A **DI** (direct input) takes the clean signal from the instrument, through an instrument input or a DI box. A **mic'd amp** places a microphone in front of the amp's speaker and records the sound the room and the amp make together.

The DI is clean and flexible: you can run it through an amp plug-in, a different amp sound or a different tone after the fact (**re-amping**), and the performance is safe whatever you decide later. The mic'd amp gives the real sound of the speaker, the room and the amp's own character. Many engineers record **both at once**, on two tracks, and choose or blend later. For bass, DI plus amp is a classic: the DI for the low end, the amp for the grit.

No amp? An **amp-style plug-in** in your DAW is a fine way to hear a guitar sound while you record. Record the DI clean, with the plug-in on only for monitoring, so you can change the sound later. Start with fresh strings, and watch out for hum: single-coil pickups pick up noise from screens and lights, so turn the guitar away from the monitor, or move until the hum drops.

- **Re-amping**: playing a recorded clean signal back through an amplifier (or amp plug-in) to change the sound after recording.
- **Single-coil pickup**: a guitar pickup with one coil. It sounds bright and clear and picks up hum from screens and lights.

| Control | Where to start | Why |
| --- | --- | --- |
| Peaks (DI or mic) | -12 to -6 dBFS | room for the loudest strum; guitars have fast peaks |
| Mic on the amp | a few centimetres from the speaker, about on the cone's edge | closer is tighter and brighter; further adds room |
| Bass tracks | a DI and an amp mic, kept as two tracks | blend them later; check they line up in time and polarity |
| Strings | fresh, stretched in | old strings sound dull and drift out of tune |

**In Ableton Live**

1. For a DI: plug into the interface's instrument input, arm an audio track, and set the gain.
2. For both: arm two audio tracks on two inputs (the DI and the amp mic), and record them together.
3. To hear an amp sound while recording a clean DI: add an amp-style device to a second track that listens to the same input, or use the stock **Overdrive** or **Saturator** for a rough idea.

> **Listen:** With the DI and the amp mic on separate tracks, play them one at a time and then together. If the together version sounds thinner than either, the two are fighting: flip the polarity of one, or nudge it in time.

**Common mistakes**

- Recording only the amp-plug-in sound and not a clean DI, then wanting a different tone. Record the DI too.
- Playing with the guitar facing the screen and getting hum. Turn away and listen.
- Putting the amp mic on the loudest point and not listening: a few centimetres sideways changes the tone a lot. Move it while the amp plays.
- Old strings. Change them before the session.

**Try it:** Record the same riff twice: once clean through the instrument input, once through an amp-style plug-in. Switch the plug-in on and off on the clean take afterward. *You'll know it worked when: You can hear the DI take with any amp sound you like on top, and you know why the clean one is worth keeping.*

<details>
<summary>Check yourself: What is the main advantage of recording a clean DI as well as the amp?</summary>

- a) It is louder
- b) You can change the amp sound later
- c) It removes hum

Answer: You can change the amp sound later. A clean DI can be run through any amp or plug-in later (re-amping), so the performance survives a change of mind about the tone.

</details>

<details>
<summary>Check yourself: You hear a buzz that changes when you turn on the guitar. What is likely?</summary>

- a) Hum from a screen or light picked up by single-coil pickups
- b) The tempo is wrong
- c) The buffer is too small

Answer: Hum from a screen or light picked up by single-coil pickups. Single-coil pickups pick up electrical noise. Move away from screens and lights, and the hum drops.

</details>

**Read next:** [Cables and levels: mic, instrument and line](Learn-live-gear) · [Set the input gain](Learn-live-record)

## Record a take

Press record, let the count-in go by, and perform. Don't stop for small mistakes: keep going, and record two or three whole **takes**. The best moments of each can be joined later (that's called **comping**).

When you're done, stop, unarm the track, and listen back once without touching anything. Save the song.

- **Take**: one pass of recording.
- **Comping**: building one best performance from the best parts of several takes.
- **Punch in**: recording over just a few bars to fix one spot.

**In Ableton Live**

1. Go to the Arrangement View, put the cursor at bar 1, and press the **Arrangement Record** button (the circle in the transport, or F9).
2. Press Space to stop. Record again over the same bars: Live 11 and 12 keep each pass as a take lane (right-click the track's name → Show Take Lanes).

**Common mistakes**

- Stopping at every small slip: keep going. The best parts of several takes can be joined later.
- Recording over a good take: use take lanes (layers) and keep them all.
- Not listening back before moving on: a take with a fault is easier to spot now than later.

**Try it:** Record two or three whole takes of one section. Stop each one only when the section ends, even if you make a slip. *You'll know it worked when: You have several takes of the same section, each one kept, and you can play any of them.*

<details>
<summary>Check yourself: What is comping?</summary>

- a) Putting a compressor on a take
- b) Building one best performance from the best parts of several takes
- c) Recording with a count-in

Answer: Building one best performance from the best parts of several takes. You choose the best phrases from several takes and join them into one.

</details>

<details>
<summary>Check yourself: You slip on a word. What should you do?</summary>

- a) Stop and start over every time
- b) Keep going and record the whole take
- c) Delete the take

Answer: Keep going and record the whole take. Whole takes keep the feel. You can fix a word later with a punch in or by comping.

</details>

**Read next:** [Punching in, loop recording and takes](Learn-live-record) · [When a take is good enough, and keeping your takes](Learn-live-record)

## Punching in, loop recording and takes

Two tools let you record just the part you need. **Punching in** starts recording at a place you choose, over an existing take, and **punching out** stops it: you fix one phrase without redoing the whole song. **Loop recording** repeats a section, and each pass becomes a new take, so you can try one phrase several times in a row.

Both give you more choice, so use it. When you record again over something you already have, **don't erase the old take**. Modern DAWs keep every pass as a take lane or a layer. You can listen to them all, compare and pick the best bits, which is **comping**.

Give yourself a bar or two before the part (a pre-roll) so you can feel the song again before you come in, and listen back to each pass before you decide.

- **Punch out**: stop recording at a place you choose, after a punch in.
- **Loop recording**: recording while a section repeats, so each pass makes a new take.
- **Take lane**: a row under the track that shows each take, so you can compare them and choose between them.
- **Pre-roll**: playing the song for a bar or two before the punch in, so you feel the music before you record.

**In Ableton Live**

1. In the Arrangement, set the loop brace around the part and switch Loop on, then record: Live keeps each pass as a take lane (right-click the track → Show Take Lanes).
2. For a punch: use the **Punch-In** and **Punch-Out** switches next to the loop switch, with the loop brace around the part you want to fix.

> **Listen:** Play the punched phrase against the take before and after it. A good punch is invisible: same tone, same level, no click where it joins. If you hear the join, redo it with a little more of the previous phrase.

**Common mistakes**

- Deleting a take because it wasn't good enough. Keep it: part of it may be best.
- Punching in at the exact start of a word: leave a little before it, so the first consonant isn't clipped.
- Changing the gain or the mic position between the first take and the punch: the join then sounds different.

**Try it:** Record a four-bar phrase. Then punch in over just the last two bars, or loop those bars and record three passes. *You'll know it worked when: You have several takes of the same bars on separate lanes or layers, and the earlier ones are still there.*

<details>
<summary>Check yourself: What is a punch in?</summary>

- a) Recording over just a section of an existing take
- b) Making the take louder
- c) Deleting the previous take

Answer: Recording over just a section of an existing take. You start recording at a chosen point and stop at another, so you replace only that part.

</details>

<details>
<summary>Check yourself: Why use take lanes (layers) instead of recording over the old take?</summary>

- a) It saves disk space
- b) Every pass stays available, so you can pick the best bits
- c) It is easier to arm the track

Answer: Every pass stays available, so you can pick the best bits. Comping needs the choice. Once a good take is gone, it is gone.

</details>

**Read next:** [Record a take](Learn-live-record) · [When a take is good enough, and keeping your takes](Learn-live-record)

## Doubling a part

A **double** is a second performance of the same part, recorded separately and played with the first. Two takes are never exactly the same: small differences in timing and tone make the sound thicker and wider than one take or a copy. It is a classic way to make a chorus bigger.

Keep the double similar to the lead, not identical: same words, same notes, but really played again. Pan the two a little apart, or one of them wide, and set the double lower in level than the lead so the lead still stands out. A **harmony** is different: it sings other notes, usually a third or a fifth above or below.

Doubles and harmonies are as good as their timing: words that start together sound like one big voice; words that don't sound sloppy. `hypnomix vocalign` lines the words of your doubles and harmonies up to the lead's, without touching the pitch. With two or more overdubs it works gently by default: words that are not clearly off move only a very little toward the group, and only the words that are further off are fixed. That keeps a little human looseness. It writes new files and never changes your originals.

- **Double**: a second recording of the same part, played again, mixed with the first to thicken it.
- **Harmony**: a part that sings different notes from the lead, usually a third or a fifth above or below.
- **Stack**: all the layers of a part together: the lead, the doubles and the harmonies.

| Control | Where to start | Why |
| --- | --- | --- |
| Double level under the lead | about 3 to 6 dB lower | the lead stays in front; the double thickens it |
| Panning | a little left and right, or one wide | separates the two so they sound like two voices, not a louder one |
| Harmonies | about 1.5 dB lower than the part they sit under | harmonies colour the melody; they should not cover it |

**In Ableton Live**

1. Make a second audio track, record the same part again, and pan it with the track's Pan control.
2. For tighter timing: `hypnomix alignset` (in a Live set) writes the timing as warp markers on the clips.

> **Listen:** Switch the double on and off while the chorus plays. The chorus should get fuller and wider, and the lead should still be clear. If the double makes the words muddy, the timing is probably loose.

**Common mistakes**

- Copying the lead and calling it a double: a copy only gets louder, it doesn't thicken. Record a real second take.
- A double as loud as the lead, so the lead disappears into it. Lower the double.
- Pulling every word to the lead's timing exactly until it sounds robotic. Keep a little looseness.

**Try it:** Record a chorus line, then record it again as a double. Pan them slightly apart and set the double a few dB lower. *You'll know it worked when: The line sounds fuller, with the lead clear in front and the double behind it.*

<details>
<summary>Check yourself: What makes a double different from a copy of the take?</summary>

- a) It is played again, so the timing and tone vary a little
- b) It is louder
- c) It has a different key

Answer: It is played again, so the timing and tone vary a little. The natural small differences between two takes are what thicken the sound. A copy has none.

</details>

<details>
<summary>Check yourself: Where should a double usually sit in level, compared with the lead?</summary>

- a) Louder than the lead
- b) Exactly the same
- c) A little lower than the lead

Answer: A little lower than the lead. The lead must stay in front. The double supports it and adds width.

</details>

**Read next:** `hypnomix vocalign` · [vocal-alignment](Vocal-alignment) · [vocal-production](Vocal-production)

## Sketch ideas in Session View

Live's **Session View** is made for trying things before they're a song. Each slot holds a clip; record a four-bar loop into one slot, another idea into the next, and play them against each other. A row of clips across the tracks is a **scene**: a verse, a chorus.

When an idea works, record it into the Arrangement: press the Arrangement Record button and launch scenes as the song plays, or drag clips across. The drum beat HypnoMix adds lands in the Session View for this reason.

- **Scene**: one row of clips, launched together.
- **Launch quantisation**: clips start on the next bar, so they stay in time when you click them.

**In Ableton Live**

1. Press Tab for the Session View. With a track armed, click a slot's record button (the circle) to record a clip; click again to stop and loop it.
2. Click a scene's play button on the right to launch the whole row.
3. To record what you launch into the timeline: Arrangement Record (F9), then launch scenes.

**Common mistakes**

- Treating a loop as a finished part: record it into the Arrangement before you finish.
- Launching clips out of time because quantisation is off: leave it on, so they land on the bar.
- Recording over a good idea in a slot: use a new slot for each try.

**Try it:** Record a four-bar loop in one slot and a second idea in the next, then launch the two scenes in turn. *You'll know it worked when: Two ideas play in time, one after the other, and you've picked which to keep.*

<details>
<summary>Check yourself: What is a scene in Live?</summary>

- a) A single clip
- b) A row of clips launched together
- c) A kind of effect

Answer: A row of clips launched together. A scene is a row across the tracks. Launching it starts every clip in the row.

</details>

<details>
<summary>Check yourself: Why does launch quantisation matter?</summary>

- a) Clips start on the next bar and stay in time
- b) It makes clips louder
- c) It changes the key

Answer: Clips start on the next bar and stay in time. Clips wait for the bar, so whenever you click, they stay in time with the rest.

</details>

**Read next:** [Record a take](Learn-live-record)

## When a take is good enough, and keeping your takes

A take is good enough when it **feels** right, not when it is perfect. Songs are heard as a whole, and a slightly rough note with the right emotion beats a flawless one that feels cold. Before you redo a line, ask: **would I notice this in the song?** If you only hear it when you listen for it, leave it.

Stop when a take has the right emotion. Singers and players get worse as they tire or try too hard. A mistake that gives the part character (a cracked note, a breath, a slide) may be the best thing in the song. Keep it.

**Name your takes** as you go (Vox_V1_T3: vocal, verse 1, take 3), and **keep every take** until the song is finished, because the part you rejected on Tuesday may be the one you need on Friday. When you have several takes, `hypnomix takes` ranks them for you on clipping, noise, pitch and timing, and gives a comp list for each section. It proposes and you decide: it measures what can be measured, and only your ears can judge feeling.

- **Comp list**: a list of which take to use for each section when building one best performance.
- **Take naming**: a short label on each take (such as Vox_V1_T3) so you can find it later.

**In Ableton Live**

1. Rename each take clip (select it and press Cmd+R / Ctrl+R) and keep unused takes in the take lanes.

> **Listen:** Play your favourite take and the one \`hypnomix takes\` ranked best. If they differ, listen to both again without looking at the screen. Trust what you feel, and use the ranking as a second opinion.

**Common mistakes**

- Chasing a perfect take until the voice is tired. Stop at the first one that feels right and has no distracting fault.
- Deleting the 'bad' takes to save space. Keep them until the song is finished.
- Letting the ranking decide for you. The tool measures clipping, noise, pitch and timing; it can't hear feeling.

**Try it:** Take your three takes of one line. Name them, listen to each with your eyes shut, and choose one by feel. Then see which one `hypnomix takes` would have ranked first. *You'll know it worked when: You have chosen by ear first, and you know whether the numbers agree.*

<details>
<summary>Check yourself: What is a good test for a small mistake in a take?</summary>

- a) Delete the take at once
- b) Always redo it until it is perfect
- c) Ask whether you would notice it in the finished song

Answer: Ask whether you would notice it in the finished song. Listeners hear the whole song, not the flaw you know about. If it doesn't stand out in context, the feeling matters more.

</details>

<details>
<summary>Check yourself: What does `hypnomix takes` do?</summary>

- a) Records new takes for you
- b) Ranks your takes on clipping, noise, pitch and timing and suggests a comp list
- c) Deletes the worst takes

Answer: Ranks your takes on clipping, noise, pitch and timing and suggests a comp list. It scores each take on what an engineer listens for and writes a suggestion. You decide, and your originals are untouched.

</details>

**Read next:** `hypnomix takes` · [Record a take](Learn-live-record) · [Let HypnoMix help with the takes](Learn-live-record)

## Let HypnoMix help with the takes

Once you have takes, HypnoMix's **first pass** (the Songs tab) checks the recording for the technical things ears miss at first: clicks where a take was cut, the level jumping between takes, notes that drifted flat, hum and hiss. It suggests a fix for each, lets you hear before and after, and changes nothing until you say yes.

For now, keep recording the rest of the song: each instrument gets its own track, recorded the same way.

**Common mistakes**

- Fixing everything the first pass suggests at once: change one thing at a time and listen after each.
- Treating the report as a verdict: it is a list of proposals, and you decide.
- Running it before you've listened yourself: listen first, then compare with what it found.

**Try it:** Run the first pass on a few takes of one section and read what it suggests. Listen to one suggested fix before and after. *You'll know it worked when: You've heard one fix with and without, and you've decided yes or no yourself.*

<details>
<summary>Check yourself: What does HypnoMix do with your original recording?</summary>

- a) Overwrites it with the fix
- b) Deletes it after the fix
- c) Leaves it alone and writes new files

Answer: Leaves it alone and writes new files. Its tools write new files and never change your originals. It proposes, you decide.

</details>

<details>
<summary>Check yourself: What does the first pass check for?</summary>

- a) Which song to release
- b) Technical problems such as clicks, level jumps, drift, hum and hiss
- c) Whether the lyric is good

Answer: Technical problems such as clicks, level jumps, drift, hum and hiss. It looks for the technical faults that ears miss at first, and suggests a fix for each.

</details>

**Read next:** `hypnomix takes` · [first-pass](First-pass) · [When a take is good enough, and keeping your takes](Learn-live-record)

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#learn-live-record](https://hypnomix.bradfieldenterprises.org/wiki/#learn-live-record)
