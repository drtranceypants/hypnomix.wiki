# What it is

*a mixing and mastering assistant, in its own DAW or as plug-ins in Live and REAPER*

HypnoMix is a free, open-source mixing and mastering assistant for Mac and Windows. Work in its own built-in [DAW](HypnoMix-DAW), or use it as plug-ins inside Ableton Live and REAPER. It takes on the technical chores, from cleaning up recordings, timing and tuning to balance, clashing frequencies and loudness for release, for any kind of music: a band, a voice and guitar, a vocal over a beat, or a track built entirely in the box. It proposes each fix, lets you hear before and after, and changes nothing until you say yes. Click through the app yourself, or let your AI agent drive it. It was built by [Dr. Trance](https://drtrance.bradfieldenterprises.org/), who writes, plays, records, mixes and masters every part of his own music.

You can use it three ways. **First pass:** point it at a Live set, a REAPER project, a HypnoMix Studio session, or a folder of recordings from any DAW. It runs every check at once, changes nothing, and writes one review list with before-and-after clips. You approve, skip or change each item, and only the approved fixes go into a *new* set next to your original. **Engineer mode:** give it a folder of stems and it cleans them up, balances them, compresses, EQs, pans, adds reverb and masters the result, then writes `MIX NOTES.md` explaining every decision. **Hands-on mode:** keep your own session and let HypnoMix set exact fader levels and plug-in parameters in the open Live set, record A/B loops, and measure what each change did. In REAPER it builds the mastering chain in the open session.

**How it decides.** Everything is measurement plus the rules an engineer would use. There are no black-box models in the mixing chain, so every decision can be written down and argued with. Its checks measure rather than listen; for an opinion by ear, the optional [Listener](Assistant) lets a Google model hear a bounce. Treat its work as a strong first pass by an assistant, then make the taste calls yourself.

**It learns how *you* work.** It asks your preferences once (loudness target, tracks never to touch, what is deliberate), reads your own finished songs to learn your habits (how far your harmonies sit under the lead, how you pan, which effect moves you draw), and remembers what you approve and skip. Proposals then start from your standards, not from someone else's numbers.

**It keeps the performance human.** Timing fixes move only the hits that are clearly out, and only part of the way. Tuning moves the centre of a note and keeps the vibrato and slides. A full snap to the grid is refused.

**It never needs a paid plug-in.** Its own processing is built in, and anything it does offline it can also build inside Live from the stock devices every Live Standard or Suite owner already has, or in REAPER from its own stock plug-ins.

**New to audio?** The app's [Teacher](Teacher) tab is a free course in your own DAW: the complete course from what sound is to releasing a song, a 101 crash course, or a tour of HypnoMix for engineers.

## The workflow at a glance

**Record** (soundcheck · takes) → **First pass** (scan · review · fix) → **Vocals** (tune · vocalign · voices) → **Feel** (timing · breathe · motion) → **Mix** (automix · masking) → **Master** (master · chain) → **Check** (translate · qc) → **Release** (🎉)

```
$ hypnomix automix "My Song stems/" --reference "song I love.wav"
prep pass (clicks, clipping, plosives, breaths, noise, silence, fades) …
  Kick          kick          (by name)
  Bass DI       bass          (by name)
  Gtr L         guitar        (by name)
  Lead Vox      lead vocal    (by name)
  …
→ My Song (automix).wav · My Song (master).wav · MIX NOTES.md · recipe.json
```

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#what](https://hypnomix.bradfieldenterprises.org/wiki/#what)
