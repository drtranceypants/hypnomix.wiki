# Decide faster, stay in charge

*lesson 4 · fewer clicks for the small things · every big thing still asked*

![A finding with confidence, common practice, why this technique, an amount slider, approve or skip the 11 like this, and a note box](https://hypnomix.bradfieldenterprises.org/wiki/assets/app-card.png)

*Each finding shows how sure the measurement is, common practice and why the technique works (and, once it has learned your style, what you usually do), plus an amount slider, "the 11 like this" and notes.*

- **Amount.** Approve a fix at 60% instead of all or nothing. It works for tuning, fades, clip gain, level and volume moves, device settings, timing nudges and frequency-fight cuts. Fixes that can't be scaled say so. Timing and tuning findings start at the amount you saved in Preferences (100% until you save one), and no amount goes past the tool's own gentle limit. Moving the slider on a fix you haven't decided approves it at that amount, and the card says so ("Approved at 60%"; screen readers hear it too). **Re-make the preview at this amount** builds the before and after clip again at the slider's value.
- **The key.** A tuning finding shows the key the scan detected and how sure it was. Choose another note and major or minor, or confirm the detected one, with **Use this key**: the song's tuning is proposed again in that key and the key is saved for the song. The chord under every note is still checked before it moves.
- **Apply to the ones like this.** Decide one small click fix and apply the same decision to the 14 like it, after seeing the list. Anything you decided one by one stays as you decided it.
- **Why.** With teaching on (the default), each finding explains the technique in two or three sentences: why a fade stops a click, why a slower release keeps the bass round.
- **The humanity budget.** After a take is tuned, `fix` checks that the feel survived: the vibrato keeps at least 90% of its depth, the natural wobble in the pitch 80%, the slides between notes 80%, and the voice colour moves no more than 2 dB. A take that costs more is tuned again at half the amount, once; if it still costs too much, it is left as you sang it and listed as "left as performed: the fix cost too much feel". `hypnomix humanity BEFORE AFTER` runs the same check on any pair of files: `--kind instrument` asks whether a drum or instrument track kept at least 85% of how loosely its hits sit around the 16th-note grid (a track quantised by accident fails), and `--kind mix` whether any section's crest factor moved more than 1.5 dB (unless the polish is "Radio polish"). To switch the gate off, add `--no-humanity` or run `hypnomix prefs set fix.humanity=off`. The design behind it is in [`docs/HUMAN-FIRST.md`](Human-first).
- **A question budget.** Tell it how many questions you want per song. The rest go into a "low priority" batch with a suggested decision for each group.

<!-- -->

```
$ hypnomix fix "hypnomix-out/scan/Song" --decide tune-Lead=approve@60
$ hypnomix fix "hypnomix-out/scan/Song" --decide-like smooth-3=approve --dry-run   # see what it matches first
$ hypnomix prefs set review.max_questions=12 review.teach=on
$ hypnomix prefs set taste.timing_amount=50 taste.tuning_amount=60   # where those sliders start
$ hypnomix scan --retune "hypnomix-out/scan/Song" --key "A minor"   # the tuning again, in the key you choose
```

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#l4](https://hypnomix.bradfieldenterprises.org/wiki/#l4)
