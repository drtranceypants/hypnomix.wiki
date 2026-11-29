# Mixing, one effect at a time

*teacher mode · REAPER · 39 lessons*

Balance first, then each effect: what it does, why, where to start. 39 lessons, in REAPER. In the app, the **Teacher** tab teaches the same lessons, with audio examples and quizzes.

## Gain staging and headroom

**Gain staging** means controlling how loud the signal is at every point it passes through: the recording, each track, each plug-in, and the master. Digital audio has a hard ceiling at 0 dBFS. Go over it and the sound clips. Staying well under it is called keeping **headroom**.

Aim for each track's peaks to land around -18 to -10 dBFS while you mix. That leaves room for ten, twenty or forty tracks to add together without the master running out of space. A good picture is a bucket: each track pours water in, and the bucket must not overflow.

The master should peak around -6 dBFS before mastering (lower is fine). That leaves about 6 dB of room, or more, for whoever masters the song, which may be you. A quiet mix is not a weak mix: you can always make it louder at the end, and you can never un-clip it.

Set the level into a plug-in with the track's **clip gain** or a trim control, not just the fader. The fader sits after the plug-ins, so it cannot change what they hear. Many compressors and saturators react to the level coming in, so a hot input changes their sound, not just the volume.

- **Gain staging**: setting a sensible level at every stage the signal passes through, so nothing clips and nothing is buried in noise.
- **Headroom**: the distance in dB between your peaks and the ceiling at 0 dBFS.
- **Clip gain**: a volume change applied to a single clip or region, before any plug-in on the track.
- **Trim**: a small gain control at the start of a track's signal path, ahead of its plug-ins.
- **Peak meter**: shows the loudest instant of the signal, which is what decides whether it clips.

| Control | Where to start | Why |
| --- | --- | --- |
| Each track's peaks | -18 to -10 dBFS | leaves room for the tracks to add up, and keeps plug-ins in their comfortable range |
| Master peaks before mastering | about -6 dBFS (6 dB of headroom, or more) | room for mastering; lower is fine, higher is not |
| Master fader | 0 dB | turn the tracks down instead of the master |
| Plug-in input and output | output the same level as the input when the effect is on | so on versus off is a fair comparison |
| Loud track fix | clip gain or trim down first, then use the fader | the plug-ins then see a sensible level |

**In REAPER**

1. Select a loud item and press **F2** (Item properties), then lower its **Volume**, or drag the item's volume handle down (the line at the top of the item).
2. Watch each track's meter while the loudest part plays: the peak number is shown on the track.
3. Keep the **Master** fader at 0 dB and check its peak meter.

> **Listen:** Turn each plug-in on and off and check the level does not jump. Then play the loudest part of the song and look at the master's peak: it should sit near -6 dBFS with no red.

**Common mistakes**

- Leaving every track near 0 dBFS and pulling the master down: the hot signals overload the plug-ins that react to level (compressors, saturators) and leave you no room to raise anything. Lower the tracks with clip gain or trim.
- Using only the fader to fix a hot track: the plug-ins before it still see the loud signal. Lower the level at the start of the track.
- Letting an effect add 6 dB of output and then judging it as better: it is only louder. Match the output so on and off sound equally loud.

**Try it:** Play the loudest chorus and note the highest peak on each track and on the master. Lower any track that peaks above about -10 dBFS with clip gain, until the master peaks near -6 dBFS. *You'll know it worked when: The master peaks around -6 dBFS with no red clip lights, and the song sounds the same, only quieter.*

<details>
<summary>Check yourself: Where should the master channel's peaks sit before mastering?</summary>

- a) At 0 dBFS, as loud as possible
- b) Around -6 dBFS
- c) Around -30 dBFS

Answer: Around -6 dBFS. About -6 dBFS leaves 6 dB of headroom for mastering. You can raise the level later, but you cannot repair a clipped mix.

</details>

<details>
<summary>Check yourself: Why use clip gain or trim instead of only the fader?</summary>

- a) The fader is less accurate
- b) The fader comes after the plug-ins, so they still hear the loud signal
- c) Clip gain makes the track louder

Answer: The fader comes after the plug-ins, so they still hear the loud signal. Plug-ins sit before the fader. Lowering the level at the start of the chain changes what they hear, which changes how they behave.

</details>

**Read next:** [Clipping and headroom](Learn-reaper-digital) · [The static balance](Learn-reaper-mix) · [mixing-mastering](Mixing-mastering)

## Balance and pan first

Most of a good mix is just **levels**. Before any effect, pull every fader down, then bring them up one at a time, starting with the most important part (usually the vocal or the drums), until the song sounds like a song.

Then **pan**: spread things left and right so they don't sit on top of each other. Keep the vocal, kick, snare and bass in the middle; move guitars, keys and backing vocals out to the sides, often in pairs.

Leave the master fader at 0 and keep the master's peaks around -6 dB: if it's hotter, turn the tracks down, not the master.

| Control | Where to start | Why |
| --- | --- | --- |
| Lead vocal, kick, snare, bass | pan centre | the song's anchors |
| Two guitars or two keyboard parts | one left, one right (30-70%) | they make room for each other |
| Master peaks | about -6 dBFS | headroom for mastering |

**In REAPER**

1. Each track's volume and pan knobs are on the track, and in the mixer (Ctrl+M / Cmd+M).

**Common mistakes**

- Starting with effects before the faders are right. Set the balance first; effects come after.
- Soloing a track to set its level: levels only mean something against the other parts, so judge them with the whole song playing.
- Panning the lead vocal or the bass to one side. Keep the anchors in the centre.

**Try it:** Pull every fader down on a song and bring them up one at a time, vocal first. Pan two similar parts to opposite sides. Listen at a low volume. *You'll know it worked when: Without any effects, the vocal is clear, the bass and kick are solid, and the guitars or keys are spread either side.*

<details>
<summary>Check yourself: What do you do first when you start a mix?</summary>

- a) Add a compressor to every track
- b) Pull the faders down and bring the parts up one at a time
- c) Turn the master fader up

Answer: Pull the faders down and bring the parts up one at a time. Most of a mix is balance. Build the levels and pan first, then add effects.

</details>

<details>
<summary>Check yourself: Where do the lead vocal, kick, snare and bass usually sit?</summary>

- a) Hard left
- b) In the centre
- c) Spread across both sides

Answer: In the centre. They carry the song, and the low end is best shared evenly between both speakers.

</details>

**Read next:** [The static balance](Learn-reaper-mix) · [Panning and the stereo picture](Learn-reaper-mix) · [Gain staging and headroom](Learn-reaper-mix)

## The static balance

The **static balance** is the mix with the faders and pan knobs alone. No EQ, no compressor, no reverb. It is called static because nothing moves yet. You are only deciding how loud each part is, and where it sits.

A mix built this way should already be about 70 percent there. If a part cannot be heard with the faders alone, no effect will rescue it without a cost. If the balance is wrong, effects only hide it for a while.

Start with the most important part. In most songs that is the lead vocal, or the kick and bass together. Set it to a comfortable level, then bring in one part at a time, listening after each. Each new part should find its place without you having to push the earlier ones down much.

- **Static balance**: the mix made with fader levels and pan only, before any effects.
- **Fader**: the slider that sets a track's volume.
- **Mono check**: listening to the mix summed to one channel, to hear whether parts disappear or fight.

| Control | Where to start | Why |
| --- | --- | --- |
| Starting level | most important part around -12 dBFS peak, then add the rest | keeps the master near -6 dBFS with room to spare |
| Listening volume | low: quiet enough to talk over | at low volume the loud and strong parts stand out, and weak ones show up |
| Order | vocal or kick and bass first, then drums, then the rest, then effects parts last | each addition is judged against what matters most |
| Mono check | once the balance is set, and again after changes | parts that vanish or jump in mono have a phase or balance problem |
| Fader notes | write down the levels at the end | your notes keep the mix a story you can retell: vocal on top, bass under it, the rest around |

**In REAPER**

1. Bypass the FX on every track (the FX button, then bypass the chain), or work before you add any.
2. Open the Mixer (Ctrl+M / Cmd+M), pull every fader down, then bring them up one at a time.
3. For the mono check, put a mono-sum tool on the master track's FX chain and switch it off afterwards.

> **Listen:** Play the chorus quietly. You should hear every part you care about and the main one clearly. If a part only shows when you turn the volume up, raise it a little.

**Common mistakes**

- Reaching for EQ before the balance is right. Fix it with the fader first: most problems are a level problem.
- Soloing each track to set its level. Levels are only meaningful against the other tracks, so set them with everything playing.
- Mixing loud all the time: your ears tire and everything seems fine. Check the balance often at a low volume.

**Try it:** Pull all faders down on a song with no effects. Bring up the vocal, then the bass and kick, then the rest, one part at a time, listening quietly. Write the fader levels down, then check the result in mono. *You'll know it worked when: The song is clear and balanced with faders and pan alone, nothing drops out in mono, and you have a list of fader levels.*

<details>
<summary>Check yourself: Why build the mix with faders and pan before any effects?</summary>

- a) Effects are hard to use
- b) Most mix problems are level problems, and effects hide them instead of fixing them
- c) It saves processing power

Answer: Most mix problems are level problems, and effects hide them instead of fixing them. A balanced static mix is most of the work. Effects then refine it, rather than rescuing a part that was too quiet.

</details>

<details>
<summary>Check yourself: What does a mono check help you find?</summary>

- a) Parts that disappear or fight when the left and right channels add together
- b) Which part is the loudest
- c) Whether the vocal is in tune

Answer: Parts that disappear or fight when the left and right channels add together. Summing to mono shows parts that cancel or clash. Many phones and speakers play mono, so the mix should hold up there too.

</details>

**Read next:** [Balance and pan first](Learn-reaper-mix) · [Panning and the stereo picture](Learn-reaper-mix) · [mixing-mastering](Mixing-mastering)

## Panning and the stereo picture

**Panning** places a sound between the left and right speakers. Together the placements make the **stereo picture**: think of a stage, with the band spread out in front of you. Centre means in the middle, **hard pan** means all the way to one side, and **soft pan** means partway.

Keep the lead vocal, kick, snare and bass in the centre. They carry the song, and the bass and kick are best kept in the middle so both speakers share the heavy work. Pan guitars, keys, and backing parts apart from each other. Two guitars playing similar parts sound wider panned left and right than both in the middle. Use **mirror pairs**: if one part goes 50 percent left, put its partner 50 percent right.

A DAW's **pan law** lowers a sound slightly in the centre, usually by 3 dB (some use 4.5 or 6), so a sound does not seem louder as it moves from the sides to the middle. You do not need to set it, but know that moving a pan knob changes the loudness a little.

Reverb makes things sound wide, but it is not the same as width. Real width comes from where the parts sit, and from stereo recordings or doubled parts. Leave space in the middle: a crowded centre is a crowded mix.

- **Pan**: to place a sound between the left and right speakers.
- **Hard pan**: all the way left or all the way right.
- **Soft pan**: partway to one side, usually 20 to 50 percent.
- **Stereo picture**: where each sound sits between the speakers, left to right.
- **Pan law**: the rule the DAW uses to adjust level as a sound is panned, so it does not change loudness at the centre.

| Control | Where to start | Why |
| --- | --- | --- |
| Lead vocal, kick, snare, bass | centre | the anchors of the song; the low end is best shared evenly |
| Two guitars or keys playing together | mirror pair, around 50-100% left and right | wider, and each leaves room for the other |
| Backing vocals and harmonies | soft-panned in pairs, 30-70% | supports the lead without covering it |
| Hi-hat and overheads | slightly off-centre or as recorded in stereo | follows where the kit sits |
| Anything below about 150 Hz | centre | low frequencies take a lot of energy; keep it shared |

**In REAPER**

1. The pan knob is on each track's control panel and in the Mixer (Ctrl+M / Cmd+M).
2. Drag it, or double-click it to reset to centre.

> **Listen:** Close your eyes and picture where each part sits. You should be able to point to each one, and the middle should still feel clear. Then check in mono: nothing should vanish.

**Hear it** in the app's Teacher tab: Mono against wide. In mono the sound sits in the middle and is narrow. Wide spreads the chords across your speakers. A mix should still work in mono.

**Common mistakes**

- Panning the lead vocal or bass off to one side. They carry the song and the low end; keep them centred.
- Panning everything hard left or hard right: the middle becomes a hole. Use soft pans and keep the anchors central.
- Panning for the sake of it. If a part sits well in the centre, leave it. Pan to solve a crowding problem.

**Try it:** Take two similar parts, such as two guitars or two keyboard lines. Pan one 50% left and the other 50% right, then play the chorus. Switch both back to the centre and listen again. *You'll know it worked when: Panned, you hear two distinct parts with space around the vocal. Centred, they crowd each other.*

<details>
<summary>Check yourself: Which part should usually stay in the centre?</summary>

- a) A second rhythm guitar
- b) The kick and bass
- c) A backing vocal

Answer: The kick and bass. The kick and bass carry the low end, which takes the most energy. Sharing that evenly between both speakers keeps the mix stable.

</details>

<details>
<summary>Check yourself: Why use mirror pairs when panning?</summary>

- a) It makes everything louder
- b) It keeps the stereo picture balanced, with equal weight on each side
- c) It removes the need for EQ

Answer: It keeps the stereo picture balanced, with equal weight on each side. If one side is much heavier than the other, the mix feels tilted. Matched pairs balance the picture.

</details>

**Read next:** [Balance and pan first](Learn-reaper-mix) · [Masking: making room](Learn-reaper-mix)

## Low cuts: clear the mud first

A **low cut** (also called a high-pass filter) removes everything below a frequency you choose and lets everything above it through. Nearly every track has a little energy down low that nobody needs: stand rumble, breath thumps, the boom of the room, the deep end of a guitar that only the bass should own.

That low energy adds up. Ten tracks each carrying a little rumble make a muddy bottom end, and the rumble eats the headroom your kick and bass need. Cutting it costs the sound almost nothing, because the part you remove was never doing a job.

Leave the kick and the bass alone, or cut them only far below what a speaker can play (about 30 Hz). Everything else gets a low cut, each one set by ear.

- **High-pass filter**: lets the highs pass and removes the lows. The same thing as a low cut.
- **Cutoff**: the frequency where the cut begins.
- **Slope**: how steeply the cut falls, in dB per octave. 12 dB per octave is gentle; 48 dB is steep.
- **Rumble**: very low noise: footsteps, stands, air-conditioning, traffic.

| Control | Where to start | Why |
| --- | --- | --- |
| Voice | 80-120 Hz, 12 dB per octave | removes stand rumble and plosive thumps; lower for a deep voice, higher for a light one |
| Acoustic guitar | 80-120 Hz | the bass and kick own the notes below |
| Electric guitar | 80-100 Hz | keeps the amp's weight, loses the mud |
| Overheads and room mics | 150-250 Hz | the kick and bass are in their own mics; cymbals don't need the boom |
| Pads and keys | 60-100 Hz | leaves the bottom to the bass |
| Kick and bass | 30-40 Hz at most | removes only what speakers can't play anyway |

**In REAPER**

1. Click the track's **FX** button → Cockos → **ReaEQ**.
2. Set band 1's type to **High pass** and drag its dot (or type the Frequency) to the cutoff.
3. Compare with the effect off: the tick box beside ReaEQ's name in the FX chain list switches it on and off.

> **Listen:** Switch the filter on and off with the whole mix playing. The track may sound thinner alone, but the bass and kick should sound clearer and the mix tighter.

**Hear it** in the app's Teacher tab: A low cut on a voice. Listen to the slow rumble under the voice in A. In B it's gone and the voice is clearer, with almost nothing lost.

**Common mistakes**

- Cutting too high on a part that carries weight (a cello, a deep voice, a floor tom): it sounds thin. Lower the cutoff until the body comes back.
- Setting every track to the same frequency: each part needs its own, found by listening in the mix.
- Judging with the track soloed: a cut that sounds thin alone is often exactly right in the mix.

**Try it:** Pick one vocal or guitar track. Put a low cut at 80 Hz, then slide it up toward 250 Hz and back while the whole song plays. Stop where the track starts to sound thin. *You'll know it worked when: You can name the frequency where the track began to thin out, and your cutoff sits a little below it.*

<details>
<summary>Check yourself: What does a low cut remove?</summary>

- a) Everything above the cutoff
- b) Everything below the cutoff
- c) Only the loudest peaks

Answer: Everything below the cutoff. It lets the highs pass and removes the lows: that is why it is also called a high-pass filter.

</details>

<details>
<summary>Check yourself: Why cut the low end of a track that doesn't have any bass notes?</summary>

- a) It makes the track louder
- b) Rumble and mud from many tracks add up and crowd the kick and bass
- c) It adds sparkle

Answer: Rumble and mud from many tracks add up and crowd the kick and bass. Each track's unused low energy is small, but it adds up across the mix and takes headroom from the parts that need it.

</details>

**Read next:** [EQ: shape the tone](Learn-reaper-mix) · [Masking: making room](Learn-reaper-mix)

## Cut before you boost

When a mix sounds wrong, the first idea is often to boost what is missing. Try the opposite: find what is in the way and **cut** it. A **subtractive** EQ move takes away a frequency that fights with another part, and the part you wanted to hear comes forward by itself.

A boost raises the level, and a louder sound seems better. That fools you. Always compare the EQ on and off at the same loudness, or you are judging volume, not tone.

