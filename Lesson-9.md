# A/B inside Live

*lesson 9 · every fix as a switch · instant, with all your plug-ins, level-matched*

![The Hypnomix device stepping through A, B, a blind test and approve](https://hypnomix.bradfieldenterprises.org/wiki/assets/device-ab.gif)

*The Hypnomix device on a finding: jump to it, hear **A · now** and **B · fix**, try it **Blind**, then approve.*

1. In the review, press **Build A/B set for Live** (or run `hypnomix abset`). It shows how many fixes are built and an estimate of the time left, and writes one new set where every proposed fix sits next to what you have, switched off: a copy of the changed device named "B · …", or a muted copy of the track with the clip fixes. If the scan was copied or moved (or the original folder is not writable), it writes into the scan's `ab/` folder instead of beside the original set (for a HypnoMix Studio `.ardour` session, it refuses in one sentence because a snapshot must live in the session's own folder to find its audio files).
2. Close your set, open the A/B set, and put the **Hypnomix** device on any track. It follows the review in the app, and Live jumps to each finding.
3. Press **A · now** and **B · fix** while it loops. With the probe on Main and **Match on**, B is turned up or down to A's loudness, so you're judging the change and not just the level.
4. Not sure? Press **Blind**: X and Y are A and B in a random order. Choose the one you like, and only then does it tell you which was which. The review shows how often you chose the fix.

![Device showing B active and levels matched](https://hypnomix.bradfieldenterprises.org/wiki/assets/device-review-ab.png)

*B is on, matched 1.2 dB quieter.*

![Device in blind mode with X, Y, I like X, I like Y](https://hypnomix.bradfieldenterprises.org/wiki/assets/device-review-blind.png)

*Blind: X and Y, then your pick.*

> The A/B set is for listening only. Approving still happens in the review, and Apply still writes the real new set from your original. Without Live or REAPER, `hypnomix ab` plays before / after clips for clip fixes, tuning, timing nudges, frequency-fight cuts and changes to modelled devices (nine of Live's stock devices, including approximate models of Saturator, Delay and Reverb, and ReaComp in REAPER). For a device it plays HypnoMix's *model* of it, not the DAW itself, and says so on the pair; for anything it cannot model (a rack, an unmodelled device, a plug-in, a return track), use this A/B set.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#l9](https://hypnomix.bradfieldenterprises.org/wiki/#l9)
