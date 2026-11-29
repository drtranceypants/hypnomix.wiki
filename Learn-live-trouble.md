# When something goes wrong

*teacher mode · Ableton Live · 8 lessons*

No sound, echoes, clicks, hum, feedback, distortion and missing files. 8 lessons, in Ableton Live. In the app, the **Teacher** tab teaches the same lessons, with audio examples and quizzes.

## No sound

You press play and hear nothing. It feels like the whole system is broken, but it is almost always one small thing. Sound travels a chain: the track, the track's plug-ins, the master, the DAW's output setting, the interface, the cable, the speakers or headphones. The sound is stopped at one link.

Find it by **elimination**: start at one end of the chain, check one link, and change one thing at a time. If you change five things at once and the sound returns, you never learn which one it was, and it will happen again.

Work from the ends toward the middle. Is the speaker plugged in and turned up? Is the DAW sending to the right device? Is the meter on the master moving? If the meter moves, the problem is after the DAW. If it stays still, it is before.

HypnoMix has a command for its own setup: `hypnomix doctor` checks Python packages, ffmpeg, the Live remote script, the Live connection, BlackHole, plug-in parameter access, your profile and the optional extras, and changes nothing. It checks HypnoMix's tools, not your interface's volume knob, so use it when a HypnoMix feature is silent, not when the whole DAW is.

- **Audio engine**: the part of the DAW that talks to your interface. Switching it off and on again restarts it.
- **Output device**: the interface (or the computer's own speakers) that the DAW sends its sound to.
- **Meter**: a moving bar that shows the level of a signal. If it moves, there is sound at that point.

| Control | Where to start | Why |
| --- | --- | --- |
| 1\. Is the meter moving? | The master meter while you play | Moving: sound reaches the master and the problem is after the DAW (steps 5 to 8). Still: the problem is inside the project (steps 2 to 4). |
| 2\. Mute, solo, bypass | Every track: a lit mute button, a solo on another track, a switched-off plug-in | A muted track is silent. If any track is soloed, all others are silent. A bypassed instrument can make no sound. |
| 3\. Track level and routing | The track's fader, its output, and any plug-in that turns the level down | A fader at the bottom, or a track sent to an output that doesn't exist, makes silence. |
| 4\. Master fader | The master track's fader and its meter | If the tracks' meters move but the master's doesn't, look at the master's fader, mute and plug-ins. |
| 5\. Output device | The DAW's audio settings: which device and which outputs it uses | A different interface, or the computer's speakers chosen by mistake, sends the sound somewhere you can't hear. |
| 6\. Interface | Its volume and monitor knobs, its headphone knob, any switch between speakers and headphones, and its power | Knobs turned down or a power cable pulled out are common. Many interfaces have a separate headphone level. |
| 7\. Cables and speakers | Each cable end, the speaker's power switch and volume, the headphone socket | Plug the headphones straight into the interface. If sound appears, the cable or speakers were the fault. |
| 8\. Sample rate and restart | The sample rate in the DAW against the one the interface uses; then restart the audio engine | A mismatch can give silence or errors. Setting both the same, then toggling the audio engine, clears many odd cases. |

**In Ableton Live**

1. Open Live's preferences (Live 12: **Live → Settings** on Mac or **Options → Settings** on Windows; Live 11: **Preferences** in the same menus), then the **Audio** tab: check **Audio Output Device** and **Output Config**; the same page shows the sample rate.
2. Check each track's **Solo** and **Track Activator** buttons: a soloed track silences the others, and a deactivated track is silent.
3. On a track's mixer strip, check **Audio To**: it must point to **Main** (called **Master** in Live 11) or the output you expect.

> **Listen:** When the sound returns, say aloud what you changed. The step that brings it back tells you which link was broken, and next time you check that link first.

**Common mistakes**

- Changing many settings at once: the sound returns and you don't know why. Change one thing, test, and write down what fixed it.
- Looking inside the project for a problem that is the interface's volume knob. Check the master meter first: it splits the chain in two.
- Forgetting a solo on another track. A lit solo silences every other track.

**Try it:** Play a song and, one at a time, mute the master, turn the interface's volume down, then solo a single track. Each time, find the cause using the checks above, then undo it. *You'll know it worked when: For each fault you found the cause in under a minute, and you could say which side of the master meter it was on.*

<details>
<summary>Check yourself: The master meter moves while the song plays, but you hear nothing. Where is the fault?</summary>

- a) Inside a track's plug-ins
- b) In the song's tempo
- c) After the DAW: the output device, interface, cable or speakers

