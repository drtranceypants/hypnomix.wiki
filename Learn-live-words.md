# The words and the screen

*teacher mode · Ableton Live · 6 lessons*

What a DAW is, and the names for everything on it. 6 lessons, in Ableton Live. In the app, the **Teacher** tab teaches the same lessons, with audio examples and quizzes.

## What a DAW is

A **DAW** (digital audio workstation) is a recording studio inside your computer: a tape machine, a mixing desk and a rack of effects in one program. You record into it, arrange the parts, mix them, and export one stereo file at the end.

Everything you'll do follows one path: **record → edit → mix → master → export**. This course walks it once, start to finish, with your own song. Take it slowly: nothing here can break your music, and every change HypnoMix makes asks you first.

- **Project / set / session**: your song's file. Live calls it a Set (.als), REAPER a Project (.rpp), HypnoMix Studio a Session (a folder).
- **Track**: one lane for one sound: a vocal, a guitar, the drums. Audio tracks hold recordings; MIDI tracks hold notes that play an instrument.
- **Clip / item / region**: a piece of recording or notes on a track. Live says clip, REAPER item, HypnoMix Studio region.
- **Audio interface**: the box your mic and guitar plug into. It turns sound into numbers (and back, for your headphones).
- **Input**: which socket on your interface a track records from: input 1, input 2…
- **Bar and beat**: music's ruler. Most songs count 4 beats to a bar; the DAW's timeline is numbered in bars.
- **BPM**: beats per minute: the song's tempo.

**Common mistakes**

- Working in a project with no clear idea which file you are in. Learn what your DAW calls a song (Set, Project or Session) and where it is saved.
- Expecting the DAW to change your recordings. Its edits are non-destructive: the audio files stay as recorded unless you export or bounce.
- Trying to learn every button at once. Learn the path first (record, edit, mix, master, export) and the rest follows.

**Try it:** Open your DAW and make a new project. Add one audio track, find the transport (play, stop, record), the timeline and the mixer, and say aloud what each one is for. *You'll know it worked when: You can point to the track, the clip (or item or region), the transport and the master, and say what each does.*

<details>
<summary>Check yourself: What is a DAW?</summary>

- a) A microphone preamp
- b) A recording studio inside your computer
- c) A kind of audio file

Answer: A recording studio inside your computer. A digital audio workstation is a program that records, edits, mixes and exports your music.

</details>

<details>
<summary>Check yourself: What is a track?</summary>

- a) One lane that holds one sound
- b) The whole song
- c) The master volume

Answer: One lane that holds one sound. A track holds one source, such as a vocal or a guitar. The master is the last track that all the others feed.

</details>

## A tour of Live's screen

Live has two main views of the same song, and you switch with the **Tab** key.

**Session View** is a grid of clips: every column is a track, every row a \*scene\*. It's a sketchpad for trying loops and ideas; clips play when you click them. **Arrangement View** is the timeline you'll know from other programs: left to right is time, and this is where a finished song lives. In this course you record in the Arrangement View.

- **Browser**: the column on the left: instruments, drum kits, audio effects, samples, and your files. Drag things from it onto tracks.
- **Device View**: the strip along the bottom (Shift+Tab shows it): the instrument and effects on the selected track, left to right in the order the sound flows.
- **Mixer**: volume, pan, sends and the arm button for each track. In the Arrangement View, View → Mixer shows it on the right.
- **I/O**: where each track's sound comes from and goes to (View → In/Out). You choose the interface input here.
- **Transport**: play, stop, record, the tempo and the metronome, along the top.
- **Master**: the last track on the right: everything ends up here, and this is what you export.
- **Return track**: a shared effect, like one reverb, that many tracks send a bit of themselves to.

**In Ableton Live**

1. Open Live and make a new set: File → New Live Set.
2. Press Tab a few times to flip between Session and Arrangement.
3. Press Shift+Tab to show or hide the Device View.
4. Turn on View → Mixer and View → In/Out in the Arrangement View: you'll use both.
5. Open the Audio tab of Live's Settings (called Preferences in Live 11): the Live menu on a Mac, the Options menu on Windows. Choose your audio interface for both input and output.

