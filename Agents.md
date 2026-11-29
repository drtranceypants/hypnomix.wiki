# With Claude Code, Codex or another agent app

*optional · ask for the mix in plain English, in the agent app you already use*

HypnoMix is a set of terminal commands that write plain-text reports, so **any AI coding agent that can run commands in a folder can drive it**. Open the HypnoMix folder in your agent and ask for what you want:

*"Mix the stems in \~/Music/Bounces/Night Drive. Make it sound like this reference."*<br> *"I'm about to record acoustic guitar on input 2. Set up a track and check my levels."*<br> *"Do a first pass on \~/Music/Song Project/Song.als. The mix is Song.wav."*<br> *"Master this for Spotify and check it'll survive on a phone."*

**Which apps.** **Claude Code** picks up [`CLAUDE.md`](Claude), the skills and the scanner subagent by itself. **Codex**, Cursor, Aider and other agents start from [`AGENTS.md`](Agents-doc). These are separate apps with their own plan or subscription, and they work on the HypnoMix folder from the terminal, so they can do anything HypnoMix can.

**Agent app or API key?** If you'd rather not install an agent app, the HypnoMix app's own [Assistant](Assistant) does the same jobs with just an API key from the AI service you like, paid per use, and can add a Listener that hears your songs. [Compare the setups.](Setup)

**Rather not use a cloud AI at all?** You don't have to. See [Run your own AI, free and offline](Local) below.

**What the agent gets.** [`AGENTS.md`](Agents-doc) in the repo is written for any agent: setup, the loop every job follows, the safety rules (ask your preferences first, scan before changing anything, one item at a time with you, new files only, measure again afterwards), the command map and how to extend the code. The `skills/` folder holds six ready-made workflows (**first-pass**, **harmony-balance**, **mix-engineer**, **mastering-engineer**, **tracking-session**, **live-mixing**), and [`docs/LESSONS.md`](Lessons) lists the real mistakes the rules come from, so your agent doesn't repeat them. Agents with skill support load them directly; any other agent can read them as plain instructions.

**Building inside Live.** The included MCP config connects the open-source Ableton MCP (telemetry off), so agents that speak MCP can create tracks and load devices, and rebuild an automix inside your set from `recipe.json`.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#agents](https://hypnomix.bradfieldenterprises.org/wiki/#agents)