Answer: After the DAW: the output device, interface, cable or speakers. A moving master meter means sound is leaving the DAW. The break is further along the chain.

</details>

<details>
<summary>Check yourself: You change five settings and the sound returns. Why is this a poor way to troubleshoot?</summary>

- a) It takes too long
- b) You don't learn which change fixed it
- c) The DAW cannot save the changes

Answer: You don't learn which change fixed it. Change one thing at a time. Otherwise you can't repeat the fix, and you may leave unneeded changes behind.

</details>

**Read next:** [Buffer size and latency](Learn-live-digital) · `hypnomix doctor`

## An echo or delay while recording

You sing or play and hear yourself a moment later, like an echo in your headphones. Nothing is wrong with the recording itself: what you hear is a late copy of your own sound.

There are four usual causes. **Double monitoring**: you hear yourself twice, once directly from the interface and once after the computer, which is late. A **buffer that is too big** makes the computer's copy later. A **plug-in with latency** (reverb, pitch correction and some limiters) on a track you monitor through adds more. And **bleed**: the sound from speakers reaches the microphone, so the mic records the playback a little late.

Find the cause by elimination. Mute the interface's direct monitor and see if the echo goes. Then turn the DAW's monitoring off. Take plug-ins off the track one at a time. Test the mic with the speakers off and headphones on.

- **Double monitoring**: hearing the same sound twice: once straight from the interface and once from the DAW, which arrives a little later.
- **Bleed**: sound from one source reaching a microphone meant for another, such as speakers or headphones leaking into a vocal mic.
- **Input monitoring**: the DAW playing the input signal back to you through its outputs while you record.

| Control | Where to start | Why |
| --- | --- | --- |
| Direct monitoring | On at the interface, with the DAW's input monitoring off | You hear yourself with almost no delay. The DAW's own copy is no longer in your ears. |
| Buffer size | 128 to 256 samples while recording, higher when mixing | A smaller buffer means less delay; a buffer that is too small causes clicks (see "Clicks, pops and dropouts"). |
| Plug-ins on the monitored track | None while recording | Add reverb and pitch correction after the take. A plug-in with latency adds to the delay you hear. |
| Mic and speakers | Headphones on, speakers off or turned down | Closed-back headphones stop playback from reaching the mic. |

**In Ableton Live**

1. On the track's mixer strip, the **Monitor** buttons are **In**, **Auto** and **Off**. With direct monitoring on at the interface, choose **Off** to avoid hearing yourself twice.
2. In Live's preferences (Settings in Live 12, Preferences in Live 11) open the **Audio** tab, choose a smaller **Buffer Size** and watch the **Overall Latency** figure.

> **Listen:** Record a short clap. If the clap you hear in your headphones sounds like two claps, you have double monitoring or a plug-in with delay on the track.

**Common mistakes**

- Leaving both the interface's direct monitor and the DAW's input monitoring on: you hear every note twice. Turn one off.
- Reducing the buffer without checking for clicks. Go down one step at a time.
- Recording with reverb on the monitored track. Add it after recording, or use a send that you don't record.

**Try it:** Record a clap with the interface's direct monitoring on, then with it off and the DAW monitoring on. Listen for the delay in each case. *You'll know it worked when: You can hear the late copy when the DAW's monitoring is on and know which switch removes it.*

<details>
<summary>Check yourself: You hear yourself twice with a slight delay. What is the likeliest cause?</summary>