To find a problem frequency: make a narrow boost of about 6 dB, sweep it slowly across the range, and listen for the spot that sounds ugly: honky, boxy or harsh. Then turn that same band into a cut, wider and gentler. Keep moves small, 1 to 3 dB. Use **wide** boosts where you want more of something, and **narrow** cuts where something is wrong.

- **Subtractive EQ**: using EQ to cut frequencies rather than boost them.
- **Sweep**: moving a narrow EQ band slowly across the frequencies to find the one that sounds bad.
- **Analyser**: a display that shows how much energy there is at each frequency, live.
- **Narrow and wide**: how much of the frequency range a band affects: narrow is a high Q, wide is a low Q.

| Control | Where to start | Why |
| --- | --- | --- |
| Boost for the sweep | +6 dB at a narrow Q (about 4-8) | makes the problem frequency stand out, then you turn it into a cut |
| Cut | -1 to -4 dB, medium Q (about 1-2) | removes the problem without making a hole |
| Boost | +1 to +3 dB, wide (Q about 0.5-1) | a gentle lift that sounds natural |
| Compare | EQ on and off at the same loudness | a boost fools you by being louder |

**In REAPER**

1. Click the track's **FX** button → Cockos → **ReaEQ**, and click a band's tab to work on it.
2. For the sweep, drag the band's dot up about 6 dB, narrow it with the scroll wheel, then drag it sideways slowly while the part plays.
3. When you find the ugly spot, drag the dot down into a cut. Switch ReaEQ off and on with the tick box beside its name in the FX chain list to hear the difference.

> **Listen:** Switch the EQ on and off at the same loudness. After a cut, the part you wanted to hear should come forward on its own, and the track should sound clearer, not just quieter.

**Hear it** in the app's Teacher tab: An EQ boost at four frequencies. Same music, same loudness: 250 Hz makes it boxy and thick, 1 kHz nasal, 3 kHz sharp and forward, 8 kHz bright and hissy. A real boost is far smaller.

**Common mistakes**

- Judging a boost without matching the level: it is louder, so it sounds better. Lower the output to match.
- Cutting too deep or too narrow, which leaves a hole or a whistle. Keep cuts small and widen them.
- Boosting several tracks at the same frequency. They then fight each other, and the mix gets harsher.

**Try it:** On one guitar, keys or vocal track, boost a narrow band by 6 dB and sweep it from 200 Hz to 5 kHz. Find the spot that sounds worst, then turn that band into a 2 to 3 dB cut and compare it on and off. *You'll know it worked when: You can name the frequency, and with the cut in place the part sounds clearer in the mix, at the same loudness.*

<details>
<summary>Check yourself: Why can a boost fool you when you compare?</summary>

- a) It makes the track quieter
- b) It makes the track louder, and louder usually sounds better
- c) It changes the pitch

Answer: It makes the track louder, and louder usually sounds better. Our ears favour the louder version. Match the loudness before you decide whether the EQ helped.

</details>

<details>
<summary>Check yourself: How do you find a bad frequency?</summary>

- a) Boost a narrow band and sweep it until it sounds ugly, then cut it
- b) Cut everything below 500 Hz
- c) Raise the track's fader

Answer: Boost a narrow band and sweep it until it sounds ugly, then cut it. A narrow boost makes the problem stand out. Once you hear it, the same band becomes a gentle cut.

</details>

<details>
<summary>Check yourself: How big should most EQ moves be?</summary>

- a) 10 to 15 dB
- b) 1 to 3 dB
- c) Always 6 dB

Answer: 1 to 3 dB. Small moves sound natural. A large move usually means the problem is somewhere else, such as the arrangement or the recording.

</details>

**Read next:** [EQ: shape the tone](Learn-reaper-mix) · [The frequency map, by instrument](Learn-reaper-mix) · [Masking: making room](Learn-reaper-mix)

## EQ: shape the tone

An **equaliser** turns some frequencies up or down: the low thump, the middle body, the high air. Use it to remove what you don't need and to make each part sit in its own space.

Start with a **low cut** (high-pass): almost nothing but bass and kick needs the deep lows, and cutting them clears mud you can't hear on its own. Then cut before you boost: a narrow cut where something boxy or harsh rings, a wide gentle boost where you want more. Small moves: 1 to 3 dB.

- **Hz (hertz)**: how low or high: 100 Hz is a deep thump, 1 kHz the middle, 10 kHz the air.
- **Low cut / high-pass**: removes everything below a frequency.
- **Bell**: a boost or cut around one frequency.
- **Q**: how narrow a bell is: high Q is narrow.
- **Shelf**: raises or lowers everything above (or below) a frequency.

| Control | Where to start | Why |
| --- | --- | --- |
| Low cut (vocal, guitar) | 80-120 Hz | removes rumble and mic thumps |
| Mud | 200-400 Hz, -2 to -4 dB, only if it sounds boxy | clears space for the bass and kick |
| Presence | 3-5 kHz, +1 to +2 dB, wide | brings the words forward |
| Air | a shelf above 10 kHz, +1 to +2 dB | a little sparkle |

**In REAPER**

1. Click the track's **FX** button → Cockos → **ReaEQ**.
2. Click band tab 1 and set its **Type** drop-down to High pass, with the frequency at about 100 Hz.
3. Drag the other bands' dots up or down; the scroll wheel on a dot changes its width.

> **Listen:** Switch the EQ off and on at the same loudness: better should mean clearer, not just louder.

**Hear it** in the app's Teacher tab: An EQ boost at four frequencies. Same music, same loudness: 250 Hz makes it boxy and thick, 1 kHz nasal, 3 kHz sharp and forward, 8 kHz bright and hissy. A real boost is far smaller.

**Common mistakes**

- Boosting a lot to fix something. If it needs a big boost, look for the problem at the source or in the arrangement.
- Not matching the loudness: a boost is louder, so it sounds better. Lower the output to match before you decide.
- EQ'ing a track alone. Check it with the whole mix playing.

**Try it:** Put an EQ on a vocal or guitar. Add a low cut near 100 Hz, then cut 2 to 3 dB around 300 Hz, and compare on and off at the same loudness. *You'll know it worked when: The track sounds clearer in the mix, and you can say which change made the difference.*

<details>
<summary>Check yourself: Which is usually the better first move on a muddy track?</summary>

- a) Boost the highs
- b) Cut a few dB in the low mids
- c) Turn the track up

Answer: Cut a few dB in the low mids. Cutting what is in the way is cleaner than boosting around it, and it leaves headroom.

</details>

<details>
<summary>Check yourself: What does a high Q mean on a bell band?</summary>

- a) A wide band
- b) A narrow band
- c) A louder band

Answer: A narrow band. Q is how narrow the bell is. A high Q affects a small range; a low Q affects a wide one.

</details>

**Read next:** [Cut before you boost](Learn-reaper-mix) · [The frequency map, by instrument](Learn-reaper-mix) · [Low cuts: clear the mud first](Learn-reaper-mix)

## The frequency map, by instrument

Every instrument has the same four zones: its **body** (what makes it sound full), its **mud** (a boxy buildup to clear), its **presence** (where it speaks and cuts through), and its **air** (the top sparkle). Where they sit depends on the instrument. A map of these helps you know where to listen.

The table below is a map, not a recipe. Every voice, guitar and room is different, so use it to know where to start looking, then listen and decide. If a part already sounds good, leave it alone.

- **Body**: the part of the sound that gives it weight and fullness.
- **Mud**: a buildup of low-mid energy that makes the sound boxy or unclear.
- **Presence**: the part of the sound that helps it cut through and be understood.
- **Air**: the very top of the sound: brightness and sparkle.

| Control | Where to start | Why |
| --- | --- | --- |
| Kick | body 50-100 Hz; mud 250-400 Hz; click 2-5 kHz | cut a little mud; lift the click if it is lost |
| Snare | body 150-250 Hz; crack 1-3 kHz; air 8-12 kHz | lift the crack for bite; cut the boxy 400-600 Hz if needed |
| Bass | body 50-100 Hz; mud 200-300 Hz; definition 700 Hz-1.5 kHz | cut a little mud; lift definition so it is heard on small speakers |
| Electric guitar | body 100-250 Hz; mud 200-400 Hz; presence 2-5 kHz | low cut at 80-100 Hz; cut mud; leave the highs alone |
| Acoustic guitar | body 80-200 Hz; boom 100-250 Hz; presence 2-5 kHz; air 8-12 kHz | low cut at 80-120 Hz; tame boom; add a little air |
| Piano | body 100-300 Hz; mud 250-500 Hz; presence 2-4 kHz | gentle low cut; cut mud if it crowds the vocal |
| Lead vocal | body 100-250 Hz; boxy 300-500 Hz; presence 2-5 kHz; S's 5-8 kHz; air 10-14 kHz | low cut at 80-120 Hz; cut boxy; add presence wide and gentle |
| Cymbals | wash 300 Hz-1 kHz; shimmer 5-8 kHz; air 10-16 kHz | low cut at 200-300 Hz or higher; the shimmer is the point |

**In REAPER**

1. Put **ReaEQ** on the track and watch where the energy sits as the part plays.

> **Listen:** Listen to the track at the frequency in the table: sweep a narrow band across the zone. Name what you hear (thump, box, bite, sparkle).

**Hear it** in the app's Teacher tab: The frequency map, band by band. The same music through one band at a time, each set to the same loudness. Notice which band carries the thump, the body, the words and the sparkle.

**Common mistakes**

- Treating the table as settings to type in. These are places to listen, not to apply: apply only what the track needs.
- Boosting presence on every part. Presence is limited: if everything is forward, nothing is.

**Try it:** Pick a vocal or guitar. Sweep a narrow band across its mud zone and its presence zone from the table, with the song playing. Name what each zone does to the sound. *You'll know it worked when: You can say, in your own words, what the mud and the presence of this part sound like and where they are.*

<details>
<summary>Check yourself: Roughly where is the mud zone for most instruments?</summary>

- a) Around 250 to 500 Hz
- b) Around 8 to 12 kHz
- c) Below 40 Hz

Answer: Around 250 to 500 Hz. The low mids, a few hundred hertz, build up across the mix and make it boxy. Many parts benefit from a small cut there.

</details>

<details>
<summary>Check yourself: What is the presence zone for?</summary>

- a) Weight and warmth
- b) Helping the part cut through and be understood
- c) Removing rumble

Answer: Helping the part cut through and be understood. Presence, roughly 2 to 5 kHz, is where the detail of speech and attack is. A little lift helps a part come forward.

</details>

**Read next:** [Cut before you boost](Learn-reaper-mix) · [Masking: making room](Learn-reaper-mix) · [EQ: shape the tone](Learn-reaper-mix)

## Masking: making room

**Masking** happens when two parts share the same frequencies at the same time. The louder one hides the quieter one. You can hear the hidden part when you solo it, but in the mix it seems to disappear. The usual cause is not a fault in either part. They are just fighting for the same space.

Fix it in this order. First, the **arrangement**: do both parts need to play at once? Then **panning**: move one off to the side. Then **EQ carving**: cut one part where the other needs room. Last, **level**: lower the less important part. The earlier fixes cost the sound the least.

Two classic pairs are kick and bass, which share the lows, and vocal and guitar, which share the midrange. Decide which one leads and let the other give way. Carve a small cut in the part that gives way, at the frequency the leader needs.

HypnoMix can help find the fights. `hypnomix masking` reads a folder of stems and reports which stems fight over which frequencies, how often they collide while both play, which one should give way, and a cut you can make in EQ Eight. It only proposes. You listen and you decide.

- **Masking**: when one sound hides another because they share the same frequencies.
- **Carving**: cutting one part at the frequency another part needs, so both are heard.
- **Arrangement**: which parts play, and when.

| Control | Where to start | Why |
| --- | --- | --- |
| Carve depth | -2 to -4 dB | enough to open a gap without making a hole |
| Carve width | medium Q, around 1-2 | narrow enough to be specific, wide enough to sound natural |
| Kick and bass | cut the bass at the kick's body, around 60-100 Hz, or the reverse | one of them owns that region at each moment |
| Vocal and guitar | cut the guitar around 2-4 kHz | leaves the vocal's presence free |
| Order of fixes | arrangement, pan, EQ carve, level | the cheapest fix for the sound comes first |

**In REAPER**

1. Click **FX** on the part that gives way → **ReaEQ**, set a band to a bell, drag its dot to the clash frequency and down 2-4 dB.
2. To see the clash, open a ReaEQ on each part: ReaEQ draws the spectrum of the part it sits on behind its curve, so you can compare the two while they play.

> **Listen:** Switch the carve on and off at the same loudness. The part you made room for should come forward, and the part you cut should still sound natural.

**Hear it** in the app's Teacher tab: Bass and kick fighting, and with a cut. Both sit on the same low note, so in A they smear into one boom. In B the bass is turned down a few dB where the kick thumps: the kick has room, and the bass is still there.

**Common mistakes**

- Reaching for EQ first. Check the arrangement and panning before you carve.
- Cutting both parts at the same place. Choose one to lead and cut only the other.
- Carving too deep and too narrow, which makes a hole you can hear. Keep it to a few dB.

**Try it:** Pick two parts that crowd each other, such as vocal and guitar, or kick and bass. Decide which should lead. Cut the other 3 dB in the clash region and compare on and off. *You'll know it worked when: The leading part is clearer in the mix, and the part you cut still sounds fine.*

<details>
<summary>Check yourself: What is the first thing to try when two parts mask each other?</summary>

- a) A big EQ boost
- b) Change the arrangement or panning
- c) Raise the master fader

Answer: Change the arrangement or panning. Not playing both at once, or moving one aside, fixes the clash without touching the sound.

</details>

<details>
<summary>Check yourself: What does carving mean?</summary>

- a) Cutting one part where another part needs room
- b) Cutting the whole song's low end
- c) Boosting both parts

Answer: Cutting one part where another part needs room. Carving makes a small gap in one part, at the frequency the other needs, so both can be heard.

</details>

<details>
<summary>Check yourself: What does `hypnomix masking` do with its findings?</summary>

- a) Applies the cuts automatically
- b) Reports where stems fight and a cut to try; you decide
- c) Mutes the quieter stem

Answer: Reports where stems fight and a cut to try; you decide. HypnoMix proposes and you decide. It reports the clash and a concrete cut to make in EQ Eight.

</details>

**Read next:** [Low cuts: clear the mud first](Learn-reaper-mix) · [Cut before you boost](Learn-reaper-mix) · `hypnomix masking`

## Compression: even out the loud and quiet

A **compressor** turns a sound down when it gets loud, so the quiet words and the loud ones sit closer together. A vocal without it jumps in and out of the mix; with too much it sounds flat and squashed.

Set the **ratio** (how hard it turns down), then lower the **threshold** until the meter shows it turning the loudest words down by 3 to 6 dB. **Attack** is how fast it grabs: slower lets the start of each word through, which keeps it lively. Then raise the **makeup** (output) gain until it's as loud as it was with the compressor off, so you judge the sound, not the volume.

- **Threshold**: the level where it starts turning down.
- **Ratio**: how much: at 4:1, 4 dB over the threshold comes out as 1 dB over.
- **Attack / release**: how fast it turns down, and how fast it lets go.
- **Gain reduction**: how much it's turning down right now, in dB.

| Control | Where to start | Why |
| --- | --- | --- |
| Ratio | 3:1 (2:1 gentle, 4:1 firm) | vocals and bass usually sit between 2 and 4 |
| Attack | 10-30 ms | faster catches peaks but dulls the consonants |
| Release | 50-150 ms (or Auto) | lets go between words |
| Threshold | until the loudest words show 3-6 dB of gain reduction | control without squashing |
| Makeup / output | the same loudness as bypassed | a fair comparison |

**In REAPER**

1. FX → **ReaComp**, after ReaEQ.
2. The gain-reduction meter is the one on the right side of ReaComp.

> **Listen:** Listen to the quietest and the loudest line: they should feel closer, with the words still breathing.

**Hear it** in the app's Teacher tab: Compression: a slow and a fast attack. With the slow attack the start of each kick and snare gets through and the drums keep their punch. The fast attack grabs it and the hits go soft and flat.

**Common mistakes**

- Judging the compressor at different loudnesses: louder sounds better. Match the level with the makeup gain first.
- Pulling the threshold down until there is more than 6 dB of gain reduction on a vocal: it sounds flat. Back it off.
- Starting with the fastest attack: the punch of each word is lost. Try a slower attack, then listen.

**Try it:** Put a compressor on a vocal. Turn the threshold down until the meter shows about 4 dB of reduction on the loudest words, then match the level and switch it off and on. *You'll know it worked when: The quiet words are easier to hear, the loud ones are not squashed, and the level did not change when you switched it.*

<details>
<summary>Check yourself: What does the threshold set?</summary>

- a) How fast the compressor reacts
- b) The level above which the compressor starts turning down
- c) How loud the output is

Answer: The level above which the compressor starts turning down. Only the part of the sound above the threshold is turned down, by an amount set by the ratio.

</details>

<details>
<summary>Check yourself: What is the makeup gain for?</summary>

- a) To make the compressor stronger
- b) To bring the level back up to match the uncompressed sound
- c) To fix the attack

Answer: To bring the level back up to match the uncompressed sound. Compression lowers the peaks; makeup gain restores the loudness so you can compare fairly.

</details>

**Read next:** [Compression in depth](Learn-reaper-mix) · [Parallel compression and compressing a group](Learn-reaper-mix)

## Compression in depth

The basic compressor step gave you the idea: turn the loud parts down so the quiet parts can be heard. This step is about the controls that change the **character**. Two compressors with the same ratio and threshold can sound completely different because of their attack and release.

