# Your room and your gear

*teacher mode · REAPER · 11 lessons*

The interface, microphones, cables, headphones, speakers and the room. 11 lessons, in REAPER. In the app, the **Teacher** tab teaches the same lessons, with audio examples and quizzes.

## The audio interface

An **audio interface** is the box that connects your microphones and instruments to the computer, and the computer to your headphones and speakers. Inside are the parts that matter: **preamps** that lift quiet signals, **converters** that turn sound into numbers (and back into sound), and amplifiers for the headphones. The computer's own sound socket has none of these done well, which is why a basic interface is the first thing worth buying.

Look at the sockets. **Inputs** take microphones (XLR), instruments (the Hi-Z jack, explained in the cables and levels lesson) or line-level gear. Many have a **combo** socket that takes either an XLR or a jack. **Outputs** go to your speakers (the monitor outputs) and a headphone socket with its own volume knob. It connects by USB or Thunderbolt: USB is plenty for a few channels; Thunderbolt is for larger boxes with many inputs.

When you sing or play, you hear yourself late if the sound has to go into the computer and back out. **Direct monitoring** fixes this: the interface sends your input to the headphones straight away, before the computer, with no delay. Use it when recording, and turn the DAW's own input monitoring off so you don't hear yourself twice.

For a first one, look for: as many inputs as the sources you will record at the same time (often just two), phantom power for condenser microphones, a Hi-Z input, a direct-monitoring control, a headphone output that is loud enough, and a maker that still updates its drivers for your computer. A **driver** is the small program that lets the computer talk to the box. On a Mac most boxes need none; on Windows you usually install the maker's driver. More expensive boxes mainly add more inputs, quieter preamps and lower delay, not a different kind of sound.

- **Audio interface**: the box that turns microphone and instrument signals into numbers for the computer, and the computer's audio back into sound for your headphones and speakers.
- **Converter**: the circuit that turns sound into numbers (analogue to digital) or numbers into sound (digital to analogue).
- **Monitor output**: the output that feeds your speakers. Its knob sets how loud the speakers play.
- **Direct monitoring**: hearing the input straight from the interface, before the computer, so there is no delay.
- **Combo socket**: an input that accepts both an XLR plug and a quarter-inch jack.
- **Driver**: the program that lets the computer talk to the interface.
- **Aggregate device**: a Mac feature that joins several audio devices into one, for example an interface plus the computer's own output. Skip it until you need two devices at once.

| Control | Where to start | Why |
| --- | --- | --- |
| Inputs to look for | 2 for a solo recordist; 4 to 8 if you track a band or a drum kit | you can only record at once as many things as you have inputs |
| Connection | USB for most home studios; Thunderbolt only for many channels | USB is simpler and cheaper, and enough for a small number of channels |
| Phantom power | a switch for +48 V (see the pickup patterns lesson) | most condenser microphones need it |
| Headphone output | its own volume knob; start with it low | headphones can be much louder than speakers |

**In REAPER**

1. Open **Options → Preferences → Audio → Device**. Choose your audio system (on a Mac, Core Audio; on Windows, ASIO if your interface offers it), then your interface.
2. Choose it for both input and output, click Apply, then OK.
3. Add a track (Ctrl+T / Cmd+T), arm it with its record button, and right-click the record button to choose which interface input it records from. Speak or play: its meter should move.

> **Listen:** Play a song through the interface's headphone output, then through the computer's own headphone socket. The interface is usually cleaner, louder without distortion, and has a steadier bottom end.

**Common mistakes**

- Hearing yourself twice, once late from the DAW and once direct from the interface: turn the DAW's input monitoring off, or the interface's direct monitoring off, and use one.
- Buying many more inputs than you will use: two good inputs beat eight you never plug anything into.
- Skipping the driver on Windows, then wondering why the box has delay or crackles.

**Try it:** Plug in your interface and open your DAW's audio settings. Choose the interface for input and output, then play a track and set the headphone knob so it is comfortably quiet. *You'll know it worked when: You hear the DAW's playback from the interface, and you can say which socket is the monitor output and which is the headphone output.*

<details>
<summary>Check yourself: What does direct monitoring do?</summary>

- a) Lets you hear the input straight from the interface, with no delay
- b) Records your voice at a higher quality
- c) Adds reverb to the headphones

Answer: Lets you hear the input straight from the interface, with no delay. The input goes to your headphones before it reaches the computer, so you don't hear yourself late.

</details>

<details>
<summary>Check yourself: Which part of the interface turns sound into numbers?</summary>

- a) The preamp
- b) The converter
- c) The headphone amplifier

Answer: The converter. The preamp lifts the signal, the converter turns it into numbers, and the headphone amplifier powers your headphones.

</details>

**Read next:** [Cables and levels: mic, instrument and line](Learn-reaper-gear) · [Microphone kinds: dynamic, condenser and ribbon](Learn-reaper-gear) · [Set the input gain](Learn-reaper-record)

## Microphone kinds: dynamic, condenser and ribbon

A microphone has a thin, light part that the sound pushes, and a way to turn that movement into a signal. There are three common ways to do it. Each gives a different sound and a different kind of toughness.

A **dynamic** microphone moves a small coil in a magnet. It is rugged, needs no power, and copes with very loud sounds: the usual choice for a guitar amp, a snare, a kick, and loud singing. It is a little less detailed in the top end. A **condenser** uses a very light diaphragm close to a metal plate. It needs power (usually phantom power) and hears more fine detail and more of the room. That makes it the usual choice for voice, acoustic guitar, piano and drum overheads in a quiet space.

