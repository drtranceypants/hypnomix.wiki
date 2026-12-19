# Command reference

*all 138 commands, by group, in one line each*

Run `hypnomix` for this list, `hypnomix <command> -h` for a command's full options and examples. Commands that change a Live set or a REAPER project always write a new one next to the original.

## Engineer: stems in, song out

| command | what it does |
| --- | --- |
| `automix` | stems folder → balanced mix + master, with notes on every move |
| `balance` | stems folder → a first fader balance as proposals, with the measurement behind each move (faders only; --plan sends them to the review) |
| `master` | stereo mix → release master at a loudness target (or a reference); options: tonal stabilizer, dynamic EQ, band width, limiter character, harshness, dither, amount |
| `rebalance` | turn vocals / drums / bass / other up or down in a finished stereo mix (separation + residual, true-peak safe) \[extra: ml, or --stems\] |
| `chain` | build the mastering chain (or channel strips) in Live from stock devices, or in REAPER or HypnoMix Studio: no paid plug-ins |
| `devices` | check every Live device by what it does (compressors, gates, limiters, EQ low cut) and suggest settings (writes a new set) |
| `duck` | duck the vocal reverb and delay: tune the ducking you have, or add a sidechained Compressor fed by the vocals (a Live set: writes a new set; a HypnoMix Studio session: compressors are written into the open engine only with --engine --ids) |
| `sidechain` | sidechain compressors: measure the ducking (depth, recovery, timing) and suggest settings (Live sets, REAPER projects and HypnoMix Studio sessions; --apply writes Live sets only) |
| `masking` | which stems fight over which frequencies, and the cut that fixes it (written as a band on the part's own EQ once approved) |
| `align` | phase/polarity/time offset between mics on one source |
| `translate` | mono, phone, earbuds, car, streaming normalisation, codec clipping; --preview to hear MP3 / AAC / as streaming plays it |
| `qc` | release checks: format, silence, true peak, loudness, phase (exit 1 on fail) |
| `album` | an EP or album as a whole: which songs sit apart in level, tone and width, the gap between each pair, order options; ALBUM.md, report first (--plan: trims, tilts and silence as findings) |
| `release` | master → the folder you upload: 24-bit and 16-bit WAV, MP3 320, AAC 256 (FLAC if you like) with tags and cover, and a report with the true peak after decoding; --check first |
| `versions` | instrumental, a cappella, TV mix and radio edit from your own exported stems (no separation); checks the stems add up to the mix; --check first |

## Studio: recording real instruments

| command | what it does |
| --- | --- |
| `prep` | raw takes → mix-ready stems: clicks, clipping, plosives, breaths, hiss, silence, fades |
| `soundcheck` | set your input gain before recording; live meter |
| `takes` | rank takes by clipping, noise, pitch, timing; comp list per section, or write a comp track into a NEW Live set (--comp-into) |
| `vocalign` | align doubles and harmonies to the lead: timing, optional pitch match, formant |
| `alignset` | align vocal parts inside a Live set or REAPER project: warp / stretch markers on your own clips |
| `tune` | natural pitch correction: each note's centre to the song's tuning, vibrato and slides kept |
| `harmony` | the chord and key under the vocal, half bar by half bar, each with how sure it is (what tune pulls notes toward) |
| `naturalness` | before/after check of a pitch correction: vibrato, jitter, slides, voice colour and joins kept? |
| `humanity` | did the fixes keep the feel? vibrato, wobble, timing spread, crest factor kept within the humanity budget |
| `clipmatch` | even out clips recorded at different gain / mic positions (files, Live, REAPER or HypnoMix Studio) |
| `dehiss` | spectral de-hiss + smart gate for one track (free stand-in for a spectral de-noiser) |
| `deess` | split-band de-esser for one vocal: turns down only the 's' moments, lists each one |
| `breaths` | turn breaths between phrases down (not off) on one vocal; report first |
| `voices` | re-arrange harmony stems into Voice 1 (lowest) … Voice N tracks: one fader per harmony step |
| `cleanup` | demo rescue: hum, noise, rumble, DC, silence |

## Ears: measure and compare

| command | what it does |
| --- | --- |
| `renders` | the folder a song's exports go in: \~/Desktop/HypnoMix/\<song>/ (one per song) |
| `measure` | loudness, true peak, bands, stereo, tempo, key → JSON |
| `spectrogram` | spectrogram + loudness curve + average spectrum PNG |
| `key` | song key + section-by-section scale map with confidence; names the disputed note when unsure |
| `pitchcheck` | pitch (cents) + loudness difference between two captures: check every re-render |
| `clicks` | find clicks and crackle in renders and processed files |
| `punch` | transient punch / pumping / harmonics A/B at matched loudness |
| `stems` | who owns which band (and a resonance) in a folder of stems |
| `reference` | what it would take to sound like a reference \[extra: reference\] |
| `match` | mix vs a reference as a list of proposals: tone by band, dynamics, width, loudness |
| `compare` | this bounce against the previous one: aligned, in plain words (loudness, tone by band, width, each section) with level-matched A/B clips of where they differ most |
| `tonal` | tonal-balance targets from your own masters or chosen references; where a mix sits outside the range, with EQ proposals and a plot |
| `harsh` | harshness report: sustained 2-6 kHz build-ups with timestamps (master --harsh tames only those) |
| `sections` | find the song's sections; loudness and vocal balance per section (give --bpm) |
| `separate` | split a mixed song into stems \[extra: ml\] |
| `midi` | audio → MIDI (+ into a Live clip) \[extra: ml\] |
| `critique` | a cloud model (Gemini) listens to a mix: notes by ear \[extra: critique, Gemini or OpenRouter key\] |

## Live: hands on the set (AbletonOSC)

| command | what it does |
| --- | --- |
| `live` | mixer, devices, VST parameters, transport, snapshots, arm/record |
| `loop` | play bars → record → measure → compare; one-change A/Bs |
| `probe` | measure every track while Live plays, after all its plug-ins (Max for Live probe): no renders, a review from what was heard |
| `abset` | one new set with every proposed fix as a switched-off B next to yours: A / B / Blind inside Live, REAPER (`reaper review`) or HypnoMix Studio (Review), loudness-matched |
| `diagnose` | solo every group in the loudest section: who owns the sub, bass, vocal band |

## Projects: REAPER (.rpp), HypnoMix Studio (.ardour), Live (.als) and session-info exports (.txt, read-only)

| command | what it does |
| --- | --- |
| `reaper` | talk to the REAPER that is open: start the bridge, tracks, installed plug-ins, parameters, mixer snapshots, loop takes and one-change A/Bs, diagnose, probes, the A/B review panel, the Align panel |
| `logic` | beta: read the open .logicx project live (tracks, fader, pan, mute, inserts, tempo, markers) beside the saved file, disagreements flagged; make small approved fader, pan and mute moves, each read back (State A / B / C); needs the separately built logic-pro-mcp server and macOS permissions |
| `preflight` | sanity of the files before any work: mixed sample rates or bit depths, stems of different length, duplicates, fake stereo, silent or clipped files, lossy sources, missing files, names that will not travel; report first |
| `project` | look inside a REAPER, HypnoMix Studio or Live project (tracks, folders, items, takes, plug-ins, automation) and render its tracks |
| `import` | import a project from another DAW into a NEW HypnoMix Studio session: .als, .logicx, .band, .dawproject, .rpp, .mid (MPE kept), or .ptx and .aaf (with the HypnoMix Studio add-on, Apple-silicon Macs only so far); audio copied in, the project only read, what was left out listed; --stems DIR adds Live audio exports for MPE tracks (every MPE track also gets a muted plain copy) |
| `importcheck` | how close an imported Live set sounds to the original: imports it, renders it offline with a private silent Studio engine and compares it with Live's own export (loudness, third-octave bands, timing, loudness over time, per-track table); one score, lower is better \[needs the Studio add-on\] |
| `export-project` | export a HypnoMix Studio session (.ardour) to a NEW .dawproject file or .rpp project: tracks, buses/folders, faders, pans, mutes, solos, colours, audio and MIDI regions, sends, markers, tempo map and automation; plug-ins named only, EXPORT-REPORT.md lists what was not carried |
| `als2ardour` | import a Live set into a NEW HypnoMix Studio session folder: tracks, colours, clips as regions (gain, fades, envelopes), faders, sends, groups, tempo; audio copied in; EQ Eight, Glue Compressor, Saturator, Utility and Limiter as ACE EQ, ACE Compressor, Hypnomix Saturator, Hypnomix Utility and Hypnomix Limiter, other devices listed, never guessed (the set is only read) |
| `studiodefaults` | write a NEW HypnoMix Studio session copy with the default HypnoMix plug-ins on every track and Main (the original is only read) |
| `inventory` | read-only inventory of every device, rack macro and plug-in parameter in a Live set (.als), as JSON and Markdown |

## Session files (.als, Live closed or open)

| command | what it does |
| --- | --- |
| `render` | render tracks from a .als to stems without opening Live (clip gain, fades, warps) |
| `plugrender` | render tracks from a .als through their real VST3/AU plug-in chains, offline, faster than real time \[extra: plugins\] |
| `name` | name every track and group by how it sounds (vocal, harmony, guitar, strings, drums…) |
| `turnaround` | Fills engine preview: periodic turnarounds, glitches and fills on a loop, offline (the device does it live) |
| `mine` | tempo, key, tracks, plug-in chains, routing, levels from a set |
| `audit` | flags EQ, stacked limiters, bypassed devices (Live set, REAPER project or HypnoMix Studio session); bounce vs your profile |
| `automation` | list/show/offset/dip automation envelopes (writes a new set) |
| `smooth` | find clicks, level jumps at cuts and spikes on clips; ease them (writes a new set) |
| `cliplevel` | lower harmony clips sitting well under the rest of their track: propose clip-gain raises (Live, REAPER or HypnoMix Studio) |
| `borrow` | offer unused loops from the song's original project as switched-off layers (MIDI nudged to the song's downbeat; writes a new set) |
| `motion` | keep repetitive sections alive: filter sweeps, reverb/delay throws, stutters, gate chops, drop-outs, as options learned from your own automation (writes a new set) |
| `unroll` | turn looped Arrangement clips into one copy per pass, so each pass can be edited on its own (writes a new set) |
| `vocallevel` | vocal level line to line, and upper harmonies under the melody: as heard (solo exports) or from renders; --apply writes per-line volume fixes (writes a new set or .rpp). Run before every final export |
| `edges` | clip edges and fades that cut into a word (a long fade-in ducking the first consonant, a comp edit that loses a sound) |
| `tidy` | retire switched-off tracks (after an archive copy) and put one instrument's clips on one track (a Live set: writes a new set; a HypnoMix Studio session: groups are written into the open engine only with --engine --ids) |
| `order` | put tracks in working order (drums, bass, keys/guitar/synth, vocals, other; low to high) and vocal-stack clips on the track for their pitch (a Live set: writes a new set; a HypnoMix Studio session: groups are written into the open engine only with --engine --ids) |
| `timing` | find hits out of time with the band; nudge only those with warp markers (--clips: also whole clips out of time or drifting, moved part of the way back; writes a new set) |
| `groove` | extract a 1- or 2-bar groove (timing offsets and velocity accents) from MIDI or audio and apply it gently to Live, REAPER or HypnoMix Studio |
| `tempomap` | map the tempo of a take played without a click; warp it to the grid, or make the grid follow it |
| `tempofollower` | real-time onset-based Tempo Follower (Ableton Tempo Follower / BeatSeeker style): track human tempo drift and export a tempo map |
| `loops` | find the best loops in a free-played take; line them up in Session slots (Live) or cue slots (HypnoMix Studio, --cues) to try |
| `loopset` | Loops mode: pick the best sections across stems to loop, align their edges, make variations, put them in Session slots of a new set |
| `loopedges` | trim a loop so its first downbeat sits on the clip start and no early hit of the next bar is stuck on the end (audio and MIDI) |
| `tighten` | pull a take's hits part of the way toward the click, in place (a gentle quantise) |
| `breathe` | let a click-recorded song breathe: small tempo changes by section, with a preview |
| `variations` | vary repetitive loops with unused takes, on new switched-off tracks next to each part (Live), or as A/B clips in cue slots (HypnoMix Studio, --cues) |
| `colour` | propose new timbres where a part sounds the same throughout: width, grit, space, movement or octave, as device chains on switched-off copies, each with a before / after clip (Live sets and HypnoMix Studio sessions; writes a new file or snapshot only for the ones you pick) |
| `distortion` | find audible distortion (clipped takes, overs, hot drive, fast bass compression); propose fixes |
| `refs` | find missing audio files in sets |
| `diff` | what changed between two sets, in plain words (faders, devices, clips, automation) |
| `check` | structural check of a written set before anyone opens it in Live (exit 1 on errors) |
| `profile` | build your sound profile from songs you love |