**Attack** decides what happens to the start of a sound. With a slow attack (20 to 40 ms) the first bit of a drum hit or a plucked note passes before the compressor grabs, so the hit keeps its punch. With a fast attack (under 5 ms) the compressor flattens that first bit and the sound gets smoother, calmer and further back.

**Release** decides how fast the level comes back. Think of the song's pulse: if the release is so long that the sound is still turned down when the next beat arrives, the music seems to sag. If it is timed so the level recovers just before the next hit, the compressor breathes with the groove. Too fast a release on a bass can add a rough, buzzing edge.

Aim for the least gain reduction that does the job. A good compressor is one you notice only when you switch it off.

- **Knee**: how gradually the compressor starts working around the threshold. A hard knee switches on suddenly; a soft knee eases in, so it is harder to hear.
- **Makeup gain**: turns the whole sound back up after the compressor has turned the peaks down, so the loudness matches the bypassed sound.
- **Peak detection**: the compressor reacts to the instant peaks of the signal. Fast and exact; good for catching sudden spikes.
- **RMS detection**: the compressor reacts to the average level over a short time, which is closer to how loud we hear something. Smoother and more musical on voices and bass.
- **Auto release**: the compressor picks its own release time from the music, shorter after a quick hit and longer after a sustained sound.
- **Lookahead**: the compressor sees the signal a few milliseconds before it acts, so it can catch a peak from the very start. It adds a little delay.

| Control | Where to start | Why |
| --- | --- | --- |
| Lead vocal | ratio 3:1, attack 10-30 ms, release 50-150 ms or Auto, 2-6 dB of gain reduction | evens the words and keeps the consonants lively |
| Bass | ratio 4:1, attack 10-30 ms, release 50-150 ms (not too fast), 3-8 dB | the bass is usually the most uneven part; a very short release can distort low notes |
| Kick and snare | ratio 4:1, attack 20-40 ms, release 50-100 ms, 4-8 dB or more | a slow attack lets the hit through; a quick release is ready for the next beat |
| Acoustic guitar | ratio 3:1, attack 15-30 ms, release 100-200 ms, 2-5 dB | evens strumming without choking the pick attack |
| Knee | soft (a few dB wide) for a gentle, hidden effect; hard for a firmer, more obvious grip | a soft knee is the safer start |
| Makeup gain | match the level with the compressor bypassed | so you judge the sound and not the loudness |

**In REAPER**

1. FX → **ReaComp**: use the **Threshold**, **Ratio**, **Attack** and **Release** sliders, and **Knee size**.
2. ReaComp has an **Auto release** tick box and an **RMS size** control (a small value makes it follow peaks; a larger one, the average level).
3. Match the loudness with ReaComp's **Wet** slider (it sets the level of the compressed sound), or tick **Auto make-up** and check by ear against the bypassed sound, watching the gain-reduction meter.

> **Listen:** Match the loudness, then switch the compressor off and on. Does the start of each word or hit still come through? Does the level seem to recover before the next beat, or does the music sag?

**Hear it** in the app's Teacher tab: Compression: a slow and a fast attack. With the slow attack the start of each kick and snare gets through and the drums keep their punch. The fast attack grabs it and the hits go soft and flat.

**Hear it** in the app's Teacher tab: Gentle compression and over-compression. In B the chords dip every time the drums hit and swell back after: that is pumping. A is steadier and still holds together.

**Common mistakes**

- Setting a fast attack and release on everything: the sound goes flat and dull. Slow the attack down until the punch returns.
- Judging by loudness: the compressed version sounds better only because it is louder. Match the level with makeup gain first.
- Using 10 dB or more of gain reduction on a vocal 'to be safe': it sounds squashed and the breaths come up. Use 2 to 6 dB, and more than one gentle stage if needed.
- Leaving the release on a long, fixed time on a fast song, so the sound never recovers between beats.

**Try it:** Put a compressor on a drum loop or a strummed guitar. Set a ratio of 4:1 and a threshold that gives about 6 dB of gain reduction. Play it with the attack at its fastest, then at 30 ms, matching the level each time. *You'll know it worked when: You can describe the difference in your own words: with the slow attack the hits stand out more, with the fast attack they are smoother and further back.*

<details>
<summary>Check yourself: What does a slow attack (20 to 40 ms) do to a drum hit?</summary>

- a) It lets the first part of the hit through, keeping the punch
- b) It flattens the start of the hit
- c) It makes the hit quieter overall

Answer: It lets the first part of the hit through, keeping the punch. The compressor only grabs after the first few milliseconds, so the sharp start of the hit passes before the level is turned down.

</details>

<details>
<summary>Check yourself: What is a sensible amount of gain reduction on a lead vocal?</summary>

- a) 10 to 15 dB
- b) 2 to 6 dB
- c) None at all

Answer: 2 to 6 dB. That range evens out the words without squashing them. More than that usually sounds flat and brings up breaths and noise.

</details>

<details>
<summary>Check yourself: Why match the loudness before judging a compressor?</summary>

- a) The meter only works at equal loudness
- b) A louder sound tends to seem better, so the compressor wins by being louder
- c) Compressors make everything quieter

Answer: A louder sound tends to seem better, so the compressor wins by being louder. We hear louder as better. Makeup gain removes that bias, so you judge the change in sound itself.

</details>

**Read next:** [Compression: even out the loud and quiet](Learn-reaper-mix) · [Parallel compression and compressing a group](Learn-reaper-mix) · [Sidechain ducking](Learn-reaper-mix)

## Parallel compression and compressing a group

**Parallel compression** (also called New York compression) means mixing a heavily compressed copy of a sound under the untouched original. The original keeps its life and its peaks. The compressed copy raises the quiet details and adds weight and body. You get the strength of hard compression without the squashed feeling.

You build it in one of two ways. Either send the track to a return with a compressor on it, set 100% wet and squeezing hard (for example 8:1 or more, 10 to 20 dB of gain reduction), or duplicate the track, compress the copy and blend it in with its fader. It works well on drums, and on a lead vocal that needs more density.

**Group (bus) compression** is the other tool in this family. Put a compressor on a group of tracks (all the drums, or all the backing vocals) with a gentle setting, and the parts begin to behave like one instrument. This is the 'glue'. Use 1 to 3 dB of gain reduction, a ratio of 2:1 or 4:1, a slowish attack of 10 to 30 ms so the hits get through, and a release timed to the groove.

- **Parallel compression**: mixing a heavily compressed copy of a sound with the uncompressed original.
- **Glue**: the feeling that separate parts belong to one performance, usually from a gentle compressor on a group.
- **Bus compression**: a compressor placed on a group or bus so it reacts to the sum of the tracks. Also called group compression.
- **Blend**: the fader or knob level that sets how much of the processed copy you hear next to the dry sound.

| Control | Where to start | Why |
| --- | --- | --- |
| Parallel copy | ratio 8:1 or higher, attack 5-20 ms, release 50-150 ms, 10-20 dB of reduction | squeezed hard on purpose, because it is only blended in |
| Blend of the copy | start well below the dry sound, raise until the body appears, then back off a little | you should miss it when it goes, not notice it when it is on |
| Group (glue) compressor | ratio 2:1 or 4:1, attack 10-30 ms, release 0.2-0.4 s or matched to the groove, 1-3 dB | ties the parts together while the hits keep their punch |
| Group release | short enough that the level is back before the next beat | avoids a sagging, pumping feel |

**In REAPER**

1. Parallel: add a track, send the source to it (route button → Add new send), put **ReaComp** on the new track and set it hard; blend with its fader. Or use ReaComp's own **Wet** and **Dry** sliders on one track.
2. Start with the parallel track's fader all the way down and raise it until the part thickens; mute the parallel track to compare.
3. Group compression: put the tracks in a folder (select them, then Track menu → Move tracks to folder, choosing a new folder) and add **ReaComp** to the folder track.

> **Listen:** Blend the compressed copy slowly, at the same total loudness. The sound should gain body and detail without losing its transients. With a group compressor, listen for the parts moving together: the group should feel tighter, not smaller.

**Common mistakes**

- Blending the compressed copy so loudly that it is simply an over-compressed sound. Bring it down until the dry sound leads.
- Forgetting latency: if the copy runs through a plug-in that delays the sound, the two copies are late against each other and sound thin or phasey. Check that the copy lines up.
- Pushing a group compressor hard 'for glue' (6 dB or more of gain reduction is a lot): the group starts to sound squashed and pumping instead of glued. Start at 1 to 3 dB and go further only if you like what you hear.
- A fast attack on the drum group: the kick and snare lose their snap. Slow the attack to 10 to 30 ms.

**Try it:** Build a parallel drum compressor on a return: ratio 8:1 or higher, 10 to 15 dB of gain reduction, 100% wet. Start with the send down and raise it slowly while the drums play. *You'll know it worked when: There is a point where the drums sound bigger and fuller, with the cymbals and room sound lifted, and the original snap is still there. You can name the send level where it starts to feel crushed.*

<details>
<summary>Check yourself: In parallel compression, what are you blending?</summary>

- a) Two different songs
- b) A heavily compressed copy with the untouched original
- c) A loud and a quiet take of the same part

Answer: A heavily compressed copy with the untouched original. The compressed copy adds density and detail; the original keeps its dynamics and its peaks.

</details>

<details>
<summary>Check yourself: About how much gain reduction suits a gentle group (glue) compressor?</summary>

- a) 1 to 3 dB
- b) 10 to 15 dB
- c) 20 dB or more

Answer: 1 to 3 dB. Glue is subtle: just enough that the parts move together. Much more turns the group into a squashed mass.

</details>

<details>
<summary>Check yourself: Why use a slow-ish attack of 10 to 30 ms on a drum group?</summary>

- a) To let the front of each hit through
- b) To make the compressor quieter
- c) To remove the cymbals

Answer: To let the front of each hit through. A slower attack leaves the transients of kick and snare alone, so the group is tied together without losing its snap.

</details>

**Read next:** [Compression in depth](Learn-reaper-mix) · [Groups: mix the drums as one](Learn-reaper-mix) · [Sends, returns and groups](Learn-reaper-mix)

## Gates and expanders

A **gate** turns a sound off when it falls below a level you choose. It is the opposite of a compressor: where a compressor turns down what is loud, a gate turns down what is quiet. Its best use is on a track with something unwanted between the parts you want: the bleed from the hi-hat into a snare microphone, or the hum of an amp between notes.

An **expander** does the same job more gently. Instead of switching the sound completely off, it turns the quiet parts down by a ratio. The result is less obvious, and the sound seems to fade rather than stop.

Set the **threshold** just above the noise, so the unwanted sound is below it and the real notes are above it. Use a fast attack so the start of each hit is not cut, and a **release** that lets each hit ring out naturally. Never chop the tail of a drum or a note: it sounds like a mistake.

Be careful on vocals. A gate can cut quiet word endings and breaths, and the singer sounds unnatural. If the noise between phrases is the problem, it is usually better to edit the silence by hand (see `step:edit-breaths-noise`).

- **Gate**: an effect that turns the sound down, or off, when it drops below the threshold.
- **Expander**: a gentler gate: it turns quiet parts down by a ratio instead of cutting them off.
- **Hold**: how long the gate stays open after the sound falls below the threshold, so it does not flutter.
- **Floor (range)**: how far the gate turns the sound down when it closes. A floor of -10 dB is gentle; a very low floor is a full cut.
- **Bleed**: sound from one instrument leaking into another's microphone.
- **Hysteresis (return)**: a gap between the level that opens the gate and the level that closes it, to stop it chattering on and off.

| Control | Where to start | Why |
| --- | --- | --- |
| Threshold | just above the noise, below the quietest note you want | closes on the unwanted sound only |
| Attack | 0.1-2 ms (as fast as it will go without clicks) | the start of each hit stays whole |
| Hold | 20-100 ms | stops fast flutter on a quiet part |
| Release | 50-300 ms, longer for ringing sounds (toms, a kick) | lets the natural decay finish |
| Floor / range | start at about -10 to -20 dB, not fully off | a softer, less noticeable effect than a total cut |
| Return (hysteresis) | a few dB | prevents chattering when the level hovers near the threshold |

**In REAPER**

1. FX → **ReaGate**: set **Threshold** just above the noise, then **Attack**, **Hold** and **Release**.
2. Use its **Hysteresis** control if the gate chatters. ReaGate has no floor control: for a softer, partial gate, set the **Dry** slider to about -12 dB (so that much of the unprocessed sound leaks through when the gate is closed) and lower the **Wet** slider to about -2.5 dB so the open level stays the same.

> **Listen:** Solo the track and play it, then play it with the rest of the mix. In the mix, the bleed should be gone and every hit or note should keep its start and its natural ending. If a note's tail is chopped, loosen the gate.

**Common mistakes**

- Putting the threshold too high: soft notes and ghost notes are cut off. Lower it until they get through.
- A long hold or release that never closes, or a very short release that chops the decay: set the release by ear on the longest-ringing hit.
- Gating a vocal to remove breaths: it sounds unnatural. Edit the silence or turn the breaths down by hand instead.
- Using a total cut where a gentle floor would do: raise the floor (or use an expander) and the effect becomes invisible.

**Try it:** Take a drum or guitar track with noise between the hits. Put a gate on it and lower the threshold from the top until the hits are always open and the noise between them is shut. Then raise the floor to about -12 dB and listen again. *You'll know it worked when: You find a threshold where the noise disappears but every hit, even the quiet ones, is untouched, and the floor setting gives you a softer version of the same effect.*

<details>
<summary>Check yourself: Where should the threshold of a gate sit?</summary>

- a) Just above the noise, below the quietest note you want to keep
- b) At the loudest peak of the track
- c) As low as it will go

Answer: Just above the noise, below the quietest note you want to keep. The unwanted sound has to fall below the threshold, and the wanted notes have to stay above it.

</details>

<details>
<summary>Check yourself: What is the difference between a gate and an expander?</summary>

- a) An expander is louder
- b) A gate cuts off, an expander turns the quiet part down gradually
- c) A gate only works on vocals

Answer: A gate cuts off, an expander turns the quiet part down gradually. A gate can switch the sound fully off. An expander lowers it by a ratio, which sounds more natural and is harder to hear.

</details>

<details>
<summary>Check yourself: Why be careful gating a vocal?</summary>

- a) It makes the voice louder
- b) It can cut word endings and breaths, so the singer sounds unnatural
- c) Vocals don't make any sound

Answer: It can cut word endings and breaths, so the singer sounds unnatural. Quiet endings of words and natural breaths sit near the noise. Editing the silence by hand keeps them.

</details>

**Read next:** [Breaths, noise and the silence between phrases](Learn-reaper-editing) · [Compression in depth](Learn-reaper-mix)

## De-essing: soften the S's

After EQ and compression, "s" and "t" sounds can get sharp. A **de-esser** is a compressor that only listens to that hissy range and turns it down just for those moments.

HypnoMix's first pass also finds harsh S's and can soften them in a new copy of the recording, if you'd rather fix it at the source.

| Control | Where to start | Why |
| --- | --- | --- |
| Frequency | 5-8 kHz (find where the S's bite) | female voices often higher, male lower |
| Reduction | 3-6 dB, only on the S's | more makes a lisp |

**In REAPER**

1. FX → **ReaXcomp**: it splits the sound into bands (the numbered tabs). Drag the thin vertical lines between the bands (or set each band's top frequency) so that one band covers only about 5-9 kHz, where the S's are. Leave the other bands doing nothing: set their Ratio to 1:1 (or their Threshold all the way up). Then lower the threshold of the S band until only the S's turn down, and use **Solo current band** to hear that slice of the sound.

**Hear it** in the app's Teacher tab: De-essing. Listen to the hiss after each note in A. In B the S sounds are turned down, and the voice itself is untouched.

**Common mistakes**

- Reducing by more than 6 dB: the voice gets a lisp. Back it off and reduce only the worst S's.
- Setting the frequency by guess: find where the S's actually bite (often 5 to 8 kHz) by sweeping and listening.
- De-essing too early, before the EQ and compressor: they change how sharp the S's are. De-ess after them.

**Try it:** Find a vocal line with a sharp S. Set the de-esser's band near 6 kHz, then sweep it until the S sounds most bitten, and reduce 3 to 4 dB. *You'll know it worked when: The S's are softer while the rest of the voice is unchanged, and the words are still clear.*

<details>
<summary>Check yourself: What does a de-esser do?</summary>

- a) Turns down the hissy S sounds only
- b) Removes all high frequencies
- c) Adds sparkle

Answer: Turns down the hissy S sounds only. It is a compressor that listens only to the S range, so only those moments are turned down.

</details>

<details>
<summary>Check yourself: How much reduction is a good start?</summary>

- a) 3 to 6 dB, only on the S's
- b) 15 dB all the time
- c) None

Answer: 3 to 6 dB, only on the S's. That range softens harsh S's without a lisp.

</details>

**Read next:** `hypnomix deess` · [EQ: shape the tone](Learn-reaper-mix)

## Reverb on a send: a shared space

**Reverb** is the sound of a room: it puts a dry recording somewhere. Instead of a reverb on every track, put one on a **return** (send) track and send a little of each track to it, so everything sounds like it's in the same place, and one knob sets how much.

On a return, the reverb is set to 100% wet (only the room, none of the dry sound), and the send knobs decide how much of each track goes in. Less than you think: if you can clearly hear it, it's often too much.

- **Send**: a knob on a track that sends a copy of it to a return track.
- **Wet / dry**: the effect alone, or the original alone.
- **Decay**: how long the room rings.
- **Pre-delay**: a short gap before the room starts, which keeps the words clear.

