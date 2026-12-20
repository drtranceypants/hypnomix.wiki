# Choose your setup

*your DAW × how you connect an AI (or don't) · HypnoDAW, the add-on · where to read next*

HypnoMix works the same way everywhere: it scans, you approve, it writes only what you approved into a **new** project or new files. What changes is **which DAW** you use and **how you drive it**. Pick one of each.

## Two separate installers: HypnoDAW or HypnoMix (Plugin Suite and DAW companion)

The [download page](https://hypnomix.bradfieldenterprises.org/download/) has **two separate installers** for each computer (Mac with Apple silicon or Intel, and Windows): **HypnoDAW** (which bundles the verified HypnoDAW engine inside the app so the DAW opens immediately with zero extra engine download step) and **HypnoMix** (Plugin Suite and DAW companion — pure MIT, smaller download with no engine bundled, for Ableton Live, REAPER, or any other DAW).

**HypnoDAW** is our full desktop DAW ([what it is built on](HypnoMix-DAW)). Its engine is for **Apple-silicon Macs** (engine 0.5.2, macOS 13 or later), and a **beta** for Intel Macs (0.5.1, macOS 12 or later) and Windows 10/11 (64-bit, 0.5.1). If you start with **HypnoMix** (Plugin Suite and DAW companion), choosing **HypnoDAW** in the one-choice-at-a-time guided setup shows an **Add HypnoDAW** button: clicking it fetches about 27 MB on Apple silicon Mac or 95 MB on Windows (beta) (about 105 MB once unpacked on Apple silicon), checked against a SHA-256 fingerprint before unpacking, and removable from **Setup → Extras**. On Linux it is **not available yet** (no engine, source only): Setup says so, your choice is remembered and nothing is downloaded.

Its engine is a separate program under the GNU General Public License (version 2 or later), downloaded on its own; HypnoMix itself stays MIT and contains none of its code. Its source is public at [github.com/drtranceypants/hypnomix-daw](https://github.com/drtranceypants/hypnomix-daw). Not yet checked: playing and recording through a real sound card, the app's native **File** menu clicked in the installed app, the add-on's own download and unpacking from the release on an installed app, signing and notarising the engine, real MPE controllers, and Intel Macs.

Everything below works with the DAW you have.

**HypnoMix's own plug-ins.** Setup's **Extras** step (and a question the first time the app opens after Setup) lists HypnoMix's plug-ins, which come inside the app: **Install all**, **Install chosen** or **Not now**. They are copied into your own plug-in folders, an older same-name plug-in is saved to `~/.hypnomix/plugin-backups/` first, in its own folder each time (two installs never share one), a plug-in you already have in a newer version is skipped, one that only partly installed is reported as partly installed, and the old copy stays put if the new one can't be moved in, and you restart your music program (or rescan plug-ins) afterwards. On a Mac they go into your Library's `Audio/Plug-Ins` folders; on Windows into `%LOCALAPPDATA%\Programs\Common\CLAP` and `...\VST3` in your own user folder, where music programs look for them and no administrator password is needed. HypnoJam's AI engine and model (about 25 GB) is an optional download listed there, unticked, with progress, Cancel and a checksum. HypnoJam needs an Apple-silicon Mac, so on Windows and Intel Macs Setup shows it greyed out and does not install it. [Install](Install) has the details.

## 1 · Your DAW

| DAW | reads the project | writes your approved fixes | works in the open DAW | read |
| --- | --- | --- | --- | --- |
| **Ableton Live** 11 or 12 | yes (`.als`) | yes: a new set next to yours | yes: Max for Live devices, Live's own mastering chain, A/B inside Live | [Inside Live](Inside-live) · [the lessons](Loop) |
| **REAPER** | yes (`.rpp`) | yes: a new project; tuned vocals as new takes | yes: a bridge for the mastering chain with REAPER's stock plug-ins | [HypnoMix in REAPER](Reaper) |
| **HypnoDAW** | yes (HypnoDAW sessions: the session folder or its `.ardour` file) | yes: fades, gain, dips and fader, pan and mute moves into a new `.ardour` snapshot (written and re-read by HypnoMix; not yet opened in the DAW). The rest is listed for you to do by hand | yes, in its own DAW view, once the add-on is added (Apple-silicon Macs, and a beta for Intel Macs and Windows) | [HypnoDAW](HypnoMix-DAW) · [DAW mode](DAW) · [Remote control and timecode](Remote-timecode) |
| **Any other DAW** | from exported tracks (no reader for other DAWs yet) | repaired audio as new files; DAW moves as a to-do list in your DAW's words, with markers (`handoff`) | no | [Any other DAW](Other-daws) |

**New to HypnoMix, or to audio?** Choose your DAW in the app's guided setup and turn on [teacher mode](Teacher): a tour of HypnoMix and its devices in your DAW, a 101 crash course from an empty song to a master, or the complete course from what sound is to releasing a song. The app's Wiki then shows your DAW's pages first.

**First launch in HypnoDAW:** Studio starts in **Simple Mode** (condensed toolbar with the Voice-Mode AI Assistant front and center, plus a 1-click **Simple / Advanced** switch and unified **Layout ▾** menu for GB-style, Logic-style, PT-style, and Ableton Live layouts). If no AI key is configured yet, an inline 2-step **Turn on Free AI (Google Gemini)** card inside the Assistant window gets you running free in seconds. The guided setup starts as a non-blocking corner prompt instead of covering the workspace, so Studio and its dialogs stay usable right away. Click **Start setup** (or open **Help → Guided Setup Wizard…** any time) for the full one-choice-at-a-time walkthrough; press **Escape**, click **×**, or click outside the box to close it, and if a Studio dialog opens while setup is open, setup steps aside automatically.

## 2 · How you drive it

| way | you need | cost | good for | read |
| --- | --- | --- | --- | --- |
| **No AI: click in the app** | nothing else | free | the whole first pass by clicking: scan, listen to A and B, approve, apply | [The app](App) |
| **Your own API key, in the app** | a key from Claude, OpenAI, Google Gemini, OpenRouter and others | pay per use, cents a session | chatting instead of clicking, and a Listener (a Google model) that hears your songs. No extra app to install. | [The Assistant and the Listener](Assistant) |
| **Installed AI CLI, in the app** | `claude`, `codex`, or `gemini` signed in on this computer | your existing CLI subscription | using your existing subscription directly inside HypnoMix's Assistant tab and Studio dock with no API key | [The Assistant and the Listener](Assistant) |
| **An agent app**: Claude Code, Codex, Cursor… | the agent app and its plan | the app's subscription | bigger jobs in plain English: whole mixes, recording sessions, changing HypnoMix itself | [With an agent app](Agents) |
| **Free and offline**: Ollama and OpenCode | 16 GB of memory | free | an AI that never leaves your computer | [Run your own AI](Local) |
| **The terminal** | nothing else | free | every command, scripted your way | [How to use it](Use) |

Any way works with any DAW above. You can also mix them: click through the review in the app, then ask an agent app for the master.

**What has been checked where.** The Live devices and the Live fix paths were tested in Live 12, and REAPER support in REAPER 7.86. The newest additions (the new commands, EQ bands written for masking cuts, `ab` previews of timing nudges and device changes, and `fix` on a HypnoDAW session) pass unit tests and HypnoMix's own structure checks on synthetic data. The REAPER files they write (the demo project, a project written by `fix`, ReaEQ masking bands, the hand-off marker and the A/B project) were opened in REAPER 7.86 and read back as written. On 2026-11-26 the newest REAPER parts were also tried in REAPER 7.86 on a two-track test project, never a real song and not judged by ear: the HypnoMix Probe, HypnoMix Main, Review and Align windows opened and their guides were captured by screenshot (not clicked through by hand); `reaper snapshot`, `diff` and `restore` were exact; `reaper loop --ab` measured its change and `--revert` put the mix back; `reaper diagnose` put every solo back (no project with folders was tried); a ReaComp written by `fix` and the `vocallevel --apply` envelopes read back as written. Not checked: clicking the windows by hand, Windows, ReaGate and ReaLimit settings, and `diagnose` with folders. The new Live sets and the HypnoDAW snapshots have not been opened in their DAWs yet, the new tools have not been run on real songs, and nothing new has been judged by ear. HypnoDAW's newest parts (take lanes, groups, the meter stream, cue slots, the A/B session) were tried only against stand-in engines and a development engine with no sound, never on Windows or by ear ([DAW mode](DAW) lists what was not tried). `import` was checked with .logicx packages decoded from real files and with test files for the other types; no imported session has been opened in a released DAW. The MPE checks read the files only: nothing has been played on a controller. [What comes next](Next).

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#setup](https://hypnomix.bradfieldenterprises.org/wiki/#setup)
