# Any other DAW

*any DAW without a reader · work from exported tracks*

HypnoMix has no reader for other DAWs' sessions yet (Live, REAPER and HypnoMix Studio sessions it reads directly, including `hypnomix tighten` with stretch markers on REAPER projects and `hypnomix diff OLD NEW` to compare two projects of the same kind before opening), but it can work on their audio. Every check that listens to the recordings works the same: clicks, plosives, hiss, timing, vocal pitch, harmony balance, loudness, release checks.

1. **Export the tracks.** Every track as its own file, all from the same start point and the same length, with effects and processing off (raw recordings are what HypnoMix fixes). Export a bounce of the mix too if you want the mix and release checks.
2. **Scan the folder.** `hypnomix scan "Song exports/" --mix "Song mix.wav"` changes nothing and writes one review list. If your DAW can export a plain-text session-info file, put that `.txt` in the same folder: HypnoMix reads it (read-only) for track names, clip positions, markers and tempo, and skips unknown sections with a note. Each clip is then checked in its own span of the track's export (name the exports like the tracks, as in `Lead.wav`); the export gives no offset into a clip's source file, so an edited clip read from the session's own audio files is played from the file's start.
3. **Review.** In the app, or `hypnomix review <scan folder> --serve`: play A and B for each finding, approve or skip.
4. **Apply.** Approved audio fixes come back as **new files** next to the originals; import them in place of the old tracks. Anything that has to be done in your DAW (a fade, a fader move, a mute) is listed as a step to do by hand.
5. **Hand it back.** `hypnomix handoff <scan folder>` turns that list into a checklist in your DAW's own words, in song order, with what to listen for, plus `markers.mid` and `markers.csv`: import one as markers so each spot is marked on your timeline.

Before importing a Live set into HypnoMix Studio, you can run `hypnomix inventory SET.als --json out.json --md out.md` to get a read-only inventory of every track's stock devices, rack chains and macros, Max for Live patches, and third-party plug-ins (with readable parameters and opaque state blob hashes, never guessed).

**DAWproject import.** If your DAW exports `.dawproject` files, `hypnomix import` turns them into a new HypnoMix Studio session: tracks, buses, sends, audio and MIDI clips, tempo, markers, and the format's built-in devices. Built-in Equalizer, Compressor, Limiter and NoiseGate devices are carried into HypnoMix Studio's own plug-ins (ACE EQ, ACE Compressor, Hypnomix Limiter and ACE Expander), with out-of-range values clamped and listed in the import report and switched-off devices kept deactivated. On a MIDI track they are listed instead, as it has no instrument yet. Opaque plug-ins (VST3, VST2, CLAP, AU) are listed by name, format and vendor.

## Exporting from HypnoMix Studio

To move a HypnoMix Studio session out to another DAW, run `hypnomix export-project SESSION.ardour OUT.dawproject` or `hypnomix export-project SESSION.ardour OUT.rpp`. The session is only read and nothing is written into the session folder; the output file must not exist yet, and audio is copied with relative paths (inside the `.dawproject` zip under `audio/`, or in a folder beside the `.rpp`).

Tracks, buses and folders, fader, pan, mute, solo, colour, audio regions (position, start, length, gain, fades, mute), MIDI regions with notes, aux sends, markers and ranges, tempo map and time signature, and volume/pan automation are carried. Plug-ins are named, never translated, and `EXPORT-REPORT.md` next to the output lists every plug-in and anything else that was not carried.

**Importing projects into HypnoMix Studio.** `hypnomix import` also opens REAPER (`.rpp`) and DAWproject (`.dawproject`) files as new HypnoMix Studio sessions: tracks, colours, folders, sends and receives, audio and MIDI regions, tempo maps, markers, and mixer automation (volume, pan, mute and send level; curved or square shapes are written as close linear runs and counted in the report). Plug-in parameter automation and MIDI CC/pitch-bend events are listed in the import report.

**Importing warp markers:** When you import a Live set (`.als`), a DAWproject file (`.dawproject`) or a REAPER project (`.rpp`) into a new HypnoMix Studio session, clips with bent warp markers or stretch markers store their markers on the region as an editable warp-map proposal (`<WarpMap>` in frames of the original audio, with guard anchors outside the clip). HypnoMix Studio does not render imported warp maps on load, so those clips play the old way (straight-line stretched for Live, unstretched for DAWproject and REAPER) until you apply the warp map in HypnoMix Studio (today by reading it with the `region_get_warp` tool and passing its anchors to `region_set_warp`: there are no warp handles yet); `IMPORT-REPORT.md` states this for every affected clip.

**The open `.logicx` project, live (beta).** For the DAW whose projects are `.logicx` packages, `hypnomix logic read` reads the open project (tracks, faders in dB, pans, mutes, tempo, markers, and with `--plugins` each track's inserts) beside the saved file and flags where they disagree, and `hypnomix logic set "Lead Vox" --db -1.5` makes one fader, pan or mute move: it shows the move, asks, writes it, reads it back and says whether it was verified. At most 3 dB per move, and nothing is saved. Fader and pan work with the DAW in the background; mute can fall back to typing keystrokes, which would land in whatever app is in front, so it runs only while the DAW is the app in front (HypnoMix never brings it forward). It needs the free logic-pro-mcp server, built once from its source, and macOS Accessibility and Automation permissions; `hypnomix logic status` says what is missing. Checked live on a stock template: the DAW's fader law measured step by step, a 1 dB fader move and a pan move written, read back and put back ([`docs/LOGIC.md`](Logic)).

Reading the sessions of other commercial DAWs (a session-info text export where there is one, read-only and fragile where the project is a closed bundle) is on the [roadmap](Next), for later. Any way of driving HypnoMix works here too: [choose your setup](Setup).

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#other-daws](https://hypnomix.bradfieldenterprises.org/wiki/#other-daws)
