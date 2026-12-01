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
| Washout (Fade-to-Grey) & Drop on Beat | One-knob transition macro: lifts high-pass filter, swells reverb and delay, and fades out the dry signal past 0.5. Click the full-width **Drop on Beat** (or **Drop**) button to return Washout to 0 on the next bar downbeat while playing (or immediately when stopped; stopping cancels a waiting Drop). |
| Keep Lows (120 Hz) | Splits the bass below 120 Hz around the processor so kick and sub stay solid |
| Wet/Dry Mix | Blends the processed bus against the dry signal |

## DJ Mode performance rack (HypnoMix Studio)

- **Compact performance rack** (`⌘6`): mounts The Entrancer live on Master or a Drums / Music / Vocals group bus with a compact grid layout.
- **25 genre-organized presets**: pick from 25 built-in presets grouped by genre for instant transitions, builds, and hypnotic bus movement.
- **Full-width Washout `Drop on Beat`**: a dedicated full-width drop bar below Washout returns the wash cleanly on the next bar downbeat.
- **Inline quick-setting buttons on knobs**: switch Drift Bars, Delay Mode (Ping-Pong / Tape / Dub), Delay Division (1/8, 3/16, 1/4), and Keep Lows right on the knob cards without opening a submenu.
- **Double-click to open associated device**: double-click any control or card to open its underlying device in the bottom Device Chain.
- **Custom macros auto-filling grid rows**: custom performance macros automatically fill available grid rows as you add them.
- **MIDI Learn**: map any knob, fader, kill, pad, or Drop button to a hardware controller; mappings are saved automatically.

## Where it runs

| Platform | Format | Install / Usage |
| --- | --- | --- |
| HypnoMix Studio | Bundled plug-in (`hypnomix_entrancer.lua`) + DJ Mode + offline CLI (`hypnomix entrancer`) | Ships bundled with HypnoMix Studio: open **Plug-ins → HypnoMix Entrancer** to insert all 19 controls on any bus or track, synced to Studio's transport. **DJ Mode** (`⌘6`) puts it on the bus you pick (Master or a Drums/Music/Vocals group) inside a compact performance rack with 25 genre-organized presets, full-width Washout **Drop on Beat**, inline quick-setting buttons on knobs, double-click to open the associated device, auto-filling custom macro rows, and MIDI Learn. Its 11 macros, 3 master faders, Drift bars, Delay mode/division, Keep Lows (120 Hz) and Drop drive the plug-in live; the 3-band Isolator, its kills, Sub Hz and the Release FX pads shape the offline render only for now. Offline CLI: `hypnomix entrancer IN.wav --bpm 120 --preset trance_drift`. |
| Ableton Live | Max for Live audio effect (`HypnoMix Entrancer.amxd`) | Verified in Live 12 (2026-11-30). `hypnomix entrancerdevice` builds and installs into Live's User Library. Exposes 13 controls (Filter, Reverb, Delay Mode/Div/Mix, Washout, Drop, Phaser, Width, Pump, Warmth, Mix, Keep Lows); Trance Amount (1.0), Filter Resonance (0.25), Filter Drift (0), base Reverb Size (0.7), and base Delay Feedback (0.45) are fixed internals to keep the Live bar compact. |
| REAPER | JSFX (`hypnomix_entrancer.jsfx`) | Verified in REAPER 7.86 (2026-11-30). `hypnomix reaper probes install` (or **Setup → Extras**) copies it into REAPER's `Effects/hypnomix/` folder. |

All real-time ports use 20 ms one-pole parameter smoothing to prevent zipper noise and flush denormals out of the reverb and delay tails.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#z-entrancer](https://hypnomix.bradfieldenterprises.org/wiki/#z-entrancer)