A **ribbon** microphone hangs a thin strip of metal in a magnet. It sounds warm and smooth, with a soft top end that flatters bright sources such as brass, guitar amps and some voices. It is delicate: a strong gust of air, such as a plosive or a blast, can stretch the ribbon, and some ribbons can be damaged by phantom power. Check the manual first.

Condensers come with a small or a large diaphragm. **Small-diaphragm** ones are usually more even, and keep a more natural tone for sound that arrives from the side, with less loss of brightness: good for acoustic guitar, hi-hats and overheads. **Large-diaphragm** ones are usually fuller and closer sounding: a common choice for voice. Price isn't the point: a modest mic in the right place usually beats an expensive one in the wrong place.

- **Dynamic microphone**: a rugged microphone that needs no power and handles loud sources.
- **Condenser microphone**: a sensitive microphone with a very light diaphragm. It needs power and hears fine detail.
- **Ribbon microphone**: a delicate microphone with a thin metal ribbon. It sounds warm and smooth.
- **Diaphragm**: the thin part of a microphone that the sound pushes.
- **Small-diaphragm / large-diaphragm**: the size of a condenser's diaphragm. Small is more even; large is fuller and warmer.
- **Plosive**: a burst of air from a sound like P or B that can overload a microphone.

| Control | Where to start | Why |
| --- | --- | --- |
| Loud sources: amp, snare, kick, loud singer | dynamic | it handles high levels and picks up less of the room |
| Voice, acoustic guitar, piano | condenser | it hears detail and air, in a quiet room |
| Overheads, hi-hats | small-diaphragm condenser | an even, natural tone, even for sound that arrives from the side |
| Bright or harsh sources: brass, some amps | ribbon, or a dynamic | a soft top end smooths them |

> **Listen:** If you can, record the same voice or guitar on two different kinds of mic, level-matched. Listen for the top end and for how much of the room comes through.

**Common mistakes**

- Choosing by price: the mic that suits the source and the room beats the expensive one that doesn't.
- Putting a condenser in a noisy or echoey room: it hears the room as clearly as the singer. A dynamic microphone close to the mouth hears less of it.
- Singing or blowing into a ribbon: breath and plosives can damage it. Keep it back, and use a pop filter on voice.

**Try it:** Write down the microphones you have or could borrow, and for each one say whether it is dynamic, condenser or ribbon. Look at the label, the manual or the maker's page. Then choose the best one for a voice in your room. *You'll know it worked when: Each microphone has a kind written next to it, and you can say why you picked one for voice.*

<details>
<summary>Check yourself: Which kind of microphone needs no power and copes best with very loud sounds, like a close guitar amp?</summary>

- a) A ribbon, because it is smooth
- b) A large-diaphragm condenser, because it is the most detailed
- c) A dynamic, because it handles loud sound and needs no power

Answer: A dynamic, because it handles loud sound and needs no power. Dynamic microphones are rugged and cope with high levels. Condensers can overload, and ribbons are delicate.

</details>

<details>
<summary>Check yourself: Which kind of microphone can be damaged by phantom power or a loud gust of air?</summary>

- a) A ribbon
- b) A dynamic
- c) A small-diaphragm condenser

Answer: A ribbon. Some ribbons, especially older ones, can be harmed by phantom power, and a hard blast can stretch the ribbon. Check the manual.

</details>

**Read next:** [Pickup patterns and phantom power](Learn-reaper-gear) · [The audio interface](Learn-reaper-gear)

## Pickup patterns and phantom power

A microphone doesn't hear equally in all directions. Its **pickup pattern** says where it hears best, and where it hears least. A **cardioid** pattern, heart-shaped, hears the front well, the sides less, and the back very little. It is the most common, because you can point it at the voice and away from the speakers and the noise. An **omni** hears equally from every direction: it sounds open and natural, and also picks up the whole room. A **figure-eight** hears the front and the back, and almost nothing at the sides. Ribbon mics are usually figure-eight.

Which way it faces matters. Most large studio microphones are **side-address**: you speak into the side with the logo or badge. Many stage microphones are **end-address**: you speak into the top. Check the manual if you are unsure. Point the front at the source and the back at whatever you want to hear less. Close to a cardioid, the bass gets bigger, an effect called **proximity effect**; the lesson on a quiet recording room covers it (`step:gear-quiet`).

A condenser microphone needs power for its electronics. Most get it from the interface as **phantom power**, +48 V sent down the same cable. Turn your speakers and headphones down first. Plug the microphone in with the gain down, then switch +48 V on, wait a few seconds, and only then raise the volume. Switch it off before you unplug. Dynamic microphones don't need it. Some ribbons can be damaged by it, so read the manual of any ribbon before you switch it on.

- **Pickup pattern**: the shape of where a microphone hears: its sensitivity around it. Also called the polar pattern.
- **Cardioid**: a heart-shaped pattern that hears the front and rejects the back.
- **Omnidirectional (omni)**: a pattern that hears equally from every direction.
- **Figure-eight**: a pattern that hears the front and the back and rejects the sides.
- **Side-address / end-address**: whether you speak into the side or the end of the microphone.
- **Phantom power (+48 V)**: power sent down the microphone cable from the interface, which most condenser microphones need.
- **Proximity effect**: the extra bass you get when a directional microphone is very close to the source. A later lesson covers it.

| Control | Where to start | Why |
| --- | --- | --- |
| Cardioid | voice, single instruments, noisy rooms | it rejects the sound behind it, so the room and the speakers matter less |
| Omni | a good-sounding room, a choir, ambience | a natural sound, and no extra bass up close |
| Figure-eight | two sources facing each other, or a ribbon on a single source | the back and the front are both heard; the sides are rejected |
| Phantom power +48 V | on for most condensers, off for dynamics and most ribbons | condensers need it; others may be harmed or gain nothing |

