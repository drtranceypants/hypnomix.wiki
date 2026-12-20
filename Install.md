# Install

*a download for Apple-silicon Mac or Windows, or fifteen minutes in the terminal*

**Two separate installers.** The download page has two installers for each computer: **HypnoDAW** (bundles the verified **HypnoDAW** engine inside the app so the DAW opens immediately with zero extra engine download step) and **HypnoMix** (Plugin Suite and DAW companion — pure MIT, smaller download without the engine, for Ableton Live, REAPER, or any other DAW). In HypnoMix, **HypnoDAW** ([what it is built on](HypnoMix-DAW)) remains available as an optional add-on in Setup: clicking Add fetches the matching engine archive (`darwin-arm64` including Rosetta, `darwin-x86_64` on Intel or macOS 12 Monterey, or `windows-x64` — about 27 MB, about 105 MB once unpacked, on Apple silicon; about 95 MB on Windows), checks its SHA-256 fingerprint before anything is unpacked, and lets you remove it any time from Setup → Extras. Today engine 0.5.2 (Apple-silicon Macs, macOS 13+) and 0.5.1 beta builds for Intel Macs (macOS 12+) and Windows (10/11 64-bit) are published; on Linux, where no archive is published yet, Setup and the DAW view say that HypnoDAW is coming later and that HypnoMix (Plugin Suite and DAW companion) works with Live, REAPER or another DAW, and the app downloads nothing. Its engine is a separate program under the GNU General Public License (version 2 or later), shipped with its own `COPYING` licence text and `SOURCE.txt` source notice; HypnoMix itself stays MIT and contains none of its code. Its source is public at [github.com/drtranceypants/hypnomix-daw](https://github.com/drtranceypants/hypnomix-daw). The engine has not been checked for playing and recording through a real sound card, through the native **File** menu in the installed app, as a downloaded add-on on an installed app, signed and notarised, with real MPE controllers, or on Intel Macs, Windows or Linux.

**The easy way: the installer.** Download HypnoMix from [the download page](https://hypnomix.bradfieldenterprises.org/download/) (Mac with Apple silicon or Intel, or Windows 10/11). It carries its own Python and ffmpeg, so there is nothing else to install. On a Mac, drag HypnoMix to Applications; on Windows, run the setup. The first time, your computer warns that the app isn't signed yet: the download page shows how to open it anyway and lists the SHA-256 checksums for each installer.

When it opens, a **guided setup** asks how you want to work (on your own, with an AI key such as Gemini's free tier, with a free model on your own computer, or with Claude Code), which DAW you use (Live, REAPER, HypnoDAW or something else; and offers [teacher mode](Teacher)), connects it, connects your DAW, and offers the optional extras. [Setting Up, and Choosing an AI](Setup-AI) walks through each option with costs.

**Optional extras in the app.** Setup's **Extras** step installs reference matching, your own VST3 / AU plug-ins, and stem separation with audio to MIDI, each on a click. They download from PyPI into `~/.hypnomix/extras`, outside the app, so an update to the app keeps them. Delete that folder to remove them. Libraries the app already has are kept at the app's own versions. A download step that stalls for more than 90 minutes is stopped with a note in the log, so you can check your internet connection and click Install again.

**HypnoMix's own plug-ins come with the app.** The installer carries HypnoBass, HypnoBoard, HypnoHarmony, HypnoJam, HypnoMaster, HypnoChannel, HypnoVocal, HypnoBalance, The Hypnotizer, HypnoSampler, HypnoDrumGate and HypnoShimmer (CLAP, VST3, and Audio Unit on a Mac), and nothing is copied until you say so. After Setup, the app asks **Install the HypnoMix plug-ins (recommended)** with the list and three choices: **Install all**, **Install chosen** (tick the ones you want) or **Not now**. You can open the same list any time from **Setup, Extras**. Installing copies them into your own plug-in folders, so no password is needed: on a Mac `~/Library/Audio/Plug-Ins/CLAP`, `VST3` and `Components`; on Windows `%LOCALAPPDATA%\Programs\Common\CLAP` and `VST3`. A plug-in with the same name that is already there is copied to `~/.hypnomix/plugin-backups/` first and never deleted. If an earlier install was stopped partway, any old copy it left next to the plug-in goes into that backup folder too, never deleted; if the plug-in itself is missing, the newest old copy is put back first. Afterwards, restart your music program or use its plug-in rescan so it finds them (HypnoDAW rescans for you when it is open). When a new version of the app carries newer plug-ins, the app offers the update with the other plug-in updates. The big add-on, **HypnoJam's AI engine and model (about 25 GB)**, is never inside the installer: it is listed as an **Optional download**, unticked, with its size and a Download button. It shows progress, can be cancelled and resumed, and is checked against its SHA-256 before it is used. The small HypnoJam plug-in is installed with the rest but cannot make sound until that download is done. HypnoJam needs an Apple-silicon Mac, so on Windows and Intel Macs Setup shows it greyed out ("Needs an Apple-silicon Mac") and does not install it or its download.

**Claude Code skills in the app.** Choosing **A desktop AI app** makes an **AI agent** folder with the repository's skills (first-pass, mix-engineer, mastering-engineer and the rest) and its scanner subagent in `.claude/`. Claude Code finds them when it opens that folder.

**From the source**, below, is for the terminal and for working on HypnoMix itself. Linux: HypnoMix may run from source there, but the project does not test on Linux.

## From the source (Mac)

1. ### Install Homebrew (skip if you have it)

   Homebrew installs the free tools HypnoMix needs. Open **Terminal** (Applications → Utilities) and paste the line from [brew.sh](https://brew.sh), then follow its prompts.
2. ### Install the tools

   ```bash
   $ brew install python ffmpeg uv git
   $ brew install blackhole-2ch rubberband   # recommended: recording from Live, best vocal re-timing
   ```
3. ### Download and install HypnoMix

   ```bash
   $ git clone https://github.com/drtranceypants/hypnomix && cd hypnomix
   $ uv venv && uv pip install -e .
   $ source .venv/bin/activate          # do this in each new Terminal window
   $ hypnomix                            # prints the command list
   ```

   No uv? `python3 -m venv .venv && source .venv/bin/activate && pip install -e .` does the same.
4. ### Connect it to Ableton Live

   ```bash
   $ hypnomix install
   ```

   This copies the bundled AbletonOSC remote script into Live's User Library and walks you through the rest, including the two-minute BlackHole setup. Then **restart Live** and choose **Settings → Link, Tempo & MIDI → Control Surface: AbletonOSC**.

   To reach more of your plug-ins' parameters: `hypnomix install --plugin-params` (adds one line to Live's `Options.txt` and leaves your own lines exactly as they are, line endings included; restart Live).
5. ### Check everything

   ```bash
   $ hypnomix doctor
   ```

   It checks ffmpeg and the Python packages, and, if you use Ableton Live, AbletonOSC, the Live connection, BlackHole and plug-in parameter access, and tells you what to fix. On a computer without Live those Live parts are marked optional (`·`) and never make it report a problem.
6. ### Optional extras

   Run each install line in the HypnoMix folder. (HypnoMix is not on PyPI, so `pip install hypnomix` does not work.)

   | extra | adds | install |
   | --- | --- | --- |
   | `reference` | `hypnomix reference` (Matchering; GPL-3.0, kept separate so HypnoMix stays MIT) | `uv pip install -e ".[reference]"` |
   | `ml` | `separate` (split a song into stems) and `midi` (audio → MIDI) | `uv pip install -e ".[ml]"` |
   | `plugins` | `plugrender` and `ab --plugins`: render through your real VST3 / AU plug-ins (pedalboard; GPL-3.0, kept separate) | `uv pip install -e ".[plugins]"` |
   | `assistant` | the app's Assistant tab: your own key from Anthropic, OpenAI or any OpenAI-compatible service, or a model on your own computer (the installers already include it) | `uv pip install -e ".[assistant]"` |
   | `critique` | a cloud model listens and writes notes by ear (your own Google Gemini or OpenRouter key; also the Assistant's Listening; the installers already include it) | `uv pip install -e ".[critique]"` |
7. ### Updating later

   ```bash
   $ cd hypnomix && git pull && uv pip install -e .
   ```

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#install](https://hypnomix.bradfieldenterprises.org/wiki/#install)
