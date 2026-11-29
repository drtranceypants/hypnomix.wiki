# Which plug-ins you have

*hypnomix plugins · list what is installed, check it loads, keep the list so proposals only name what you have*

**What it does.** `hypnomix plugins` looks in the standard plug-in folders of your computer and lists what is there, by format: VST3, Audio Units (on a Mac), CLAP and LV2. The ones that are on the [free list](Plugins) in the README are marked, so a proposal can use them. Every other plug-in is listed but never proposed. Nothing is changed: the only file it ever writes is your preferences, when you ask with `--save`, and when the app's first pass of a project runs that same command for you (see **In the first pass** below).

**Try it.**

```
hypnomix plugins                       # what is installed
hypnomix plugins --free                # only the free list
hypnomix plugins --check               # also load each one, without its window
hypnomix plugins --save                # keep the list in your preferences
hypnomix plugins --json                # the same as data, for an agent
```

**Checking that each one loads.** `--check` opens every VST3 and Audio Unit once, without showing its window, to see that it starts. Each plug-in is opened in its own process with a time limit (`--timeout`, 60 seconds by default), so one that crashes or hangs is listed as FAILED with the reason, and the run goes on to the next. It needs the optional `plugins` extra (the same one `plugrender` uses). CLAP and LV2 plug-ins are listed as found but marked "not checked", because the host can only open VST3 and Audio Units.

**Keeping the list.** `--save` writes two things into your preferences: `tools.plugins`, the free-list plug-ins you have (and, with `--check`, that load), and `tools.plugins_found`, everything found. Plug-ins you added by hand to `tools.plugins` stay unless you give `--replace`. `--save` always keeps the whole list, so it is refused together with `--only` or `--free`, which only narrow what is shown. `--json FILE` writes a new file in a folder that exists and never replaces one that is already there. `hypnomix prefs` shows the list. [colour](Colour) reads it, so it only names plug-ins you have.

**In the first pass.** The app's first pass of a Live set, REAPER project or HypnoMix Studio session runs `hypnomix plugins --save` as its first step without asking, so the list in your preferences is current (that is the one thing the first pass writes outside the scan folder), and its last step (`hypnomix plugrecs`) uses it to suggest plug-ins for each track and Main on the Review page, under **Plug-ins to consider**. When the first pass also writes a copy with the HypnoMix default devices (Live, REAPER, or HypnoMix Studio), `--with-defaults` counts what those devices cover (on HypnoMix Studio: only the limiter on Main counts as covered, because the inserted ACE EQ and ACE Compressor on audio tracks, buses and Main start at neutral settings and still get advice; a MIDI track gets none). It only advises and never writes a third-party plug-in into a set. A job counts as done when a switched-on device on the track (or in a rack or group around it) does it: a plug-in by its real name, one of Live's own devices by what it is, whatever you named it (an EQ you named after the limiter that follows it is still an EQ), and a rack or Max for Live device by the job words in the name you gave it. The order is: what you have (paid ones included), then your DAW's own device, then a free Store item when you have nothing for the job (a Store item you installed earlier is something you have, and is not offered again). Noise reduction on a vocal points to the same Store item as on any other track: the Store's speech suppressor is made for talking and is never suggested for singing. A job is only suggested when nothing on the track or on a group it sits in already does it (a switched-off device does not count; a device inside a Live rack counts when it, its chain and the rack are on; a plug-in on Main covers Main only), and only when there is something to name, so a well-covered song gets one line saying nothing more is needed. Each suggestion says why: the track's role (a lead vocal usually wants a compressor and a de-esser; Main a limiter and a meter) or a finding from the scan. Run it on its own with `hypnomix plugrecs SONG` (`--scan DIR` uses a scan's track names and findings).

**If yours live somewhere else.** Add the folder with `--folder FORMAT=DIR` (for example `--folder vst3=D:\Plugins`), as often as you like, or use `--no-system` to look only there.

**Limits.** It reads folders, not a host's own scan: a plug-in in a folder HypnoMix doesn't know isn't listed until you add the folder. Audio Units are read from their Info.plist, the others by file name. It does not say whether a plug-in is licensed or in a demo period; "loads" means it started.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#plugins-list](https://hypnomix.bradfieldenterprises.org/wiki/#plugins-list)