> **Listen:** Speak or play at one microphone while you turn it slowly around in front of the source. Listen for the point where the sound is clearest, and where it fades or goes hollow.

**Common mistakes**

- Facing the microphone the wrong way, so its back points at the singer: it sounds distant and dull.
- Switching on phantom power before the microphone is plugged in, or leaving it on while unplugging: this can make a loud bang in the headphones.
- Switching phantom power on for a ribbon without checking: some are damaged by it.

**Try it:** Plug in a microphone with the gain down, with phantom power off, and find which end or side you speak into. If it is a condenser, take your headphones off or turn them right down, switch phantom power on, wait a few seconds, then raise the gain slowly. Turn the headphones down and switch it off before unplugging. *You'll know it worked when: You know your microphone's front, you can say whether it needs phantom power, and you did the switching in the right order.*

<details>
<summary>Check yourself: A cardioid microphone hears best...</summary>

- a) From every direction equally
- b) From the sides
- c) From the front, and least from the back

Answer: From the front, and least from the back. Cardioid means heart-shaped: sensitive in front, less at the sides and very little behind.

</details>

<details>
<summary>Check yourself: What is the safe order for phantom power?</summary>

- a) On before you plug in, off after you unplug
- b) Plug in, then switch it on; switch it off, then unplug
- c) Leave it on all the time

Answer: Plug in, then switch it on; switch it off, then unplug. Plugging a microphone in or unplugging it while phantom power is on can cause a loud thump and, for some ribbons, damage. So connect first, switch +48 V on with the volume down, and switch it off before you unplug.

</details>

<details>
<summary>Check yourself: Which microphone type can most easily be damaged by phantom power?</summary>

- a) A dynamic
- b) A large-diaphragm condenser
- c) A ribbon, some of them

Answer: A ribbon, some of them. Some ribbons, especially older ones, can be damaged. Condensers are built for it and dynamics ignore it.

</details>

**Read next:** [Microphone kinds: dynamic, condenser and ribbon](Learn-reaper-gear) · [A quiet recording: noise sources, pop shield and the proximity effect](Learn-reaper-gear) · [The audio interface](Learn-reaper-gear)

## Cables and levels: mic, instrument and line

Three kinds of signal come out of the things you plug in, and each wants a different input. A **microphone** makes a tiny signal that needs a **preamp** to lift it. A guitar or bass pickup makes a bigger signal that wants a special high-impedance input (a **Hi-Z** or instrument input). A keyboard, a drum machine or the output of another box makes a strong **line level** signal that needs no lifting at all.

Plug a line-level signal into a mic input and it distorts, because the preamp lifts something that was already loud. Plug a guitar into a mic input and it sounds thin and dull, because the input loads the pickups wrongly. The fix is the right input, or a **DI box** that turns the instrument's signal into a clean, mic-like one.

Cables matter in one way. A **balanced** cable (XLR, or a TRS jack) carries the signal twice, once flipped, so noise picked up along the way cancels at the far end. An **unbalanced** cable (a guitar lead, an RCA) can't do that, so keep unbalanced runs short.

- **Mic level**: the tiny signal from a microphone. It needs a preamp.
- **Instrument level (Hi-Z)**: the signal from a guitar or bass pickup. It wants an instrument input or a DI box.
- **Line level**: the strong signal from keyboards, drum machines and gear outputs. It needs no preamp gain.
- **Balanced / unbalanced**: a balanced cable cancels the noise it picks up; an unbalanced one doesn't.
- **XLR, TRS, TS**: the plugs: XLR is the three-pin mic plug, TRS a jack with a tip, one ring and a sleeve (balanced, or stereo for headphones), TS a jack with only a tip and a sleeve (an unbalanced guitar lead).
- **DI box**: a box that turns an instrument's signal into a balanced, mic-like one, so a long cable doesn't hurt it.
- **Preamp**: the circuit that lifts a quiet signal to a level the converter can use. Its knob is the input gain.

| Control | Where to start | Why |
| --- | --- | --- |
| Microphone | an XLR mic input, gain up slowly from zero | mic signals are tiny; the preamp lifts them |
| Electric guitar or bass | an instrument (Hi-Z) input, or a DI box into a mic input | keeps the tone full and the level right |
| Keyboard, synth, drum machine | a line input | already strong; a mic input would overload |
| Long cable runs | balanced (XLR or TRS) | noise cancels over the distance |
| Guitar leads | unbalanced, as short as practical | a long lead picks up hum and loses top end |

> **Listen:** Record a few seconds of the same guitar into an instrument input and into a mic input. The right input sounds fuller and clearer; the wrong one sounds thin or buzzy.

**Common mistakes**

- Plugging a keyboard into a mic input and turning the gain up: the signal is already strong, so the preamp overloads and the sound turns crunchy. Use a line input instead.
- Running a 10-metre guitar lead when a short lead and a DI box would stay clean.
- Leaving a phantom-power switch on when plugging in or unplugging a mic: switch it off first (see the pickup patterns and phantom power lesson).

**Try it:** Look at the back and front of your interface and find the mic, instrument and line inputs. Plug in one thing at the matching input and set its gain so the loudest sound peaks around -12 to -6 dBFS on the meter, well below the top and never touching it. *You'll know it worked when: You can say which input each of your sources uses and why, and the meter peaks well below the top.*

<details>
<summary>Check yourself: You plug a keyboard into a mic input and it sounds crunchy. What is the likely cause?</summary>

- a) The keyboard is out of tune
- b) A line-level signal went into a preamp that lifted it further
- c) The cable is too short

Answer: A line-level signal went into a preamp that lifted it further. A keyboard already puts out a strong line-level signal. Use a line input, or turn the gain right down.

</details>

<details>
<summary>Check yourself: What does a balanced cable do?</summary>