## Where the sound goes

Sound travels one way: **interface input → track → its effects, left to right → its fader → the master → your speakers** (and, when you export, a file).

Two habits save beginners a lot of grief. Keep every track's peaks well under 0 dB (the top of the meter), so nothing distorts. And change one thing at a time, listening before and after: that's how your ears learn what each control does.

- **dB (decibel)**: how loud. 0 dBFS is the very top of the digital scale; going over it distorts. A change of 1 dB is small, 6 dB is a lot.
- **Fader**: the slider that sets a track's volume.
- **Pan**: where a sound sits from left to right.
- **Headroom**: the space left between your loudest peak and 0 dB.

**Common mistakes**

- Judging a track by its fader alone. A track's level is the recording, its effects and then the fader: check the whole path.
- Letting the master meter hit 0 dB while you mix. Keep it well below, so there is room for mastering.
- Changing several controls at once, then not knowing which one changed the sound. Change one thing at a time.

**Try it:** Play a song and follow its sound with your eyes: from one track's input, through its effects, to its fader, then the master. Mute that track's effects one at a time. *You'll know it worked when: You can say the order the sound travels in, and which effect changed the sound each time you switched it off.*

<details>
<summary>Check yourself: In what order does sound pass through a track?</summary>

- a) Fader, then effects, then input
- b) Input, then effects, then fader, then master
- c) Master, then fader, then input

Answer: Input, then effects, then fader, then master. Sound comes in, passes the effects left to right, goes through the fader, and ends at the master.

</details>

<details>
<summary>Check yourself: Why keep peaks well under 0 dB?</summary>

- a) So nothing distorts
- b) So the song sounds quiet
- c) So the meter looks neat

Answer: So nothing distorts. 0 dB is the top of the digital scale. Going over it distorts, so leaving room protects the sound.

</details>

<details>
<summary>Check yourself: What is a sensible way to learn what a control does?</summary>

- a) Change several at once
- b) Change one thing and listen before and after
- c) Read about it and never touch it

Answer: Change one thing and listen before and after. One change at a time lets your ears connect the control to the sound.

</details>

**Read next:** [Set the input gain](Learn-live-record) · [Clipping and headroom](Learn-live-digital) · [What a DAW is](Learn-live-words)

## Audio settings and the buffer

Before the first recording, tell your DAW which audio device to use. If it is set wrongly, you hear nothing, or you hear your laptop's own speakers, or the mic never records. It takes two minutes and you only do it once.

Choose your **audio interface** as both the **input** (where sound comes in) and the **output** (where the DAW plays out to your headphones and speakers). Then check the **sample rate** matches what you want for the song (48 kHz or 44.1 kHz), and pick a first **buffer size**. Start with 128 samples while you record and raise it to 512 or more when you mix; the lesson on buffers explains the trade.

Then test it. Play a sound and watch the meter. If the meter moves and you hear it, output is working. For input, arm a track, make a noise into the mic, and watch that track's meter. A moving meter means the sound is arriving.

- **Audio device**: the thing your DAW sends sound to and gets sound from: usually your audio interface. The laptop's own speakers and mic are also devices.
- **Input / output**: input is where sound enters the DAW (the mic); output is where it leaves (headphones, speakers).
- **Driver type**: the way the DAW talks to the device. On a Mac the default is fine; on Windows an ASIO driver from the interface's maker is usually best.
- **Meter**: the level display on a track or the master. Moving means signal is arriving.

| Control | Where to start | Why |
| --- | --- | --- |
| Audio device | your audio interface, for input and output | the laptop's own speakers and mic add delay and are poor quality |
| Sample rate | 48 kHz (or 44.1 kHz) | match what the song will use; keep it for the whole project |
| First buffer size | 128 samples | low enough to record without a noticeable delay |
| Buffer when mixing | 512 samples or more | gives the computer time for plug-ins |

**In Ableton Live**

1. Open the Audio tab of Live's Settings (called Preferences in Live 11): the Live menu on a Mac, the Options menu on Windows.
2. Set the Audio Device to your interface (the driver type first, if Live asks for one), then check the Sample Rate and Buffer Size.
3. Make a new audio track, set its input in the track's In/Out section, arm it, and watch the meter while you speak.