- a) The mic is faulty
- b) Monitoring through both the interface and the DAW
- c) The sample rate is too low

Answer: Monitoring through both the interface and the DAW. One copy comes straight from the interface, the other after the computer, so it is late.

</details>

<details>
<summary>Check yourself: Which setting makes the computer's copy of your sound later?</summary>

- a) A bigger buffer
- b) A shorter cable
- c) A lower sample rate

Answer: A bigger buffer. The buffer is the time the computer waits to collect audio. The bigger it is, the longer the delay.

</details>

**Read next:** [Monitoring and latency](Learn-live-record) · [Buffer size and latency](Learn-live-digital)

## Clicks, pops and dropouts

A click is a very short, sharp sound that is not in the music. It comes in two kinds, and the fix is different for each, so the first job is to tell them apart.

**In the recording**: the computer couldn't keep up, so some audio was lost as it was recorded (a dropout). Usual causes are a buffer that is too small, a heavy project (see "The computer can't keep up"), a weak USB port or hub, a laptop on battery power, wireless interference, or other apps running. These clicks are baked into the file: play the take again and they are in the same places.

**In the edit**: you cut or joined clips and the waveform jumps from one value to another at the cut. The ear hears the jump as a tick. These come and go as you move edits. A short fade at each cut removes them.

To tell them apart: play the audio file on its own. If the click is in the raw file, it came from the recording. If it appears only at an edit, it is a missing fade.

Two HypnoMix commands help you find them. `hypnomix clicks` finds clicks and crackle in renders and processed files: it looks for samples where the waveform jumps far more than the sound around it, then prints the count and the worst times. `hypnomix smooth` reads a saved Live set and reports clicks at clip edges with no fade, level jumps at cuts and short spikes; it changes nothing unless you ask it to write a new set, and never touches the original.

- **Dropout**: a gap or glitch where the computer failed to deliver audio in time.
- **Fade (edit fade)**: a very short change in level at the start or end of a clip, so the wave starts and ends at zero.
- **USB power**: power drawn through the USB cable. An overloaded hub or port can make an interface unreliable.

| Control | Where to start | Why |
| --- | --- | --- |
| Click is in the raw file | A recording problem: raise the buffer, close other apps, plug the interface directly into the computer, use mains power | The computer couldn't keep up. You must re-record the part, or repair it. |
| Click only at a cut | An edit problem: put a short fade at each cut | The wave jumps at the join. A fade of a few milliseconds, which you can't hear as a fade, removes the tick. |
| Buffer size | 256 to 512 samples while recording on a busy project; 512 or higher when mixing | A bigger buffer gives the computer more time and fewer dropouts, at the cost of delay. |
| USB port | Another port, and no hub | A weak or shared port can starve the interface. A direct, powered connection is the most stable. |
| Background apps and wireless | Close browsers and syncing apps; turn off Wi-Fi and Bluetooth for a session if clicks continue | These steal processing time and can add interference. |

**In Ableton Live**

1. In Live's preferences (Settings in Live 12, Preferences in Live 11) open the **Audio** tab, raise **Buffer Size** one step and record again.
2. For edits, in the Arrangement View drag the small fade handle at the top corner of a clip, or use a short fade at each join.

> **Listen:** Loop the click with headphones on and play it from a few seconds before. Then look at the waveform at that point: a jump or a gap points to the cause.

**Common mistakes**

- Treating an edit click as a hardware problem. If the click is only at a cut, add a fade; changing the buffer won't help.
- Raising the buffer and then forgetting to lower it again. Large buffers add delay while you record.
- Trusting a laptop on battery. Plug it in: power-saving modes slow the processor.

**Try it:** Cut a clip in two, nudge one half so the waveform jumps at the join, and play it. Add a short fade at the join and play it again. *You'll know it worked when: The tick is clear before the fade and gone after it, and you can find the join on the waveform.*

<details>
<summary>Check yourself: A click appears only where two clips meet. What fixes it?</summary>

