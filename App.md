# The app and the Live device

*no terminal, no AI, no API key · the whole first pass by clicking*

**The web app.** One command opens it in your browser; it runs on your computer only. Choose a Live set, a REAPER project, a HypnoMix Studio session, or a folder of recordings from any DAW (or paste its path into the Path box; on macOS and Windows the Choose button opens the system's own file or folder dialog; the bounce of the mix and the song you love have a path box of their own too, and a Clear button), and press one button (it works straight after a paste, without clicking elsewhere first): it runs every check and builds the before-and-after clips. The review shows the fixes you can hear first, by severity, each with one player and A and B buttons that swap the clip at the same moment, and three choices: Approve, Skip, Change. You can do the whole review at the keyboard (**j** and **k** move, **a** (or **y**), **s** (or **n**) and **c** decide, **space** plays, **b** switches A and B, **\[** and **\]** jump to the previous or next undecided one, **?** lists the keys), and a click changes only its own card, so the clip you are hearing keeps playing. The bar counts what you approved and how many of those you never played. *Approve all low* and *Approve the N like this* show you the whole list first and record nothing until you confirm; the first never includes tuning or other taste calls, tidy steps, or protected tracks. Items HypnoMix cannot do itself wait in a *By hand in your DAW* section, and a filter row narrows the list by decision or tool. A long review (more than 150 findings) opens with its first group built and every other big group behind a button that shows its full count; a group builds a hundred more cards as you scroll to its end or press its button, and the keyboard builds the next card as it reaches it (the counts in the bar and in the group headings always cover all of the findings). A note you add changes only its own card. A few tidy-up steps (track order, removing switched-off tracks, joining one instrument onto one track) are **on by default**: they say so on their cards, run unless you press Turn off, and are listed on the Apply card before the button. Apply writes only what you approved into a new file next to your original (a new .als, .rpp or .ardour), says in plain words which file names it will create and which approved items are by hand and will not be applied, then shows what was applied, what was not and why, where to listen, and an Undo button where one exists (Live sets). *Make the handoff list* turns the by-hand items into a checklist with a marker at each spot. *Re-scan* repeats a scan on the song as it is now, and the review says so if the project was saved after the scan. While a scan runs, the page shows how many of its checks are done and which are still running, with an estimate once the song has been scanned before (never a percentage). The Activity log keeps the newest 4,000 lines of a long command, and says how many older ones it left out. Your preferences and every other HypnoMix tool are a click away, each with a form. The page remembers the last song you chose and the review you were on.

**The Live device.** A Max for Live device you drop on any track; audio passes through it untouched. It shows the finding you are on and steps through them, and Live jumps to each one: the track is selected, the playhead moves to the spot, the loop brace goes around it and the clip opens. Approve or skip right there. "Show in Live" buttons in the app do the same jump. Press **Float** (top right of the device) and the same panel opens in a small floating window: a jump selects the finding's track, so Live shows that track's clip where the device was, and the floating panel stays in view. The device never edits the set it sits in: applying still happens in the app, into a new set.

**DAW mode.** HypnoMix Studio is an add-on to this one app (see [HypnoMix Studio](HypnoMix-DAW)): its engine, a separate program, is fetched once from Setup on a click and runs only while the DAW view is open. Its engine is for **Apple-silicon Macs** (macOS 13 or later), and a **beta** for Intel Macs (macOS 11 or later) and Windows 10/11 (64-bit). An ordinary install has no Studio tab until an engine is found or the app is started with `hypnomix app --daw`. With it, the **DAW** tab (Arrangement, Session, Mixer, Review, Record, DJ Mode and the Assistant) runs the engine underneath, starting it again if it stops — complete with **DJ Mode** & `Slow-Mo` live bus evolution, **Groove Drummer**, custom-titled presets on every device, collapsed Mixer Group Buses with a `>= 220px` Device/Clip bar, Review **Global Fix Strength**, and an **Export Audio** Finder folder picker (WAV, FLAC, MP3). [DAW mode.](DAW)

**The Teacher tab.** A guided course in your own DAW: a tour of HypnoMix and its devices if you already engineer, a 101 crash course (recording to a click, each effect, mastering), or the complete course A to Z (148 to 156 lessons depending on your DAW, from what sound is to releasing a song, with audio examples, quizzes and a glossary) if you're new to audio. It can do the hands-on steps in Live and REAPER for you, asking first each time. [Teacher mode.](Teacher)

**The Wiki.** Every lesson, how-to guide, command and FAQ answer on this site is also in the app's Wiki tab, with search, and it works offline. Each article you open gets its own address (`#wiki/` and its name), so the browser's Back and Forward move between the articles you read. While you search, **Best match** at the top lists the articles whose titles match (the same title first, with its group so you can tell one DAW's page from another's), and Enter opens the first of them. Every tab has its own address too (`#prefs`, `#store`, `#teach` …), so a reload stays on the tab you were on and Back returns to the one before. When the website has newer articles, the app shows those: it only downloads the articles, and you can switch that off in the tab. While the Wiki is in use it asks the website at most once an hour, saying which copy it already has, so a list that has not changed costs a few hundred bytes and one that has comes compressed; the Wiki tab reads that list once when you open it, not again for each article. Whatever comes from the website is cleaned before it is shown: scripts, forms, frames and drawings are removed, and a link has to be a web address, an email address or a place inside the wiki. Only the wiki's own styling names are kept, so an article cannot pose as one of the app's buttons, a website copy that is damaged is skipped (the app's own articles show instead), and an article longer than 1 MB is cut short. Pictures, videos and sounds are downloaded only in the usual kinds and up to 50 MB each; any other file is offered as a download and never opened in the app.

**Updates are signed.** The version number at the top right checks for a newer HypnoMix (once a day, also while the app stays open, or when you ask). In the installed app, **Update app and plug-ins** (or **App only**) first checks the publisher's signature on the release's list of checksums, then downloads the installer and checks it against that list. If the list is unsigned, or its signature does not match, or the installer does not match the list, the update is refused and the download is deleted; you see a message such as "the release's checksum list is unsigned, so the update was refused and any download was deleted". Nothing is installed in that case. An app run from source is told to `git pull` instead.

**Your plug-ins stay up to date too.** HypnoMix looks at the parts of it you have installed: the Max for Live devices, the REAPER effects, the AbletonOSC remote script and the added HypnoMix Studio engine. When one is older than the app, a notice offers **Update all**, in the app and in the Studio view. **Update app and plug-ins** does both: the new version updates them the first time it opens. Nothing new is added, the old files are kept in `~/.hypnomix/backups`, and your Live sets and REAPER projects are not touched. Close and reopen Live or REAPER to load the new versions. The version popup lists each part and whether it is up to date. If you edited one of these devices or effects yourself, it counts as out of date: choose **Later** to keep yours.

**Report a problem.** The button at the top right (and **Report this** on any error message or failed job) writes a report on your computer and shows you exactly what it says, with your paths, names and keys hidden as far as HypnoMix can tell (read it before you share it). You copy it, save it, or open the project's issue page and paste it yourself: HypnoMix never sends anything. A bug in the app leaves a crash record on your computer and a quiet notice at the top. See [Reporting a problem](Reporting).

**The Store tab.** Free and open-source plug-ins, synths, drum kits and sample packs, each with its licence and source, installed with one click from the publisher's own download. Nothing downloaded is run: installer packages open for you to run yourself. Mac only for now: on another system the tab says so. [The store.](Store)

**The Assistant and the Listener (optional).** Rather talk than click? The Assistant tab is a chat with the AI of your choice that runs HypnoMix for you, and a Listener, a Google model with its own key, can hear a bounce and give notes by ear. Both use your own keys, and each listen waits for your click. [How to set them up.](Assistant)

Both run on your computer only. Nothing about your songs is sent anywhere unless you set up a Listener and click Send it, and the app refuses requests from other sites. On a shared computer with more than one user account, this protection needs the switch on (by default, another user account can still open the page and read data routes). Turn on **Ask for a code when another person on this computer opens HypnoMix** in Preferences: the Mac app signs itself in from your private `~/.hypnomix/app-token` file, and any browser that has not been let in sees an unlock screen that makes a fresh one-time code (shown in your terminal, in `~/.hypnomix/app-code`) and stores your session in an `HttpOnly`, `SameSite=Strict` cookie (the access token is never put in a URL or command line). Two limits remain even with the switch on: browsers share cookies across all ports on `127.0.0.1` (so only open your own pages on `127.0.0.1`), and the Max for Live device and REAPER panel routes (`/api/live/*`, `/api/ab/*`, `/api/master/chain*` and `record`, `/api/align/*` including `/api/align/run` which writes a new set as you, and `/api/probe/status`, `cmd`, `card` and `song`) stay open to other local user accounts because those DAW callers cannot hold a browser cookie. The device needs Max for Live (Live Suite, or the add-on). It has been loaded and used in Live 12 Suite on a real song; it is new, so tell us what breaks.

**New:** measure every track while Live plays (Record is dimmed, with the reason, while the probe receiver is not running), tell HypnoMix what each track is and what the song is, A/B every fix inside Live with a blind test, build an editable mastering chain of Live’s own devices that matches your loudness target, and record a review before export. All of it has been tested in Live 12. See the [lessons in this wiki](Loop) for step-by-step pictures and videos.

**Text size and Studio zoom.** In **Preferences** the app text size is one of two choices: **Comfortable** (the default, larger) and **Compact**, and small labels never go below a readable minimum. Inside HypnoMix Studio ([DAW mode](DAW)), the workspace opens at **100% default UI zoom** (comfortable `1.5×` Studio scale), adjustable from `70%` to `130%` via the **Zoom** toolbar popover alongside separate **Themes** controls.

## Watch the demo (8 minutes)

[Video: An eight-minute narrated demo of HypnoMix and HypnoMix Studio on a real song](https://hypnomix.bradfieldenterprises.org/assets/app/walkthrough.mp4)

*A narrated tour of the full v1.0 app and HypnoMix Studio on a real song by Dr. Trance, with sound: Setup and the five AI workflows, Preferences, the First Pass, Live companion devices and Tools, the review list with level-matched before-and-after players, the Assistant, offline Wiki, Teacher and free Store, plus HypnoMix Studio — Arrange, Session, Groove Drummer, the grouped Mixer, reactive plug-in visualizers, custom-titled device presets, Review with Global Fix Strength, DJ Mode with The Entrancer and Slow-Mo, Record mode, and Finder audio export.*

## The four steps, up close

[Video: Choosing a set, starting the first pass and watching every check run](https://hypnomix.bradfieldenterprises.org/assets/app/loop-first-pass.mp4)

**1 · Start**Choose a set and press one button. Every check runs; it only reads your song. (Sped up.)

[Video: Reviewing findings: playing before and after, then Approve, Skip and Change](https://hypnomix.bradfieldenterprises.org/assets/app/loop-review.mp4)

**2 · Review**Play it as it is, play it with the fix, then Approve, Skip, or leave a note and mark it Change. You decide each item.

[Video: Applying the approved fixes into a new set and reading the change log](https://hypnomix.bradfieldenterprises.org/assets/app/loop-apply.mp4)

**3 · Apply**Only what you approved goes into a new set next to your original, with a plain list of what changed.

[Video: The Tools tab: every HypnoMix command with its options](https://hypnomix.bradfieldenterprises.org/assets/app/loop-tools.mp4)

**4 · Everything else**Every other HypnoMix tool has a form too, with its options explained underneath.

## The Live device, stepping through findings

[Video: Ableton Live jumping to five findings in turn while the floating HypnoMix panel describes each one](https://hypnomix.bradfieldenterprises.org/assets/app/loop-device.mp4)

*Real captures from Live 12 on a real song: each step selects the track, moves the playhead and loop brace to the spot and opens the clip, while the floating panel says what was found and what is proposed. Captured a few frames a second, so it looks steppier than Live does.*

![The HypnoMix panel: a plosive thump finding on a vocal track, the proposed fix, and Prev, Next, Next open, Approve, Skip, Brace and App buttons](https://hypnomix.bradfieldenterprises.org/wiki/assets/device-panel.png)

*The panel itself: Prev / Next / Next open, Approve or Skip, Brace, and App to open the full review. Nothing is applied from here.*

## Plug-ins to consider

For a Live set, REAPER project or HypnoMix Studio session, the first pass also lists the plug-ins you have, saves that list in your preferences (`hypnomix plugins --save`: the one thing it writes outside the scan folder) and then, for each track and for Main, works out what could still help. The Review page shows it in a collapsed **Plug-ins to consider** section after the findings. It only advises: HypnoMix never writes a plug-in of someone else's into your set. For each job it names what you already have first (paid ones included), then your DAW's own device, then a free item from the Store when you have nothing for it, with a button to the Store tab. A folder of recordings skips this step. For a Live set (**Live devices**), a REAPER project (**REAPER plug-ins**), or a HypnoMix Studio session (**HypnoMix Studio plug-ins**), the advice also counts the HypnoMix devices the first pass puts into a new copy on every track and Main (only when that copy was really written).

## Recommended plug-ins (HypnoMix's own)

For a Live set or REAPER project, the review also shows a checklist of HypnoMix's own plug-ins, one card per track with Main last: a de-esser on a vocal, a light compressor, a Saturator at a low drive where the scan finds a thin or dull sound, a Utility where it finds a phase or width problem, and a limiter on Main. Each has a tick and one plain line about why, and everything starts ticked. **Tick all** / **Untick all** switches every box, and your choice is kept for that scan. It is advice only: **Write N plug-ins to the handoff list** saves the ticked list as `PLUGINS-TO-ADD.md` and `plugins-to-add.json` in the scan's handoff folder, and nothing is added to your Live set or REAPER project. In HypnoMix Studio the same list can be applied for you after a Quick Mix & Master scan.

## The screens

[![Songs screen: choose a Live set or a folder, an optional bounce, and Start the first pass](https://hypnomix.bradfieldenterprises.org/wiki/assets/songs.jpg)](https://hypnomix.bradfieldenterprises.org/wiki/assets/songs.jpg)

**Songs**Pick a Live set, or a folder of recordings from any DAW.

[![Activity screen: the log of a finished scan listing findings per check](https://hypnomix.bradfieldenterprises.org/wiki/assets/activity.jpg)](https://hypnomix.bradfieldenterprises.org/wiki/assets/activity.jpg)

**Activity**See each check as it runs, and the commands it used.

[![Review screen: a plosive thump finding with A and B players and Approve, Skip, Change and Show in Live buttons](https://hypnomix.bradfieldenterprises.org/wiki/assets/review-ab.jpg)](https://hypnomix.bradfieldenterprises.org/wiki/assets/review-ab.jpg)

**Review**What is wrong, where, the proposed fix, and before / after players.

[![Apply panel: approved fixes are written into one new set, followed by the change log](https://hypnomix.bradfieldenterprises.org/wiki/assets/apply.jpg)](https://hypnomix.bradfieldenterprises.org/wiki/assets/apply.jpg)

**Apply**A new set, never your original, and a log of every change.

[![Preferences screen: loudness target, review style, tuning and timing taste](https://hypnomix.bradfieldenterprises.org/wiki/assets/prefs.jpg)](https://hypnomix.bradfieldenterprises.org/wiki/assets/prefs.jpg)

**Preferences**Asked once: your targets and how you like to work. Clearing a choice or number resets it to unanswered, any invalid answer is marked next to its question while valid answers are still saved, and a Light or Dark look plus UI size (Comfortable by default, or Compact) can be picked here (both are shared with HypnoMix Studio).

[![Tools screen: the list of every HypnoMix command by group](https://hypnomix.bradfieldenterprises.org/wiki/assets/tools.jpg)](https://hypnomix.bradfieldenterprises.org/wiki/assets/tools.jpg)

**Tools**Every command, grouped, each with a form (the list wraps to fit a phone screen; `qc` has fields for its loudness target and release format; the note that a tool writes a NEW set shows only on tools that write one, and the browser Back button returns to the tools list).

```
$ hypnomix app          # opens http://127.0.0.1:8791 in your browser
$ hypnomix device       # optional: puts the Max for Live device in your Live User Library
$ uv pip install -e ".[assistant]"   # from source, in the HypnoMix folder: the Assistant tab (chat with your own AI key)
$ uv pip install -e ".[critique]"    # from source, in the HypnoMix folder: the Listener (a Google model hears a bounce)
```

In the installed app (Mac or Windows) both are already included. HypnoMix is not on PyPI, so `pip install hypnomix[...]` does not work.

## The Mac and Windows app

**The easiest way to get it:** the installer for Mac (Apple silicon or Intel, macOS 12 Monterey / 12.7.6 or later) or Windows from [the download page](https://hypnomix.bradfieldenterprises.org/download/). On a Mac it's **Hypnomix.app**, a window of its own; on Windows the Start menu opens it in your browser. There is one installer for everyone, for Live, REAPER, HypnoMix Studio and any other DAW; HypnoMix Studio, HypnoMix's own, is an add-on for Apple-silicon Macs (macOS 13 or later), and a beta for Intel Macs (macOS 12 Monterey / 12.7.6 or later in the app; engine built for macOS 11+) and Windows (Setup → Extras says what it is and adds it on your click; on an Intel Mac or on Windows it is marked beta and says it has not been tested on many computers yet). Its engine is a separate program under the GNU General Public License (version 2 or later); what it is built on is in [HypnoMix Studio](HypnoMix-DAW); HypnoMix itself stays MIT. The first time it opens, a guided setup asks how you'd like to work (on your own, with an AI key, with a free model on your computer, or with Claude Code), which DAW you use and whether you'd like teacher mode, and shows the costs and the pros and cons of each: [Setting Up, and Choosing an AI](Setup-AI).

**Installed from the source?** You can build the same Mac app yourself in about a minute, made for (and trusted by) your own Mac:

**1.** Install Apple's command line tools once, if you haven't: `xcode-select --install`.<br> **2.** In the HypnoMix folder, run `macapp/build.sh`.<br> **3.** Open `macapp/dist/Hypnomix.app`, or drag it into Applications.

If you move or reinstall the HypnoMix folder, run the build again. The web app and the Mac app are the same thing inside; use whichever you like.

```
$ xcode-select --install     # once
$ cd hypnomix && macapp/build.sh
$ open macapp/dist/Hypnomix.app
```

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#app](https://hypnomix.bradfieldenterprises.org/wiki/#app)
