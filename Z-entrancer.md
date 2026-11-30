# The Entrancer

*Slow, hypnotic, section-aware bus movement · HypnoMix Studio, Ableton Live, and REAPER*

**The Entrancer** is HypnoMix's master and group-bus song-evolution processor. Where *Turnaround* adds short, punchy bar-end fills, The Entrancer adds slow, hypnotic movement across sections so static loops and arrangements breathe over time.

## Controls

| Control | What it does |
| --- | --- |
| Trance Amount | Master depth scaling filter drift, reverb wash, delay, phaser, width breathing, pump, and warmth |
| Filter Pos (-LP / +HP) | Bipolar TPT SVF DJ filter: negative sweeps warm low-pass (18 kHz down to 180 Hz), positive sweeps airy high-pass (25 Hz up to 3.5 kHz), 0 is transparent bypass |
| Filter Resonance | Resonance of the bipolar SVF (0 to 0.85) |
| Filter Drift & Drift Bars | Slow tempo-synced multi-bar LFO drifting the filter around its position |
| Reverb Wash & Size | Lush 4-comb diffuse space reverb wash with stereo decorrelation and 4.5 kHz damping |
| Delay Mix, Mode, Div, Feedback | Tempo-synced bus delay in Ping-Pong, Tape, or Dub mode (1/8, 3/16, or 1/4 note) |
| Slow Phaser | Tempo-synced 2-stage allpass phaser sweeping 300 Hz to 2.4 kHz |
| Width Breathe | Slow Mid/Side stereo width modulation |
| Trance Pump | 1/4-note sidechain pump envelope applied to the parallel reverb and delay sends |
| Warmth | Unity-gain-normalized tanh saturation that rounds peaks without boosting quiet passages |
| Washout (Fade-to-Grey) | One-knob transition macro: lifts high-pass filter, swells reverb and delay, and fades out the dry signal past 0.5 |
| Keep Lows (120 Hz) | Splits the bass below 120 Hz around the processor so kick and sub stay solid |
| Wet/Dry Mix | Blends the processed bus against the dry signal |

## Where it runs

| Platform | Format | Install / Usage |
| --- | --- | --- |
| HypnoMix Studio | Bundled Lua DSP plugin (`hypnomix_entrancer.lua`) + offline CLI (`hypnomix entrancer`) | Bundled with HypnoMix Studio's engine scripts (New Lua Processor → HypnoMix Entrancer). Follows transport tempo and beat phase while rolling; uses the Tempo (BPM) knob when stopped. Offline CLI: `hypnomix entrancer IN.wav --bpm 120 --preset trance_drift`. |
| Ableton Live | Max for Live audio effect (`HypnoMix Entrancer.amxd`) | `hypnomix entrancerdevice` builds and installs into Live's User Library. Exposes 12 controls (Filter, Reverb, Delay Mode/Div/Mix, Washout, Phaser, Width, Pump, Warmth, Mix, Keep Lows); Trance Amount (1.0), Filter Resonance (0.25), Filter Drift (0), base Reverb Size (0.7), and base Delay Feedback (0.45) are fixed internals to keep the Live bar compact. |
| REAPER | JSFX (`hypnomix_entrancer.jsfx`) | `hypnomix reaper probes install` (or **Setup → Extras**) copies it into REAPER's `Effects/hypnomix/` folder |

All real-time ports use 20 ms one-pole parameter smoothing to prevent zipper noise and flush denormals out of the reverb and delay tails.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#z-entrancer](https://hypnomix.bradfieldenterprises.org/wiki/#z-entrancer)