- a) A bigger buffer
- b) A different USB port
- c) A short fade at the join

Answer: A short fade at the join. The wave jumps at the join. A short fade makes the start and end of the clips meet smoothly.

</details>

<details>
<summary>Check yourself: A click is in the raw audio file of a take. What does that tell you?</summary>

- a) It was added at the edit
- b) The computer lost audio while recording
- c) The speakers are damaged

Answer: The computer lost audio while recording. The click was recorded into the file, so it came from the recording chain, not from your edit.

</details>

**Read next:** [Cuts, fades and crossfades: why cuts click](Learn-live-editing) · [Buffer size and latency](Learn-live-digital) · `hypnomix clicks` · `hypnomix smooth`

## Hum and buzz

Hum is a steady low drone, and buzz is the same with a harsher edge. Both come from the mains electricity: its frequency is 50 Hz in many countries and 60 Hz in others, and the sound also has **harmonics** at 100 and 150 Hz (or 120 and 180 Hz), which give the buzz.

The usual causes are a **ground loop** (two pieces of equipment connected to earth in two places, which makes a small current loop), unbalanced or long cables, light dimmers and other electrical gear nearby, and single-coil guitar pickups placed near a computer screen.

Fix it at the source. Hum that is in the recording stays in the recording, and removing it later always costs some of the sound. Find it by elimination: unplug things one at a time until it goes.

If a recording already has hum and you can't record it again, two HypnoMix commands are there to rescue it. `hypnomix cleanup` is for a rough demo or a noisy recording: it deals with DC, rumble, mains hum, steady background noise and the silence at the start and end, and is conservative by default. `hypnomix dehiss` is a spectral de-noiser plus a gentle gate for one track. Both write new files; your original is not changed. Listen to the result before you use it.

- **Hum**: a steady low tone at the mains frequency, 50 or 60 Hz, with harmonics above it.
- **Ground loop**: a loop of earth connections between devices that lets mains current into the signal.
- **Ground lift**: a switch on a DI box that disconnects the earth wire between two devices to break a ground loop.
- **Notch filter**: an EQ that cuts one narrow frequency, used to remove a single hum tone.

| Control | Where to start | Why |
| --- | --- | --- |
| Plug everything into the same power strip | Computer, interface, amp and monitors on one strip | Equipment on the same strip shares one earth, so there is no loop. |
| Balanced cables | Use balanced cables (XLR or TRS) for long runs | A balanced cable cancels noise picked up along the way. An unbalanced cable doesn't. |
| A DI box with a ground lift | For a guitar or bass going into the interface | The ground lift breaks the loop, and the DI box gives a balanced signal. |
| Distance from screens and lights | Move a guitar and its pickups away from the screen; turn off dimmers | Single-coil pickups pick up the screen's electric field. A dimmer makes buzz. |
| Unplug to find it | Unplug devices one at a time while you listen | When the hum stops, the last device you unplugged is the cause or part of it. |
| De-hum last | A narrow notch at the hum frequency and its harmonics, or a tool | This removes the hum but also a little of the music near those frequencies. |

**In Ableton Live**

1. If you must treat it in the mix: **EQ Eight**, narrow bands (a high **Q**) cut at 50 or 60 Hz and the multiples above it.
2. Fix it at the source first, before you reach for the EQ.

> **Listen:** Hum is easiest to hear in the gaps between notes with the monitors turned up a little. Turn the volume down before you test: a loud hum can surprise you.

**Common mistakes**

- Cutting the hum with an EQ and leaving the cause. The hum comes back on every recording. Find and fix the source.
- Using a wide EQ cut. A wide cut takes the body out of the sound; keep the notch narrow.
- Ignoring the guitar's position. Turning slightly away from the screen can remove hum without any equipment.

**Try it:** Record ten seconds of silence with the input gain up. Then unplug one thing at a time, or move the guitar away from the screen, and record again. *You'll know it worked when: You find at least one change that lowers the hum, and you can say which cable or device caused it.*

