# Ask for a part in plain words

*askpart · the Assistant's make_part tool · a request, a plan you read first, then takes made by rule*

You do not have to learn the settings of every Workshop tool to get a part out of it. In the Assistant tab you can ask for one in plain words, and the Assistant does the translating: it turns your sentence into a small **part request**, checks it against the tool that will make the part, shows you what it understood, and waits for you. The notes are still made by HypnoMix's own rules (`drums`, `part`, `pulse`), from your song's lead sheet, so the same request with the same seed always gives the same takes. This is `askpart`, and the Assistant reaches it through one tool, `make_part`.

```
$ python -m hypnomix.create.askpart --sheet sheet.json --summary     # the song on one small page (what the model is shown)
$ python -m hypnomix.create.askpart --params drums                   # the settings the tool for a role understands
$ python -m hypnomix.create.askpart --sheet sheet.json --request '{"role": "drums", "sections": ["chorus"], "density": 0.3}'
$ python -m hypnomix.create.askpart --sheet sheet.json --request request.json --out takes   # write takes/askpart-1/take-1.mid ...
```

How a request goes, in the Assistant

- **You ask.** "A slow bass under the chorus, a little behind the beat (twelve milliseconds later than your song's own feel, said in the plan)." The song needs a lead sheet in your songs folder (`leadsheet` makes one, and you correct and approve it).
- **It reads the song.** The Assistant calls `make_part` with `summary`: bars, key, the sections with how hard each plays, the chords bar by bar (repeats written once), how your players sit on the beat in one line, and where the vocal sings. It is small on purpose, about a thousand tokens for a four-minute song, because every token is paid for on your own plan. There are no notes in it and no audio: only this text goes to the model you chose, and nothing at all goes anywhere when you use a model on your own computer.
- **It checks the request.** `plan` checks the request against the settings of the tool that will make the part and returns the plan in plain words. A value out of range is brought into range and said (density 1.7 is above 1, used 1). A setting the tool does not have is dropped and said. A request that cannot be understood, such as a role this cannot make, a bar the song does not have or a word where a number belongs, is refused in one sentence before anything is made. The plan also lists what could not be used, before anything is made: asking for a bass that keeps out of the way of the vocal says that a bass does not read that setting (a pad, comp, arp, counter or hook does), instead of pretending, and a setting the plan lists under Not used is not passed on and not claimed as in force. For drums and pulse, which work through the whole song and then cut to your bars, the plan also says about how many seconds that takes.
- **You see the plan, then it makes the takes.** `make` writes new files only: `take-N.mid` (editable in any DAW, with notes only in the bars you asked for) and `take-N-sketch.wav` (a plain synthesised sketch of those bars, made by HypnoMix), with `request.json` saying what was asked, what was changed to fit and that an assistant helped choose the settings. Without a folder it only previews. The reply lists the takes with a short chart of each.
- **You listen.** The takes are checked by measurement (the notes are inside the chosen bars, the number of takes, the same seed gives the same file). Nothing is judged by ear. Audition them in your song with `hear` and put a chosen one into a copy of your session with `land`.

What a request can say

- **role**: `drums`, `pulse` (the pattern of notes that follows the song's own drum hits), `bass`, `comp` (chords), `pad`, `arp`, `counter` (a counter-melody) or `hook`. Plain words like "chords", "beat" or "melody" are understood.
- **where**: `bars` like `9-16` or `9-12, 17`, and/or `sections` by name (`chorus` is every chorus, `chorus 2` the second). Nothing is made outside them: the MIDI is the length of the song with the part only in those bars, and the sketch is exactly those bars.
- **density**, **complexity**, **register** (low, mid, high), **follow_kick**, **avoid_vocal**, **feel**: each becomes whichever of the tool's own settings fits it. If the tool has none, or the role does not read it, the plan says it was not used. follow_kick and avoid_vocal are also not used when the lead sheet has no kick hits or has not read the vocal. For **feel**, measured (the default) keeps your song's own habit; tight uses about half of that habit and under a third of its scatter, loose 1.3 times the habit and all of the scatter (for a part from the `part` tool; drums and pulse always take your song's own feel and say so). **behind** moves the whole part 12 milliseconds later and **ahead** 8 milliseconds earlier than your song's own feel puts it. That is one stated amount, capped at 12 ms, not something measured in your song, and no scatter is added to it: the plan says so, and request.json records it.
- **style**: a few plain words (sparse, busy, intricate, behind the beat, with the kick, out of the way of the vocal). They only fill in what the request left alone, and the plan names the word behind each setting. Words that match nothing change nothing and are listed.
- **preset** and **settings**: a preset of the tool, or any of its own settings by name. `askpart --params ROLE` lists them with their ranges, and the Assistant can read the same list.
- **takes** (1 to 6, default 4) and **seed**.

Who writes the notes

The rules do. In this version the model only **chooses and tunes** the rule-based generators: it never writes notes, and no model, downloaded loop or sample is used to make a take. The feel comes only from what was measured in your own song, as in every Workshop tool; nothing is quantised and there is no drifting timing. An option where a model writes the notes itself is on the roadmap, and when it arrives it will be a separate, plainly labelled choice that you switch on.

Clicks and the gate

Reading the song (`summary`), listing a tool's settings and checking a plan never write anything and never wait for you. Making takes writes new files, so it waits for your click and shows you the plan, with one exception that follows the rule a scan already uses: when the Assistant writes inside the app's own scan folder under your songs folder, where the app looks for its results, it runs at once, and the plan is still shown in the chat. Anywhere else you see a card headed *The assistant wants to make a part for your song* with the plan and the folder, and nothing is written until you press **Make it** (**Don't** ends it; the assistant is told you chose not to). The card says it is made by rule, writes new files only and changes nothing of your song or session. When the takes are made, the Assistant lists them and offers to audition them with `hear --from FOLDER`. With no folder it only previews and writes nothing that stays. Only a lead sheet inside your songs folder can be read this way.

Without the Assistant

`askpart` is not one of the `hypnomix` commands (a request is a small JSON note written for an assistant; at a terminal you ask `drums`, `part` and `pulse` directly), but you can run it as a module, as in the lines above, with the same checks and the same plan. Like every Workshop command it is report first: with no `--out` it prints the plan and a chart of each take and writes nothing; with `--out DIR` it writes into `DIR/askpart-1/`, then `-2`, never over a file. A sheet that is not approved and holds chords it was not sure of is refused unless you add `--draft`. It does not keep bars of an earlier take (`--lock`): use the part's own command for that.

**Measured, not heard.** What `askpart` checks, it checks by measurement: the request against the tool's settings, the notes against the chosen bars, the sketch's length and its true peak (at or under -1 dBTP), and that the same request and seed give the same file. Whether a take sounds right in your song is for your ears. The `part` tool is asked to write only the bars you chose, so a few bars take a few seconds even in a long song. `drums` and `pulse` work through the whole song whatever you chose, so four takes of a 32-bar song take about ten to fifteen seconds on a laptop and a four-minute song about a minute; the plan gives the figure before you click

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#askpart](https://hypnomix.bradfieldenterprises.org/wiki/#askpart)
