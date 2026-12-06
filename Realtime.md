# Live grain, echo and reverb in REAPER

*hypnomix_grain, hypnomix_echo, hypnomix_reverb · the Workshop tools' textures as live effects, with the same controls*

**The idea.** The Workshop commands write a new file. Sometimes you want the same texture while the song plays, to turn a knob and hear it, and to leave the effect on the track. `hypnomix_grain`, `hypnomix_echo` and `hypnomix_reverb` are those three tools as REAPER effects (JSFX: plain text files REAPER compiles when you add them). The controls have the same names, units and starting values as the options of `hypnomix granulate`, `hypnomix echo` and `hypnomix reverb`, so a setting you found with the command carries over by reading it off the report.

Everything is made by rule from numbers: no model, no sample, no impulse response, no random drift. Nothing is downloaded and nothing is bundled.

Put them in REAPER

The three `.jsfx` files are in the HypnoMix folder under `reaper/jsfx`. Copy them into the `hypnomix` folder inside the Effects folder of REAPER (the same one that holds the Probe and Main effects; in REAPER, Options, Show REAPER resource path in explorer/finder, then Effects). Then add them like any effect from the FX window: type `hypnomix` in the search box. No restart is needed.

The granulator: `hypnomix_grain`

It writes what comes in into a rolling buffer of the last **8 seconds** and plays tiny grains from it. **Grain size** (80 ms to start), **size spray**, and either **overlap** (4 grains sounding at once) or **density** (grains a second; 0 uses the overlap) say how thick the cloud is, and **scatter** how evenly they are spaced. **Position** says how far back in the eight seconds the grains start (0 is the sound that has just played, 1 is eight seconds ago), and **spray** how far each may stray from there. **Pitch** and **pitch spray** are in semitones; **pan spread**, **level spray**, the **window** shape and a **reverse chance** shape each grain. **Freeze** stops writing, so the grains keep reading the sound that was held: a pad out of one chord. **Seed** sets the random choices, which restart when playback starts, so the same input and settings give the same sound.

A grain can never read the future: it always starts at least as far back as it will travel, so at position 0 the cloud trails the input by roughly one grain. At most 64 grains sound at once; an extra one is skipped. The cloud is set to sit about 2 dB under the loudness of the input (**level** moves it): the effect counts how many grains sound at once (at most 64 do, and it counts at most 56) and turns each down by that, so it holds from one grain at a time to a dense cloud, and measured 1 to 4 dB under for overlaps from 0.5 to 48. The exception is a very sparse cloud: under an overlap of about 0.25 there is silence between the grains and the lift is limited to 12 dB, so the level falls (6.6 dB under at 0.1; raise **level**). The grains have a few milliseconds of fade at each end, so they do not click.

The echo: `hypnomix_echo`

The delay time is a **note value** (1/1 down to 1/32, each straight, dotted or triplet; 1/8 dotted to start) at the **host's tempo**, so the repeats stay on the beat when you change the tempo. A time over five seconds is halved until it fits, and the effect's small window says so. **Free time** sets milliseconds instead. When the tempo or the note changes, the delay glides to its new time (like a tape) and never jumps. **Feedback** goes up to 95 percent and never further; the loop also holds a soft limiter, so no setting can make it grow. Every pass goes through a **low cut** and a **high cut** (so each repeat is darker than the last) and a soft **saturation**. **Ping-pong** sends the repeats left, right, left. **Wow** and **flutter** (with their rates) move the delay time with a few steady sines, about 8 and 6 cents of pitch at 100 percent: no random drift. **Duck** pushes the repeats down while the dry sound plays and lets them back in the gaps, judged against the sound's own loud passages.

The reverb: `hypnomix_reverb`

Eight delay lines feed each other through an orthogonal mix, each with its own loss, so the tail falls 60 dB in the **decay** you set (2.2 seconds to start). **Size** sets the line lengths from a small room to a large hall; **pre-delay** comes first; **damping** makes the highs die sooner, at the **damping frequency** (at 100 percent the mids shorten a little too, because a one-pole filter cannot lift the low end above the loop's own gain). **Diffusion** smears the input, **early reflections** add eight fixed taps a side that grow with the size, **modulation** moves the line lengths slowly, **width** goes from mono to wider than the input, and a **low cut** and **high cut** shape the result. The tail is set to about the loudness of the input at level 0. **Freeze** closes the input and lets the tail circulate with almost no loss, so it is held as a pad; unfreeze and it falls away at the set decay.

Mix, safety and cost

**Mix** is the one starting value that differs from the commands. The commands write the effect alone (100); a live insert starts at 50, equal power, so the dry sound stays. Move it to 100 on a send or return.

**Safe at every slider extreme.** Each wet signal is left alone up to a point and then bent smoothly so it stays under full scale; the echo's feedback is capped at 95 percent and has its own limiter; every reverb loop's gain is below 1; values that fall to nothing are flushed to zero, so no denormal numbers slow the effect down on a long silence; gain changes are smoothed over 10 ms. The dry sound is never touched at mix 0.

**Memory is bounded and stated** at the top of each file: the echo uses two buffers of 5.25 seconds (about 0.5 million slots at 48 kHz, 2 million at 192 kHz), the reverb about 3.7 seconds' worth (180 thousand slots at 48 kHz), the granulator its 8-second stereo buffer (770 thousand slots at 48 kHz, 3.1 million at 192 kHz). All three are far under the 8 million slots an effect has by default. None adds latency.

**What they do not do.** They do not read the lead sheet: no swing from your drums, no throws on the last word of a phrase, no key lock, no bursts on your kicks, no impulse-response or plate engine, no shimmer, no multi-tap. Those need the song's bars and are in the commands.

**What was checked, and by what.** The files are checked as text (sections, sliders, no name that differs only in case, no call to a function that does not exist, no name read that is never set, nothing from one computer in them). Their arithmetic was checked by running the same code translated to C: the echo's repeats land within 0.3 ms of the note value at 120, 90 and 140 beats a minute, feedback 40 percent makes each repeat 0.40 of the last, the reverb's decay measures within 5 percent of what is asked from 1 to 8 seconds (a half-second decay in a large room comes out up to 18 percent long), the tail's energy lands within about 2 dB of the input's, and every slider at both ends, alone and all together, stays finite and under full scale. That translation is not REAPER, and nothing here was judged by ear: add the effects to a track, set the mix, and listen before you rely on them.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#realtime](https://hypnomix.bradfieldenterprises.org/wiki/#realtime)