<details>
<summary>Check yourself: At which frequency does mains hum sit in a country with 60 Hz power?</summary>

- a) 6 kHz
- b) 60 Hz, with harmonics at 120 and 180 Hz
- c) 600 Hz only

Answer: 60 Hz, with harmonics at 120 and 180 Hz. Hum follows the mains frequency and has harmonics at its multiples.

</details>

<details>
<summary>Check yourself: What is the best first fix for a hum that appears when you plug in an instrument?</summary>

- a) A notch filter in the mix
- b) Fix the source: a ground lift, a balanced cable or moving away from the screen
- c) Raise the track volume

Answer: Fix the source: a ground lift, a balanced cable or moving away from the screen. Hum in the recording stays there and removing it costs sound. Stop it at the source first.

</details>

**Read next:** `hypnomix cleanup` · `hypnomix dehiss`

## Feedback

Feedback is the loud howl or squeal that rises when a microphone hears the speaker it is feeding. The sound goes in the mic, comes out of the speaker, goes into the mic again, and each trip is louder than the last until one frequency rings out.

In a home studio, the classic cause is a microphone that is **live and monitored through speakers**: you arm a track, the DAW plays the input through the monitors, and the mic is in the same room. Turn the volume up and it howls.

Stop it by breaking the loop. Turn the speakers down or turn them off and use headphones. Turn the monitoring off. Move the mic away from the speakers. Every one of these cuts the loop's gain, and the howl stops when the loop's gain is below one.

- **Feedback loop**: a signal that goes from a mic to a speaker and back to the mic, getting louder each time.
- **Dead side**: the side of a microphone that picks up least sound. A cardioid mic's dead side is its back.
- **Ringing**: a single frequency that sticks out and begins to howl.

| Control | Where to start | Why |
| --- | --- | --- |
| Headphones instead of speakers | Use closed-back headphones when a live mic is in the room | No speaker, no loop. |
| Monitoring | Off for armed tracks, or use direct monitoring at the interface | The DAW playing the input back through speakers is the usual cause. |
| Mic position | Away from the speakers, with the mic's dead side pointing at them | The speakers are where the mic hears least. |
| Gain | Keep the mic gain as low as the sound allows | The howl starts when the loop's gain reaches one. Lower gain keeps you safe. |
| Cut the ringing frequency | A narrow EQ cut where it rings (live sound) | A last resort in a live setting. In a studio, use headphones. |

**In Ableton Live**

1. On the track, set **Monitor** to **Off** while a live mic is on and speakers are playing.
2. Lower the **Main** volume (called **Master** in Live 11) before you arm a mic.

> **Listen:** Before you arm a mic, turn the monitors down. Listen for a faint ring on a single note as you raise them: that is the early warning.

**Common mistakes**

- Reaching for the volume knob and then back up again. Fix the loop: headphones, monitoring off or the mic moved.
- Pointing the mic's front at the speakers. A cardioid mic should point its back at them.
- Setting the gain too high and trying to cut the howl with an EQ. Lower the gain first.

**Try it:** Take your headphones off and turn the speaker volume right down. With the mic armed and one hand on the volume control, raise it a tiny bit at a time. The moment you hear a faint ring, turn it down straight away. Never let it howl: it can hurt your ears and damage speakers. Then turn the mic around, or switch to headphones with the speakers off and the volume low, and repeat. *You'll know it worked when: You hear the ring begin, and you can stop it by changing the mic's position or the monitoring, not by luck.*

<details>
<summary>Check yourself: What is the classic cause of feedback in a home studio?</summary>

- a) A low sample rate
- b) A long cable
- c) A live microphone being played through speakers in the same room

Answer: A live microphone being played through speakers in the same room. The mic hears the speaker, which plays what the mic hears, and the loop grows.

</details>

<details>
<summary>Check yourself: Which change stops feedback most reliably?</summary>

- a) Turning the mic's gain up
- b) Using headphones instead of speakers
- c) Raising the buffer