| Control | Where to start | Why |
| --- | --- | --- |
| Dry/Wet (on the return) | 100% wet | the track's own sound stays on the track |
| Decay | 1.2-2 s | a room to a small hall |
| Pre-delay | 20-40 ms | keeps the vocal in front |
| Low cut / high cut on the reverb | 200 Hz / 8 kHz | a cleaner, darker room |
| Send from the vocal | start around -15 dB | raise until you just hear it, then back off a little |

**In REAPER**

1. Add a track (Ctrl+T / Cmd+T) and name it Reverb. Click its **FX** button and add **ReaVerbate** (or ReaVerb): set Wet to 0 dB and turn Dry all the way down, so the track plays only the room.
2. Drag from a track's route button (I/O) to the Reverb track to make a send (or click the route button, then Add new send → Reverb), then set its level.
3. Each send shows in the track's route window and as a small knob on its mixer strip: turn that one to set how much of the track goes into the room.

**Hear it** in the app's Teacher tab: A short and a long reverb. The short reverb makes a small room: close and clear. The long one makes a hall, and the notes wash into each other.

**Common mistakes**

- Too much send: the vocal moves back and the mix goes blurry. Lower it until you only notice the reverb when you mute it.
- Forgetting to set the return to 100% wet: the dry sound doubles and the balance changes.
- A long decay on a fast song: the tail runs into the next phrase. Shorten it.

**Try it:** Put a reverb on a return at 100% wet and send your lead vocal at a low level. Raise the send until you can clearly hear the reverb, then lower it until you can only just hear it. *You'll know it worked when: You can hear that the lower setting keeps the vocal in front while still giving it a space.*

<details>
<summary>Check yourself: Why set a return's reverb to 100% wet?</summary>

- a) The dry sound is already on the track
- b) It sounds louder
- c) It saves power

Answer: The dry sound is already on the track. The track keeps its own dry sound; the return supplies only the reverb, and the send sets the amount.

</details>

<details>
<summary>Check yourself: What does the decay time set?</summary>

- a) How long the reverb rings
- b) The gap before the reverb starts
- c) The size of the send

Answer: How long the reverb rings. Decay is the length of the tail. The gap before it begins is the pre-delay.

</details>

**Read next:** [Reverb kinds and pre-delay](Learn-reaper-mix) · [Sends, returns and groups](Learn-reaper-mix)

## Reverb kinds and pre-delay

Reverb comes in several kinds, and each suggests a different kind of space. A **room** is small and close, with a short decay: it adds life without a sense of distance. A **hall** is large and slow, with a long, smooth tail. A **plate** was originally a big sheet of metal that vibrated; it is bright, dense and flattering on voices and snares. A **spring** is the boingy sound of a guitar amp. A **chamber** is a real room built to ring nicely.

Reverb plug-ins work in one of two ways. **Algorithmic** reverbs calculate the sound with a recipe, so you can change the size and the decay freely. **Convolution** reverbs play back a recording of a real space (a church, a hall, a hardware unit), so they sound very real but are less flexible.

Three settings do most of the work. **Decay time** is how long the reverb rings. **Pre-delay** is a short gap before the reverb begins: it keeps the dry sound clear, so the words are not smeared. And on a return you shape the reverb with an **EQ**, because a bright, boomy reverb makes the whole mix muddy and harsh.

- **Room**: a small, short reverb that adds life without much distance.
- **Hall**: a large reverb with a long, smooth tail.
- **Plate**: a dense, bright reverb that began as a vibrating metal sheet; common on vocals and snares.
- **Spring**: a reverb made by springs, with a bouncy character; typical of guitar amps.
- **Chamber**: the sound of a real room built for reverb, with a natural, mid-sized tail.
- **Algorithmic reverb**: a reverb that calculates its sound with a recipe; very adjustable.
- **Convolution reverb**: a reverb built from a recording of a real space or device.

| Control | Where to start | Why |
| --- | --- | --- |
| Decay (room feel) | 0.4-0.8 s | adds life and closeness without washing things out |
| Decay (plate or hall on vocals) | 1.2-2.5 s: shorter for fast songs, longer for slow ones | the tail should fade before the next phrase begins |
| Pre-delay | 10-40 ms | keeps the dry sound clear at the front |
| Dry/Wet on a return | 100% wet | the track keeps its own dry sound; the send sets the amount |
| EQ on the return | low cut at about 200 Hz, tame the highs above about 8 kHz | stops mud and harshness in the reverb |

**In REAPER**

1. On a reverb track, add **ReaVerbate** (a simple algorithmic reverb) or **ReaVerb** (a convolution reverb); set the wet level at 0 dB and the dry off.
2. Add **ReaEQ** after it: a high-pass near 200 Hz and a gentle cut of the top.

> **Listen:** Compare a short and a long decay at the same send level. Then switch pre-delay between 0 and 30 ms: with pre-delay the voice should feel clearer and a little closer; without it, softer and further in.

**Hear it** in the app's Teacher tab: A short and a long reverb. The short reverb makes a small room: close and clear. The long one makes a hall, and the notes wash into each other.

**Hear it** in the app's Teacher tab: Pre-delay off and on. With none the reverb sits on top of each note and the voice sounds further away. With a little pre-delay the note comes first, then the space: clearer and closer.

**Common mistakes**

- A long decay on a busy, fast song: the tail never clears and the mix turns to mush. Shorten the decay until each phrase ends clean.
- No EQ on the return: the reverb adds low mud and bright hiss. Cut the lows near 200 Hz and soften the highs.
- Setting the reverb to 50% on a return: the dry sound is now doubled and the level changes in odd ways. On a return, use 100% wet.
- Using the same big hall on every part: the mix has no depth. Use a short room for the close parts and a longer plate for one or two.

**Try it:** On a lead vocal send, set a plate or room reverb on a return at 100% wet. First use a decay of about 0.6 s, then about 2 s, with pre-delay at 0 and then 30 ms. *You'll know it worked when: You can say which decay suits the song's tempo, and you hear that 30 ms of pre-delay keeps the words clearer.*

<details>
<summary>Check yourself: What does pre-delay do?</summary>

- a) Makes the reverb longer
- b) Leaves a short gap before the reverb starts, keeping the dry sound clear
- c) Removes the reverb's highs

Answer: Leaves a short gap before the reverb starts, keeping the dry sound clear. The reverb begins slightly after the dry sound, so the front of each word is not smeared by it.

</details>

<details>
<summary>Check yourself: What Dry/Wet setting belongs on a reverb on a return track?</summary>

- a) 0%
- b) 50%
- c) 100% wet

Answer: 100% wet. The track already carries the dry sound. The return carries only the reverb, and the send knob decides how much.

</details>

<details>
<summary>Check yourself: Why EQ the reverb return?</summary>

- a) To make the reverb quieter at every frequency
- b) To cut low mud and tame harsh highs in the reverb
- c) To make it stereo

Answer: To cut low mud and tame harsh highs in the reverb. Reverb adds energy across the spectrum. Cutting the lows near 200 Hz and softening the top keeps the mix clean.

</details>

**Read next:** [Reverb on a send: a shared space](Learn-reaper-mix) · [Sends, returns and groups](Learn-reaper-mix)

## Delay: echoes in time

A **delay** repeats the sound, in time with the song. A quiet eighth- or quarter-note echo on a return makes a vocal feel bigger without the wash of a reverb. Like the reverb, it lives on a return, 100% wet.

| Control | Where to start | Why |
| --- | --- | --- |
| Time | 1/4 or 1/8 note, synced to the tempo | the echoes fall on the beat |
| Feedback | 20-35% | two or three repeats |
| Filter | cut the lows and the highs of the echoes | so they sit behind the dry sound |

**In REAPER**

1. A second send track with **ReaDelay**: set the length in musical time (1/8 or 1/4).

**Hear it** in the app's Teacher tab: A slap delay and a tempo-synced delay. The slap is one quick echo that thickens the voice. The synced delay is set to a dotted eighth at 100 BPM (450 ms) and repeats a few times: in a song at that tempo the echoes would fall in the beat's own rhythm.

**Common mistakes**

- Echoes that bury the next line: lower the feedback or shorten the time.
- Delay time not set to the tempo: use a note value (sync) so the echoes fall on the beat.
- Unfiltered repeats that are as bright as the dry vocal: cut the highs and lows of the return.

**Try it:** Put a delay on a return, 100% wet and synced to an eighth note. Send a vocal to it at a low level and listen to where the echoes fall against the beat. *You'll know it worked when: The echoes land on the beat, and you can say the delay time in milliseconds at your tempo.*

<details>
<summary>Check yourself: What does feedback do on a delay?</summary>

- a) It sets how many repeats you hear
- b) It sets the delay time
- c) It makes the delay louder only

Answer: It sets how many repeats you hear. Part of the echo goes back into the delay, so each repeat is quieter than the last. More feedback means more repeats.

</details>

<details>
<summary>Check yourself: Why sync a delay to the tempo?</summary>

- a) So the echoes fall on the beat and fit the groove
- b) To make it quieter
- c) It is required by the DAW

Answer: So the echoes fall on the beat and fit the groove. Echoes that sit on note values support the rhythm instead of fighting it.

</details>

**Read next:** [Delay kinds and throws](Learn-reaper-mix) · [Cheat sheet: reverb and delay times from the tempo](Learn-reaper-cheats)

## Delay kinds and throws

There are three common kinds of **delay**. A **slap** is a single quick echo, 60 to 120 ms late: it thickens a voice or a guitar without sounding like an echo, a classic old-record sound. A **tempo-synced** delay repeats on a note value (a quarter, an eighth or a dotted eighth), so the echoes sit on the beat. A **ping-pong** delay bounces the echoes from side to side.

**Feedback** sets how many repeats you hear. Filter the repeats (cut the lows, soften the highs) so they sit behind the dry sound instead of competing with it.

A **throw** is a delay used on one word or note: usually the last word at the end of a line. You keep the send closed, then automate it open just for that word, so the echo repeats it into the space before the next line. It adds interest without cluttering the rest of the vocal.

To work out a time yourself: a quarter note in milliseconds is 60000 divided by the tempo in BPM. An eighth is half of that, and a dotted eighth is 0.75 of a quarter. At 120 BPM: quarter 500 ms, eighth 250 ms, dotted eighth 375 ms.

- **Slap**: a single short echo, about 60 to 120 ms late, used to thicken rather than to echo.
- **Tempo-synced delay**: a delay whose time follows the song's tempo, in note values.
- **Dotted eighth**: an eighth note lengthened by half: three sixteenths long, a classic delay time that makes a bouncy rhythm.
- **Ping-pong delay**: a delay where the repeats alternate between left and right.
- **Feedback**: how much of the echo is fed back in, which sets how many repeats you hear.
- **Throw**: a delay (or reverb) opened for just one word or note by automating the send, so that word echoes away.

| Control | Where to start | Why |
| --- | --- | --- |
| Slap | 60-120 ms, one repeat, little feedback | thickens without an obvious echo |
| Tempo-synced | 1/4, 1/8 or dotted 1/8 note | the echoes fall on the beat and fit the groove |
| Feedback | 15-35% (a few repeats) | enough to hear a tail, not enough to build up |
| Filter on the repeats | low cut near 200-300 Hz, high cut near 5-8 kHz | the echoes sit behind the dry sound |
| Dry/Wet on a return | 100% wet | the send level sets the amount |
| Throw | send turned all the way down (-inf) in general, raised only on the last word of a line | adds a moment of interest without clutter |

**In REAPER**

1. On a delay track, add **ReaDelay**: set the length in musical time (1/4, 1/8, dotted) and the feedback, and use its filters on the repeats.
2. For a throw, show the send's volume envelope (the send's envelope button on the routing display) and draw a short rise for one word.

> **Listen:** Compare a slap with a tempo-synced delay on the same voice, at the same send level. The slap should feel like a thicker voice, the synced delay like a rhythmic echo. Check that the echoes fade before the next line begins.

**Hear it** in the app's Teacher tab: A slap delay and a tempo-synced delay. The slap is one quick echo that thickens the voice. The synced delay is set to a dotted eighth at 100 BPM (450 ms) and repeats a few times: in a song at that tempo the echoes would fall in the beat's own rhythm.

**Common mistakes**

- Echoes that play on top of the next phrase: lower the feedback, or shorten the time, or use a throw rather than a constant delay.
- A delay time that is not synced to the tempo, so the repeats sit awkwardly against the beat. Use a note value, or calculate it from the BPM.
- Unfiltered repeats: they muddy the lows and make the echoes as bright as the dry vocal. Cut the lows and soften the highs of the return.
- A heavy delay on every line: the vocal gets cluttered. Save it for the end of a line.

**Try it:** Put a tempo-synced eighth-note delay on a return with about 25% feedback. Send a vocal to it at a low level, then automate the send open for the last word of one line only. *You'll know it worked when: The last word echoes away into the gap, the rest of the vocal stays clean, and you can say what the delay time is in milliseconds at your song's tempo.*

<details>
<summary>Check yourself: What is a quarter note in milliseconds at 100 BPM?</summary>

- a) 400 ms
- b) 600 ms
- c) 1000 ms

Answer: 600 ms. 60000 divided by 100 is 600 ms. An eighth is 300 ms and a dotted eighth is 450 ms.

</details>

<details>
<summary>Check yourself: What is a throw?</summary>

- a) A delay opened on one word at the end of a line, by automating the send
- b) A very long reverb
- c) A delay with 100% feedback

Answer: A delay opened on one word at the end of a line, by automating the send. The send stays closed for most of the song and opens for one word, so only that word echoes into the space after it.

</details>

<details>
<summary>Check yourself: Why filter the repeats of a delay?</summary>

- a) To make them louder
- b) So they sit behind the dry sound, without mud or harshness
- c) To change the tempo

Answer: So they sit behind the dry sound, without mud or harshness. Cutting the lows and softening the highs makes the repeats darker and smaller than the dry sound, so they support it.

</details>

**Read next:** [Delay: echoes in time](Learn-reaper-mix) · [Cheat sheet: reverb and delay times from the tempo](Learn-reaper-cheats) · [Sends, returns and groups](Learn-reaper-mix)

## Modulation: chorus, flanger, phaser and tremolo

**Modulation** effects use a slow wobble (an LFO, a low-frequency oscillator) to change something about a sound over time. Each is a different thing that wobbles, and all of them should be used in small amounts.

**Chorus** copies the sound and varies the pitch and timing of the copy slightly, so it sounds like several players. It thickens and widens a clean guitar or a synth. **Flanger** mixes in a very short delay that sweeps, giving a jet-like whoosh. **Phaser** sweeps a set of notches through the sound for a softer, swirling effect. **Tremolo** is simply the level going up and down, in time or not.

Two settings run through all of these: **rate** (how fast the sweep goes) and **depth** (how far it goes). Slow and shallow is subtle and useful; fast and deep is a special effect. Always check the mix in **mono**: a wide chorus can thin out or cancel when the speakers are summed, for instance on a phone.

- **Modulation**: a slow, repeating change applied to some property of a sound: pitch, delay, level or filter.
- **LFO**: low-frequency oscillator: the slow wobble that drives a modulation effect.
- **Chorus**: an effect that mixes in a slightly detuned, slightly delayed copy to thicken and widen a sound.
- **Flanger**: an effect that mixes in a very short, sweeping delay, for a whooshing, metallic sound.
- **Phaser**: an effect that sweeps notches through the sound for a soft, swirling movement.
- **Tremolo**: a regular rise and fall of the level.
- **Rate**: how fast the modulation moves.
- **Depth (amount)**: how far the modulation moves.

| Control | Where to start | Why |
| --- | --- | --- |
| Chorus rate | 0.2-1 Hz | a slow movement sounds natural; fast sounds like vibrato |
| Chorus depth / amount | small, about 10-30% | enough to thicken, not enough to hear the wobble |
| Chorus Dry/Wet | about 20-40% | you should feel the width, not hear the effect |
| Flanger / phaser rate | 0.1-0.5 Hz | a long, slow sweep; faster is a special effect |
| Flanger / phaser Dry/Wet | 20-50% | the sweep appears only in the mix of dry and wet |
| Tremolo rate | 3-7 Hz or synced to a note value | synced to the beat, it becomes a rhythmic pulse |
| Tremolo depth | 10-40% | a gentle pulse; 100% chops the sound on and off |

**In REAPER**

1. REAPER's own JS chorus, flanger and tremolo effects: in the FX browser, type **chorus**, **flang** or **tremolo** in the search box and add one of the 'JS:' entries.
2. Set a low rate and a small depth, and mix the effect in with its wet/dry control.

> **Listen:** Switch the effect on and off at the same loudness. It should add width or movement, not a visible wobble. Then press mono: the sound should stay full, not hollow.

**Common mistakes**

- Fast, deep settings that sound like a gimmick: slow the rate and cut the depth.
- A wide chorus on a bass: the bass loses weight in mono. Keep low parts unmodulated.
- Putting chorus on everything: the mix gets wide and vague. Use it on one or two parts that need width.
- Never checking in mono: some modulation effects cancel part of the sound when summed. Listen in mono before you finish.

**Try it:** Add a chorus to a clean guitar or a synth pad. Start with the Dry/Wet at 0% and bring it up while the song plays, then press mono and compare. *You'll know it worked when: You can find a setting where the part sounds wider and more full, with no wobble, and it still sounds solid in mono.*

<details>
<summary>Check yourself: What is tremolo?</summary>