- a) Makes the signal louder
- b) Cancels noise picked up along the cable
- c) Adds stereo width

Answer: Cancels noise picked up along the cable. It carries the signal twice, once flipped, so noise that gets into both copies cancels when they are recombined.

</details>

**Read next:** [The audio interface](Learn-reaper-gear) · [Set the input gain](Learn-reaper-record)

## Headphones against speakers

You need headphones for two jobs, and they are different ones. For **recording**, use **closed-back** headphones. They seal around the ear and keep the sound in, so the click or the backing track doesn't leak into the microphone. For **mixing**, **open-back** headphones, or speakers, are the better tools: they sound more natural and tire the ear less. Open-back headphones leak a lot, so they are no good while a microphone is open.

Each way of listening has strengths. Headphones give you detail, and they leave the room out of it, so a bad room can't fool you. But they place the sound inside your head, and they can mislead you about bass and about how wide a stereo mix is. Speakers give real space, and you feel the bass in your body, but they need a good room and a good position. A boomy room will lie to you about the bottom end.

So check on both. A mix that works on headphones and on speakers is likely to work on a phone, a car and a stereo. Look for a **flat** or neutral pair: one that doesn't push the bass or the top. No pair is perfect, so learn yours: play songs you know well and love, and note what they sound like. Then when your mix sounds different, you can tell what is missing or too much.

- **Closed-back headphones**: headphones that seal around the ear and keep sound in. Good for recording.
- **Open-back headphones**: headphones that let sound pass through the cups. They sound more natural but leak. Good for mixing.
- **Flat / neutral**: a sound that doesn't add its own bass or treble, so what you hear is what is in the recording.
- **Studio monitors**: speakers made for listening to a mix as it is, not for flattering it.
- **Leakage (spill)**: sound from your headphones getting into the microphone.
- **Translation**: how well a mix still sounds right on other systems, like a phone, a car or a hi-fi.

| Control | Where to start | Why |
| --- | --- | --- |
| Recording | closed-back headphones | the click and the backing track don't leak into the microphone |
| Mixing, first choice | speakers in a treated room, or open-back headphones | a natural balance and less ear fatigue |
| Checking | both, plus a phone or a car | if the mix works in all of them, it will work almost anywhere |
| Listening level | low to moderate; turn it up only briefly to check, and never to a level that is uncomfortable, especially on headphones | the ear tires when loud, and then you hear less |

> **Listen:** Play a song you know on speakers, then on headphones, at the same loudness. Notice how the bass, the width and the vocal position change, and what you would need to remember about your own pair.

**Common mistakes**

- Mixing only on headphones and adding too much bass or width, because both sound different on speakers: check on speakers or another system.
- Using open-back headphones to record: the sound leaks into the microphone. Use closed-back.
- Mixing loud for hours: your ears tire and your judgement slips. Listen quietly and take breaks.

**Try it:** Choose three songs you know well. Play them on your headphones and on speakers (or on your phone) at the same loudness, and write one line about how each sounds different. *You'll know it worked when: You have a short note about what your headphones do to bass, width and brightness, which you can use when you mix.*

<details>
<summary>Check yourself: Why use closed-back headphones to record?</summary>

- a) They keep the sound from leaking into the microphone
- b) They sound more natural
- c) They are always cheaper

Answer: They keep the sound from leaking into the microphone. Closed-back cups seal the sound in, so the click or the backing doesn't get into the microphone.

</details>

<details>
<summary>Check yourself: What is a strength of speakers over headphones?</summary>

- a) They remove the effect of the room
- b) They give real space and you feel the bass
- c) They never need a good room

Answer: They give real space and you feel the bass. Speakers play into a real space. The cost is that the room affects them.

</details>

<details>
<summary>Check yourself: What helps you trust headphones you have never used before?</summary>

- a) Learning them with music you know well
- b) Turning the bass up
- c) Using them only at low volume

Answer: Learning them with music you know well. Songs you know let you hear what your pair adds or hides, so you can allow for it.

</details>

**Read next:** [Speaker placement and where to sit](Learn-reaper-gear) · [The room: reflections and cheap treatment](Learn-reaper-gear) · [The audio interface](Learn-reaper-gear)

## Speaker placement and where to sit

Speakers sound best when you sit in the right place relative to them. The starting rule is an **equilateral triangle**: the two speakers and your head form a triangle with all three sides about the same length. The distance between the speakers equals the distance from each speaker to you. Turn each speaker in a little (toe it in) so they point at your head, or just behind it.

Put the **tweeters**, the small speakers that make the high sounds, at ear height when you sit. Highs are the most directional, so a tweeter pointing at your chest or the ceiling sounds dull. If the speakers must sit above or below ear height, tilt them to face your ears. Stand them on the desk with **isolation pads** or on stands, so the speaker doesn't shake the desk and add bass to it.

Keep the speakers away from walls and corners. The bass bounces back off a nearby surface and piles up, so a speaker pushed into a corner sounds boomy. Try to leave some space behind them, and have the same distance to the side walls on each side. Where you sit matters too: a common starting rule is about **38 percent** of the room's length from the front wall (the one behind the speakers). It is only a place to start. Move your chair a little, listen for where the bass is even, and use that spot. The room itself is the next lesson (`step:gear-room`).

- **Equilateral triangle**: a triangle with three equal sides: here, the distance between the speakers equals the distance from each one to you.
- **Toe-in**: turning each speaker inward toward your head.
- **Tweeter**: the small driver in a speaker that makes the high sounds.
- **Listening position**: the spot where you sit to mix, the corner of the triangle.
- **Isolation pad**: a foam or rubber pad under a speaker that stops it vibrating the desk or stand.
- **Bass build-up**: extra bass, from sound reflecting off walls and corners, that makes a place sound boomy.

