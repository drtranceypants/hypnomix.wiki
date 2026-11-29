# Mastering

*lesson 12 · options and fine controls · every move logged with why*

![A mix's tonal balance plotted against a target range built from finished songs](https://hypnomix.bradfieldenterprises.org/wiki/assets/tonal.png)

*Tonal balance against a target built from your own released songs: inside the band is fine, outside it gets a proposed EQ move.*

| option | what it does |
| --- | --- |
| `tonal build` · `tonal check` | a target tone range from your releases or songs you choose; where your mix sits outside it |
| `--amount 0-100` | scales every mastering move: 100 is the full proposal, 50 is half of each |
| `--stabilize TARGET` | slow dynamic EQ that moves a band back toward the target only when it drifts out |
| `--dyneq` | your own dynamic EQ bands: frequency, threshold, ratio, width |
| `--width-bands` · `--mono-below` | stereo width per frequency range; a mono low end |
| `--limiter-mode clean\|punch\|loud` | the limiter's character; every run reports loudness gained against punch lost |
| `--harsh` · `harsh` | finds and gently tames build-ups in the 2–6 kHz range only where they happen |
| `--dither` | proper dither on 16- and 24-bit files |
| `rebalance` | turn the vocal, bass or drums up or down inside a finished stereo mix |
| `translate --preview` | hear it as MP3 and AAC, and as a streaming service plays it |

```
$ hypnomix tonal build "Release 1.wav" "Release 2.wav" "Release 3.wav" --name mine
$ hypnomix tonal check "Song mix.wav" --target mine
$ hypnomix master "Song mix.wav" --target -11 --limiter-mode punch --stabilize mine --amount 80 --plan
$ hypnomix rebalance "Song master.wav" --vocals +1.5
$ hypnomix translate "Song master.wav" --preview
```

> After the master: [`compare`](Compare) sets this bounce against the last one, [`album`](Album) puts the songs of a record side by side, [`versions`](Versions) makes the instrumental and the radio edit from your own stems, and [`release`](Release) writes the folder you upload. Each writes only new files.

> Mastering inside Live: HypnomixMain can build this kind of chain from Live's own devices on Main, follow your song card's ceiling and character, and match the loudness target while the song plays. See [lesson 7](Lesson-7).

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#l12](https://hypnomix.bradfieldenterprises.org/wiki/#l12)