- a) The pitch going up and down
- b) The level going up and down
- c) A very short delay that sweeps

Answer: The level going up and down. Tremolo changes the volume. Changing the pitch is vibrato, and a sweeping short delay is a flanger.

</details>

<details>
<summary>Check yourself: Which settings usually sound best for a subtle chorus?</summary>

- a) Slow rate, small amount, low Dry/Wet
- b) Fast rate, deep amount
- c) Maximum everything

Answer: Slow rate, small amount, low Dry/Wet. Subtle movement thickens the sound without a visible wobble. Fast and deep sounds like an effect.

</details>

<details>
<summary>Check yourself: Why check a modulation effect in mono?</summary>

- a) It makes it louder
- b) It is required by streaming services
- c) Parts of the sound can cancel when summed, leaving it thin

Answer: Parts of the sound can cancel when summed, leaving it thin. Wide effects rely on differences between left and right. On a mono speaker those differences can cancel.

</details>

**Read next:** [Sends, returns and groups](Learn-reaper-mix) · [Masking: making room](Learn-reaper-mix)

## Saturation: warmth and weight

**Saturation** adds a little gentle distortion, the way tape and old gear did. A touch makes a bass or vocal feel thicker and helps it come through on small speakers. Blend it in; you should miss it when it's off rather than notice it when it's on.

| Control | Where to start | Why |
| --- | --- | --- |
| Amount | 15-30% | a touch: the amount is the whole control, so start low |
| Track fader | lower it until the track is as loud as with the effect bypassed | louder always sounds better, so compare at the same level |

**In REAPER**

1. Click the bass or vocal track's **FX** button, type **saturation** in the search box and add **JS: Saturation**, after ReaComp in the chain.
2. Set Amount to about 20%. Switch it off and on with the tick box beside its name in the FX chain list, and lower the track's fader until both sound equally loud.

**Hear it** in the app's Teacher tab: Clean and saturated. At the same loudness, the saturated one is a little thicker and has more bite, because it has added harmonics. It is pushed a bit so you can hear it: in your own mix a touch is enough, and too much turns into fuzz.

**Common mistakes**

- Too much drive: the sound becomes gritty and harsh. Lower it until you only notice it when you switch it off.
- Not matching the level: saturation adds loudness, and louder sounds better. Lower the output to match.
- Saturating a bass and then judging only on large speakers: check on small ones, where the extra harmonics help.

**Try it:** Put a saturator on a bass or a vocal. Raise the drive by a few dB with the output turned down to keep the loudness equal, then toggle it on and off. *You'll know it worked when: With the loudness matched, the sound is thicker or more present, and still clean.*

<details>
<summary>Check yourself: What does saturation add?</summary>

- a) Gentle distortion that adds harmonics
- b) Reverb
- c) A delay

Answer: Gentle distortion that adds harmonics. The extra harmonics make a sound feel thicker and help it come through on small speakers.

</details>

<details>
<summary>Check yourself: How should you set the Dry/Wet of a saturator?</summary>

- a) Blend it in, usually 20 to 40%
- b) Always 100%
- c) Always 0%

Answer: Blend it in, usually 20 to 40%. A light blend adds warmth without replacing the clean sound.

</details>

**Read next:** [EQ: shape the tone](Learn-reaper-mix)

## Sidechain ducking

Normally a compressor listens to the sound it is compressing. With **sidechain**, it listens to a different track instead. The compressor turns down its own track whenever the other track is loud. This is **ducking**.

Common uses: duck the bass under the kick, so the two stop fighting for the same low frequencies; duck a pad or a guitar under the vocal, so the words are clearer; duck a reverb or delay tail under the vocal, so it blooms in the gaps between words. Used lightly, you hear a cleaner mix, not an effect. Used hard, you hear the pumping of dance music.

Set it up like this: put a compressor on the track to be ducked (the bass), switch on the compressor's sidechain, and choose the trigger (the kick) as its input. Then use a fast attack, a release matched to the groove so the level has returned by the next beat, and bring the threshold down until the gain reduction is 2 to 6 dB.

- **Sidechain**: an extra input on a compressor that tells it what to listen to, instead of the sound it processes.
- **Ducking**: turning one sound down while another is playing.
- **Trigger**: the track the compressor listens to, for example the kick.
- **Pumping**: an obvious rising and falling of the level, caused by heavy or badly timed ducking or compression.

| Control | Where to start | Why |
| --- | --- | --- |
| Attack | 0-5 ms (fast) | the duck starts with the kick |
| Release | set to the groove: the level should be back before the next kick, often 80-250 ms | too long and the bass never recovers; too short and it clicks or distorts |
| Ratio | 4:1 or higher | firm, so the duck is clear |
| Gain reduction (kick and bass, clarity) | 2-4 dB | kick and bass stop clashing, with no audible pumping |
| Gain reduction (dance pump) | 6 dB or more | an obvious pumping effect, only if you want it |
| Vocal ducking a reverb or delay | about 3 dB, attack about 10 ms, release 200-400 ms | the tail steps back for the words and returns in the gaps |

**In REAPER**

1. On the track to be ducked (the bass), click its route button and set its track channels to 4.
2. On the trigger track (the kick), route button → **Add new send** → the bass track, and set the send's audio channels to go to 3/4 of the bass track.
3. Put **ReaComp** on the bass and set **Detector input** to **Auxiliary Inputs**. Set a fast attack, a release matching the groove, and lower the threshold until the gain-reduction meter on ReaComp's right shows 2 to 6 dB on each kick.

> **Listen:** Play the kick and bass together and switch the ducking on and off at the same loudness. The kick should be clearer, and the bass should still feel full and steady. If you can hear the level pumping, reduce the depth or shorten the release.

**Hear it** in the app's Teacher tab: A bass ducking under the kick. In A the bass and the kick pile up and the kick gets lost. In B the bass dips every time the kick hits, so the kick is clear and the mix pumps in time. This duck is exaggerated so you can hear it: for clarity in a real mix, 2 to 4 dB of ducking is plenty.

**Common mistakes**

- Too much ducking (more than 6 dB) on a clarity job: the bass vanishes with every kick. Back the threshold off.
- A release that is longer than the gap between kicks: the bass never recovers. Shorten it until the level is back on time.
- A very fast release on a low bass: the gain change bends each cycle and sounds like distortion. Lengthen it.
- Choosing the wrong source in the sidechain chooser, or leaving the sidechain switched off: nothing ducks. Check that the meter moves with the kick.

**Try it:** Put a compressor on a bass track, switch on its sidechain with the kick as the trigger, and lower the threshold until you see 3 dB of gain reduction on each kick. Then try the release at 80, 150 and 250 ms. *You'll know it worked when: You find a release where the bass is back at full level before the next kick, and the kick and bass are clearer without audible pumping.*

<details>
<summary>Check yourself: In sidechain compression, what does the compressor listen to?</summary>

- a) The sound it is processing
- b) A different track you choose
- c) The master output only

Answer: A different track you choose. That is what makes it a sidechain: the trigger track, not the processed track, controls the gain reduction.

</details>

<details>
<summary>Check yourself: Which release is right for kick-triggered ducking?</summary>

- a) One that lets the level return before the next kick
- b) The longest available
- c) Zero

Answer: One that lets the level return before the next kick. If the level has not returned by the next kick the bass sags, and an extremely short release can distort low notes.

</details>

<details>
<summary>Check yourself: About how much ducking suits a 'clarity' job on the bass?</summary>

- a) 2 to 4 dB
- b) 12 to 20 dB
- c) None, just EQ

Answer: 2 to 4 dB. That is enough to clear space for the kick without an audible pumping effect.

</details>

**Read next:** [Compression in depth](Learn-reaper-mix) · `hypnomix sidechain` · `hypnomix duck`

## Sends, returns and groups

A **send** is a knob on a track that sends a copy of it to another track, called a **return** (or an aux or effects track). Why use one shared reverb or delay instead of one on every track? It glues the mix, because everything sits in the same space. It uses less computer power, and you have one place to change the sound for the whole song.

A send can be **post-fader** or **pre-fader**. Post-fader (the usual choice) means the amount sent follows the track's fader: turn the track down and its reverb goes down with it. Pre-fader sends the same amount whatever the fader does, which is handy for an effect you want to keep when the dry sound is faded away, or for a headphone mix.

A **group** (a bus) is different. Several tracks are summed into one track, so you can control and process them together: turn all the drums down with one fader, or put one compressor on the whole kit. Sends are for effects; groups are for tracks that belong together.

- **Send**: a knob on a track that sends a copy of its sound to another track.
- **Return (aux track)**: a track that receives sends and carries an effect, usually 100% wet.
- **Bus**: a track that sums several signals into one so they can be controlled together.
- **Group**: tracks combined into one for a shared fader and shared effects.
- **Pre-fader / post-fader**: a send taken before or after the track's fader.

| Control | Where to start | Why |
| --- | --- | --- |
| Reverb and delay returns | effect at 100% wet | the track keeps its own dry sound |
| Send type | post-fader for most effects | the effect follows the track's level |
| Send level to start | low (around -15 to -20 dB for a vocal reverb), raise until you just hear it | most reverb is used too loudly |
| Drums or backing vocals | put them in a group | one fader, shared processing, one place to treat them |

**In REAPER**

1. Make a new track for the effect. On a source track, click its **route** button and add a send to the effect track (or drag from the route button to it).
2. Each send has a mode menu to set pre-fader or post-fader. Group tracks into a folder (select them, then Track menu → Move tracks to folder, choosing a new folder): the folder track is the bus.

> **Listen:** Turn the shared reverb send up and down while the whole song plays. All the tracks should sound as if they are in the same room, and the dry sounds should stay in front.

**Common mistakes**

- Leaving the return's effect at 50% wet: the dry sound doubles and the levels get confusing. Set a return to 100% wet.
- Sending too much: the mix gets distant and blurry. Lower the sends until you only feel the effect.
- Using a pre-fader send by mistake, then pulling the fader down and hearing the reverb stay: switch to post-fader.
- Putting effects on a group that should be on a return, or the other way round: ask whether you need to treat tracks together (a group) or share a space (a return).

**Try it:** Create one reverb return. Send your vocal, a guitar and a snare to it at low levels. Then take the reverb off the individual tracks if they have one. *You'll know it worked when: The tracks share a believable room and you can change the whole mix's space with one control, with no extra reverb on any track.*

<details>
<summary>Check yourself: Why use one shared reverb on a return instead of one on each track?</summary>

- a) It sounds worse, but it is cheaper
- b) It glues the mix into one space, saves computer power and gives one place to adjust
- c) Reverbs only work on returns

Answer: It glues the mix into one space, saves computer power and gives one place to adjust. All the tracks share the same room, and only one reverb runs.

</details>

<details>
<summary>Check yourself: What does a post-fader send do when you pull the track's fader down?</summary>

- a) The effect level goes down with it
- b) The effect level stays the same
- c) The effect switches off at once

Answer: The effect level goes down with it. A post-fader send takes the signal after the fader, so a quieter track sends less.

</details>

<details>
<summary>Check yourself: What is the main job of a group (bus)?</summary>

- a) To add reverb
- b) To record audio
- c) To sum several tracks so they can be controlled and processed together

Answer: To sum several tracks so they can be controlled and processed together. A group has one fader and one set of effects for all its tracks.

</details>

**Read next:** [Reverb on a send: a shared space](Learn-reaper-mix) · [Delay: echoes in time](Learn-reaper-mix) · [Groups: mix the drums as one](Learn-reaper-mix)

## Groups: mix the drums as one

Once you have several drum or backing-vocal tracks, put them in a **group** (a bus): their sound comes together on one track, with one fader and one set of effects. Turning the whole drum kit down a little becomes one move.

**In REAPER**

1. Select the tracks, then use the **Track** menu → **Move tracks to folder** and pick a new folder (or run the action 'Track: Move tracks to new folder' from the Actions list): the folder track is the bus.

**Common mistakes**

- Putting reverb on the group when a return would do: a group is for treating tracks together, a return is for a shared space.
- Forgetting that the group's fader sits on top of the tracks' own faders: a mix that was balanced can shift. Re-check the balance after grouping.
- Heavy processing on the group, which hides problems in individual tracks. Fix those first.

**Try it:** Group your drum tracks. Turn the group fader down 2 dB, then put a Glue Compressor or Compressor on the group with 1 to 2 dB of reduction. *You'll know it worked when: One fader controls the whole kit, and with a gentle group compressor the drums feel tighter together.*

<details>
<summary>Check yourself: What is a group (bus) for?</summary>

- a) Controlling and processing several tracks together
- b) Recording audio
- c) Adding reverb to one track

Answer: Controlling and processing several tracks together. Their sounds are summed on one track, which has one fader and one set of effects.

</details>

<details>
<summary>Check yourself: Which is best for sharing one reverb across many tracks?</summary>

- a) A group
- b) A return track with sends
- c) A separate song

Answer: A return track with sends. Sends let each track decide how much goes in. A group would send them all in equally, along with the dry sound.

</details>

**Read next:** [Sends, returns and groups](Learn-reaper-mix) · [Parallel compression and compressing a group](Learn-reaper-mix)

## A vocal chain, step by step

The vocal is the part everyone listens to first, so it gets the most care. A **chain** is the list of effects on the track, in order. There is no single right chain, but there is a sensible order, and each step has a reason.

Start before the effects. Fix problems at the source: edit out clicks and loud breaths, even out the loud and quiet words with **clip gain** (turning single words or phrases up or down by hand), and soften the worst S sounds by hand or with a copy of the clip. A compressor can't fix what you can fix with a fader.

Then build the chain one step at a time. Add one effect, set it, switch it on and off at the same loudness, and keep it only if the voice sounds better, not just louder. Keep it natural: if you hear the processing, you have gone too far.

- **Clip gain**: turning one clip, word or phrase up or down before it reaches any effect.
- **Gain riding**: moving the fader up and down by hand, or with automation, so quiet words come forward and loud ones sit back.
- **Plate reverb**: a reverb that imitates a large metal sheet: bright, dense and smooth, popular on vocals.
- **Slap delay**: a single short echo, about 60-120 ms, that thickens a sound without a clear repeat.
- **Vocal chain**: the effects on a vocal track, in the order the sound passes through them.

| Control | Where to start | Why |
| --- | --- | --- |
| 1\. Source fixes | edits, clip gain, hand de-essing | problems are cheapest to fix before any effect makes them louder |
| 2\. Low cut | 80-120 Hz, 12 dB per octave | removes stand rumble and plosive thumps |
| 3\. Cut mud or boxiness | a narrow cut of 2-4 dB between 200 and 500 Hz, only if it sounds boxy | cutting first keeps the compressor from reacting to the mud |
| 4\. Compression | 2:1 to 4:1, attack 10-30 ms, release 50-150 ms, 3-6 dB of gain reduction | evens out the line; slower attack keeps the words lively |
| 5\. De-ess | 5-8 kHz, 3-6 dB on the S's only | compression can bring the S's forward, so de-ess after it |
| 6\. Presence and air | +1 to +2 dB wide at 3-5 kHz; a shelf above 10 kHz, +1 to +2 dB | clarity last, once the tone is controlled |
| 7\. Sends | plate reverb 1.2-2 s, pre-delay 20-40 ms; slap or 1/8-note delay, 20-35% feedback; each with its own EQ (low cut about 200 Hz, high cut about 8 kHz) | the vocal sits in a space without getting muddy |
| Optional: a second compressor | parallel, or a gentle one for glue | adds density only if the first pass left the line uneven |

**In REAPER**

1. Click the track's **FX** button and add, in this order: **ReaEQ** (low cut and mud cut), **ReaComp**, **ReaXcomp** (as the de-esser, see `step:deess`), then a second **ReaEQ** for presence and air.
2. Make a track for the reverb (**ReaVerbate**) and one for the delay (**ReaDelay**), each 100% wet with a **ReaEQ** after it, and send the vocal to both (route button → Add new send).
3. Clip gain is the item volume (right-click the item → Item properties, or its volume handle); drawn moves are Volume envelopes (the track's envelope button → Volume).

> **Listen:** After each step, switch the new effect off and on at the same loudness. Ask one question: does the voice sound clearer and more even, or only processed? At the end, check the vocal against the whole band, not soloed.

**Hear it** in the app's Teacher tab: De-essing. Listen to the hiss after each note in A. In B the S sounds are turned down, and the voice itself is untouched.

**Common mistakes**

- Adding every effect at once, then not knowing which one helped. Add one at a time and keep only what you can hear helping.
- Compressing hard to fix uneven words. Even out the loud and quiet words with clip gain first; the compressor then has less to do. Use fader rides after it for what is still uneven.
- Putting the reverb on the vocal track itself, so the room can't be shaped. Use sends, and give the return its own EQ.
- Boosting presence and air before taming the mud, so the boost only makes the voice harsh. Cut first, boost last.

**Try it:** Take one lead vocal. Build the chain in the order above, one effect at a time, and each time bypass it and compare at the same loudness. Delete any step you can't hear helping. *You'll know it worked when: Your finished chain has fewer steps than the list, every step is one you could defend by ear, and the vocal sounds natural.*

<details>
<summary>Check yourself: Why put the de-esser after the compressor?</summary>

- a) Compression can bring the S's forward, so the de-esser catches them afterwards
- b) A de-esser always has to be the last effect of all
- c) It makes the compressor quieter

Answer: Compression can bring the S's forward, so the de-esser catches them afterwards. Turning the loud parts down and the whole track up (makeup gain) lifts the S's. De-essing after that deals with them at the level you will actually hear.

