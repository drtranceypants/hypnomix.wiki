# With an AI agent

*lesson 15 · it runs the loop · you make the calls*

Open the `hypnomix` folder in Claude Code (or another agent) and ask for a first pass. The repo comes with instructions, skills and a scanner sub-agent. The agent runs the scan in parallel, then goes through the findings with you one at a time, records each decision, applies only what you approved and checks the result. It asks before taste calls, before anything changes in a set, and before it touches Live. On a long scan it reads the review a page at a time (`fix --list --undecided --top 15`, then `fix --show ID` for one finding) instead of the whole file.

```
you:  first pass on "Song.als" — learn my style from my library first, and build me an A/B set for Live
you:  the key is A minor; protect the lead vocal; I want it around -11 LUFS
```

Questions, ideas, a bug? [Open an issue on GitHub](https://github.com/drtranceypants/hypnomix/issues).

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#l15](https://hypnomix.bradfieldenterprises.org/wiki/#l15)