## Workflow: scan a song, review, fix

| command | what it does |
| --- | --- |
| `demo` | a 40-second demo song with labelled problems (click, level jump, hiss, clipping, a drifting harmony, late hits) to try scan, ab and fix on nothing of your own; a folder of stems or a REAPER project |
| `scan` | first pass: run every check on a set or a folder of recordings, change nothing, write REVIEW.md |
| `fix` | apply only the findings you approved, into ONE new set (original untouched) |
| `taste` | your tastes and standards from your own finished songs: levels, pans, sends, chains, vocals (TASTE.md); --library studies every set on this computer: style plus where to improve |
| `prefs` | your preferences, asked once: targets, protected tracks, how you like to review |
| `ab` | before/after clips for each proposed fix (clips, tuning, timing nudges, device changes it can model), level-matched, so you hear it before approving |
| `review` | the review as one page: play each A/B, tick approve / skip / change |
| `history` | every version fix wrote for a song: list, diff, undo into a new set, rebuild without one item |
| `handoff` | turn the by-hand list into your DAW's own words: HANDOFF.md checklist by position, plus markers (a new set with locators, a new REAPER project with markers, or a MIDI marker file and CSV) |
| `watch` | watch a set or project while you work: a quick incremental scan on every save (read-only) |

## Workshop: new parts, textures and effects from your own song