Answer: Using headphones instead of speakers. With no speaker in the room, the mic has nothing to hear, so the loop is broken.

</details>

**Read next:** [Monitoring and latency](Learn-live-record)

## Distortion

Distortion is a harsh, crunchy or fuzzy change to the sound that you didn't want. The usual cause is **clipping**: a signal reaches the highest level a stage can handle, and its peaks are cut flat.

Clipping can happen in several places, and it matters which. At the **preamp or converter** (the interface turning sound into numbers), clipping is permanent: the take is damaged, and you must record it again at a lower level. **Inside the DAW**, the levels are stored in a floating-point format in many DAWs, so a track above 0 dB doesn't clip there. It clips later: at a plug-in that can't take that level, at the master output, or when you export.

A third cause is the file itself: a **lossy** file (MP3, AAC) can sound harsh if the original was loud, and some plug-ins are meant to add drive.

Find it by elimination. Look at the meters from the source to the end. The first place that hits the top, or the first place the sound goes harsh, is where to look.

`hypnomix distortion` looks for audible distortion in a Live set, in audio files, or both: clipped (flat-topped) recordings, clicks, signs of clipping or saturation in loud passages, inter-sample overs, and effects set to drive hard (Saturator, Overdrive, a limiter doing heavy work, extreme EQ boosts, limiters stacked in series). It writes nothing unless you ask; with `--apply` it writes a new set containing only plain parameter changes, and it reports clipped takes for you to re-record.

- **Clipping**: a signal that is too big for a stage, so its peaks are cut flat.
- **Gain staging**: setting the level at every step so that none of them clips and the signal stays well above the noise.
- **Floating point**: a way of storing audio that has so much room that a track can go above 0 dB inside the DAW without clipping there.
- **Overdrive**: a plug-in or circuit that adds distortion on purpose.

| Control | Where to start | Why |
| --- | --- | --- |
| Input gain at the interface | Peaks around -12 to -6 dBFS while you play your loudest | Leaves room for a louder moment. A converter that clips ruins the take for good. |
| Each track's meter | Peaks below 0 dB; look at the peak, not only the average | A track that goes red before its plug-ins may overload them. |
| Master fader and master meter | Peaks below 0 dB, with a few dB to spare before the limiter | A master that peaks above 0 dB clips when it is exported or sent to the interface. |
| Plug-ins that add drive | Check amp, saturation, overdrive and clipper plug-ins; bypass them one by one | Drive makes distortion by design. If it is unwanted, turn it down or off. |
| The file you are listening to | Compare with the original WAV, not an MP3 or streaming copy | A lossy file adds its own harshness. Listen to the lossless original first. |

**In Ableton Live**

1. Watch each track's meter and the **Main** meter (**Master** in Live 11): a red peak indicator shows an over.
2. Turn plug-ins off one at a time with the **Device Activator** (the power button on each device) while the loud part plays.

> **Listen:** Play the loudest part and switch plug-ins off one at a time. When the harshness goes, the last one you switched off is the cause.

**Common mistakes**

- Fixing a clipped take with a plug-in. Clipping at the converter is permanent: lower the gain and record again.
- Believing that a track in the red is always clipping inside a floating-point DAW. It may be fine there and still overload a plug-in or the master.
- Checking only the master. The fault may be on a single track long before it.

**Try it:** Turn your monitor or headphone volume down first. Then take a loud track and turn up the input gain at the start of its chain until its meter goes red, bringing the volume up only as far as is comfortable. Play it, then lower the gain and play it again. *You'll know it worked when: You hear the harshness when the meter is red and its disappearance when you lower the level, and you can say where in the chain you changed the level.*

<details>
<summary>Check yourself: A take clipped at the interface's converter. What fixes it?</summary>

- a) A plug-in on the track
- b) Lowering the input gain and recording it again
- c) Raising the master fader

Answer: Lowering the input gain and recording it again. Once the peaks are cut flat in the file, the lost information can't be restored. Record again at a lower level.

</details>

