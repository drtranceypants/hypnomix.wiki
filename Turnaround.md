# HypnoMix Turnaround and loops

*Fills on a running loop, clean loop edges, and loop sets made from your stems or long takes · Ableton Live, REAPER, HypnoMix Studio, and offline*

Four tools work together here. HypnoMix Turnaround runs live in Ableton Live (Max for Live), REAPER (JSFX) and HypnoMix Studio (a bundled plug-in), `hypnomix turnaround` renders the same fills offline for any DAW, and `loopedges` and `loopset` prepare loop material (with Live Session set building).

## The fill timeline in HypnoMix Studio

In HypnoMix Studio the Turnaround device shows its own timeline: a strip of 16 bars with the loop region shaded, a block where each fill lands (the last **Where** steps of every **Phrase**, after the **Offset**; with **Grow** on, every second fill is twice as long and every fourth four times, and the block is taller) and a playhead that moves while the song plays. Picking a preset moves the blocks to that preset's phrase and fill length. The strip follows the loop when one is on, and pages along as the song plays.

## Where it runs

| Platform | Format | Install / Usage |
| --- | --- | --- |
| HypnoMix Studio | Bundled plug-in (`hypnomix_turnaround.lua`) + DJ Mode quick-fill buttons + offline renderer (`hypnomix turnaround`) | Ships bundled with HypnoMix Studio: open **Plug-ins → HypnoMix Turnaround** (all 18 fill effects, 3 modes — **Predictable**, **Random**, and **Echo Throws** — 16 presets, and instant **Fill Now**, synced to Studio's transport; its device panel is labelled **TURNAROUND** and its Amount readout **AMOUNT**). In **DJ Mode** (`⌘6`), click **Fill: Master** or **Fill: Drums** in the Release FX header to automatically insert HypnoMix Turnaround (before any Limiter) on Master or the Drums bus/tracks and fire a turnaround fill on the next beat. Offline CLI: `hypnomix turnaround LOOP.wav --bpm 124`. |
| Ableton Live | Max for Live audio effect (`HypnoMix Turnaround.amxd`) | `hypnomix turnarounddevice` builds and installs into Live's User Library (pure native MSP signal chain, all 18 fill effects, **Predictable** / **Random** / **Echo Throws** modes, 16 presets, and instant **Fill now**) |
| REAPER | JSFX (`hypnomix_turnaround.jsfx`) | Verified in REAPER 7.86 (2026-11-30): fills follow the transport and land on phrase ends. `hypnomix reaper probes install` (or **Setup → Extras**) copies it into REAPER's `Effects/hypnomix/` folder (11 core fill effects synced to REAPER's transport). Its buffers follow the sample rate and hold reverse and rearrange down to 40 BPM in 4/4 at any rate; below that, or in a very long bar, they read as far back as they can instead of playing wrong audio. A bar is the project's real bar (3/4 and 6/8 work), not always 4/4. |

## HypnoMix Turnaround (Fills)