| command | what it does |
| --- | --- |
| `chords` | read the chords of a song bar by bar from its recording or session, each with how sure it is: the first page of a lead sheet |
| `feel` | measure how your own players sit against the grid (per instrument and slot, swing, velocity habits) from the recording |
| `humanise` | give a part made by rule the feel measured from your own song: gentle timing and velocity habits, never quantising your parts |
| `leadsheet` | the song on one page (bars, tempo map, key, chords, sections, feel, drum hits, vocal gaps): read from a recording or made from a few typed lines, corrected by you |
| `drums` | a drum part that fits the song's grid, feel and sections, as editable MIDI takes to choose from |
| `part` | a bass, chord, pad or melody part that follows the song's chords and keys, as editable MIDI takes to choose from |
| `hear` | audition a part as a labelled sketch over your own mix, level-matched, with a click and a bar-by-bar chart |
| `land` | place a chosen take into a NEW copy of your session as a switched-off track, or as plain files; report first, never in place |
| `loopbox` | a local box of loops from your own folders and your own song: find, audition and fit them to the song's tempo and key |
| `chop` | re-cut a recording on its own hits into a new arrangement that keeps the song's skeleton |
| `granulate` | turn a recording into clouds of tiny grains for texture, with controls for size, density, pitch and spread |
| `sampler` | play slices of your own audio as notes: a MIDI part plus a rendered take |
| `reverb` | a reverb made by hypnomix, rendered offline: rooms, plates and halls, level-matched and true-peak safe |
| `echo` | a feedback delay with darker, moving repeats, in time with the song's tempo map |
| `degrade` | worn-tape and lo-fi wear for a part: wobble, noise, dropouts, lost highs and bit depth, level-matched |
| `stack` | a choir that follows the chords: harmonies built from a vocal at the song's chord tones, vowel colour kept |
| `pulse` | a rhythmic gate or pulse that follows the song's own drum hits |
| `recipe` | run several Workshop steps in order as one named recipe; report first, new files only |