> **Listen:** Play a loud part of any song: the master meter should move, and the sound should come from your headphones or speakers, not the laptop. Then arm a track and say a word: that track's meter should jump with your voice.

**Common mistakes**

- Leaving the laptop's own microphone as the input. The track records, but it records the room, not your interface.
- Monitoring through both the DAW and the interface so you hear a short echo of yourself. Turn off one of them.
- Setting a different sample rate in the DAW and in the interface's own control panel. Match them.

**Try it:** Open your audio settings and choose your interface. Set the buffer to 128, play a song, then arm a track and speak into the mic. *You'll know it worked when: You hear the song from the right place and both meters move: the master while it plays, and the track's while you speak.*

<details>
<summary>Check yourself: You press play and see the master meter move, but you hear nothing. What is the likely cause?</summary>

- a) The sample rate is wrong
- b) The output device isn't your interface
- c) The buffer is too small

Answer: The output device isn't your interface. The DAW is playing, so the meter moves, but the sound is going to a different output. Choose your interface as the output.

</details>

<details>
<summary>Check yourself: What is a sensible first buffer size for recording?</summary>

- a) 64 to 128 samples
- b) 2048 samples
- c) 8192 samples

Answer: 64 to 128 samples. A small buffer keeps the delay low, so you hear yourself without a lag.

</details>

**Read next:** [Buffer size and latency](Learn-live-digital) · [Where the sound goes](Learn-live-words) · [setup](Setup)

## A starting template

Every song starts the same way. You make the tracks, set the click, add a reverb for the voice and a delay, name everything. If you do that fresh each time, it eats the first ten minutes of every session and it is where mistakes creep in. A **template** is a project you saved with all of that done, so each new song begins from it.

Put in only what you use every time. A set of **named tracks** (lead vocal, a harmony, guitar, bass, drums), the **click** switched on, a **reverb** and a **delay** on shared send tracks, and a **vocal track** set up with its input chosen and an EQ and a compressor ready. Keep the levels low and the effects off or gentle: the template is a starting point, not a sound.

Save it with a clear name such as 'Template' and open a copy for each new song, saving it under a new name straight away so the template stays clean. Update the template when you learn a better way of working.

- **Template**: a saved project with your usual setup, used as the start for each new song.
- **Send / return track**: a shared effect track (a reverb or delay), fed by a send knob on each track.
- **Click**: the metronome. It keeps your playing in time with the tempo.

| Control | Where to start | Why |
| --- | --- | --- |
| Tracks in the template | the ones you use on every song, named | no need to create and name them each time |
| Click | on, at a sensible default tempo (such as 100 BPM) | ready to record; change the tempo for each song |
| Reverb and delay sends | one of each, levels low | the whole song shares one space, and each track just sends some |
| Vocal track | input chosen, EQ and compressor loaded | the one you set up most; ready to record on |

**In Ableton Live**

1. Set up a new Set with your tracks, return tracks (reverb and delay), and click.
2. Use File → Save Live Set As... and save it as 'Template'. For each new song, open it and use Save Live Set As... straight away to give the song its own name.
3. In Live 11 and 12, use File → **Save Live Set As Template...** to add it to your Templates folder, or File → **Save Live Set As Default Set...** so every new Set opens with it.

> **Listen:** Open a new song from the template and press play. The click should sound, the vocal track should meter when you sing, and the reverb return should be ready but quiet.

**Common mistakes**

- Saving over the template while working on a song. Save as the song's name first.
- Filling the template with effects you don't need, so every song starts with a sound you didn't choose.
- Never updating the template. When you notice yourself fixing the same thing in every song, change the template.

**Try it:** Build a project with a lead vocal track, a guitar track, a reverb send and a delay send, with the click on. Save it as a template, then open a new song from it. *You'll know it worked when: The new song opens with every track named and the click ready, and you saved it under a different name before you recorded anything.*

<details>
<summary>Check yourself: What is a template for?</summary>

- a) To make your songs sound the same
- b) To avoid doing the same setup every time
- c) To fix a mix automatically

Answer: To avoid doing the same setup every time. It holds the setup you repeat on every song, so you start recording sooner. The sound is still yours.