| Control | Where to start | Why |
| --- | --- | --- |
| Triangle | speakers and you equally far apart, about 1 to 1.5 metres for desktop speakers | an even stereo picture: a phantom centre between them |
| Height | tweeters at ear height; tilt if not | the highs are directional and are weakest off-axis |
| Distance from wall behind | 30 to 60 cm or more, and never in a corner | close surfaces cause bass build-up |
| Listening position | about 38 percent of the room's length from the front wall, then move by ear | it avoids the worst bass peaks and dips in many rooms, but each room differs |

> **Listen:** Play a mono bass-heavy song and move your chair back and forth by 30 cm. Listen for where the bass sounds even, with no boom and no hole.

**Common mistakes**

- Putting the speakers on the desk against the wall with no pads: the bass booms and the desk vibrates. Pull them out and use pads.
- Sitting at the exact middle of the room: it is where several low notes cancel. Move your seat forward or back.
- Setting the speakers too far apart, so the middle of the sound opens into a hole. Bring them in until the centre firms up.

**Try it:** Measure the distance between your speakers. Sit that same distance from each one, tweeters at ear level, and toe them in. Then play a song with a centred vocal and move your chair 30 cm forward and back. *You'll know it worked when: The singer seems to sit in the middle between the speakers, and you have chosen the seat where the bass sounds most even.*

<details>
<summary>Check yourself: What is the usual starting shape for speakers and listener?</summary>

- a) A straight line
- b) A right angle
- c) An equilateral triangle

Answer: An equilateral triangle. Equal sides give an even stereo picture, with a clear phantom centre.

</details>

<details>
<summary>Check yourself: Why keep speakers out of corners?</summary>

- a) Bass reflects and piles up, so the sound gets boomy
- b) The highs disappear
- c) The stereo width doubles

Answer: Bass reflects and piles up, so the sound gets boomy. The walls and the floor reinforce the bass, and corners do it most.

</details>

<details>
<summary>Check yourself: What is the 38 percent rule?</summary>

- a) A mixing loudness target
- b) A starting place to sit, measured from the front wall
- c) A speaker volume setting

Answer: A starting place to sit, measured from the front wall. It is a place to start to try; the right place still depends on your room, so move and listen.

</details>

**Read next:** [The room: reflections and cheap treatment](Learn-reaper-gear) · [Headphones against speakers](Learn-reaper-gear)

## The room: reflections and cheap treatment

A microphone hears the room as well as the voice. Sound leaves the singer, hits the walls, floor and ceiling, and comes back a few milliseconds later. The mic records the direct sound and all those copies together. In a bare, small room that sounds boxy, hard or hollow, and no plug-in removes it cleanly afterwards.

Three problems are common. **Flutter echo** is a fast buzzy ring between two parallel bare walls: clap and you hear it. **Comb filtering** is what happens when a reflection arrives just after the direct sound and the two partly cancel, which leaves a hollow, phasey tone. **Standing waves** pile up low notes in certain spots, especially in corners, so the room sounds boomy on some notes and thin on others.

You can fix most of it cheaply. Soft, thick, uneven things soak up reflections: a sofa, curtains, a rug, a bookcase full of books, a duvet or moving blankets hung behind the singer. Thick absorbent panels (rockwool or similar, around 5 to 10 cm) work. Egg boxes and thin foam sheets mostly kill the highs and leave the boxy low mids alone. Put thicker absorbers (**bass traps**) in corners, where low notes build up.

Before buying anything, find the best room you already have and put the mic in the right place. For a voice, a cupboard or a corner full of hanging clothes is often the best booth in the house. Mic placement and a quiet, soft room matter more than the price of the mic.

- **Reflection**: sound that bounces off a wall, floor or ceiling and reaches the mic after the direct sound.
- **Flutter echo**: a quick buzzy ringing between two flat, parallel, hard walls. You hear it when you clap.
- **Comb filtering**: a hollow, phasey tone made when a sound and a slightly late copy of itself are added together.
- **Standing wave**: a low note that builds up between room surfaces, so some notes boom and others vanish depending on where you stand.
- **Absorber**: a soft, thick material that soaks sound up instead of bouncing it back.
- **Bass trap**: a thick absorber placed in a corner to calm low notes that build up there.

| Control | Where to start | Why |
| --- | --- | --- |
| Absorber thickness | 5 to 10 cm of dense absorbent material, or a thick duvet | thin material only takes the highs; low mids need depth |
| Behind the singer | a duvet or moving blanket on a stand or on the wall, with a small gap behind it if you can | stops the reflection that goes back into the mic |
| Corners | the thickest absorbers or a pile of cushions and blankets | low notes collect in corners |
| Floor | a rug or carpet under the mic and singer | a hard floor gives a strong early reflection |

> **Listen:** Record a few seconds of speech in the bare room, then again with a duvet behind you and a rug underneath. The second take sounds closer and drier, less hollow.

**Common mistakes**

- Covering the walls with egg boxes or thin foam sheets: they kill the highs but not the boxy tone. Use thick, dense material.
- Treating only one wall. Reflections come from everywhere, so soften the wall behind the singer and the one behind the mic first, then the corners.
- Moving the mic away to 'get more room' in a small room. In a small untreated room that only adds more boxiness: get closer and soften the room.

**Try it:** Do the blanket test. Stand where you will record, clap once and listen to the ring. Hang a duvet or put clothes around you, clap again, and compare. Then record a spoken sentence both ways. *You'll know it worked when: You can hear the ring shrink when the room gets softer, and the second recording sounds closer and less hollow.*

<details>
<summary>Check yourself: You clap in your room and hear a quick buzzy ring. What is that?</summary>

