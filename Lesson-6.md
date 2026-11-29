# History and undo

*lesson 6 · every applied version is kept · undo writes a new set, it never deletes*

```
$ hypnomix history "Song"                       # every version: when, what was approved, what changed
$ hypnomix history "Song" --diff 2 3            # what changed between two versions
$ hypnomix history "Song" --undo-item tune-Lead  # the latest version without one fix
$ hypnomix history "Song" --undo 2               # go back to version 2 (as a new set)
```

`--undo` and `--undo-item` normally write the new set beside the original. On a copied or moved scan (or when the original folder is not writable), they write into the scan's `fixed/` folder instead, with media paths kept pointing at the original audio; for a HypnoMix Studio (`.ardour`) session on a copied scan, they refuse so the session folder is never touched.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#l6](https://hypnomix.bradfieldenterprises.org/wiki/#l6)