</details>

<details>
<summary>Check yourself: After opening your template for a new song, what do you do first?</summary>

- a) Record straight away
- b) Save it under the song's name
- c) Delete the unused tracks

Answer: Save it under the song's name. Saving under the new name keeps the template clean for the next song.

</details>

**Read next:** [Naming and colouring tracks](Learn-live-words) · [Project folders, saving, backups and versions](Learn-live-digital)

## Naming and colouring tracks

A DAW names new tracks 'Audio 1', 'Audio 2', 'Audio 3'. By the tenth track, nobody knows which is the lead vocal and which is a harmony. Give every track a **clear name** the moment you make it: 'Lead Vocal', 'Harmony 1', 'Acoustic Guitar', 'Bass', 'Kick'. You will move faster, and you will stop turning down the wrong track.

Then give related tracks the **same colour**. Drums are all one colour, vocals another, guitars a third, bass its own. On a screen with thirty tracks you can find the vocals at a glance, and a track that is the wrong colour for its group stands out.

HypnoMix has a command that helps with the naming. `hypnomix name SET.als` is a dry run on a Live set: it proposes a name for every track that still has a default-style name ("Audio 2", "4-MIDI", "7-Group") by what it sounds like, using clues in the existing names, clip file names, devices and presets, and the audio itself. It also names groups after what their tracks mostly are, and in a vocal group the part that sings most is 'Lead Vocal' and the others are 'Harmony 1' upward from low to high. A low-confidence guess is called 'Instrument' and listed for you to name. It changes nothing until you add `--apply`, which renames the tracks in the open Live set, and `--undo` puts the previous names back. It leaves names you chose yourself alone unless you add `--all`. HypnoMix proposes; you decide.

- **Track name**: the label on a track. A clear one saves time and prevents mistakes.
- **Track colour**: a colour you give a track, so related tracks are easy to find at a glance.
- **Group**: several tracks combined so you can control them together, such as all the drums. Colour a group the same as its tracks.

| Control | Where to start | Why |
| --- | --- | --- |
| Names | short, specific, one idea per track: 'Lead Vocal', 'Harmony 1', 'Bass' | readable on a narrow track and in the mixer |
| Colour by family | drums one colour, vocals another, guitars another, bass another | finds the family at a glance |
| When to name | as soon as you create the track | naming later never happens |

**In Ableton Live**

1. Click the track's name, then press Cmd+R (Ctrl+R on Windows), or right-click the name and choose Rename. Type the name and press Return.
2. Right-click the track name to open the menu and pick a colour from it.

> **Listen:** Open the mixer with the song playing and look at the whole thing. You should be able to point to every vocal, every drum and every guitar without reading a single name.

**Common mistakes**

- Leaving 'Audio 12' because you'll rename it later. Do it when you create the track.
- Using a different colour for every track, which makes the colours meaningless. Colour by family.
- Long names that get cut off in the mixer. Keep them short: 'Gtr Rhythm', not 'Rhythm guitar played on the green amp'.

**Try it:** Open a song and name every track. Give all the drum tracks one colour, the vocals another, and the guitars a third. *You'll know it worked when: You can find the lead vocal in under two seconds, and no track in the song is still called Audio 1, 2 or 3.*

<details>
<summary>Check yourself: Why colour related tracks the same?</summary>

- a) It makes the song sound better
- b) You find a family of tracks at a glance
- c) The DAW needs it to mix

Answer: You find a family of tracks at a glance. Colour doesn't change the sound. It makes a big project readable at a glance.

</details>

<details>
<summary>Check yourself: What does `hypnomix name SET.als` do without --apply?</summary>

- a) Renames the tracks in the open Live set
- b) Shows proposed names as a dry run, changing nothing
- c) Deletes tracks with default names

Answer: Shows proposed names as a dry run, changing nothing. Without --apply it is a dry run: it proposes names and prints a report. Only --apply renames, and --undo puts the old names back.

</details>

**Read next:** `hypnomix name` · [A starting template](Learn-live-words)

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#learn-live-words](https://hypnomix.bradfieldenterprises.org/wiki/#learn-live-words)