- a) Standing wave
- b) Flutter echo between hard parallel walls
- c) Preamp noise

Answer: Flutter echo between hard parallel walls. Flutter echo is a fast ring between flat, parallel, hard surfaces. Soft furnishings and absorbers break it up.

</details>

<details>
<summary>Check yourself: Why are egg boxes a poor way to treat a room?</summary>

- a) They absorb mostly the highs and leave the low mids
- b) They are too heavy
- c) They add too much bass

Answer: They absorb mostly the highs and leave the low mids. Thin, light material only takes the highest frequencies. Boxy and boomy tone needs thick, dense absorbers.

</details>

<details>
<summary>Check yourself: What is the cheapest way to get a better vocal sound at home?</summary>

- a) Buy a more expensive mic
- b) Record in the softest room you have, close to the mic, with a duvet behind you
- c) Turn the gain up

Answer: Record in the softest room you have, close to the mic, with a duvet behind you. A soft room and good mic placement beat expensive gear. Fix the source before the mix.

</details>

**Read next:** [A quiet recording: noise sources, pop shield and the proximity effect](Learn-reaper-gear) · [Starting mic positions: voice](Learn-reaper-gear)

## A quiet recording: noise sources, pop shield and the proximity effect

Every recording has a **noise floor**: the constant low hiss and hum under the music. Your job is to keep the sound you want well above it. The gap between the two is the **signal-to-noise ratio**. A bigger gap means a cleaner recording, and noise cannot be removed later without costing some of the sound you wanted.

Start with the room. Computer fans, a fridge, the heating, traffic outside and a buzzing light all reach the mic. Switch off what you can, and move the computer or put it in another room. Listen on headphones with the mic live and no one playing: if you hear it there, it will be on the recording. Then get close to the sound. Halving the mic's distance makes the wanted sound about 6 dB louder against the room and the noise, so close recording cuts noise without touching a control.

Voices make bursts of air on **P** and **B** sounds (plosives). A **pop shield** (a mesh disc) or a foam **windscreen** breaks the burst up before it hits the mic. Put a pop shield about a hand's width from the mic, with the singer a little behind it.

Directional mics have a **proximity effect**: the closer you get, the more bass you hear. Used on purpose it adds warmth to a thin voice; too close it turns boomy. Last point: do not record quietly and turn it up later. The noise comes up with it.

- **Noise floor**: the constant hiss and hum under a recording. Keep the wanted sound well above it.
- **Signal-to-noise ratio**: how far the sound you want sits above the noise. Bigger is cleaner.
- **Plosive**: a burst of air on P and B sounds that makes the mic thump.
- **Pop shield**: a mesh disc between singer and mic that breaks up plosive air blasts.
- **Windscreen**: a foam cover on the mic that softens air blasts and light wind.
- **Proximity effect**: the bass boost a directional mic gives as the sound source gets closer.

| Control | Where to start | Why |
| --- | --- | --- |
| Pop shield distance | a hand's width (about 8 to 10 cm) from the mic | far enough to slow the air, close enough to be in the way |
| Singer to pop shield | another hand's width | keeps the singer near the mic without hitting it |
| Noise check | listen on headphones with the mic live and nobody playing | if you can hear it now, it is on the recording |
| Recording peaks | around -12 to -6 dBFS on the meter | high enough above the noise floor, low enough to leave room for a surprise |

> **Listen:** Turn off every noise source you can, record 10 seconds of 'silence', and listen to it with the volume up. Then compare the noise-floor demo: a loud recording against a quiet one turned up.

**Hear it** in the app's Teacher tab: A quiet recording turned up. Both end up as loud as each other. In B the hiss that was always there came up with the voice. Record at a good level and you never need to.

**Common mistakes**

- Recording quietly 'to be safe' and turning it up later. The hiss rises with it. Record healthy peaks instead.
- Leaving the fridge, a fan or a computer running because you can't hear it. The mic does. Check on headphones.
- A pop shield pressed right against the mic. The air still reaches it. Give it a hand's width.

**Try it:** Record 10 seconds of silence with everything off, then again with the computer fan or the heating on. Record a sentence with lots of P and B words with and without a pop shield. *You'll know it worked when: You can hear which noise sources show up and how much of the P and B thump the shield removes.*

<details>
<summary>Check yourself: You record a vocal very quietly and boost it later. What happens to the noise?</summary>

- a) It stays the same
- b) It is boosted with the voice
- c) It disappears

Answer: It is boosted with the voice. The noise floor was recorded with the voice, so lifting the level lifts both. Record healthy levels in the first place.

</details>

<details>
<summary>Check yourself: What is the proximity effect?</summary>

- a) Plosives get louder
- b) A directional mic gives more bass as you get closer
- c) The mic hears more of the room

Answer: A directional mic gives more bass as you get closer. Directional mics boost low frequencies at short distances. Use it for warmth, or step back if it gets boomy.

</details>

<details>
<summary>Check yourself: Where does a pop shield go?</summary>

- a) Touching the mic
- b) About a hand's width from the mic, between it and the singer
- c) Behind the singer

Answer: About a hand's width from the mic, between it and the singer. It needs some distance from the mic so the air is slowed before it reaches the capsule.

</details>

**Read next:** [The room: reflections and cheap treatment](Learn-reaper-gear) · [Set the input gain](Learn-reaper-record)

## Starting mic positions: voice

Mic position is the first EQ on the track. A few centimetres change the tone more than a plug-in would. Every number below is a place to start. Move the mic, listen on headphones, then choose.

With a **cardioid** condenser mic, start about 15 to 20 cm away, roughly a hand span, with a pop shield between you and the mic. Closer gives more bass and a more intimate, in-your-ear sound but more plosives and mouth noise. Further gives a thinner sound with more room in it.

