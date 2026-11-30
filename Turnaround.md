# HypnoMix Turnaround and loops

*Fills on a running loop, clean loop edges, and loop sets made from your stems or long takes · Ableton Live, REAPER, and offline*

Four tools work together here. HypnoMix Turnaround runs live in Ableton Live (Max for Live) and REAPER (JSFX), `hypnomix turnaround` renders the same fills offline for HypnoMix Studio or any DAW, and `loopedges` and `loopset` prepare loop material (with Live Session set building).

## Where it runs

| Platform | Format | Install / Usage |
| --- | --- | --- |
| HypnoMix Studio | Offline renderer (`hypnomix turnaround`) | `hypnomix turnaround LOOP.wav --bpm 124` renders phrase-end fills offline with the same seeded patterns — Studio's Lua DSP engine cannot safely hold multi-bar capture buffers without real-time GC stalls (a native LV2/CLAP port is post-1.0) |
| Ableton Live | Max for Live audio effect (`HypnoMix Turnaround.amxd`) | `hypnomix turnarounddevice` builds and installs into Live's User Library (all 18 fill effects) |
| REAPER | JSFX (`hypnomix_turnaround.jsfx`) | `hypnomix reaper probes install` (or **Setup → Extras**) copies it into REAPER's `Effects/hypnomix/` folder (11 core fill effects synced to REAPER's transport) |

## HypnoMix Turnaround (Fills)

`hypnomix turnarounddevice` makes the HypnoMix Turnaround Max for Live audio effect and puts it in your Live User Library (or `--out` a folder). Drop it on a track playing a loop. Every few bars it changes the end of the loop: repeats, stutters, reverses, crushes, echoes, gaps, so the loop doesn't sound the same each time round.

| Control | What it does |
| --- | --- |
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

Use `--preset NAME` (or `--list-presets`) on the CLI, or pick a template from the **Preset** slider (`0 = Custom`, `1..7`) in the REAPER JSFX plugin. Any flag you pass alongside `--preset` overrides just that parameter.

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

loopset finds the parts of a song that loop best and builds a set of them for you to play with. It has two modes.

**From stems.** Export every track from your song (all starting at bar 1) and run `hypnomix loopset STEMS_FOLDER`. It finds the tempo and the first bar from the drums, scores every 1, 2, 4 and 8 bar window on how well its end leads back to its start and how steady the section is, keeps the best `--top` (6) from different sections, cuts every stem on the same clean edges and makes `--variations` (4) of the drum loop. `--complexity subtle|normal|complex` sets how far the variations go.

**From long takes.** `hypnomix loopset --takes SET.als` reads a Live set with long recorded takes (a B-take of a guitar part, say). For each track (`--tracks "Guitar,Keys"` to choose) it finds the best `--per-track` (6) loops, makes variations, and adds `--combos` (16) scenes that play loops from different tracks together.

Add `--set SET.als --apply NEW.als` (stems mode) or `--apply NEW.als` (takes mode) to get a new Live set. It adds a "\<track> loops" track for each source, fills scenes named "Combo n", "Pick n" and "Pick n v2", warps every clip at the set's tempo, and uses the set's empty scenes before adding new ones. It never overwrites a file: give it a new name. Close the original set in Live before you open the new one.

HypnoMix Turnaround sits well on the new loop tracks: fire a scene, and the fills keep it moving.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#turnaround](https://hypnomix.bradfieldenterprises.org/wiki/#turnaround)