</details>

<details>
<summary>Check yourself: Where does a problem such as a loud breath best get fixed?</summary>

- a) With a stronger compressor
- b) At the source: by editing or clip gain, before any effect
- c) With extra reverb

Answer: At the source: by editing or clip gain, before any effect. A fader or an edit fixes it exactly where it is. A compressor treats everything near it and can make the problem louder.

</details>

<details>
<summary>Check yourself: You boost presence and the voice gets harsh. What is the likely cause?</summary>

- a) The reverb is too long
- b) Mud or harshness was left in below it; cut first, then boost a little
- c) The low cut is too low

Answer: Mud or harshness was left in below it; cut first, then boost a little. A boost raises everything in that range, including a build-up you had not cut. Cut first, boost last, in small steps.

</details>

**Read next:** [Low cuts: clear the mud first](Learn-reaper-mix) · [Compression: even out the loud and quiet](Learn-reaper-mix) · [De-essing: soften the S's](Learn-reaper-mix) · [Reverb on a send: a shared space](Learn-reaper-mix)

## Lead vocal and harmonies: stacks, levels and width

A **stack** is a lead vocal with doubles and harmonies behind it. The lead carries the words and the melody; the others support it. A good stack sounds like one big voice with the lead on top, not like several singers competing.

Keep the lead in the centre. Put the harmonies and doubles behind it in level, and out to the sides in pairs. A common start is harmonies **3-6 dB under the lead**, and upper harmonies about **1.5 dB under the melody part below them**. No part should be louder than the part below it unless you chose that on purpose, because the ear follows the highest, loudest line and will start to hear it as the tune.

Keep it human. Gentle timing and tuning work on the stack is fine, but leave a little looseness: tuned and aligned to perfection, a stack turns thin and robotic. HypnoMix proposes, you decide, and every tool writes a new file.

- **Double**: the lead line sung a second time, panned out to the side to thicken it.
- **Harmony**: a part sung at another pitch, usually a third, a fifth or an octave away, to support the lead.
- **Stack**: all the vocal parts of a song together: the lead, doubles and harmonies.
- **Mirrored pair**: two parts panned the same distance left and right, so the stack stays balanced.

| Control | Where to start | Why |
| --- | --- | --- |
| Lead vocal | pan centre | the anchor of the song |
| Harmonies | 3-6 dB under the lead | support, not competition |
| Upper harmonies | about 1.5 dB under the melody part below them | keeps the ear on the tune |
| Doubles and harmonies | pan in mirrored pairs, 30-70% each side | balance and width, with the lead still clear |
| Wide or narrow | narrow in a verse, wider in a chorus | the chorus opens up; check it in mono too |
| Tuning and timing | gentle: only the notes that are clearly off, only partway | keeps the human feel |

**In REAPER**

1. Give each part its own track, drag them into a folder track (see `step:groups`) and set each volume against the lead.
2. Pan in mirrored pairs on the track pan knobs, and check mono by clicking the **Mono** button on the master strip in the Mixer (or by using a mono-sum plug-in) on and off.

> **Listen:** Play the verse and the chorus at the same loudness. The lead should be clearly on top, the harmonies should be felt rather than picked out, and the whole stack should still sound like one voice in mono.

**Hear it** in the app's Teacher tab: Mono against wide. In mono the sound sits in the middle and is narrow. Wide spreads the chords across your speakers. A mix should still work in mono.

**Common mistakes**

- A harmony louder than the part below it, so it takes over the tune. Bring it down until the lead leads again.
- Panning every part hard left and right: the lead sounds small in the middle. A good start is 30-70% on each side; go wider only when the centre still sounds full.
- Tuning and aligning every part to perfection, which makes the stack thin and robotic. Fix only what is clearly off and only partway.
- Setting the levels by listening to one line. Check the whole song: a part that is right in the verse can be too loud in the last chorus.

**Try it:** Take a lead and two harmonies. Set the lead alone first, then bring each harmony up until you just notice it, then back it off 1 dB. Pan the harmonies in a mirrored pair and switch to mono. *You'll know it worked when: The harmonies are sitting 3-6 dB under the lead, the lead is still easy to follow in mono, and no part is louder than the part below it.*

<details>
<summary>Check yourself: How loud should an upper harmony sit against the melody part below it?</summary>

- a) Louder, so it is heard
- b) About 1.5 dB under it
- c) As quiet as possible, 15 dB under

Answer: About 1.5 dB under it. Slightly under keeps the ear on the melody. Much quieter and the harmony stops doing its job.

</details>

<details>
<summary>Check yourself: Where do you put the lead vocal?</summary>

- a) Hard left
- b) Wherever the harmonies are
- c) In the centre

Answer: In the centre. The lead is the anchor. Doubles and harmonies go out to the sides in mirrored pairs.

</details>

<details>
<summary>Check yourself: Your harmonies are perfectly aligned and tuned and the stack sounds thin. What is a good first move?</summary>

- a) Ease the correction back: less strength, only the notes that are clearly off
- b) Add more reverb
- c) Pan them to the centre

Answer: Ease the correction back: less strength, only the notes that are clearly off. Small differences in timing and pitch are what make several voices sound like several voices. Keep a little of that.

</details>

**Read next:** [Balance and pan first](Learn-reaper-mix) · [Groups: mix the drums as one](Learn-reaper-mix) · `hypnomix vocallevel` · `hypnomix vocalign`

## Drums: kick, snare and the rest

A drum kit is several instruments, each with a job. The **kick** is the weight, the **snare** is the backbeat, the **toms** are fills, and the **hi-hat** is the pulse. The mix starts with the question 'what is each one for?'

Level and pan follow that. Kick and snare sit in the centre and carry the beat. The hi-hat and toms are panned a little the way a listener in front of the kit hears them, or the other way round if you want the drummer's view. Hi-hats are bright and can poke out of the mix, so keep them behind the snare.

If the drums are **samples** (a drum machine, a drum plug-in), they come clean: EQ only to place them. If they are **recordings** of a real kit, each microphone also picks up the rest of the kit (**bleed**), and microphones on the same drum can cancel each other. Check the phase before you EQ.

- **Kick**: the bass drum: the low thump and the click of the beater.
- **Snare**: the drum on the backbeat, with a body and a crack.
- **Tom**: a drum between the kick and the cymbals, used for fills.
- **Hi-hat**: a pair of small cymbals played with a stick or a foot pedal, usually the steady pulse.
- **Close mic**: a microphone placed near one drum, to record mostly that drum.
- **Bleed**: the sound of other drums in a close mic.

| Control | Where to start | Why |
| --- | --- | --- |
| Kick: low cut | 30 Hz (very low) | removes only what speakers can't play |
| Kick: mud cut | -2 to -4 dB at 250-400 Hz | clears the boxiness |
| Kick: click | +1 to +3 dB at 2-5 kHz | the beater, so it speaks on small speakers |
| Snare: body | 150-250 Hz, +1 to +2 dB if thin | weight |
| Snare: crack | 2-5 kHz, +1 to +3 dB | the attack that cuts through guitars |
| Snare: compression | 3:1-4:1, attack 10-30 ms, 3-6 dB | a slower attack lets the crack through; the compressor lengthens the sustain |
| Toms | low cut 60-100 Hz; cut 200-400 Hz if boxy; gate if there is bleed | weight without the ring of the others |
| Hi-hat | low cut 300-500 Hz; roll off above 12 kHz if it hisses; pan 20-40% | keeps it light, behind the snare |

**In REAPER**

1. Click the track's **FX** button and add **ReaEQ**, with a **High Pass** band near 30 Hz, a bell cut near 300 Hz and a bell boost near 3 kHz for the kick.
2. Put **ReaComp** on the snare with the attack at 10-30 ms, so the stick's hit gets through before it turns down.
3. Pan the tracks on their pan knobs. For two snare mics, click the track's phase invert button (Ø on the track or mixer strip, or **Invert phase** in its Route window) on the bottom mic and compare.

> **Listen:** Play the drums with the rest of the song at the same loudness. The kick should be felt and clear, the snare should land on the beat without hiding the vocal, and the hi-hat should be there without anyone noticing it.

**Hear it** in the app's Teacher tab: Compression: a slow and a fast attack. With the slow attack the start of each kick and snare gets through and the drums keep their punch. The fast attack grabs it and the hits go soft and flat.

**Common mistakes**

- Boosting the kick's low end instead of cutting its mud: it gets bigger in the solo and boomy in the mix. Cut 250-400 Hz first.
- Adding a lot of top to the hi-hat until it fizzes. Lower it a decibel and cut the low end instead.
- Not checking the phase between the top and bottom snare mics: the snare sounds thin. Flip the polarity of one mic and keep whichever sounds fuller.
- Treating samples like recordings: clean samples need little EQ. Place them by level and pan first.

**Try it:** Take a kick and a snare. Cut the kick's mud at 300 Hz by 3 dB, then boost its click at 3 kHz by 2 dB. On the snare, compress with a slow attack, then a fast one, and compare. *You'll know it worked when: The kick sounds tighter and clearer in the full mix, and you can hear the snare's crack stay with the slow attack and fade with the fast one.*

<details>
<summary>Check yourself: Where is the mud on a kick drum, usually?</summary>

- a) About 250-400 Hz
- b) About 8-12 kHz
- c) Below 30 Hz

Answer: About 250-400 Hz. A cut of a few decibels there takes out the boxy sound without losing the thump or the click.

</details>

<details>
<summary>Check yourself: Why does a slower compressor attack help a snare?</summary>

- a) It makes the snare quieter
- b) It lets the first crack through before the compressor turns it down
- c) It removes the bleed

Answer: It lets the first crack through before the compressor turns it down. The attack time is how long the compressor waits before turning down. A slower attack lets the start of the hit pass, so the crack stays.

</details>

<details>
<summary>Check yourself: The snare sounds thin when the top and bottom mics play together. What do you check?</summary>

- a) Their pan positions
- b) Their polarity: flip one and compare
- c) The room reverb

Answer: Their polarity: flip one and compare. The two mics face each other, so they can cancel. Flipping the bottom mic's polarity often brings the body back.

</details>

**Read next:** [Low cuts: clear the mud first](Learn-reaper-mix) · [Cut before you boost](Learn-reaper-mix) · [Gates and expanders](Learn-reaper-mix) · [Groups: mix the drums as one](Learn-reaper-mix)

## Overheads, room mics and the drum group

On a recorded kit, the **overheads** are microphones above the drums. They carry the cymbals and the picture of the whole kit. The **room mics** are further away, and they carry the size of the space. Together they tell the listener how big the kit is and where it sits.

Compress the room mics hard and the sound gets fat: the tails of the room come up and the kit sounds bigger. Blend them in under the close mics until the kit feels wide, then stop.

Send all the drum tracks to a **drum bus** (a group) and treat the kit as one instrument: a gentle glue compressor, an EQ, perhaps a little saturation. A second, heavily crushed copy blended in underneath (**parallel compression**) adds weight without squashing the main sound.

- **Overheads**: microphones above the kit that pick up the cymbals and the whole kit.
- **Room mics**: microphones placed some distance from the kit to pick up the sound of the room.
- **Drum bus**: one track that all the drum tracks are sent to, so they share effects and one fader.
- **Glue compression**: light compression on a group, 2-4 dB, that makes the parts sound like one.

| Control | Where to start | Why |
| --- | --- | --- |
| Overheads: low cut | 150-250 Hz | the kick and snare have their own mics |
| Room mics: compressor | 4:1 or higher, fast attack, 6-10 dB of gain reduction | brings up the room's tail for a fat sound |
| Room mics: level | blended in until the kit feels wide, usually well under the overheads | size, not mess |
| Drum bus: glue compressor | 2:1-4:1, slow attack 10-30 ms, auto or medium release, 2-4 dB | holds the kit together |
| Drum bus: EQ | a gentle shape, 1-2 dB | tone for the whole kit |
| Drum bus: saturation | a little, blended in | warmth and weight |
| Parallel crush | a copy on a send, heavily compressed, blended in underneath | density with the punch kept |

**In REAPER**

1. Select the drum tracks, then right-click one of them → **Move tracks to folder** → **New folder track** (see `step:groups`). Put **ReaComp** and **ReaEQ** on the folder track.
2. Overheads: **ReaEQ**, band 1 as a high-pass at about 200 Hz. Room mics: **ReaComp** with a fast attack and 6-10 dB of gain reduction.
3. For parallel compression, send the folder to a track with a heavily set **ReaComp**.

> **Listen:** Switch the room mics in and out at the same loudness: the kit should get bigger and more present, not messier or more distant. Check that the overheads and the close mics together don't thin the sound.

**Hear it** in the app's Teacher tab: Two mics: adding and cancelling. Two mics on one voice. In A they add up and it sounds full. Flip one and B goes thin and quiet, because the mics cancel each other. Loudness is not matched on purpose.

**Common mistakes**

- Too much room: the drums wash out and lose their punch. Bring the room mics down until the close mics are clear again.
- Skipping the phase check between the overheads and the close mics: the kit sounds thin. Flip one polarity and compare, or nudge the tracks in time.
- A drum bus compressor with a fast attack: the transients vanish. Use 10-30 ms.
- Setting the parallel track as loud as the original. Blend it in underneath and listen for weight, not squash.

**Try it:** On a recorded kit, bring up the overheads under the close mics. Flip the overheads' polarity and listen. Then add the room mics, compress them hard, and blend them in. *You'll know it worked when: You can say which polarity is fuller, the kit sounds bigger with the room mics in, and the drums still punch.*

<details>
<summary>Check yourself: What does compressing the room mics do?</summary>

- a) Removes the cymbals
- b) Brings up the room's tail so the kit sounds fatter
- c) Makes the kick louder

Answer: Brings up the room's tail so the kit sounds fatter. Heavy compression turns the loud hits down and lets the quiet room sound come up behind them.

</details>

<details>
<summary>Check yourself: Why low-cut the overheads at 150-250 Hz?</summary>

- a) The kick and snare already have close mics for their low end
- b) Cymbals have no high frequencies
- c) It makes them wider

Answer: The kick and snare already have close mics for their low end. Everything below that in the overheads is boom from the kit, which muddies the mix. The close mics already carry it.

</details>

**Read next:** [Groups: mix the drums as one](Learn-reaper-mix) · [Parallel compression and compressing a group](Learn-reaper-mix) · [Drums: kick, snare and the rest](Learn-reaper-mix)

## Bass and kick together

The kick and the bass both live in the low end, and the low end has room for only one big thing at a time. If they play the same notes together, they add, cancel and smear. The fix is to decide that **one of them owns the sub**, the deepest octave, and give the other a different place.

A common split: the kick gets its thump at about 60-80 Hz, and a click at 3-5 kHz so it speaks on small speakers. The bass keeps its body at 80-200 Hz. Cut a little of the bass where the kick thumps, or the other way round, or duck the bass for a moment on every kick.

Also check the **phase** at the low end: two low sounds that are out of step can cancel and leave a hole. Keep everything below about 120 Hz in the centre (mono): the low end carries the power, and it doesn't need width.

- **Sub**: the deepest bass, below about 60-80 Hz, felt as much as heard.
- **Low end**: the bass and kick region of the mix, roughly 30-200 Hz.
- **Carving**: cutting a little from one part where another part needs room.
- **Bass mono**: making everything below a chosen frequency mono.

| Control | Where to start | Why |
| --- | --- | --- |
| Kick thump | 60-80 Hz, +1 to +3 dB | the weight of each hit |
| Kick click | 3-5 kHz, +1 to +3 dB | audible on small speakers |
| Bass body | 80-200 Hz | the note itself, which is clear on most speakers |
| Carving | -2 to -3 dB on the bass at the kick's thump, or on the kick at the bass's body | choose who owns the sub, cut the other |
| Sidechain | bass ducked 2-4 dB on every kick, release timed to the next kick | kick and bass stop fighting without audible pumping |
| Mono below | about 100-120 Hz | tight, powerful low end that survives any speaker |

**In REAPER**

1. Carving: add a **ReaEQ** band as a bell cut on the bass at the kick's thump (or a second one on the kick at the bass's).
2. Sidechain: set the bass track to 4 channels (its route button), send the kick to it on channels 3/4 (the send's channel setting), then in **ReaComp** set **Detector input** to **Auxiliary Inputs** and lower the threshold until the bass ducks on each kick.
3. Mono low end: on the master, HypnoMix Main's **Build chain** includes bass mono below 120 Hz.
4. Phase: use the bass track's phase invert button (Ø on the track or mixer strip, or **Invert phase** in its Route window) to flip and compare. Flip one of the two tracks, not both.

> **Listen:** Play kick and bass together at the same loudness, then in mono. Every kick should land with a clear thump and the bass line should still be easy to follow underneath.

**Hear it** in the app's Teacher tab: Bass and kick fighting, and with a cut. Both sit on the same low note, so in A they smear into one boom. In B the bass is turned down a few dB where the kick thumps: the kick has room, and the bass is still there.

**Common mistakes**

- Boosting both at the same frequency: the low end is loud and indistinct. Pick one to own it and cut a little from the other.
- Sidechaining so hard that the bass pumps audibly. Aim for 2-4 dB and a release that is back before the next kick.
- Judging the low end on small speakers or earbuds only: they can't reproduce it. Use a set of speakers or headphones that go low, and check on small ones afterwards.
- Leaving wide stereo in the bass: the low end gets weak in mono and on a club system. Make it mono below 100-120 Hz.

**Try it:** Play the kick and the bass together. Cut 3 dB from the bass at the kick's thump and listen. Then undo it and try a sidechain from the kick onto the bass instead, 2-4 dB. Run `hypnomix masking` on your stems folder to see which parts fight. *You'll know it worked when: The kick and the bass are each clear, and you know which method (carving or sidechain) you preferred and why.*

<details>
<summary>Check yourself: Two parts play the same low notes together. What is a sensible first move?</summary>

- a) Boost both for more weight
- b) Pick one to own the sub and cut a little from the other
- c) Pan them to opposite sides