## App: no terminal, no AI needed

| command | what it does |
| --- | --- |
| `app` | the first pass in a window: choose a song, hear each fix, approve, apply (this computer only) |
| `device` | make the Max for Live device: review from inside Live, and jump Live to each finding |
| `chatdevice` | make the HypnoMix AI Chat device: floating AI assistant chat window inside Live |
| `arrangerdevice` | make the HypnoMix AI Arranger device: AI part generation and loop redo inside Live |
| `remixerdevice` | make the HypnoRemix device: AI song remixer, critic ratchet, HypnoMaster, and 64-pad micro-sample kit inside Live |
| `abdevice` | make the HypnoMix Snapshot A-B device: whole-set A/B/C/D mix snapshots inside Live |
| `aligndevice` | make the Hypnomix Align device: align a vocal stack from inside Live |
| `turnarounddevice` | make the HypnoMix Turnaround device: turnarounds, glitches and fills at the end of every phrase, live in Live |
| `entrancerdevice` | make the HypnoMix Entrancer device: bipolar filter, reverb wash, tempo delay, phaser, width, pump and warmth, live in Live |
| `store` | the HypnoMix store: search, install, update and uninstall free and open-source plug-ins, synths, drum kits and sample packs |
| `engine` | HypnoMix Studio, the add-on (Apple-silicon Macs on macOS 13 or later; beta for Intel Macs and Windows 10/11 64-bit): what is added, and (only with --yes) fetch it once, checked against a SHA-256 before it is used, or remove it; report first |

## Setup

| command | what it does |
| --- | --- |
| `install` | install the Live remote script into Live's User Library (--dry-run shows it first) |
| `doctor` | check ffmpeg and the Python packages (and, if you use Live: AbletonOSC, BlackHole, plug-in parameter access) |
| `report` | write a problem report on this computer (what happened, your setup, the last job's log, a crash record), with paths, names and keys hidden as far as it can tell; prints it, nothing is sent; --copy and --open help you send it yourself |
| `plugins` | list the plug-ins installed on this computer (VST3, Audio Units, CLAP, LV2), mark the free ones HypnoMix knows, optionally load each safely; --save keeps the list in your preferences \[--check: extra plugins\] |
| `plugrecs` | recommend plug-ins per track and for Main from what each needs and what you have installed (advice only; nothing is written into your set) |

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#commands](https://hypnomix.bradfieldenterprises.org/wiki/#commands)
