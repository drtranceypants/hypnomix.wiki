# Faster every time

*lesson 14 · only what changed is looked at again*

```
$ hypnomix scan "Song.als" --quick                 # structure, edges, levels: seconds, no rendering
$ hypnomix scan "Song.als" --since "hypnomix-out/scan/Song"   # only the tracks you changed
$ hypnomix watch "Song.als"                        # every time you save, a quick check of what changed (a Live set, a REAPER project or a HypnoMix Studio session)
```

Rendered clips are cached by their source file and settings, so a second scan of the same song re-renders nothing it has already rendered. The library scan, the names, the pitch analysis and the sound classifier are cached the same way. The render cache is kept under 2 GB, removing the least recently used clips first (set `HYPNOMIX_RENDER_CACHE_MB` to change the cap, or `HYPNOMIX_NO_CACHE=1` to turn the cache off).

A re-scan into the same folder keeps each decision you made on the finding it was made for, matched by what the finding is (tool, track, kind and place), never by its number. A decision whose finding is gone is counted, set aside in a file and never applied.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#l14](https://hypnomix.bradfieldenterprises.org/wiki/#l14)
