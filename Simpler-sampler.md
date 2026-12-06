# HypnoMix Simpler and Sampler

*Two built-in instruments that play your own sound files · HypnoMix Studio*

HypnoMix Studio has two built-in instruments that play sound files. **HypnoMix Simpler** plays one sample. **HypnoMix Sampler** is the MPE multi-sampler. This page is about loading a sample and the Simpler's controls.

## Add one and load a sample

1. Select a MIDI track.
2. Open the **Browser**, go to **Instruments**, and double-click **HypnoMix Simpler** or **HypnoMix Sampler**.
3. In the device panel, press **Load sample** and choose an audio file. Or drag a sound from the Browser, or a file from your desktop, onto the waveform.

The panel shows the file name and the real waveform of the file. Loading a sample is a change to the session, so Save lights up. Open the session again later and the panel shows the same sample. Demo mode keeps the file name on the device, so you can try the panel without the engine.

## Start and end

Two blue markers sit on the waveform. Drag them to set where the sound starts and ends. One drag is one undo step. The Start and End knobs move with the markers.

## The three modes (Simpler)

| Mode | What it does |
| --- | --- |
| Classic | The sample is a pitched instrument. **Root Note** is the key that plays it at its own pitch. Other keys play it higher or lower. With **Loop** on, the part between the markers repeats while you hold the key, and the waveform shades it green. |
| One-Shot | A key plays the sample from start to end, once, even if you let go early. |
| Slice | The part between the markers is cut into equal slices. **Slice Count** sets how many. The first slice plays on the note set by **Slice Base Note**, the next one on the note above it, and so on upward. Slice lines show on the waveform. The panel names the first note. |

## Shaping the sound

- **Attack, Decay, Sustain, Release**: how a note fades in, falls to its held level, and fades out after you let go.
- **Filter**: a type (off, low-pass, band-pass, high-pass, notch), a cutoff and a resonance.
- **Glide**: how long a new note takes to slide from the last pitch.
- **Voices**: how many notes can sound at once.
- **Gain**: the level of the whole instrument.

## MPE

The Simpler follows each note's own pitch bend (up to 96 semitones, set by **MPE Bend Range**). It ignores pressure and slide. The Sampler follows bend, pressure and slide, and also the strike and lift of each note. Each of those can steer the filter, drive, LFO or effects. The Sampler panel shows the bend range and a small picture of the pressure curve. The picture is rough.

## Limits

The waveform is drawn from files up to twenty minutes long. The Studio engine has to be running to load a sample into a real session. Nothing here has been judged by ear yet.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#simpler-sampler](https://hypnomix.bradfieldenterprises.org/wiki/#simpler-sampler)
