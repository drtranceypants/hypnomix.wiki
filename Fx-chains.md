# Chain Library: ready-made effect chains

*load a whole chain of effects onto a track in one click, save your own, and share them as a file*

An FX chain is a saved list of effects in order, with every setting. Instead of adding an equaliser, then a compressor, then a reverb and dialling each one in, you load the chain and start from a good place. Everything it adds is a normal insert, so you can change or remove any of it afterwards.

## Load a chain onto a track

1. Click the track you want in the Arrangement or Session view.
2. In the device rack at the bottom, click **Chain Library** (the button with the small library icon, next to Macros and **Chains**; **Chains** is the separate parallel effect rack). A panel opens above it, below the menus.
3. Look through the cards. Each shows the chain's name, what it is for, and its devices in the order they run (1, 2, 3 …). A device shown struck through is loaded switched off. A small lock marks a built-in chain.
4. Choose **Append** (add after the inserts the track already has) or **Replace** (remove the track's current inserts first), then press **Load**. The devices are added with their settings and a message tells you what happened. If a plug-in is not installed on this computer, it is skipped and the message says how many.
5. Not happy? Press **⌘Z** (Edit, Undo). Loading is one undo step: it removes exactly the inserts it added, and after a Replace it puts the old inserts back.

Once a chain is loaded, a **Bypass chain** button appears at the top of the panel. Press it to switch all of that chain's devices off (the inserts stay), and again to switch them back on, so you can hear what the chain does. It forgets the chain if you change the inserts yourself.

Loading needs the HypnoMix Studio engine to be running with a session open. **Just after installing**, the engine scans your plug-ins for a couple of minutes. If you load a chain during that scan, the panel says so ("Your plug-ins are still being scanned"), waits, tries again every two seconds and loads the chain when the scan finishes. Press **Cancel** to stop waiting; plug-ins that are still being scanned are never reported as missing.

## Find the right chain

- **Search** looks in the name, description, tags and device names.
- **Category** narrows to vocal, drums, bass, keys, synth, guitar, bus, master, fx or other.
- **All / Built-in / Mine** switches between every chain, the six starters, and the chains you saved or imported.

## Save your own

1. Select the track whose inserts you like and open **Chain Library**.
2. Press **Save this track's chain…**, type a name and pick a category, then press **Save**.
3. The chain keeps each plug-in's name, format, on/off state and every setting. It appears under **Mine**.

The built-in chains cannot be changed or deleted; saving over one makes your own copy. On a chain of yours, **Edit** changes its name, category, tags and description in place, and **Delete** removes it after one confirmation (tracks that already use it are not touched). With no track selected, **Save this track's chain…** is switched off and says so.

## Share chains

Each card has its own **Export** button for that one chain. **Export all** downloads all your own chains as one `hypnomix-fx-chains.json` file. **Import…** reads such a file and adds its chains to your library; any entry that is not a valid chain is skipped and counted in the message. Chains refer to plug-ins by name and ID, so a friend needs the same plug-ins installed for a chain to load fully. The free ones are in the Store.

Your chains are kept in the `fx_chains` folder of your HypnoMix files, one small file each, so they survive updates.

## Keys

**Esc** closes the panel and puts the focus back on the Chain Library button. Everything in it can be reached with **Tab**, and **Enter** presses the focused button.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#fx-chains](https://hypnomix.bradfieldenterprises.org/wiki/#fx-chains)