Aim the mic slightly **off axis**. Put it a little above the mouth, angled down, or just to one side. The air blasts from P and B sounds pass the capsule instead of hitting it, and sharp S sounds soften. Keep the singer's position steady: if the voice moves, the tone and level move too. On loud notes, lean back a little; on quiet lines, stay put.

A **reflection filter** (a curved absorber behind the mic) helps in a bare room, and a closed-back headphone keeps the click and the backing track out of the mic. Make sure the singer can hear themselves comfortably.

- **Cardioid**: a mic pattern that hears mostly in front, less at the sides, least behind.
- **Off axis**: not pointing straight at the sound source. It softens plosives and sibilance.
- **Reflection filter**: a curved absorber that sits behind the mic and catches room reflections.
- **Closed-back headphones**: headphones that seal around the ear so little sound leaks into the mic.

| Control | Where to start | Why |
| --- | --- | --- |
| Mic distance | 15 to 20 cm (a hand span) | close enough to beat the room, far enough to avoid boom and plosives |
| Closer for intimate / quiet | 10 to 15 cm | more bass and presence; watch plosives |
| Further for loud / belting | 25 to 30 cm, or lean back on loud notes | stops the preamp and capsule being overloaded |
| Height and angle | a little above the mouth, angled down toward it | air blasts miss the capsule; sibilance softens |
| Pop shield | a hand's width from the mic | see the quiet-recording lesson |

> **Listen:** Record the same line from three distances and from straight on and off to one side. Listen on headphones and pick the one with the fullest voice and the least thump and hiss.

**Common mistakes**

- Standing too close for a loud song, then fighting boom and distortion. Back up on the loud lines.
- Changing position between takes. Mark the floor or the stand so the tone matches.
- Using open-back headphones to record: the backing track leaks into the mic. Use closed-back.

**Try it:** Set a cardioid mic at about 15 cm with a pop shield, record one verse, then repeat at 25 cm and with the mic slightly above and angled down. *You'll know it worked when: You can hear the distance change the bass and room, and the angle soften P, B and S, and you pick a position on purpose.*

<details>
<summary>Check yourself: What does aiming a mic slightly off axis from the mouth help with?</summary>

- a) Plosives and harsh S sounds
- b) Bass boost
- c) Noise from the fridge

Answer: Plosives and harsh S sounds. Air blasts and sharp S sounds travel straight out; a little off axis lets them pass the capsule.

</details>

<details>
<summary>Check yourself: A good starting distance for a cardioid condenser on a voice is:</summary>

- a) 1 to 3 cm
- b) 15 to 20 cm
- c) 2 metres

Answer: 15 to 20 cm. A hand span is a common starting point. Move closer for warmth, further for a thinner, roomier sound.

</details>

<details>
<summary>Check yourself: Why use closed-back headphones to record?</summary>

- a) They sound brighter
- b) Less of the backing track leaks into the mic
- c) They need no cable

Answer: Less of the backing track leaks into the mic. Open-back headphones leak sound that the mic picks up as a ghost of the track.

</details>

**Read next:** [A quiet recording: noise sources, pop shield and the proximity effect](Learn-reaper-gear) · [Starting mic positions: acoustic guitar, an amp, piano and keys, hand percussion](Learn-reaper-gear)

## Starting mic positions: acoustic guitar, an amp, piano and keys, hand percussion

The rule for every instrument is the same: **the mic position is the EQ before the EQ**. Put the mic, listen on headphones, move it a few centimetres, listen again. The numbers below are where to start.

**Acoustic guitar.** Start 20 to 30 cm from the guitar, aimed at the point where the neck meets the body, between the 12th fret and the sound hole. Pointing straight into the sound hole sounds boomy. Closer to the bridge sounds thinner and brighter; closer to the hole sounds warmer.

**Guitar amp.** Use a dynamic mic close to the speaker cone, a few centimetres away. Aim at the centre of the cone for a brighter, harder tone; toward the edge for a darker, smoother tone. **Piano.** Use a pair of mics inside the lid for a close sound, or a stereo pair some distance away for more room. **Keyboards and digital pianos:** use the line output or a DI box, no mic needed.

**Hand percussion** (shaker, tambourine, congas): a small-diaphragm condenser about 30 to 50 cm away, off to one side of the player and away from the line of the strike or air blast.

- **Dynamic mic**: a rugged mic that handles loud sources well, often used on amps and drums.
- **Small-diaphragm condenser**: a condenser mic with a thin capsule, good for detail on acoustic instruments and percussion.
- **Speaker cone**: the moving part of a speaker. On an amp, mic position across it changes brightness.
- **Stereo pair**: two mics set up together to capture width and position.

| Control | Where to start | Why |
| --- | --- | --- |
| Acoustic guitar | 20 to 30 cm, aimed at the 12th fret to sound hole area | avoids the boomy sound-hole and picks up the whole body |
| Guitar amp (dynamic mic) | a few cm from the grille, centre to edge of cone | centre is bright, edge is darker |
| Piano | a pair inside the lid, or a stereo pair 1 to 2 m back | close = clear and dry; further = more room and natural blend |
| Keyboards, digital piano | line out or DI | a clean signal with no room |
| Hand percussion | 30 to 50 cm, off to the side | avoids the blast of air and the loudest strike |

> **Listen:** Move the mic a hand's width at a time and listen on headphones. Choose the spot where the instrument sounds like it does in the room, not just the loudest.

**Common mistakes**

- Pointing a mic straight into the sound hole of an acoustic guitar. It turns boomy. Aim between the 12th fret and the hole.
- Putting a mic right in front of a shaker or tambourine, where air bursts hit it. Move off to the side.
- Using a mic on a digital keyboard in a noisy room when a cable from its line out would be clean.