Answer: Pick one to own the sub and cut a little from the other. The low end can only have one big thing at a time. Cutting where the parts overlap restores clarity.

</details>

<details>
<summary>Check yourself: Why keep the low end in mono?</summary>

- a) It makes it sound brighter
- b) Left and right can cancel at low frequencies, and it needs to hit the same on every speaker
- c) It uses less disk space

Answer: Left and right can cancel at low frequencies, and it needs to hit the same on every speaker. Low notes are long waves that do not localise, so width adds nothing and risks cancellation. Mono keeps the power.

</details>

<details>
<summary>Check yourself: What does a sidechain from the kick to the bass do?</summary>

- a) Turns the bass down briefly on every kick
- b) Turns the kick up
- c) Pans the bass away

Answer: Turns the bass down briefly on every kick. The kick triggers the compressor on the bass, which ducks it for a moment so the kick gets the space.

</details>

**Read next:** [Masking: making room](Learn-reaper-mix) · [Sidechain ducking](Learn-reaper-mix) · `hypnomix masking` · `hypnomix sidechain`

## Guitars

Guitars fill the middle of the mix and share it with the vocal, the snare and the keys. The job of the mix is to give them character without letting them cover the singer.

An **acoustic guitar** needs a low cut to clear the boom, a gentle compressor to even out the strumming, and a little reverb. Keep its body: don't thin it too far. An **electric guitar** is about the mid-range: that is where it speaks, at 1-3 kHz, and also where the vocal lives. Lower the high fizz, and leave room for the voice.

Guitars are often **double-tracked**: the same part played twice, then panned one left and one right. That makes them wide and leaves the centre free for the vocal. Clean guitars need a light touch; distorted guitars are already dense, so they need more cutting than boosting.

- **Double-tracking**: playing the same part twice on two separate tracks, panned left and right, for a wide sound.
- **Rhythm guitar**: the guitar that plays the chords and the groove.
- **Lead guitar**: the guitar that plays the solos and the melodic lines.
- **Fizz**: harsh high frequencies on a distorted guitar, roughly above 5-6 kHz.

| Control | Where to start | Why |
| --- | --- | --- |
| Acoustic: low cut | 80-120 Hz | removes boom; bass and kick own the low notes |
| Acoustic: compressor | 2:1-3:1, attack 10-30 ms, 2-4 dB | evens out the strum and keeps the body |
| Acoustic: reverb | a slap delay or a small plate, quietly | space without distance |
| Electric: low cut | 80-100 Hz | keeps the amp's weight, loses the mud |
| Electric: mid-range | focus 1-3 kHz; a small cut of 1-3 dB there to make room for the vocal if they fight | where it speaks; leaves the voice clear |
| Electric: high roll-off | a gentle cut above 6-8 kHz | removes fizz |
| Double-tracked pair | one left, one right, 50-100% | wide, with the centre left clear |
| Rhythm and lead | rhythm at the sides; lead nearer the centre or up in level for solos | each does its job |

**In REAPER**

1. **ReaEQ** on each guitar track: band 1 as a high-pass at 80-120 Hz, a high-shelf or low-pass above 6-8 kHz for electric, a bell near 2 kHz.
2. Acoustic: **ReaComp**, ratio 2:1-3:1, attack 10-30 ms, and a send to a short **ReaVerbate**.
3. Pan the double-tracked parts left and right on the track pan knobs.

> **Listen:** Solo the guitar only to hear its character, then listen with the vocal. The vocal should still be easy to follow, and the guitar should sound full without being the loudest thing.

**Common mistakes**

- Leaving the full low end on the guitars: the mix gets muddy. Low cut at 80-120 Hz.
- Boosting the guitar's mid-range in the solo until it sounds great, then losing the vocal. Check it in the full mix.
- Panning a single guitar hard to one side: the mix leans. Pair it with something, or keep it near 50%.
- Compressing a distorted guitar hard: it is already compressed by the distortion, and it just loses life. Use little or none.

**Try it:** With the vocal playing, sweep a 3 dB cut across 1-3 kHz on a guitar track until the vocal's words become clearer. Leave the cut at that frequency. *You'll know it worked when: You can hear the lyrics more clearly with the cut on, and the guitar still sounds like itself.*

<details>
<summary>Check yourself: Why are electric guitars often double-tracked and panned left and right?</summary>

- a) It makes them quieter
- b) It makes them wide and leaves the centre free for the vocal
- c) It removes the need for EQ

Answer: It makes them wide and leaves the centre free for the vocal. Two separate performances panned apart sound wide and big, and the centre stays clear for the lead vocal.

</details>

<details>
<summary>Check yourself: Where does an electric guitar mostly speak?</summary>

- a) Around 1-3 kHz
- b) Below 80 Hz
- c) Above 12 kHz

Answer: Around 1-3 kHz. The mid-range is where its character is, and also where the vocal lives, so that is where they need to share.

</details>

**Read next:** [Masking: making room](Learn-reaper-mix) · [Panning and the stereo picture](Learn-reaper-mix) · [Low cuts: clear the mud first](Learn-reaper-mix)

## Keys, pads and synths

Keys and synths can be anything from a few notes to a wall of sound. A **piano** needs a low cut to leave the bass alone and some presence in the middle so that it doesn't vanish. A **pad** (a long, slow, smooth sound) is a different problem: it is full of low and mid energy, it holds notes for a long time, and so it can mask almost everything else.

Take pads and long synth notes out of the way of the lead: cut the low end hard (about **120 Hz**) and carve out the vocal region with a gentle dip around **1-3 kHz**. A wide stereo pad also leaves the centre free. If the pad still gets in the way, duck it from the vocal with a sidechain.

Put reverb on keys for space, but go easy on the pad, since many pads already have a reverb built in. Check it dry first. Keep long notes from hiding the lead and let the level move: a little more in the chorus, a little less in the verse.

- **Pad**: a long, smooth, sustained synth or string sound that fills the background.
- **Sustain**: the part of a note that holds after the start.
- **Stereo width**: how far left and right a sound spreads.

| Control | Where to start | Why |
| --- | --- | --- |
| Piano: low cut | 60-100 Hz | leaves the low end to the bass |
| Piano: presence | +1 to +2 dB at 2-4 kHz | it reads in the mix |
| Pads: low cut | about 120 Hz, 12-24 dB per octave | removes the mud that masks everything |
| Pads: vocal carve | -2 to -4 dB, wide, at 1-3 kHz | leaves the voice clear |
| Pads: width | wide stereo | leaves the centre for the lead |
| Sidechain to the vocal | 2-3 dB of ducking | the pad gets out of the way only when the singer sings |
| Reverb on keys | a short plate or room, quietly | space; none on a pad that has its own |
| Level automation | up 1-2 dB in the chorus | the arrangement opens up |

**In REAPER**

1. **ReaEQ** on each track: band 1 as a high-pass (about 120 Hz for pads, lower for piano) and a wide bell cut at 1-3 kHz on the pad.
2. Width: REAPER's JS effects include stereo-width tools (type stereo in the FX browser's search box); widen the pad a little, and check it in mono.
3. Sidechain to the vocal: set the pad track to 4 channels, send the vocal to it on channels 3/4 and set **ReaComp**'s **Detector input** to **Auxiliary Inputs**.
4. Chorus lift: show the track's Volume envelope (its envelope button → Volume) and draw it up by 1-2 dB in the chorus.

> **Listen:** Play the section with the vocal at the same loudness with the pad on and off. The vocal should be clearer with the pad carved, and the pad should still feel big around it.

**Common mistakes**

- Leaving a full-range pad in the mix: the low end gets muddy and the vocal loses clarity. Low cut it at about 120 Hz.
- Carving too deep: the pad disappears and sounds hollow. A 2-4 dB dip is usually enough.
- Adding reverb to a pad that already has a big built-in space. Check it dry first.
- Setting the keys once and leaving them: the chorus sounds the same as the verse. Automate a small lift.

**Try it:** Put a low cut at 120 Hz on a pad and a 3 dB wide dip at 2 kHz. Play it under the lead vocal, bypass the EQ, and compare at the same loudness. *You'll know it worked when: With the EQ on, the vocal's words are clearer and the low end is tighter, and the pad still sounds full.*

<details>
<summary>Check yourself: Why do pads need a hard low cut?</summary>

- a) They have no bass
- b) They hold long, full-range notes that mask the bass, the guitars and the vocal
- c) It makes them louder

Answer: They hold long, full-range notes that mask the bass, the guitars and the vocal. Long notes with low and mid energy sit under everything else and blur it. Cutting the lows at about 120 Hz gives that space back.

</details>

<details>
<summary>Check yourself: What does a sidechain from the vocal to a pad do?</summary>

- a) Raises the pad when the vocal is silent
- b) Turns the pad down slightly while the vocal is singing
- c) Pans the pad away

Answer: Turns the pad down slightly while the vocal is singing. The vocal triggers the pad's compressor, so the pad ducks a little while the singer sings and comes back in the gaps.

</details>

<details>
<summary>Check yourself: Where do you carve a pad to leave room for the vocal?</summary>

- a) Around 1-3 kHz
- b) Below 40 Hz
- c) Above 15 kHz

Answer: Around 1-3 kHz. That range holds the voice's clarity, so a gentle dip in the pad leaves the words clear.

</details>

**Read next:** [Masking: making room](Learn-reaper-mix) · [Sidechain ducking](Learn-reaper-mix) · [Automation: the mix moves](Learn-reaper-mix)

## Automation: the mix moves

Real mixes move: the vocal comes up a little in the chorus, the reverb swells at the end. **Automation** records those moves, so a fader or knob follows a line you draw over time.

Do it last, after the balance and effects are set, and keep the moves small.

**In REAPER**

1. Click the track's envelope button (trim/arm), tick Volume, then click points on the envelope lane.

**Common mistakes**

- Big moves: a 6 dB jump on a vocal sounds like a fader, not a performance. Keep moves to 1-3 dB; see the lesson on rides.
- Drawing automation before the balance is set: do it last, otherwise you redo it after every change.
- Forgetting existing automation: when you add moves, look at what is already there before you draw over it.

**Try it:** Pick a vocal, find a chorus, and draw a rise of 1.5 dB at its start and a fall of the same size at its end, with ramps of about a second. *You'll know it worked when: The chorus lifts without you hearing the move. Switch the automation off and on to confirm it is working.*

<details>
<summary>Check yourself: What is automation?</summary>

- a) A line that moves a fader or knob over time
- b) A plug-in that mixes for you
- c) A way to make the master louder

Answer: A line that moves a fader or knob over time. It records or draws a control's movement so the DAW repeats it on every play.

</details>

**Read next:** [Rides: moving the fader to follow the song](Learn-reaper-mix)

## Rides: moving the fader to follow the song

A **ride** is a small, deliberate fader move that follows the music. An engineer sits with a hand on the fader and nudges the vocal up for a quiet line, down for a shouted one, and brings a bass note forward where it gets lost. Today you draw those moves as **automation** instead of doing them live.

A compressor evens out a vocal by rule. A ride evens it out by judgement: you hear that one line is buried and you lift it. Use both. Compress first for the broad control, then ride what is still uneven. Three common places: a vocal line by line, a single bass note that disappears, and a guitar solo that needs to lift over the band and then step back.

Keep the moves small: 1 to 3 dB is plenty. If you can hear the fader moving, the ride is too big. The aim is that the song moves, not the fader. Do rides after the balance and effects are set, and leave the master alone.

To see where a vocal needs rides, `hypnomix vocallevel -h` explains a check that measures vocal level line by line and whether the upper harmonies sit under the melody. With `--apply` it writes volume-automation fixes to a new set, never over the original. You listen and decide which to keep.

- **Ride**: a small fader move that follows the music, made by hand or drawn as automation.
- **Automation**: a recorded or drawn line that moves a fader or knob over time.
- **Clip gain**: a volume change on one recorded clip, set before the track's effects. Good for fixing one word or one note.
- **Read mode**: the DAW plays back the automation you made. Nothing you touch is recorded.
- **Write mode**: the DAW records your fader moves as automation while the song plays. Anything it passes over is replaced.
- **Touch mode**: the DAW records only while you are holding the fader, and returns to the old line when you let go.

| Control | Where to start | Why |
| --- | --- | --- |
| Size of a ride | 1-3 dB | enough to be felt; bigger moves are heard as a moving fader |
| Vocal rides | up 1-2 dB on weak lines, down 1-2 dB on loud ones | lifts what a compressor leaves behind, line by line |
| Bass note ride | up 1-3 dB on the one note that drops out | a single note can sit in a room dip; ride it, don't boost the whole track |
| Guitar solo | up 1-3 dB for the solo, back at the end | the solo steps forward, then the band closes around it |
| Fade of a move | a short ramp (tens of ms to a second), not a jump | a sudden step is heard as a click or a pump |

**In REAPER**

1. Click the track's **Env** button and choose (tick) **Volume** to show the volume envelope.
2. Click on the envelope to add points and drag them; keep each move to a few dB.
3. To ride it by hand instead, set the track's automation mode to **Latch**, play and move the fader, then set the mode back to **Read** so the moves play back.

> **Listen:** Play a section with the rides on, then off, at the same overall loudness. The rides should be hard to hear as moves, but the quiet lines should be easier to follow and the loud ones less pushy.

**Common mistakes**

- Rides of 6 dB or more: the vocal seems to surf. Lower them, or fix the line at the source with clip gain or a better compressor setting.
- Riding the master fader to fix one track: ride the track that needs it.
- Riding in Write mode over good work: in Write the DAW replaces what it passes. Use Touch or draw points by hand, and keep a saved version first.

**Try it:** Pick the lead vocal. Find the quietest line you can barely follow. Add four automation points: before it, at its start, at its end, after it. Lift the middle two by 1.5 dB. *You'll know it worked when: The line is easier to understand, and when you play it with the other lines nobody would say 'the fader moved'.*

<details>
<summary>Check yourself: What size is a good starting ride on a vocal line?</summary>

- a) 1 to 3 dB
- b) 6 to 10 dB
- c) Exactly 0.1 dB

Answer: 1 to 3 dB. Small enough that the fader move isn't heard, big enough that the line is easier to follow.

</details>

<details>
<summary>Check yourself: When is clip gain a better tool than a fader ride?</summary>

- a) For the whole song's balance
- b) For one loud word or one weak note, before the track's effects
- c) Never; the two are identical

Answer: For one loud word or one weak note, before the track's effects. Clip gain changes the level going into the effects, so a compressor reacts to an even signal; the fader moves it after. Both are useful for different jobs.

</details>

**Read next:** [Automation: the mix moves](Learn-reaper-mix) · `hypnomix vocallevel`

## The mix bus: light touches on the master

The **mix bus** (the master) is where every track meets. Anything you put on it changes the whole song at once. So the usual answer while mixing is: put almost nothing on it.

If you add something, make it gentle: a **glue compressor** turning down 1 to 2 dB on the loudest moments, to make the parts feel like one performance. Keep the **limiter off** until mastering. A limiter on the master during mixing hides peaks, makes everything seem louder, and tricks you into mixing too hot.

Leave **headroom**. With the master fader at 0, aim for peaks around -6 dBFS. A mastering engineer (or you, later) needs room to work. That is the **handoff**: mixing ends with a clean, un-limited file, and mastering starts from it.

When you switch the bus compressor on and off, match the level first. Turn the makeup gain until the loudness is the same. If it is louder, you will like it whether or not it is better.

- **Mix bus**: the track everything is summed to before it reaches the speakers. Also called the master.
- **Glue compressor**: a gentle compressor on the whole mix, at a low ratio and a small amount of gain reduction, that makes the parts feel together.
- **Headroom**: the space between your loudest peak and the digital maximum (0 dBFS).
- **Handoff**: the moment the finished mix goes to mastering, with room to spare and no limiter.
- **Level matching**: setting two versions to the same loudness before comparing them.

| Control | Where to start | Why |
| --- | --- | --- |
| Master fader | 0 dB | leave it; turn tracks down, not the master |
| Master peaks | about -6 dBFS | headroom for mastering |
| Bus compressor ratio | 2:1 | a gentle glue, not a squeeze |
| Bus compressor gain reduction | 1-2 dB on the loudest moments | more starts to change the balance |
| Bus compressor attack and release | attack 10-30 ms, release 100-300 ms or auto | lets the start of each hit through; recovers before the next beat |
| Limiter on the master | off | save it for mastering |

**In REAPER**

1. Show the master track (View menu → Master track), click its **FX** button and add **ReaComp**.
2. Ratio 2:1, threshold until the loudest moments show 1-2 dB of reduction on the meter on ReaComp's right.
3. Match the level with its output so the mix is as loud on and bypassed (the tick box beside its name in the FX chain list); no ReaLimit on it yet.

> **Listen:** Switch the bus compressor in and out with the makeup gain set so the loudness is the same. It should feel a bit more together, not louder or squashed. If you can't hear a difference, leave it out.

**Common mistakes**

