# Faster every time

*lesson 14 · only what changed is looked at again*

```
$ hypnomix scan "Song.als" --quick                 # structure, edges, levels: seconds, no rendering
$ hypnomix scan "Song.als" --since "hypnomix-out/scan/Song"   # only the tracks you changed
$ hypnomix watch "Song.als"                        # every time you save, a quick check of what changed (a Live set, a REAPER project or a HypnoMix Studio session)
```

Rendered clips are cached by their source file and settings, so a second scan of the same song re-renders nothing it has already rendered. The library scan, the names, the pitch analysis and the sound classifier are cached the same way. The render cache is kept under 6 GB (2 GB when the disk has under 24 GB free), removing the least recently used clips first (set `HYPNOMIX_RENDER_CACHE_MB` to change the cap, or `HYPNOMIX_NO_CACHE=1` to turn the cache off).

A first scan of a song is faster than it used to be, with the same findings. A track's clips are rendered side by side (`HYPNOMIX_RENDER_JOBS`; set it to `1` for one clip at a time), `hypnomix name` measures the audio tracks in several worker processes (`--jobs 1` for one after the other), the recordings check measures the source files in worker processes first, the slowest checks start first, and the pitch tracker's note-by-note search skips the work that cannot change its answer (`HYPNOMIX_FAST_VITERBI=0` turns that off). The results are the same sample for sample as before.

A re-scan into the same folder keeps each decision you made on the finding it was made for, matched by what the finding is (tool, track, kind and place), never by its number. A decision whose finding is gone is counted, set aside in a file and never applied.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#l14](https://hypnomix.bradfieldenterprises.org/wiki/#l14)