**Try it:** Pick one instrument you have. Record 15 seconds with the mic in a first position, then move it 10 cm and record again, then once more at a third spot. Listen on headphones. *You'll know it worked when: You can hear tone changes from position alone, and you choose the best spot by ear, not by habit.*

<details>
<summary>Check yourself: Where do you aim a mic on an acoustic guitar to avoid boom?</summary>

- a) Straight into the sound hole
- b) Between the 12th fret and the sound hole
- c) At the headstock

Answer: Between the 12th fret and the sound hole. The sound hole is where low frequencies pile up. Aiming where the neck joins the body picks up a balanced tone.

</details>

<details>
<summary>Check yourself: On a guitar amp, what does moving the mic toward the edge of the speaker cone do?</summary>

- a) Makes it brighter
- b) Makes it darker and smoother
- c) Makes it quieter only

Answer: Makes it darker and smoother. The centre of the cone is brighter; toward the edge is darker and less harsh.

</details>

<details>
<summary>Check yourself: How do you record a digital piano or keyboard cleanly?</summary>

- a) A mic in the room
- b) Its line output or a DI box
- c) A pop shield

Answer: Its line output or a DI box. A line out gives a clean signal with none of the room.

</details>

**Read next:** [Starting mic positions: voice](Learn-reaper-gear) · [Two mics on one source and the 3-to-1 rule](Learn-reaper-gear)

## Two mics on one source and the 3-to-1 rule

Sometimes one source gets two mics: a guitar amp and a room mic, an acoustic guitar close and far, a snare top and bottom. Two mics give you two tones to blend, but also a problem. The sound reaches one mic a little before the other, and when the two are added together some frequencies cancel. The result sounds thin or hollow.

The **3-to-1 rule** helps when two mics are on different sources, like two singers or two instruments side by side. Put the second mic at least three times as far from the first source as the first mic is. If mic 1 is 10 cm from its singer, mic 2 should be at least 30 cm from that singer. That keeps the leakage roughly 10 dB quieter than the direct sound, so it neither cancels much nor adds much.

Sound takes about 3 milliseconds to travel 1 metre. A difference of 30 cm between two mics on the same source is about a millisecond of delay. Flip the **polarity** (the phase button on the interface, or a polarity or phase-invert control in the DAW) on one mic, sum them to mono and listen. If the low end gets fuller, keep the flip. If it gets thinner, undo it. Use `hypnomix align` to measure it: it compares each file to the first one and reports time offset, polarity and how much fuller the sum gets once fixed.

- **Leakage (bleed)**: sound from one source that is picked up by another source's mic.
- **3-to-1 rule**: the second mic is at least three times as far from the first source as the first mic is, so leakage stays small.
- **Polarity**: whether a signal's wave goes up or down first. Flipping it turns it upside down.
- **Phase cancelling**: two copies of a sound that are slightly late or flipped adding together and thinning the sound.
- **Time offset**: how much later the sound reaches one mic than the other, in milliseconds.

| Control | Where to start | Why |
| --- | --- | --- |
| Second mic on a different source | at least 3 times the first mic's distance from the first source | keeps leakage low, so it cancels or adds little |
| Two mics on one source | measure the distance difference; 30 cm is about 1 ms | tells you the delay you might line up |
| Polarity check | flip one mic, sum to mono, compare the two | the fuller one wins |
| Time alignment | a small nudge, often under a few ms | only if the sum thins out and a flip did not fix it |

> **Listen:** Play both mics together in mono. Flip one and compare. The fuller, warmer one is right. Hear the polarity demo for what cancelling sounds like.

**Hear it** in the app's Teacher tab: Two mics: adding and cancelling. Two mics on one voice. In A they add up and it sounds full. Flip one and B goes thin and quiet, because the mics cancel each other. Loudness is not matched on purpose.

**Common mistakes**

- Judging polarity with the stereo image. Sum to mono: that is where cancelling shows.
- Flipping polarity on everything. It only helps when two mics hear the same source.
- Aligning two mics so exactly that it sounds lifeless. A small offset is part of the sound; fix only what thins the tone.

**Try it:** Record a guitar (or your voice) with two mics at different distances. Pan both centre, flip one's polarity, and compare in mono. Optional: run `hypnomix align` on the two files. *You'll know it worked when: You can hear the sum thin or fill out when the polarity changes, and you keep the setting that sounds fuller.*

<details>
<summary>Check yourself: What does the 3-to-1 rule say?</summary>

- a) Use three mics per source
- b) The second mic is at least three times as far from the first source as the first mic is
- c) Mix at three times the volume

Answer: The second mic is at least three times as far from the first source as the first mic is. That distance ratio keeps leakage quiet enough that cancelling is small.

</details>

<details>
<summary>Check yourself: Two mics on one guitar sound thin when summed. What is the first thing to try?</summary>

- a) Add a reverb
- b) Flip the polarity of one mic and listen again
- c) Turn both down

Answer: Flip the polarity of one mic and listen again. A flipped polarity makes the mics cancel. Flipping one can restore the fullness.

</details>

<details>
<summary>Check yourself: About how long is the delay from 1 metre of extra distance?</summary>

- a) About 3 ms
- b) About 30 ms
- c) About 300 ms

Answer: About 3 ms. Sound travels roughly 343 metres a second, so a metre takes about 3 milliseconds.

</details>

**Read next:** [Starting mic positions: acoustic guitar, an amp, piano and keys, hand percussion](Learn-reaper-gear) · `hypnomix align` · [align](Align)

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#learn-reaper-gear](https://hypnomix.bradfieldenterprises.org/wiki/#learn-reaper-gear)
