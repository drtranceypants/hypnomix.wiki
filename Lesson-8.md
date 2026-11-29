# Measure while you play

*lesson 8 · every track at once, after all of its plug-ins · no renders, no exports*

[Video: live-meters.mp4](https://hypnomix.bradfieldenterprises.org/wiki/assets/live-meters.mp4)

*The app's Live tab while a chorus plays: loudness, peak, tone and stereo for every track, and what you told HypnoMix in Live. Here the demo song's tracks are replayed through the probe's own measurements.*

The probe measures each track ten times a second, after every device and plug-in on it, which is what you actually hear. A full scan used to render each track without its effects. Now one play of the song measures them all, third-party plug-ins included. Press **Record** in the Live tab, play the song (or just the part you're working on), press Stop, and you get a normal review:

- frequency fights between tracks while they play together, with the band and who should give way (your *priority* settings decide)
- the lead vocal's level against the band, section by section
- a low end that isn't mono, a mix that's too wide or narrow
- Main's loudness and peak against your song card
- tracks running hot into the next plug-in

<!-- -->

```
$ hypnomix probe status                         # who's sending, loudness right now
$ hypnomix probe listen --bars 49-64 --play     # Live plays the chorus; a review comes back
```

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#l8](https://hypnomix.bradfieldenterprises.org/wiki/#l8)
