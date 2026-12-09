# What you need

*free tools, plus the DAW you already use*

**With the installer** ([download page](https://hypnomix.bradfieldenterprises.org/download/)) you need only a Mac (Apple silicon or Intel) running macOS 12 Monterey (including 12.7.6) or newer, or a Windows 10/11 PC (64-bit), plus Live for the Live features: Python and ffmpeg come inside it. The table is for the source install. The app's [Teacher](Teacher) tab, the free course in your own DAW, needs nothing more than the app, and no AI.

| app | needed for | get it |
| --- | --- | --- |
| **A Mac or a Windows PC** | Everything. Built and tested mostly on macOS; Windows is early and less tested; the unit tests run on both for every change. Linux: HypnoMix may run from source there, but the project does not test on Linux. |   |
| **Python 3.9 or newer** | Runs HypnoMix. (Anthropic's library, for the Assistant's Claude provider, needs Python 3.10 or newer; on 3.9 the other providers work.) | `brew install python` |
| **ffmpeg** | Reading and writing audio formats, codec checks. | `brew install ffmpeg` |
| **uv** (recommended) | Fast, tidy installs into their own environment. Plain `pip` works too. | `brew install uv` |
| **git** | Downloading and updating HypnoMix. | `brew install git` |
| **Ableton Live 11 or 12** | Only the Live features: controlling the open set, recording, building device chains. The file tools work without Live. A set saved by a newer major version of Live is read with one warning, and the tools that write a new set refuse it unless forced. Stock-device mastering uses Glue Compressor (Live Standard or Suite). | [ableton.com](https://www.ableton.com/live/) |
| **REAPER** (optional), **HypnoMix Studio** (add-on, Apple-silicon Macs; beta on Intel Macs and Windows) | If you mix there instead: `scan` and `project` read REAPER projects (`.rpp`) and HypnoMix Studio sessions (`.ardour`) directly. HypnoMix Studio is an add-on whose engine is for Apple-silicon Macs (macOS 13 or later), and a beta for Intel Macs (macOS 11 or later) and Windows 10/11 (64-bit), and its engine is free software under the GNU General Public License: see [HypnoMix Studio](HypnoMix-DAW). | [HypnoMix Studio](HypnoMix-DAW) · [reaper.fm](https://www.reaper.fm/) |
| **BlackHole 2ch** (Mac only) | Recording what Live plays on macOS: `loop`, `diagnose` and `chain --verify`. On Windows, HypnoMix captures the default WASAPI output in loopback mode without a separate driver. | `brew install blackhole-2ch` |
| **Rubber Band** (optional) | Needed by `tune` and by `vocalign`'s formant and transpose options; best-quality re-timing in `vocalign`, which falls back to its own method without it. Without it `tune` stops with one line that says how to get it on your system, and `doctor` lists it. | `brew install rubberband` (Mac) · `sudo apt install rubberband-cli` (Linux) · Windows: the free command-line program from [breakfastquay.com/rubberband](https://breakfastquay.com/rubberband/), its folder on your PATH |
| **An AI coding agent** (optional) | Asking for mixes in plain English. Any agent that can run terminal commands works. Open-source agents paired with a local model run entirely on your Mac: no account, no subscription, nothing leaves the computer. | see [With an AI agent](Agents) · [free & offline](Local) |

The Python libraries (numpy, scipy, librosa, soundfile, pyloudnorm, noisereduce, python-osc and friends) install automatically in step 3 below. The bundled AbletonOSC remote script is installed for you in step 4.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#requirements](https://hypnomix.bradfieldenterprises.org/wiki/#requirements)
