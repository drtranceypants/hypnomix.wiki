# The Entrancer

*Slow, hypnotic, section-aware bus movement & DJ Mode Slow-Mo · HypnoMix Studio, Ableton Live, and REAPER*

**The Entrancer** is HypnoMix's master and group-bus song-evolution processor. Where *Turnaround* adds short, punchy bar-end fills, The Entrancer adds slow, hypnotic movement across sections so static loops and arrangements breathe over time.

## Controls

| Control | What it does |
| --- | --- |
| Trance Amount | Master depth scaling filter drift, reverb wash, delay, phaser, width breathing, pump, and warmth |
| Filter Pos (-LP / +HP) | Bipolar TPT SVF DJ filter: negative sweeps warm low-pass (18 kHz down to 180 Hz), positive sweeps airy high-pass (25 Hz up to 3.5 kHz), 0 (`Flat`) is transparent bypass |
| Filter Resonance | Resonance of the bipolar SVF (0 to 0.85) |
| Filter Drift & Drift Bars | Slow tempo-synced multi-bar LFO (or beat-synced wobble) drifting the filter around its position |
| Reverb Wash & Size | Lush diffuse space reverb wash (Hall, Plate, or Shimmer in DJ Mode) with stereo decorrelation and high damping |
| Delay Mix, Mode, Div, Feedback | Tempo-synced bus delay in Ping-Pong, Tape, Dub, Stereo, Shimmer, or Slap mode (1/8, 1/8T, 3/16, 1/4, 1/2, or 2-bar divisions, with Full Mix or Drums Only input) |
| Slow Phaser | Tempo-synced allpass phaser (2, 4, or 8 stages in DJ Mode) sweeping 300 Hz to 2.4 kHz |
| Width Breathe | Slow Mid/Side stereo width modulation |
| Trance Pump, +1 Beat, Drums Dry & Wet/Dry | Tempo-synced (1/4, 1/8, or 1/2) sidechain pump envelope with dedicated **Wet/Dry** slider, **+1 Beat** toggle (shifts pump start by 1 beat so Beat 1 — the downbeat — plays un-ducked at full impact), and **Drums Dry** toggle (preserves percussive drum transients and kick punch while synths, pads, vocals, and tails pump around them) |
| Warmth, Saturation & Distortion | Unity-gain-normalized tanh warmth plus selectable Tape, Tube, Console, Fuzz, and Wavefold drive characters |
| Washout (Fade-to-Grey) & Drop on Beat | One-knob transition macro: lifts high-pass filter, swells reverb and delay, and fades out the dry signal past 0.5. Click the full-width **Drop on Beat** button to return Washout to 0 on the next bar downbeat while playing (or immediately when stopped; stopping cancels a waiting Drop). |
| Keep Lows (120 Hz) | Splits the bass below 120 Hz around the processor so kick and sub stay solid |
| Wet/Dry Mix | Blends the processed bus against the dry signal |

## DJ Mode performance rack & Slow-Mo (HypnoMix Studio)