<details>
<summary>Check yourself: In a floating-point DAW, a track peaks above 0 dB. Where can it first cause clipping?</summary>

- a) Nowhere, it is always safe
- b) At a plug-in, the master output or the export
- c) At the sample rate

Answer: At a plug-in, the master output or the export. Inside the DAW the number can go above 0 dB, but the next stage that has a limit, such as a plug-in or the output, will clip it.

</details>

**Read next:** `hypnomix distortion`

## The computer can't keep up

As a project grows, the computer has more to calculate. When it can't keep up, you hear **crackles**, **dropouts** or stopped playback, and the DAW's **CPU meter** shows a high or full bar.

Treat it like a budget. Every plug-in uses some of the computer's time, and reverbs, large synths and lots of processing use the most. To fix it, spend less (fewer plug-ins, shared effects), give the computer more time (a bigger buffer), or turn finished work into audio (freeze or bounce).

Each fix costs something. A bigger buffer adds delay, so raise it for mixing and lower it for recording. A frozen track can't be edited until you unfreeze it.

- **CPU meter**: the DAW's display of how much of the computer's processing time is in use.
- **Freeze**: turning a track and its plug-ins into audio to save processing, with a way to undo it.
- **Bounce**: rendering a track or section to a new audio file.
- **Send**: a way to route part of many tracks to one shared effect, such as one reverb.

| Control | Where to start | Why |
| --- | --- | --- |
| Buffer size | 256 to 512 samples to record; 512 to 2048 when mixing | A bigger buffer gives the computer more time to finish each block. |
| Reverb and delay | On sends shared by many tracks, not a copy on each track | One reverb used by ten tracks costs the processing of one. |
| Freeze or bounce heavy tracks | Large synths, amp simulators and long plug-in chains once you're happy with them | Playing audio is cheap; running the same plug-ins every time isn't. |
| Number of plug-ins | Remove what you can't hear making a difference | Each plug-in you don't need still uses the processor. |
| Other apps and power | Close the browser, sync apps and others; use mains power and a high-performance setting | Other programs compete for the same processor. |
| Project sample rate | Keep it at 44.1 or 48 kHz unless you have a reason | Doubling the rate roughly doubles the work for most plug-ins. |
| Disk speed | Work from an internal SSD, not a slow external drive | Many tracks of audio need a disk that can read them all at once. |

**In Ableton Live**

1. The **CPU meter** is at the top right of the window; the **Overall Latency** is on the **Audio** tab of Live's preferences (Settings in Live 12, Preferences in Live 11).
2. Right-click a track's title (or open the **Edit** menu) → **Freeze Track**; the same place offers **Unfreeze Track**, and **Flatten** makes the frozen audio permanent.

> **Listen:** Play from the busiest part, with the CPU meter in view. The dropouts happen when the meter goes full; a small drop in the meter after a change shows the change is working.

**Common mistakes**

- Lowering the buffer to mix. Use a bigger buffer for mixing, a smaller one for recording.
- Putting a reverb on every track. Use a send.
- Freezing a track and then trying to change a plug-in inside it. Unfreeze first, make the change, then freeze again.

**Try it:** Find the heaviest track in a project and check the CPU meter while it plays. Freeze or bounce it, and check the meter again. *You'll know it worked when: The CPU meter drops after the change and the track still sounds the same.*

<details>
<summary>Check yourself: Which change saves the most processing when ten tracks all need a reverb?</summary>

- a) A reverb on each track
- b) One reverb on a send shared by all
- c) A smaller buffer

Answer: One reverb on a send shared by all. A send uses one reverb for all ten tracks. Ten reverbs cost about ten times as much.

</details>

<details>
<summary>Check yourself: What does raising the buffer do?</summary>

- a) Gives the computer more time per block, at the cost of delay
- b) Reduces the file size
- c) Changes the sample rate

Answer: Gives the computer more time per block, at the cost of delay. A larger buffer means fewer dropouts and more delay, which doesn't matter when mixing.

</details>

