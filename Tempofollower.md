# Follow the tempo of a drummer

*tempofollower · how fast is the human playing, and where does it drift? · reads only, changes nothing*

People who play live drift. `tempofollower` listens to a drum stem or a take and follows the tempo as it moves, the way a tempo follower in a DAW does. It only reads the file.

```
$ hypnomix tempofollower "Drums.wav"
$ hypnomix tempofollower "Drums.wav" --out "Drums-tempo.json"   # the tempo map as JSON
$ hypnomix tempofollower "Drums.wav" --json                    # the whole report on stdout
```

It reads WAV, FLAC and AIFF files. It finds the onsets (the hits), works out the beat spacing between them, and keeps only tempos inside its range.

## What you get

- The **median** tempo, the lowest and highest tempo it saw, and the **final** tempo at the end of the file.
- **LOCKED** or **UNLOCKED**, with a confidence from 0 to 1. Locked means the hits agree on one tempo; unlocked means the file has no steady tempo it can trust.
- A **tempo map**: a list of (time in seconds, BPM) points, one for each frame it followed. With `--out` it is written as JSON.

## Options

- `--min-bpm` and `--max-bpm` (60 and 180 by default) set the range. A tempo that is a power of two away from it is folded into the range, so a half-time or double-time reading is not reported as wrong.
- `--smooth` (0.35 by default, 0 to 0.98) sets how slowly the tempo may move. Higher is steadier and slower to follow a real change.

The REAPER version of the same follower ships as a JSFX plug-in (**hypnomix_tempofollower.jsfx**).

**Measured, not heard.** The numbers show what the hits say. Check the tempo map against the song by ear before you use it to set a grid or a tempo change.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#tempofollower](https://hypnomix.bradfieldenterprises.org/wiki/#tempofollower)