- **Streamlined 1-row top knobs & 1-row bottom faders** (`⌘6`): mounts The Entrancer live on Master or a Drums / Music / Vocals group bus with all 13 performance knobs arranged in one horizontal row at the top, 8 momentary Release FX pads in the middle, and all 7 Isolator, Sub, and Master faders unified in one horizontal row at the bottom, backed by **30 genre-organized presets**.
- **`Slow-Mo` poly-phrased evolution**: click **Slow-Mo** in the DJ Mode bar to engage slow, tempo-synced poly-phrased knob automations where multiple effects swell in and recede together across sections — sweeping up to 80–90% of max travel without ever pegging knobs at 100%. Choose from **6 musical presets** (*Dream Drift*, *Velvet Tide*, *Gentle Pulse*, *Cosmic Shimmer*, *Dub Currents*, and *Subtle Breathe*) and tempo-synced phrase rates from **`1` to `64` bars** (`1`, `2`, `4`, `8`, `16`, `32`, or `64` bars). Turning a knob by hand biases its evolving range smoothly around your move.
- **Per-knob `On` / `Off` bypass & `Slow-Mo`-only `Auto` buttons**: every knob card has an **On** / **Off** button that temporarily bypasses that effect to its neutral setting while remembering your dialled value when turned back **On**. While **Slow-Mo** is active, every knob card also reveals an **Auto** toggle (hidden when Slow-Mo is off) so you choose which knobs evolve and which hold steady.
- **3-band live Isolator & kills + `Keep Lows`**: Low, Mid, and High isolator faders with instant **KILL** buttons alongside **Keep Lows** (keeping sub-bass below 120 Hz clean and solid).
- **Full-width Washout `Drop on Beat`**: a dedicated full-width drop bar below Washout returns the wash cleanly on the next bar downbeat.
- **8 momentary Release FX pads (`Keys 1–8`) & one-click `Fill: Master` / `Fill: Drums`**: hold (or Latch) pads `1`–`8` for momentary beat rolls (1/4–1/32), Vinyl Brake, Backspin, Echo Out, and Riser sweeps that snap cleanly back to your knob settings on release. In the Release FX header, **Fill: Master** and **Fill: Drums** automatically insert [HypnoMix Turnaround](Turnaround) (before any Limiter) if needed and trigger a turnaround fill on the next beat.
- **Inline quick-setting buttons, Device link & MIDI Learn**: switch Drift rates, Delay mode and division, Full Mix / Drums Only delay feed, and per-knob character presets right on the cards; double-click any control or card to open its underlying device in the bottom Device Chain; custom macros auto-fill grid rows; and **MIDI Learn** maps any knob, fader, kill, pad, or Drop button to a hardware controller.

## Where it runs

| Platform | Format | Install / Usage |
| --- | --- | --- |
| HypnoMix Studio | Bundled plug-in (`hypnomix_entrancer.lua`) + DJ Mode + offline CLI (`hypnomix entrancer`) | Ships bundled with HypnoMix Studio: open **Plug-ins → HypnoMix Entrancer** on any bus or track, synced to Studio's transport. **DJ Mode** (`⌘6`) drives it live on Master or a Drums/Music/Vocals group bus with 30 genre-organized presets, **Slow-Mo** (6 presets across 1–64 bars), per-knob **On**/**Off** bypass and **Auto** toggles, 3-band live Isolator & kills, **Keep Lows** (120 Hz), full-width Washout **Drop on Beat**, 8 momentary Release FX pads (`Keys 1–8`), one-click **Fill: Master** / **Fill: Drums**, and MIDI Learn (variable Sub Hz shapes the offline render; on an older \<28-port engine plug-in, Isolator and kills shape the offline render only). Offline CLI: `hypnomix entrancer IN.wav --bpm 120 --preset trance_drift`. |
| Ableton Live | Max for Live audio effect (`HypnoMix Entrancer.amxd`) | Verified in Live 12 (2026-12-10). `hypnomix entrancerdevice` builds and installs into Live's User Library. Exposes 13 controls (Filter, Reverb, Delay Mode/Div/Mix, Washout, Drop, Phaser, Width, Pump, Warmth, Mix, Keep Lows); Trance Amount (1.0), Filter Resonance (0.25), Filter Drift (0), base Reverb Size (0.7), and base Delay Feedback (0.45) are fixed internals to keep the Live bar compact. |
| REAPER | JSFX (`hypnomix_entrancer.jsfx`) | Verified in REAPER 7.86 (2026-12-10). `hypnomix reaper probes install` (or **Setup → Extras**) copies it into REAPER's `Effects/hypnomix/` folder. The REAPER build is a smaller twin, not a port: a 2-pole DJ filter, a 4-comb reverb (not the 8-line Hall, Plate and Shimmer reverb), 3 delay modes and 3 divisions, one phaser, width, pump and warmth; no isolator, kills or distortion, and its defaults and ranges differ. Its reverb is scaled so it never adds gain at any size, and its output has a soft ceiling: untouched below -1 dBFS, then a smooth knee that never passes 0 dBFS. Bar lengths follow the project's time signature. |

All real-time ports use 20 ms one-pole parameter smoothing to prevent zipper noise and flush denormals out of the reverb and delay tails. In HypnoMix Studio the Entrancer sounds the same at any audio buffer size. Tape and Warm saturation (and Warmth with either) run at twice the sample rate there and in the Live device, so heavy drive adds little false tone (aliasing); Tube keeps its original sound. Warmth in the REAPER build runs at twice the sample rate too.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#z-entrancer](https://hypnomix.bradfieldenterprises.org/wiki/#z-entrancer)