`hypnomix turnarounddevice` makes the HypnoMix Turnaround Max for Live audio effect and puts it in your Live User Library (or `--out` a folder). Drop it on a track playing a loop (or trigger **Fill: Master** / **Fill: Drums** live in HypnoMix Studio's DJ Mode). Every few bars — or on demand with **Fill now** — it varies the end of the phrase: repeats, stutters, reverses, crushes, echoes, gaps, or clean dub/ping-pong delay throws in **Echo Throws** mode (which ring across Beat 1 without chopping the dry groove).

| Control | What it does |
| --- | --- |
| Mode | **Predictable** (deterministic phrase-consistent fills), **Random** (fresh multi-segment fills), or **Echo Throws** (short delay throws that leave the dry groove intact) |
| Fill now | Fires an immediate turnaround fill on the next beat (or right away when stopped) |
| Cycle | A fill every 4, 8 or 16 bars |
| Where | How long the fill is: the last 4, 8, 16 or 32 steps of the cycle |
| Level | 1 subtle, 2 busier, 3 wild |
| Chance | How likely each fill is to play at all |
| Evolve | A new pattern every N fills (0 keeps one pattern) |
| Effect weights | How often each effect is picked; 0 turns it off |
| Keep lows | Keeps the bass and kick steady under the fill |
| Mix | Fill against the dry loop |

## Crazy delays and DJ moves

A second panel on the right of the device holds seven more effects. They start at 0 (off), so your fills sound as they did until you turn one up; turn a few up and the device picks them like any other.

| Dial | What you hear |
| --- | --- |
| Tape echo | A warm, slightly wobbly tape delay that saturates as it repeats |
| Ping-pong | Echoes that bounce left and right |
| Dub | A dub throw: the feedback climbs through the fill, band-passed and gritty, and rings on into the next phrase |
| Spiral | The delay time sweeps while it repeats, so the echoes dive down in pitch (or rise up) |
| Backspin | The record is spun back and fades out just before the downbeat |
| Scratch | A baby scratch back and forth on the first beat of the fill |
| Jet | A flanger sweep, the classic jet-plane whoosh |

The delay tails keep ringing past the downbeat, like a DJ throwing an echo. In `turnaround` the names work in `--weights`, for example `--weights dub=3,spiral=2,backspin=1`.

Every cut gets a short fade, so fills never click, and the timing follows Live's transport.

## Hear it offline: turnaround

`hypnomix turnaround fx LOOP.wav --bpm 124` renders the same fills onto a loop file without opening Live, with the same controls as flags (`--cycle`, `--where`, `--level`, `--chance`, `--evolve`, `--weights repeat=3,echo=0`, `--seed`, `--mix`). The same seed gives the same fills as the device. `--json` writes the pattern it chose.

## Built-in presets

Use `--preset NAME` (or `--list-presets`) on the CLI, pick one from the **Preset** menu (`Custom` or 1..7; turning any dial afterwards switches back to `Custom`) in the Live Max for Live device, or pick a template from the **Preset** slider (`0 = Custom`, `1..7`) in the REAPER JSFX plugin (a preset applies only when you move the slider, never when a project loads, so your saved dial settings stay; the dials then update to the preset's values). Any flag you pass alongside `--preset` overrides just that parameter.

| Preset | JSFX | Character |
| --- | --- | --- |
| `subtle_groove` | 1 · Subtle Groove | 8-bar cycle, short 4-step fills, gentle repeats, filters, and echoes at 75% wet |
| `club_build` | 2 · Club Build | 4-bar club turnaround with snare rolls, filter sweeps, drops, and risers |
| `dub_throw` | 3 · Dub Throw | Spacious dub and tape echo throws ringing across the downbeat |
| `glitch_hop` | 4 · Glitch Hop | Choppy, syncopated stutters, reverses, gates, bit-crush, and rearranged steps |
| `trance_lift` | 5 · Trance Lift | Long 8-bar euphoric lifts with rolls, filter sweeps, gates, and diffuse washes |
| `vinyl_dj` | 6 · Vinyl DJ | Turntable tricks: tape stops, half-time, backspins, scratches, and jet flanger |
| `wild_break` | 7 · Wild Break | High-energy, dense multi-effect chaos across the final bar of every 4-bar phrase |

## Clean loop edges: loopedges

`hypnomix loopedges FILE --bpm 124 --bar 9 --bars 4` cuts a loop so its first downbeat sits exactly at the clip start and nothing of the next bar's first hit leaks onto the end. It works on audio (WAV, FLAC, AIFF) and on MIDI files. Use `--downbeat` for where bar 1 starts in seconds, `--bpb` for beats per bar and `--fade-ms` for the edge fades.

## Loop sets: loopset

loopset finds the parts of a song that loop best, labels each section (Intro, Verse, Chorus, Bridge, Outro) from bar-to-bar repetition and energy, and builds a Session set of them to jump between. It has two modes.

**From stems.** Export every track from your song (all starting at bar 1) and run `hypnomix loopset STEMS_FOLDER`. It finds the tempo and the first bar from the drums, scores every 1, 2, 4 and 8 bar window on seam quality, section steadiness, pitch accuracy (for pitched stems), and timing consistency against the track's own groove (never punishing human swing or lay-back). It keeps the best `--top` (6) across sections, cuts every stem on the same clean edges, and makes `--variations` (4) of the drum loop. `--complexity subtle|normal|complex` sets how far the variations go.

**From long takes.** `hypnomix loopset --takes SET.als` reads a Live set with long recorded audio or MIDI takes (bass, synth, keys, guitar, drums — main lane and Live 12 take lanes). For each track (`--tracks "Bass,Keys"` to choose) it finds the best-timed, in-tune `--per-track` (6) loops, labels each by song part, fixes audio edges with `loopedges`, and fixes MIDI edges with human feel (only the first note nudges onto the clip start if within 1/16, interior notes are never quantised, and notes crossing the loop end are trimmed cleanly so the next pass starts clean).

**Session rows & JSON.** Add `--set SET.als --apply NEW.als` (stems mode) or `--apply NEW.als` (takes mode) to write a new Live set with a "\<track> loops" track per source and **8 Session scene rows by default** (pass `--rows N` for more), ordered by song part then rank (for example `Verse 1 · 4b`, `Chorus 1 · 4b`, `Bridge 1 · 4b` — with no accidental BPM text so scene-header tempo parsing stays intact). Extra scenes are written into the new set automatically when the source set has fewer rows. Pass `--json` to print a machine-readable summary (used by the HypnoMix Studio Arranger panel and assistant). It never overwrites a file: give it a new name. Close the original set in Live before you open the new one.

HypnoMix Turnaround sits well on the new loop tracks: fire a scene, and the fills keep it moving.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#turnaround](https://hypnomix.bradfieldenterprises.org/wiki/#turnaround)
