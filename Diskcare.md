# Disk care

*HypnoMix clears its own old renders and caches · weekly, or at once when the disk is nearly full*

Every scan, A/B comparison and render leaves audio behind, and a few songs can fill tens of gigabytes. The app looks after this itself: there's nothing to install or schedule. The free space shows at the top right; click it to see what would go, clean now, or switch it off. The list scrolls inside its box, so the buttons stay in reach on a short window.

## When it runs

While the app is open it checks once an hour. It cleans when a week has passed since the last clean, or straight away when the disk is nearly full: under 8% of the disk, counted as at most 50 GB and at least 20 GB, so a big disk with 70 GB left is not called full. When the disk is nearly full it also uses shorter ages and shows a banner.

On a Mac it sends a notification only when the news is worth hearing: it freed more than 1 GB, the disk got fuller than at its last notice, or once a day while the disk stays nearly full. It never repeats the same warning every hour.

## What it clears

| what | when |
| --- | --- |
| **Render cache** (`~/.hypnomix/cache/render`) | unused for 7 days (1 day when the disk is nearly full). Each render also keeps the cache under 6 GB (2 GB when the disk has under 24 GB free), removing the least recently used clips first (set `HYPNOMIX_RENDER_CACHE_MB` to change the cap, or `HYPNOMIX_NO_CACHE=1` to turn the cache off). The pitch cache only when the disk is nearly full. |
| **Audio in old scans**: A/B clips and renders | once the whole scan has been untouched for 14 days. The findings, your decisions and the reports stay, so the review still opens; **Make A/B clips** builds the clips again. |
| **Audio in hypnomix-out** | unused for 14 days |
| **HypnoMix's own temporary folders** (`hypnomix-render-…`, `hypnomix-work-…`, in `~/.hypnomix/cache/tmp` and the system temp folder) | untouched for 1 day. A command that needs a scratch copy of your tracks (`devices`, `duck`, `cliplevel`, `tidy`, `alignset`) removes its folder when it ends, even after an error or Ctrl-C, so these are only what a crash, a power cut or a forced quit left. Only folders with these names are cleaned. |
| **Store leftovers** (`~/.hypnomix/store`) | unfinished downloads after 2 days, kept installer packages after 30, and the trash of plug-ins you chose to replace after 60 (all sooner when the disk is nearly full). Installed plug-ins and sounds are never touched. See [The store](Store). |
| **Crash records** (`~/.hypnomix/crashes`) | the newest 20 are kept, whatever their age, and the popup lists the folder with its size. They are small text files that HypnoMix wrote when it hit a bug; nothing in them is ever sent. See [Reporting a problem](Reporting). |
| **Master bounces** | older than 30 days; the newest 5 always stay |
| **Old WAVs on the Desktop and in Downloads** (only if you switch it on) | older than 30 days. They're *moved* to `~/.hypnomix/holding`, not deleted, and deleted from there 14 days later. **Restore moved WAVs** puts the last batch back. |

The app's own scans are always included. If you scan into your project folders (from the command line or an AI agent), add those folders under **Also look in** and their HypnoMix scans and `hypnomix-out` folders are looked after too.

Because Disk care deletes old audio inside the folders you add, each one must be a folder that exists inside your home folder. It can't be your whole home folder, the top of the disk, `Library`, or all of `Music`, `Desktop` or `Documents` at once: pick the folder your projects are in (a folder inside those is fine). If you add one that isn't allowed, the app says why and keeps the list as it was. A folder you saved with an earlier version that isn't allowed now (a project folder on an external drive, say) is no longer cleaned, but it is still read, so the audio its projects use stays protected.

## Folders from older versions

Before this was fixed, `devices`, `duck`, `cliplevel` and `tidy` left a full render of your set in the system temp folder on every run, under a name like `tmpwack_btj` that says nothing about who made it. Disk care **never removes those on its own**, because nothing proves HypnoMix made a given one. If it finds folders that look like them (a name of that kind, a day old, holding only WAV files, or only a small track-name list left by `duck` or `cliplevel` run without `--names`), the Disk care box says how many and how much space they take, lists the biggest with a few file names, and has a button, **Clear them**, that asks once and then removes exactly the folders it listed. From a terminal: `python -m hypnomix.app.diskcare --clear-old` lists them and asks `y/N` before it removes them (`--yes` answers for you when there is no terminal to ask on).

## Big temporary renders

When a command is about to write more than about 1 GB of temporary audio, it says so before it starts, in one line: how much, where, that it is removed when the command ends, and how much room is left. Big scratch folders are made under `~/.hypnomix/cache/tmp` rather than in the system temp folder, which is often on the small start-up disk.

## What it never touches

- Any audio file a Live, REAPER or HypnoMix Studio project on this computer uses. Projects under Music, Documents, Desktop and the folders you added are read to check.
- Files with "final" or "master" in their name, on the Desktop and in Downloads.
- Anything changed in the last hour, and anything while a job is running.
- A folder in the temp folder that does not carry a HypnoMix name, unless you click **Clear them** on the list above.
- Your projects, their Samples folders, findings, decisions and reports.

On a Mac, the first time it looks in Desktop, Documents or Downloads macOS asks whether HypnoMix may. If you said no, the preview names the folders it couldn't read: allow HypnoMix in System Settings → Privacy & Security → Files and Folders.

From a terminal: `python -m hypnomix.app.diskcare` shows what would go, and `--run` cleans now.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#diskcare](https://hypnomix.bradfieldenterprises.org/wiki/#diskcare)