- Leaving a limiter on the master 'to hear how it will sound': you will mix too hot and the file you hand over is already limited. Take it off before you bounce.
- Comparing the bus compressor on and off without matching the level: the louder one always wins. Match the level first.
- Peaks at -0.1 dBFS 'because it sounds good': mastering then has no room. Turn the tracks down.

**Try it:** Add a gentle bus compressor (ratio 2:1) and lower the threshold until the loudest moments show 1 dB of reduction. Then set makeup so the loudness matches bypass, and switch it on and off. *You'll know it worked when: You can say whether it made the mix feel more together, and whether you would keep it. Both answers are fine.*

<details>
<summary>Check yourself: What should be on the master while you mix?</summary>

- a) A limiter set as hot as possible
- b) Usually nothing, or a gentle compressor taking 1-2 dB
- c) A strong EQ boost for brightness

Answer: Usually nothing, or a gentle compressor taking 1-2 dB. The master is for light touches. A limiter belongs in mastering, not in the mix.

</details>

<details>
<summary>Check yourself: About how high should the master's peaks be at the end of a mix?</summary>

- a) 0 dBFS
- b) -6 dBFS
- c) -30 dBFS

Answer: -6 dBFS. Around -6 dBFS leaves headroom for mastering, without being so quiet that you lose detail.

</details>

**Read next:** [A good mastering chain](Learn-reaper-master) · [Reference songs](Learn-reaper-mix) · [mixing-mastering](Mixing-mastering)

## Reference songs

A **reference** is a finished song, in the style of yours, that you love and trust. You play it next to your mix to check your ears. After an hour of mixing, your ears have moved. A reference brings them back to a fixed point.

Pick two or three songs. Put each on its **own track** in your project with no plug-ins on it, and send that track around the master (the steps below show how), so it doesn't pass through your plug-ins, the master's included. Then **match the level**: turn the reference down until it is as loud as your mix, then switch between them. A louder song always seems better. That is a trick of the ear, not a fact about the mix.

Listen to four things: the **low end** (how much, how tight), the **vocal level** against the band, the **brightness**, and the **width**. Do not copy the sound. Ask what it has that yours lacks, then decide if you want it.

HypnoMix can help. `hypnomix match -h` compares a mix with a reference at matched loudness and lists proposals (tone in eight bands, dynamics, width, loudness) as a report: it processes nothing. `hypnomix reference -h` takes a mix and a reference and has `--out` and `--keep` options; use `match` when you want the readable list of proposals.

- **Reference track**: a finished song you compare your mix against. It stays on its own track, unprocessed.
- **Level matching**: setting two sounds to the same loudness so you judge the sound, not the volume.
- **Tonal balance**: how the lows, middles and highs share the sound.
- **Width**: how far the sound spreads left to right.

| Control | Where to start | Why |
| --- | --- | --- |
| Reference level | turn it down until it matches your mix's loudness | otherwise the louder one wins |
| How many references | 2-3, in the style of your song | one can mislead; a few show what is normal |
| Switching | short sections of the same part (a chorus against a chorus), a few seconds at a time | your ears forget quickly |
| Plug-ins on the reference track | none | you want to hear it as it is |

**In REAPER**

1. Use Insert → **Media file...** (or drag the file in) to put it on a new track.
2. Lower that track's fader until the loudness matches; leave its FX list empty. To keep it out of the master's FX, click the track's **Route** button, untick **Master send**, and add a hardware output send to the same outputs your master uses (usually 1/2).

> **Listen:** At the same loudness, switch between the reference and your mix a few seconds at a time. Ask in turn: is my bass the same weight? Is my vocal as clear? Is the top as bright? Is it as wide?

**Hear it** in the app's Teacher tab: Louder sounds better. B nearly always feels better, though it is only louder. C is a real change, judged fairly because it is the same loudness as A. Always match levels before you compare.

**Common mistakes**

- Comparing at different volumes: a reference that is 2 dB louder will beat any mix. Turn it down first.
- Running the reference through your master plug-ins: it no longer sounds like the record. Keep it on its own track with no plug-ins, and send that track around the master.
- Copying the reference's sound note for note: your song is different. Use it for the question, not the answer.

**Try it:** Import one song you love in your style on its own track. Match its loudness to your mix by ear, then compare only the low end: switch back and forth on a chorus. *You'll know it worked when: You can say in one sentence whether your bass is lighter, heavier or the same, and what you'd change, if anything.*

<details>
<summary>Check yourself: Why turn the reference down before comparing?</summary>

- a) Loud songs are always bad
- b) A louder sound seems better, so an unmatched comparison misleads you
- c) It saves your speakers

Answer: A louder sound seems better, so an unmatched comparison misleads you. Our ears favour louder sounds. Matching the level makes the comparison about tone and balance.

</details>

<details>
<summary>Check yourself: Where should the reference sit in your project?</summary>

- a) On its own track, with no plug-ins
- b) Through your master EQ
- c) Inside your vocal group

Answer: On its own track, with no plug-ins. Plug-ins would change the reference, and then you're not comparing against the finished record.

</details>

**Read next:** `hypnomix match` · `hypnomix reference` · [Why louder seems better](Learn-reaper-sound)

## Checking in mono, on small speakers, earbuds and in a car

A mix has to survive the places people will hear it. A phone speaker. Laptop speakers. Earbuds. A car. A club or a shop that plays it in **mono**. And at a low volume, late at night. If it only works on your good speakers, it only half works.

Listen for three things. The **bass disappears**: small speakers can't play deep notes, so a bass that is mostly sub will vanish. The **vocal gets lost**: if it's only clear because of width or effects, it will sink in mono. **Harshness**: earbuds and phones lift the highs, and a sharp mix becomes tiring.

You don't need to fix everything. The question is whether the song still works: can you follow the bass line, hear every word, and listen to the end. Fix the biggest problem, then check again.

`hypnomix translate -h` checks a file for you: what is lost in mono, how it holds up on a small phone speaker, cheap earbuds and a car, how much streaming services turn it up or down, and whether it clips after MP3 and AAC encoding. `--render` writes the phone, earbud, car and mono versions so you can listen; `--preview` writes what the MP3 and AAC encoders (and a Spotify-style normalisation) hand back, so you can hear it. `hypnomix qc -h` runs the release checks (format, silence, true peak, loudness, phase) on a finished file.

- **Mono**: the left and right channels added into one. Phones with a single speaker, small Bluetooth speakers, shop systems and some PAs play it.
- **Translation**: how well a mix keeps its balance on other speakers and in other places.
- **Codec**: the way a file is squeezed for streaming (MP3, AAC). It can add small peaks.
- **Streaming normalisation**: a service turning your song up or down so everything plays at a similar loudness.

| Control | Where to start | Why |
| --- | --- | --- |
| Mono check | sum the master to mono for a minute | shows what cancels: the vocal, the guitars, the width |
| Quiet listen | very low volume, as quiet as you can still hear the vocal | tells you the balance without loudness helping |
| Small speakers | a phone or laptop speaker, at a normal level | can you still hear the bass line and the words? |
| Earbuds and car | a pair you know well; a drive if you can | tests harshness and low-end boom |

**In REAPER**

1. In the Mixer, click the **Mono** button on the master strip to hear the mix in mono, and click it again to go back to stereo (or put a mono-sum plug-in at the end of the master's FX chain). Switch it off before you bounce.

> **Listen:** Switch between stereo and mono at the same loudness. The vocal and the bass should stay; if something vanishes or gets thin, that part is relying on phase or width.

**Hear it** in the app's Teacher tab: Mono against wide. In mono the sound sits in the middle and is narrow. Wide spreads the chords across your speakers. A mix should still work in mono.

**Common mistakes**

- Only listening on the monitors you made the mix on: the room and the speakers hide the problems. Check on two or three other systems.
- Making a big fix for a small change: a 1 dB difference in phone speakers is normal. Fix only what makes the song fail.
- Forgetting to switch mono off before bouncing the mix: the file comes out in mono.

**Try it:** Bounce or play your mix and listen on three systems: your monitors, a phone speaker, and earbuds. On each, write down one thing that changed (the bass, the vocal, the highs). *You'll know it worked when: You have a short note for each system, and you have decided on at most one change to try.*

<details>
<summary>Check yourself: What often vanishes first on a phone speaker?</summary>

- a) The vocal's words
- b) The deep bass notes
- c) The hi-hat

Answer: The deep bass notes. Small speakers can't move enough air for the lowest notes. If the bass line is mostly sub, it disappears.

</details>

<details>
<summary>Check yourself: Why check a mix in mono?</summary>

- a) Because most listening is mono
- b) To find parts that cancel out or rely on width
- c) To make it louder

Answer: To find parts that cancel out or rely on width. Some places sum left and right. Parts that are out of phase or only clear because of width get weaker or vanish.

</details>

**Read next:** `hypnomix translate` · `hypnomix qc` · [When is a mix finished?](Learn-reaper-mix)

## Let HypnoMix check the mix

When it sounds good to you, run HypnoMix's **first pass** on the song. It looks for what's easy to miss: two parts fighting over the same frequencies, a part much louder in one section, a plug-in left switched off, clipping. Every finding is a suggestion with a before and after to hear; you decide.

**Common mistakes**

- Treating the findings as orders: every one is a suggestion with a before and after to hear. You decide.
- Running it before the mix is roughly balanced: run it once it sounds good to you, then again before the final export.

**Try it:** Run HypnoMix's first pass on a finished song. Pick one finding, play its before and after at the same loudness, and decide whether to keep it. *You'll know it worked when: You have approved or skipped each finding you looked at by ear, and none was applied without a listen.*

<details>
<summary>Check yourself: What does HypnoMix do with its findings?</summary>

- a) Proposes them, and you decide by listening
- b) Applies them automatically
- c) Deletes the original files

Answer: Proposes them, and you decide by listening. HypnoMix proposes and you decide. Its tools write new files and never change your originals.

</details>

**Read next:** [first-pass](First-pass) · [When is a mix finished?](Learn-reaper-mix)

## Ear fatigue, breaks and a fresh listen

Your hearing adapts. After an hour or so of loud listening, you lose some of the highs, and your sense of balance drifts. This is **ear fatigue**. A mix made while tired often sounds wrong the next day: too bright, too much bass, over-compressed. Your ears told you it was fine.

The fix is simple and boring. Take a **10-minute break** every hour, in quiet. Mix at a **low volume** most of the time and turn it up only briefly to check. Stop when you're tired.

Come back the next day. The **first listen of the day** is gold: fresh ears hear everything that is out of place. Write down what you notice before you touch anything. A friend with fresh ears can do the same job in a minute.

- **Ear fatigue**: the temporary loss of sensitivity (especially to highs) after long or loud listening.
- **Fresh ears**: your hearing and judgement after a rest, before it has adapted to the mix.

| Control | Where to start | Why |
| --- | --- | --- |
| Listening level | about conversation level | lower is easier on your ears; turn it up only briefly to check a loud section |
| Break | 10 minutes every hour | quiet, away from the screen |
| Session length | 2-3 hours at most before a longer rest | judgement fades before you notice |
| Overnight pause | before a final decision | fresh ears catch what tired ears miss |

> **Listen:** After a rest, play the mix once without touching anything. Note what you notice first: too bright, too boomy, a vocal too quiet. That first impression is the one to trust.

**Common mistakes**

- Mixing for four hours without a break, then keeping the changes: re-listen the next day before you accept them.
- Turning it up when it feels dull: your ears have adapted. Take a break instead.
- Making big decisions when tired: save a version and decide tomorrow.

**Try it:** Mix for 45 minutes, then take a break of 10 minutes away from sound. Come back and listen to the mix once without touching a thing. Write down the first three things you notice. *You'll know it worked when: You have a short list from fresh ears, and at least one item you didn't notice before the break.*

<details>
<summary>Check yourself: What is a good way to protect your judgement while mixing?</summary>

- a) Mix louder to hear the detail
- b) Take a break every hour and mix at a low volume
- c) Mix without stopping so you stay in the groove

Answer: Take a break every hour and mix at a low volume. Short breaks and a lower level slow the adaptation of your ears, so your judgement stays reliable for longer.

</details>

**Read next:** [How we hear, and looking after your ears](Learn-reaper-sound) · [When is a mix finished?](Learn-reaper-mix)

## When is a mix finished?

A mix is never perfect. It is **finished** when the song moves you, when it holds up on the checks in the translation lesson (mono, small speakers, earbuds), and when you have stopped making changes you can't hear when you A/B them.

The danger is the **'one more tweak' loop**: nudging a fader by 0.2 dB, then 0.3 dB back, forever. If you can't hear the difference when you switch between two versions at the same loudness, the change doesn't matter. Stop.

Accept imperfection. Records you love have small flaws. Set a **deadline**. Then **bounce a version**, save the project under a new name, and listen to the bounce away from the screen: in the kitchen, in the car, on a walk. If nothing bothers you after a couple of listens, release it to mastering.

Two HypnoMix checks fit the end. `hypnomix scan -h` is a read-only review: it runs the checks on a song, changes nothing, and writes one review list for you to go through. `hypnomix qc -h` runs release checks and says PASS, WARN or FAIL per check. They propose; you decide.

- **Bounce**: render the mix to a stereo audio file.
- **Version**: a saved copy of the project at a point in time, so you can go back.
- **Deadline**: a time you decide in advance when the mixing stops.

| Control | Where to start | Why |
| --- | --- | --- |
| Version names | song-mix-v1, v2, v3 | you can always go back, and you can see how far you've come |
| Listening away from the screen | 2 or 3 plays, in different rooms | problems show when you're not looking at the waveform |
| Deadline | a fixed day, or a fixed number of sessions | stops the loop |

**In REAPER**

1. File → **Render...** to bounce; File → **Save project as...** for the version.

> **Listen:** Listen to the bounce away from the screen and the DAW, at a normal level. Notice whether you are following the song or listening for problems. When you're following the song, you're done.

**Common mistakes**

- Treating mastering as a rescue for a mix you aren't happy with: fix the big problems in the mix, then hand over.
- Chasing tiny changes you can't hear when you A/B: stop and save the version.
- No saved version before the last changes: keep each version so you can go back.

**Try it:** Bounce your mix. Listen to it twice away from the screen (a different room, or earbuds). Write down at most three changes that matter. Make only those. *You'll know it worked when: You have a version saved, a short list, and the feeling that the next change would be small.*

<details>
<summary>Check yourself: When is a mix finished?</summary>

- a) When every meter is green
- b) When the song moves you, it holds up on your checks and further tweaks make no audible difference
- c) When it is as loud as a commercial record

Answer: When the song moves you, it holds up on your checks and further tweaks make no audible difference. Finished is a judgement by ear: the song works, it translates, and you are no longer making changes you can hear.

</details>

<details>
<summary>Check yourself: How can you tell a tweak is worth keeping?</summary>

- a) It makes the waveform look better
- b) You can hear it when you switch back and forth at the same loudness
- c) It took a long time to do

Answer: You can hear it when you switch back and forth at the same loudness. A change you can't hear in an A/B, at matched loudness, does not help the listener.

</details>

**Read next:** [Checking in mono, on small speakers, earbuds and in a car](Learn-reaper-mix) · `hypnomix qc` · `hypnomix scan`

## The ten most common beginner mistakes

Almost everyone makes the same mistakes at first. Here they are, each with the fix. The lesson that fixes it is in brackets.

**1. Mixing too loud for too long.** Your ears tire and your judgement slips. Fix: low volume, a break every hour (Ear fatigue). **2. No low cuts.** Rumble builds up and the mix goes muddy. Fix: a low cut on every track that doesn't need the lows (Low cuts). **3. Boosting instead of cutting.** Boosts add up and make everything harsh. Fix: cut what is in the way first (EQ: cut first).

**4. Too much reverb.** The mix washes out and loses the words. Fix: lower the send until you only just notice it (Reverb). **5. Over-compressing everything.** The mix goes flat and lifeless. Fix: 3-6 dB on the loudest words, and leave some tracks alone (Compression in depth). **6. Soloing everything.** A part that sounds great alone may not fit. Fix: set sounds with the whole mix playing.

**7. Comparing without level matching.** The louder version always seems better (Why louder seems better). **8. No reference.** Without one you don't know what normal is (Reference songs). **9. Mixing through the master limiter.** It hides peaks and fools you into mixing hot. Fix: take it off until mastering (The mix bus). **10. Not checking in mono and on small speakers.** Fix: check before you call it done (Checking in mono, on small speakers, earbuds and in a car).

> **Listen:** Look at your current project and tick off the ten. Which one would you fix first?

**Common mistakes**

- Trying to fix all ten at once: change one thing at a time, and compare at the same loudness.
- Treating the list as rules: every one has exceptions. Use your ears.

**Try it:** Go through the ten against a mix you are working on. For each, write yes, no or not sure. Pick the one that is most likely to be affecting the sound and fix only that. *You'll know it worked when: You have one change made, you compared before and after at the same loudness, and you can say what you heard.*

<details>
<summary>Check yourself: Which of these is a common beginner mistake?</summary>

- a) Comparing two versions without matching their loudness
- b) Taking a break every hour
- c) Checking the mix on small speakers

Answer: Comparing two versions without matching their loudness. The louder version always seems better, so an unmatched comparison misleads you.

</details>

**Read next:** [Low cuts: clear the mud first](Learn-reaper-mix) · [Reference songs](Learn-reaper-mix) · [The mix bus: light touches on the master](Learn-reaper-mix) · [Checking in mono, on small speakers, earbuds and in a car](Learn-reaper-mix)

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#learn-reaper-mix](https://hypnomix.bradfieldenterprises.org/wiki/#learn-reaper-mix)