**Read next:** [Buffer size and latency](Learn-live-digital)

## A project that won't open, or has missing files

A project that won't open, or opens with silent tracks and warnings, is frightening, but the audio is almost always still on the disk. A project file is a small list that points to audio files, plug-ins and settings. When something it points to has moved, been renamed or is not installed, the project shows a **missing file** or an **offline plug-in**.

Before anything else, **don't panic and don't overwrite**. Copy the whole project folder to a safe place. Then work on the copy. If you save over the project while files are missing, you can lose track of where they were.

Find the files by elimination: where did the project last find them? Look in the project's own folder, in any folder you moved, and on drives that may be unplugged. Then point the DAW to the right place with its locate or search tool. Plug-ins that are missing show as offline: install or replace them, or remove them.

Two HypnoMix commands check sets without opening them in Live. `hypnomix refs` checks that every audio file a Live set uses can be found, the way Live looks (the saved path first, then the path relative to the set's folder), and lists the missing ones per track. `hypnomix check` is a structural check of a set that a tool wrote, before anyone opens it in Live: file format, duplicate ids, automation, clips, and that audio files are found. It can't prove Live will open the set; only Live can.

- **Missing file**: an audio file that the project points to but the DAW can't find.
- **Offline plug-in**: a plug-in the project uses that isn't installed or can't load.
- **Autosave**: a backup copy that the DAW writes at intervals while you work.
- **Locate**: telling the DAW where a missing file now is.

| Control | Where to start | Why |
| --- | --- | --- |
| 1\. Copy the project | The entire project folder, to a safe place | Everything you do next is on the copy. The original stays as it was. |
| 2\. Plug in the drives | Any external drive the project used | A drive that is unplugged makes its files look missing. |
| 3\. Keep the folder together | Don't rename or move the audio folders inside the project | The project looks for files by their path. A renamed folder breaks the path. |
| 4\. Use the DAW's locate tool | Point the DAW to one found file or its folder; it often finds the rest | One correct folder can fix many files at once. |
| 5\. Offline plug-ins | Install the plug-in again, or replace it with a similar one | The settings may not carry over to a different plug-in. |
| 6\. Look for backups | The project's backup or autosave folder | An older copy of the project file may open when the latest one won't. |

**In Ableton Live**

1. If Live reports missing files when you open a set, use the search or manual options it offers to find them.
2. File → **Manage Files** shows the files the set or project uses, and lets you collect and save them into the project.
3. Live keeps older copies of the set in the project's **Backup** folder.

> **Listen:** When you reopen the project, play each track from the start. A track that is silent or shows an offline plug-in still needs attention.

**Common mistakes**

- Saving over the project while files are missing. Copy first, then work on the copy.
- Moving or renaming audio files outside the DAW. Use the DAW's own tools to collect and save files.
- Deleting an offline plug-in's track. Note the plug-in name first so you can find or replace it.

**Try it:** Copy a small project, rename one audio folder inside the copy, and open it. Find the missing files with the DAW's locate tool, and rename the folder back. *You'll know it worked when: The project plays again with every track present, and your original project was never touched.*

<details>
<summary>Check yourself: A project opens with warnings about missing files. What do you do first?</summary>

- a) Copy the whole project folder and work on the copy
- b) Save it so the warnings go away
- c) Delete the tracks that are silent

Answer: Copy the whole project folder and work on the copy. Saving or deleting can lose the information about where files were. A copy keeps the original safe.

</details>

<details>
<summary>Check yourself: What does an offline plug-in mean?</summary>

- a) The plug-in is switched off on purpose
- b) The project uses a plug-in that is not installed or can't load
- c) The plug-in needs the internet

Answer: The project uses a plug-in that is not installed or can't load. The project knows the plug-in's name but can't load it, so the track plays without its effect.

</details>

**Read next:** `hypnomix refs` · `hypnomix check`

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#learn-live-trouble](https://hypnomix.bradfieldenterprises.org/wiki/#learn-live-trouble)
