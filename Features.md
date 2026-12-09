# What it can do

*every command, grouped the way you'll use them · run hypnomix \<command> -h for full options · new = passes its tests and the structure check, still young: keep your original and listen*

## First pass

scan a song, hear each fix, approve, apply

- **`app`<sup>new</sup>**: The whole first pass in a window: choose a song, hear each fix, approve, apply. No terminal and no AI needed.
- **`device`<sup>new</sup>**: A Max for Live device: step through the findings inside Live, and Live jumps to each one.
- **`chatdevice`<sup>new</sup>**: A Max for Live audio effect (`HypnoMix AI Chat.amxd`) that passes audio through untouched and opens a floating, resizable HypnoMix AI Assistant chat window inside Live.
- **Teacher mode<sup>new</sup>**: The app's Teacher tab teaches audio production in your own DAW (Live, REAPER or HypnoMix Studio): the complete course from what sound is to releasing a song (14 chapters, 148 to 156 lessons depending on your DAW, with audio examples, quizzes and a glossary), a 101 crash course, or a tour of HypnoMix. Free, and no AI needed.
- **`prefs`**: Asked once: your loudness targets, tracks to protect, what is deliberate, and how you like to review. It checks every answer (a loudness target of `abc` is refused with the numbers that would work) and remembers what you usually approve and skip.
- **`demo`<sup>new</sup>**: A 40-second synthetic song with six labelled problems (a click, a level jump, hiss, clipped peaks, a drifting harmony, late hits), as stems or a REAPER project, to learn the whole loop on nothing of your own.
- **`preflight`<sup>new</sup>**: Checks the files before any work: mixed sample rates or bit depths, stems of different length or that start apart, duplicates, fake stereo, silent or clipped files, lossy sources, missing files, names other systems refuse. Report first; `prep` repairs what it can.
- **`scan`**: Runs every check on a Live set, a REAPER project, a HypnoMix Studio session, or a folder of recordings or stems from any DAW. Changes nothing. Writes `REVIEW.md`, most severe first, with each kind of fix explained once and every item holding only what is its own, and lists any check that could not run. On a REAPER project it also judges each ReaComp (`devices`) and checks the project file itself (`structure`: it reads back exactly, folders close, sends come from real tracks, faders at the top or nearly silent; listed only). A re-scan keeps your decisions on their own findings and never reuses another song's folder.
- **`project`<sup>new</sup>**: Looks inside a REAPER project, a HypnoMix Studio session or another DAW's plain-text session-info export (read-only) without opening the DAW: tracks, buses, items or regions, takes, plug-ins and automation. `--render` renders each track to a full-length mono file (stereo sources are summed to one channel).
- **`reaper`<sup>new</sup>**: Talks to the REAPER that is open: starts the bridge, lists tracks, installed plug-ins and their parameters. `reaper snapshot` saves every fader, pan, mute, solo, send and plug-in setting, puts one back as a single undo step, and says what changed between two in plain words; `reaper loop --bars 33-40` renders and measures that stretch against the previous take, with a one-change A/B heard at matched loudness; `reaper diagnose` solos each folder in the loudest bars and says who owns the sub, the bass and the vocal band; each run keeps its files in a new numbered folder (run-001, run-002 …), so an earlier run is never replaced. HypnoMix Probe and HypnoMix Main (REAPER effects) and the Review and Align panels draw their own modern windows with live meters, and each has a built-in step-by-step guide behind its **?**. The snapshot, loop and diagnose tools are new: run on a two-track test project in REAPER 7.86 (2026-11-26), not on a real song and not judged by ear; `diagnose` has not been tried on a project with folders. The windows and their guides were opened and captured by screenshot, not clicked through by hand, and nothing was tried on Windows.
- **`logic`<sup>beta</sup>**: A live link to the project open in the DAW whose projects are `.logicx` packages, through the logic-pro-mcp server (MIT, built separately). `hypnomix logic status` says whether the DAW runs, which project is open and which macOS permissions are missing; `hypnomix logic read` lists tracks (fader in dB, pan, mute, solo), tempo and markers, with `--plugins` and `--params` the inserts and readable stock settings, beside the saved file with every disagreement flagged; `hypnomix logic set TRACK --db -1.5` (or `--to-db`, `--pan`, `--mute`) makes one approved move, reads it back and reports State A (written and read back), B (not verified) or C (failed). At most 3 dB (pan 0.25) per move; nothing is saved. dB follow the DAW's fader law, measured step by step; pan reads as the DAW shows it (C, 13 L). Mute runs only while the DAW is the app in front, because it can fall back to keystrokes. Checked live on a stock template; mute, inserts and parameters not yet live ([`docs/LOGIC.md`](Logic)).
- **`ab`**: Before-and-after clips for each proposed fix, at matched loudness, so you hear it before you approve it: clip fixes, tuning, timing nudges, masking cuts, and changes to nine of Live's stock devices (Compressor, Glue Compressor, Gate, EQ Eight, Utility, Limiter, and simple approximations of Saturator, Delay and Reverb), the last labelled as a model of the device, not Live itself. On a REAPER project it renders clip fixes, timing nudges, ReaComp changes and masking cuts with HypnoMix's own renderer (never REAPER itself); a ReaComp or masking pair is labelled as a model.
- **`review`**: The whole review as one page: play A, play B, click approve, skip or change. Approve part of a move with an amount, decide the ones like this together, read why each technique works, leave notes, and merge a collaborator's review.
- **`fix`**: Applies only what you approved into one new set, then measures it again to show which problems are gone. Refuses a set that changed since the scan, never overwrites a file, asks again before a protected track. Before it writes it lists every file it is about to create and the clean-ups that are on by default (`--no-defaults` leaves them out); afterwards it lists what it did not apply and what to do next. `fix DIR --list --undecided --top 15` pages through a long scan and `--show ID` prints one finding in full.
- **`check · diff`**: Every set HypnoMix writes gets a structure check before you open it, and a plain list of what changed. Tracks are matched by id, so a new order or new names show as expected changes, not errors.
- **`taste`**: Reads your own finished songs: fader levels against the lead, panning, reverb and delay amounts, device chains, what you automate. What you always do becomes a standard; what varies becomes a question. `--library` studies every set on your computer at once (in seconds after the first run) and adds where you could improve, with the evidence.
- **`profile`**: Your sound as measured ranges, from songs you love.
- **`handoff`<sup>new</sup>**: Turns the by-hand list into a checklist in your DAW's own words, in song order, with what to listen for and a marker at each spot: locators in a new Live set, markers in a new REAPER project, or a MIDI marker file and CSV for any other DAW.
- **`history`<sup>new</sup>**: Every version `fix` wrote for a song: list them, see what changed between two, undo to any version or rebuild without one fix. Undo always writes a new set.
- **`watch`<sup>new</sup>**: Keeps an eye on a set while you work: every time you save, a quick check of only what changed. Read-only.
- **`import`<sup>new</sup>**: Brings a project from another DAW across as a NEW HypnoMix Studio session (`import PROJECT OUTDIR`, or Import in the DAW view's engine panel): a `.als`, `.logicx`, `.dawproject` or `.rpp` project, or a `.mid` file with every channel message kept (MPE too), and with the HypnoMix Studio add-on (Apple-silicon Macs, and a beta for Intel Macs and Windows) a `.ptx` session or an `.aaf` export. Tracks and their regions with the audio copied, and what each file type holds of faders, pans, mutes and tempo; plug-ins listed by name where the file type has them; `IMPORT-REPORT.md` lists what was left out. The project is only read. [What each file type carries.](HypnoMix-DAW)
- **`als2ardour`<sup>new</sup>**: Brings a Live set across as a NEW HypnoMix Studio session folder (`als2ardour SET.als OUTDIR`): tracks, clips, fades, gain, automation and tempo, with the audio copied (written and re-read by HypnoMix; not yet opened in a released DAW). The Live project is only read, and EQ Eight, Glue Compressor, Saturator, Utility and Limiter come across as ACE EQ, ACE Compressor, Hypnomix Saturator, Hypnomix Utility and Hypnomix Limiter with their settings; `IMPORT-REPORT.md` lists what they could not take and everything that was not carried (other devices, plug-ins, warp maps, Session clips). [HypnoMix Studio.](HypnoMix-DAW)
- **`export-project`<sup>new</sup>**: Exports a HypnoMix Studio session to a NEW `.dawproject` file or `.rpp` project (`export-project SESSION.ardour OUT.dawproject`): tracks, buses and folders, faders, pans, mutes, solos, colours, audio and MIDI regions, sends, markers, the tempo map and volume/pan automation. The session is only read; plug-ins are named, never translated, and `EXPORT-REPORT.md` lists what was not carried. Checked by unit tests on synthetic sessions.
- **`inventory`<sup>new</sup>**: A read-only list of every device in a Live set (`inventory SET.als [--json OUT] [--md OUT]`): stock device parameters, rack chains and macros, Max for Live patches, and plug-ins with their plain parameters. Plug-in state that cannot be read is given only as a byte count and SHA-256, never guessed. Checked by unit tests on synthetic sets.
- **`store`<sup>new</sup>**: Free and open-source plug-ins, synths, instruments, drum kits and sample packs, from their publishers' own downloads: `search`, `info`, `install`, `uninstall`, `updates`. Mac only for now. Nothing downloaded is run, and a download that cannot be checked against a SHA-256 is refused unless you confirm it with `--unverified`. The app's Store tab does the same. [The store.](Store)
- **Studio UI, Clip Viewer & Preferences<sup>new</sup>**: HypnoMix Studio opens at 100% default UI zoom (comfortable `1.5×` Studio scale, adjustable from `70%` to `130%` in the **Zoom** toolbar popover) alongside separate **Themes** controls, `Shift+Scroll` horizontal and column-width zoom across Arrange, Session & Mixer, and single-row toolbars with a right-end **More ▾** overflow menu. Every device (built-in, LV2/Lua, and external AU/VST3) supports **Custom-Titled Device Presets** (save, retitle, recall, and delete from **Presets** or its pop-out window); the **Mixer** defaults to collapsed Group Buses (`▸ N` / `▾ N` pill + **Groups** toolbar toggle); the bottom **Devices / Clip** bar enforces a comfortable `>= 220px` minimum height with non-clipping knob readouts; **Review** includes **Global Fix Strength** (**Low** 35% / **Med** 65% / **High** 100% + `5%`–`100%` slider); and **Export Audio** (`⇧⌘R`) opens a Finder folder picker when clicking **Output Folder** or **Browse…** (WAV, FLAC, or MP3). Its Ableton-style Clip Viewer & MIDI Editor combines a waveform viewer, transient detection & alignment (**Map → Warp**, **Align Transients**), per-clip Tune & Warp markers, Clip Envelopes, and a full MIDI Piano Roll. Press `⌘,` for **Studio Preferences** (Audio interface, buffer size, sample rate, headphone cue monitoring, MIDI & Control Surfaces, Plug-Ins & Latency Compensation, Record/Warp/Launch defaults, Look & Feel, and **Low-Latency Monitoring Mode** to bypass high-latency mastering suites or lookahead limiters while tracking). [DAW mode.](DAW)

`engine`<sup>new</sup>

HypnoMix Studio, the add-on (HypnoMix's own DAW; the engine is for **Apple-silicon Macs** (macOS 13 or later), and a **beta** for Intel Macs (macOS 11 or later) and Windows 10/11 (64-bit); [what it is built on](HypnoMix-DAW)): `engine` says what is added, `engine where` the folder, and `engine install` / `engine remove` report what they would do and change nothing until you add `--yes`. A fetch is checked against a SHA-256 before anything is unpacked; the engine is a separate program under the GNU General Public License (version 2 or later), HypnoMix itself is MIT.

## Clean-up in the set

the first tidy of a session, without opening Live

- **`name`**: Names every track and group by how it sounds: drums, bass, guitar, strings, lead vocal, harmonies, keys, pads.
- **`order`<sup>new</sup>**: Tracks in working order, and each part of a vocal stack on the track for its pitch. Never changes the sound. On a HypnoMix Studio session it proposes groups, written into the open engine only for the ids you pass with `--engine --ids`.
- **`tidy`<sup>new</sup>**: Retires switched-off tracks (after an archive copy with every take) and puts one instrument's clips on one track. Clips may overlap only where the overlap is silence, which is cut away: no sound is ever overwritten. On a HypnoMix Studio session it proposes a group per instrument, written into the open engine only with `--engine --ids`.
- **`devices`<sup>new</sup>**: Checks every stock compressor, gate, limiter and EQ low cut by what it does to its track, and suggests settings. Applying or previewing one suggestion judges only the track it is on (the numbers stay the scan's), and the checks around a fix look at only the tracks it changes. In a REAPER project each ReaComp is judged on its own track's signal and `fix` writes the suggested threshold, ratio, attack and release into a new project (read back exactly on a two-track test project in REAPER 7.86 (2026-11-26), not on a real song and not judged by ear); ReaGate and ReaLimit are listed, not judged, and so is a ReaComp with Wet at 0 or with dry and wet mixed (parallel compression), with no fix. Plug-ins on the master track are not read. In a HypnoMix Studio session each ACE Compressor is judged the same way (its Range, Auto Release and Mix included), with the settings listed to set by hand; ACE EQ's High Pass band counts as a low cut, and a hard-driven Hypnomix Saturator gets a lower Drive suggested. In a Live set a Compressor or Glue Compressor with Dry/Wet under 97 % is parallel compression: listed with what you hear, not judged. Space checks, by hand and as options only: a delay that is not synced and is more than about 5 % off the nearest note value at the song's tempo (1/4, 1/8, dotted, triplets; anything shorter than a 1/16 triplet is a doubling and is left alone) gets the nearest value in ms and notes, and a reverb with no low cut, or one under about 150 Hz on a return, gets a low cut around 200-400 Hz suggested; a reverb on a bass or kick track gets a note. In REAPER the settings saved inside ReaDelay and ReaVerbate are not read yet, so ReaDelay times are not judged and only a ReaEQ high pass on the track counts as a reverb's low cut. In HypnoMix Studio ACE Reverb has no low cut of its own, so an ACE EQ high pass or an ACE High/Low Pass Filter on the same track or bus counts. Checked on small test projects, not on real songs.
- **`smooth`**: Clicks at clip edges and loop seams, level jumps at cuts, and real pops: eased with short fades and dips. A consonant that opens a sung phrase is left alone; plosives get at most 3 dB.
- **`timing`**: Detects the song's grid (straight, triplets or mixed), finds hits out of time with the band and nudges only those, part of the way. In passes: drums, then bass toward the drums, then the rest. Audio and MIDI.
- **`distortion`**: Audible distortion in takes and device chains (clipped takes, hot drive, fast bass compression), with a fix for each.
- **`sidechain`**: Measures every sidechain's ducking (depth, recovery, timing) and suggests settings for clarity, pump or vocal ducking. Also on a REAPER project or a HypnoMix Studio session (listed as findings; the new set is for Live only).
- **`duck`<sup>new</sup>**: Vocal reverb and delay that step back while the singer sings and bloom in the gaps: tunes what you have, or adds it. On a HypnoMix Studio session the compressors are written into the open engine only for the ids you pass with `--engine --ids`.
- **`cliplevel`<sup>new</sup>**: Finds single harmony clips sitting far under the rest of their track and offers a clip-gain raise.
- **`unroll`<sup>new</sup>**: A looped clip becomes one copy per pass, so a single pass can be nudged or changed on its own.
- **`automation`**: List, show, offset or dip automation envelopes.
- **`mine · audit · refs`**: Tempo, key, plug-in chains and routing; stacked limiters and bypassed devices; missing audio files. `audit` reads a Live set, a REAPER project (`.rpp`) or a HypnoMix Studio session: in a session, ACE EQ's High Pass / Low Pass bands, ACE Compressor's Range, Auto Release and Mix, and Hypnomix Saturator's curve and drive show in each chain, and its EQ, limiter and doubled-compressor flags are the same as for a Live set (sends are not checked there). In a REAPER project, ReaEQ bands, ReaComp/ReaLimit stacked and doubled dynamics across folders, bypassed plug-ins or whole FX chains switched off, hot faders and full sends are flagged, while plug-ins whose state is not read are listed as not read.

## Vocals & recordings

real instruments, real voices

- **`prep`**: Raw takes → mix-ready stems: clicks, clipping, plosives, breaths, hum, hiss, silence, fades, gain staging. `--plan` turns every repair into an item you approve.
- **`tune`**: Extremely gentle pitch correction to the song's own tuning: a 35% nudge, only notes over 20 cents off, never more than 25 cents, and only the moved notes are replaced. A note is measured where its pitch has settled, and one too short or unsteady to measure is left alone. Each correction glides in and out and is joined to the take where the waveforms line up, so there is no click, dip or pitch jump at a join. From a Live set it tunes the takes under your comp clips, so the comp stays yours. A take's pitch track is kept (in `~/.hypnomix/cache/pitch`, named by the audio itself, so a changed take is always measured again), so the scan, the previews and the fix do not track the same take twice.
- **`key`**: The song's key with a confidence, mapped section by section; names the one disputed note when it is unsure.
- **`edges`<sup>new</sup>**: Finds the start of a word your comp loses: an “s” or “t” the take sings but a fade or a comp edit turns down, only where the word goes on right after. Fixes are clip edits on your own comp (a shorter fade, an earlier start, a later comp switch), re-checked until clean.
- **`vocalign`**: Doubles and harmonies in time with each other, syllable by syllable (one smooth warp per part; `--preset tight-stack` for a tighter stack), with presets, protected areas and sync points; optional pitch matching (chord-checked) and formant.
- **`alignset · aligndevice`<sup>new</sup>**: Aligns the vocal parts inside a Live set as warp markers on your own clips, in a new set; or from the Hypnomix Align device in Live. In REAPER, the same from the HypnoMix Align panel (`hypnomix reaper align`) or `alignset Song.rpp`: stretch markers or new takes on your own items, in a new project.
- **`vocallevel`<sup>new</sup>**: Does the vocal stay at an even level from lyric line to lyric line, and do the upper parts sit under the melody? Measured as heard. Run it in the first pass and again before every final export, because edits since then can change it. `--apply` writes the fixes as volume automation into a new set, or as volume envelope points into a new REAPER project (opened and read back on a two-track test project in REAPER 7.86 (2026-11-26), not on a real song and not judged by ear); approving one in the review writes nothing by itself. It never writes over a file: an existing `--apply` or `--json` name, the original under any spelling of its name, or a folder that does not exist is refused in one sentence. Envelope points far from every change are left exactly as they are, and a track whose envelope is, or would go, above +6 dB where it changes is refused and listed: make that change by hand.
- **`voices`**: Balances harmonies around the part you choose, or splits them into one track per voice. `--learn` reads the spacing you use in your own songs; in a set it is judged as heard and written as volume automation.
- **`dehiss · deess · breaths`**: Spectral de-hiss with a smart gate; a split-band de-esser; breaths turned down, not off. Each reports before it writes, and none writes over a file that already exists.
- **`clipmatch`**: Evens out clips recorded at different gain or mic positions.
- **`takes`**: Ranks takes by clipping, noise, pitch and timing; writes a comp list per section. `--comp-into` writes the comp as a new track into a NEW copy of a Live set (the original is never changed).
- **`soundcheck`**: Listens to your input and tells you how to set the preamp. `--watch` is a live meter.
- **Record mode<sup>new</sup>**: The **Record** view in HypnoMix Studio (`⌘5`): set up one track per hardware input, big resizable clock with record timer and free disk time, meter bridge with latching clip lights, per-track soundcheck advice, virtual soundcheck, and a one-click scan offer when you stop recording. [Record mode.](Record)
- **`cleanup`**: Demo rescue: hum, noise, rumble, DC, silence.

## Tempo, feel & variety

keep it human, keep it moving

- **`tempomap`<sup>new</sup>**: Follows the beat of a take played without a click. Then warps the take to the grid, or makes the grid follow the take. A click check comes first.
- **`groove` · Groove Drummer<sup>new</sup>**: Takes a 1- or 2-bar groove (timing per 16th and velocity accents) from a MIDI clip or audio and applies it gently, halfway by default and never a hard quantise, to a Live set or REAPER project (as a new file) or a HypnoMix Studio region (one undo step); `groove list` and `show` list the saved grooves. In HypnoMix Studio (and as a Max for Live MIDI device), **Groove Drummer** generates humanized 12-style multi-section drum arrangements with a 2D Complexity × Energy X-Y pad, Seed Groove DNA from MIDI or audio clips, Audio-to-Kit one-shot SFZ/SF2 slicing, and 5 built-in drum kits. [Groove pool and Groove Drummer.](Groove)
- **`loops`<sup>new</sup>**: The best 1, 2, 4 and 8 bar loops in a free-played take, grouped by groove, lined up in Session slots to try (in HypnoMix Studio, `--cues` puts them in clip slots on a track of their own next to the take; as in Live, the track keeps playing its Arrangement until you launch one).
- **`tighten`<sup>new</sup>**: A gentle quantise: hits move part of the way to the click, close ones stay put, a full snap is refused. Works on Live sets and REAPER projects.
- **`breathe`<sup>new</sup>**: Small tempo changes by section for a song recorded to a rigid click, with a preview of your mix bent along the new tempo.
- **`motion`<sup>new</sup>**: Risers, filter dips, reverb swells, delay throws, stutters and drop-outs for repetitive sections, in the lengths and depths of your own automation. Options only.
- **`variations`<sup>new</sup>**: Unused takes of a part that fit the loop it keeps repeating, on a new switched-off track next to it (in HypnoMix Studio, `--cues` puts each A and B into clip slots to launch on the bar).
- **`colour`<sup>new</sup>**: Where a part sounds the same every time round, proposes a new colour (width, grit, space, movement or an octave copy) as a chain of stock effects on a switched-off copy, each with a before and after clip. Proposals only. Live sets, REAPER projects and HypnoMix Studio sessions.
- **`borrow`<sup>new</sup>**: Loops the song's original project had and the new version dropped, offered as switched-off layers that fit the key and groove.
- **`entrancer` · DJ Mode & `Slow-Mo`<sup>new</sup>**: Slow, hypnotic master or group-bus evolution in HypnoMix Studio's compact **DJ Mode** (`⌘6`) performance rack (also available as a bundled Studio plug-in, offline CLI, Max for Live device, and REAPER JSFX): **`Slow-Mo`** gentle tempo-synced poly-phrased knob automations across `1`–`64` bars (6 musical presets: *Dream Drift*, *Velvet Tide*, *Gentle Pulse*, *Cosmic Shimmer*, *Dub Currents*, and *Subtle Breathe*) that never max knobs out, per-knob **`On`/`Off`** bypass and `Slow-Mo`-only **`Auto`** toggles, 30 genre-organized presets, 3-band live Isolator & kills, **Keep Lows**, full-width Washout **`Drop on Beat`**, 8 momentary Release FX pads (`Keys 1–8`), one-click **`Fill: Master`** / **`Fill: Drums`** ([HypnoMix Turnaround](Turnaround)), double-click to open associated devices, custom macros auto-filling grid rows, and MIDI Learn. [The Entrancer.](Z-entrancer)

## Engineer

stems in, song out

- **`automix`**: Stems folder → balanced mix + master, with notes on every move. `--plan` lists each EQ, compressor, level and pan move for approval first.
- **`balance`<sup>new</sup>**: A first fader balance for a folder of stems, as proposals: one move per part with the measurement behind it (its role, how loud it plays, the vocal against the band, your own fader range). Faders only; `--plan` sends the moves to the review. A big folder is read one stem at a time, so memory does not grow with the number of stems.
- **`master`**: Stereo mix → release master at a loudness target, or matched to a reference. Codec-safe. Options: a tonal stabilizer toward your own target, dynamic EQ, width by band, limiter character (clean, punch, loud), harshness taming, dither, and an amount for everything. `--plan` stage by stage.
- **`rebalance`<sup>new</sup>**: Turns the vocal, drums or bass up or down inside a finished stereo mix, true-peak safe.
- **`chain`**: Builds the mastering chain (or per-track channel strips) inside Live from stock devices and dials in every value. `--reaper` builds it in REAPER from its stock plug-ins; `--ardour` in the open HypnoMix Studio session from the engine's own EQ (with its low cut) and compressor plus HypnoMix's utility, saturator and true-peak limiter.
- **`masking`**: Which stems fight over which frequencies, and the exact cut that fixes it. A big folder is read one stem at a time.
- **`align`**: Phase, polarity and time offset between mics on one source (kick in/out, DI + amp).
- **`album`<sup>new</sup>**: An EP or album as a whole: which songs sit apart in level (judged on the loudest section as well as the whole), which are brighter, darker or boomier, the gap each pair could have, order options. Report first; any trim, tilt or silence change is a finding you approve.
- **`translate`**: Mono, phone, earbuds and car checks; streaming loudness; clipping after MP3/AAC encoding. `--preview` to hear it as MP3, AAC, and at the level a streaming service plays it.
- **`qc`**: Release checklist: format, silence, true peak, loudness, phase. Exits 1 on failure.
- **`release`<sup>new</sup>**: Turns a finished master into the folder you upload, always new: your master as a 24-bit WAV (untouched), a dithered 16-bit WAV, MP3 320 and AAC 256 with tags and cover, and a report that measures every file, including the true peak after the lossy ones are decoded. `--check` first.
- **`versions`<sup>new</sup>**: An instrumental, a cappella, TV mix and radio edit from your own exported stems (no separation). Checks the stems add up to your mix and runs the release checks on every file. `--check` first.

## Workshop

new parts, textures and spaces from your own song, by rule · report first, new files only

- **`leadsheet`<sup>new</sup>**: The song on one page, read from a recording, a Live set, a REAPER project or a HypnoMix Studio session, or made from a few typed lines: bar lines and tempo map, key of each part, chords with how sure each is, sections and their energy, how your players sit against the grid, drum hits, where the singer rests. Unsure things are numbered questions; `--set` and `--answer` correct into a new sheet, `--approve` says you checked it, `--click` plays the bar lines and chord roots over your song.
- **`chords`<sup>new</sup>**: The chords of a song bar by bar from a recording, a set or a MIDI file, each with its confidence and nearest alternatives. The bar lines are checked against the chords first. About 80 percent right on clean pop harmony: check it.
- **`feel`<sup>new</sup>**: How your own players sit against the grid, per instrument and slot of the beat, with swing, accents and looseness, in milliseconds. Nothing is quantised.
- **`humanise`<sup>new</sup>**: Gives a MIDI part made elsewhere the feel measured from your song: swing, the instrument's habit, a little white jitter never larger than your own looseness.
- **`drums`<sup>new</sup>**: A drum part from a style, following your sections and feel (or `--around`: only what your own drums leave free). MIDI takes plus a sketch.
- **`part`<sup>new</sup>**: One instrument at a time: bass (locked to your kick), pad, chords, arpeggio, counter-melody (only in the vocal's gaps) or hook. MIDI takes plus a sketch.
- **`pulse`<sup>new</sup>**: A sound gated, pumped or chopped by your own drum hits, or a drone from the key; optionally the pattern as MIDI.
- **`chop`<sup>new</sup>**: A recording re-cut on its own hits and played in a new order on your song's groove. `--chaos 0` returns the original.
- **`granulate`<sup>new</sup>**: A recording turned into clouds of grains: ten presets, key lock, bursts on your own kick.
- **`sampler`<sup>new</sup>**: A short clip of yours played as an instrument by a MIDI part. The only sound is your clip.
- **`stack`<sup>new</sup>**: A choir that follows the chords, in-key harmonies or a wall of doubles, built from one vocal take. The lead is never touched.
- **`reverb`<sup>new</sup>**: A hall, plate or made impulse response rendered as a new file, with its decay measured against what you asked, optionally tied to the song's tempo.
- **`echo`<sup>new</sup>**: A delay in note values through the song's tempo map, each repeat darker, feedback below 1, optional throws on the last word of a phrase.
- **`degrade`<sup>new</sup>**: A worn-tape or lo-fi copy of a part: wobble, tone loss, dropouts, bit depth, noise, level-matched.
- **`loopbox`<sup>new</sup>**: A local shelf of your own loops: index, search, fit to the song's tempo and key, make a starter pack, or cut loops from your own song.
- **`recipe`<sup>new</sup>**: Sixteen ready-made chains of the tools above, each a place to start.
- **`hear`<sup>new</sup>**: Audition a part in your song: four level-matched files per take (the song alone, with the part, the part alone, with a click), each starting on a bar line.
- **`land`<sup>new</sup>**: Put the parts you kept where you work: files with import notes, a new REAPER project or Live set beside yours with switched-off tracks. Never in place. The Live path has not been opened in Live.
- **The Workshop tab<sup>new</sup>**: The same tools on one page of the app: choose a song or start one from a few chords, check its lead sheet, add a part, hear each take in the song, keep what you like and land it.
- **Ask for a part<sup>new</sup>**: In the Assistant, ask for a part in plain words. A model chooses and tunes the settings; the rules write every note. You see the plan first.
- **Live effects for REAPER<sup>new</sup>**: `hypnomix_grain`, `hypnomix_echo` and `hypnomix_reverb`: the three textures as real-time effects with the same controls.

## Ears

measure and compare

- **`measure`**: Loudness, true peak, bands, stereo, tempo and key → JSON.
- **`sections`**: Finds the song's sections; loudness and vocal balance in each. When the music never clearly changes it says so and splits the song evenly, instead of presenting equal blocks as real sections.
- **`match`**: Your mix against a song you love, as proposals: tone by band, dynamics, width, loudness.
- **`compare`<sup>new</sup>**: This bounce against the previous one, in plain words: loudness, peaks, dynamics, tone and stereo width by band, each section, with level-matched A/B clips of the three spots that differ most.
- **`tonal`<sup>new</sup>**: A target tone range built from your own released songs (or ones you choose), and where a mix sits outside it, with the EQ move and a plot.
- **`harsh`<sup>new</sup>**: Lists the moments with a harsh 2–6 kHz build-up, with timestamps; `master --harsh` tames only those.
- **`spectrogram`**: Spectrogram, loudness curve and average spectrum as a PNG.
- **`pitchcheck · clicks`**: Pitch and loudness difference between two captures; clicks and crackle in renders.
- **`punch`**: Transient punch, pumping and harmonics A/B at matched loudness.
- **`stems`**: Who owns which band (and any resonance) in a folder of stems.
- **`reference`<sup>extra</sup>**: What it would take to sound like a reference (Matchering).
- **`separate · midi`<sup>extra</sup>**: Split a finished song into stems; audio → MIDI, and into a Live clip.
- **`critique`<sup>extra</sup>**: Multi-choice AI Listeners hear a mix and write notes by ear, with timestamps, checked against HypnoMix's measurements. In Studio's **Review** mode (which auto-hides the Browser), toggle **Connect AI Listener** (with an in-app **Instructions** Setup Wiki modal) to combine packaged local listeners (**MIR Pipeline** and **Built-in DSP**), cloud models (default **Gemini 4 Carbon**, plus optional **Gemini 4 Hydrogen**, **Gemini 3.5 Flash**, and **Qwen3-Omni** using your Gemini or OpenRouter key), and optional downloadable local LLMs (**TinyMU 229M**, **Music Flamingo 8B**) — producing separate per-model reports plus a combined summary and auto-populating Arrangement View sections and chords/scales. From the terminal, `critique` sends a reduced mono copy only when you confirm (it shows the length, model and estimated cost and asks y/N, and `--estimate` only prints). [The Assistant and the Listener.](Assistant)

## Inside Live

Max for Live devices · no renders, no exports

- **`probe`<sup>new</sup>**: HypnomixProbe on every track measures it after all its plug-ins while Live plays: one play of the song is a deep scan. Tell it what each track is, its priority and whether it's protected. HypnomixMain on Main holds the song card (genre, key, scale, chords, loudness target, ceiling, limiter character), builds an editable mastering chain of Live's own devices (Build chain, Match target, Save as a template) and records Main for a review before export.
- **`abset`<sup>new</sup>**: Every proposed fix as a switched-off B next to what you have, in one new set (or, on a REAPER project, one new project; on a HypnoMix Studio session, one new snapshot): the HypnoMix device, the REAPER panel or the DAW view's Review switches A, B and a blind test instantly, with all your plug-ins and matched loudness.
- **`plugins`<sup>new</sup>**: Lists the plug-ins installed on this computer (VST3, Audio Units, CLAP, LV2), marks the free ones HypnoMix knows, can load each one safely, and keeps the list in your preferences so proposals only name what you have.
- **`plugrecs`<sup>new</sup>**: Recommends plug-ins for each track and for Main from what each still needs (EQ, compressor, de-esser, noise reduction, limiter, loudness meter) and what you have installed: yours first, then the DAW's own device, then a free Store item. Advice only: nothing is written into your project.
- **`studiodefaults`<sup>new</sup>**: Writes a new copy of a HypnoMix Studio session with the default HypnoMix plug-ins on every audio track, bus and Main (the original is only read). The first pass runs it when you tick **HypnoMix Studio plug-ins**.
- **`plugrender`<sup>extra</sup>**: Renders tracks offline through your real VST3 and AU plug-ins, restored from the settings saved in your set, so before/after clips include your chain.

## Live

hands on the open set, through AbletonOSC

- **`live`**: Faders in exact dB, sends, pans, mute and solo; any device or VST/AU parameter in real units; transport; snapshots; input routing, arming and punch recording with take lanes.
- **`loop`**: Plays bars, records them, measures them and compares. `--ab "db Lead -2" --revert` for one-change A/Bs.
- **`diagnose`**: Solos every group in the loudest section: who owns the sub, the bass and the vocal band.
- **`render`**: Not Live at all: renders a set's tracks to stems with Live closed, following every warp marker with pitch preserved (looped clips too; without Rubber Band a phase vocoder does it, and a clip that still cannot is named in the render report), hits within 3 ms of their markers, and held notes (down to 55 Hz bass) kept level across joins. Without Rubber Band the pitch is still kept, but hits on clips with several warp markers can land up to about 15 ms off; installing Rubber Band avoids that.
- **`install · doctor`**: Installs the Live remote script (`--dry-run` shows what it would do and changes nothing); checks ffmpeg and the Python packages and, for Live users, AbletonOSC, BlackHole and plug-in parameter access.
- **`report`**: Writes a problem report (or, with `--crash`, the newest crash record) on this computer and prints it, with paths, names and keys hidden as far as HypnoMix can tell (read it before you share it); changes nothing. `--out` saves it, `--copy` copies it, `--open` copies it and opens the project's issue page to paste it into. Never sends anything itself.

## How automix decides, move by move

| move | the rule behind it |
| --- | --- |
| **Roles** | Reads each stem's name first (kick, snr, bass, gtr, keys, vox, bv, pad…), then the sound. Name your stems: it's the single best thing you can do for the result. |
| **Clean-up EQ** | High-passes parts with nothing useful down low (vocals and guitars \~90 Hz, hats \~300 Hz); cuts resonances only when present in most of the song; wide cuts for mud (200–500 Hz) and harshness (2.5–5 kHz). |
| **Tone EQ** | Only where needed: kick weight at 60 Hz and click at 4 kHz, bass harmonics around 800 Hz for small speakers, vocal presence at 3 kHz and air at 10 kHz. |
| **Compression** | Set by result, not threshold: vocal \~5 dB at 3:1, bass \~5 dB at 4:1, drum bus \~2 dB at 2:1. The vocal gets a split-band de-esser after it. |
| **Balance** | From each part's loudness *while it is sounding*: lead vocal on top, kick \~3 dB under, bass and snare \~4, guitars and keys \~7, pads \~12. |
| **Panning** | Kick, snare, bass and lead centred; doubles, backing vocals and keys spread in pairs; low end kept mono. |
| **Masking** | Two parts fighting in the same band at the same time: the less important one gives way with a 2–3 dB cut. The lead vocal is never the one cut. Approve it and the cut is written into a new file as one band on that track's EQ, or on a new EQ added to its chain if it has none (EQ Eight in Live, ReaEQ in REAPER). |
| **Space & glue** | One shared plate (1.8 s, 25 ms pre-delay) puts everything in one room; kick and bass stay dry. Drums glued at 2:1, 30 ms attack, \~2 dB. |

## The mastering chain

| step | what and why | in Live (stock) |
| --- | --- | --- |
| 1 · Subsonic | High-pass at 22 Hz: energy no speaker plays still eats limiter headroom. | EQ Eight |
| 2 · Tone match | Optional: moves your tonal balance part of the way (default 60%, capped ±3 dB) toward a reference. | EQ Eight |
| 3 · Glue | 1.5:1, slow attack, \~1.5 dB. More than \~2 dB becomes an effect. | Glue Compressor |
| 4 · Mono lows | Below 120 Hz, only if the low end is wide. | Utility |
| 5 · Warmth | Optional saturation so bass is heard on small speakers. | Saturator |
| 6 · Limiter | True-peak limiting to the loudness target, 4× oversampled. | Limiter |
| 7 · Codec-safe | Test-encodes AAC 256 and MP3 320; lowers the ceiling if they'd clip. | Limiter ceiling |
| 8 · Top & tail | Head silence trimmed to 50 ms, a 3 ms fade-in, a fade-out if the song ends abruptly. |   |

> That chain is set from a bounce. To master inside Live as you go, use **HypnomixMain** on Main: **Build chain** puts the same kind of chain in an editable rack of Live's own devices (Tone, Glue, Tame, Warmth, Width, Limiter, every gain at 0 dB), **Match target** turns the Limiter until Main sits on your loudness target, and **Save** keeps your edited chain, or a rack of your own, as a template. See [Tell it in Live](Lesson-7).

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#features](https://hypnomix.bradfieldenterprises.org/wiki/#features)
