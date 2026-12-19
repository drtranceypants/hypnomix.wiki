# The AI Chat device in Ableton Live

*chatdevice · a floating HypnoMix assistant inside Live · writes a Max for Live device*

The AI Chat device lets you ask the HypnoMix assistant about the set you have open in Live, without leaving Live. It is a Max for Live audio effect, so you need Max for Live.

```
$ hypnomix chatdevice                       # writes into your Live User Library
$ hypnomix chatdevice --out "Test folder"       # writes into a folder you choose
```

Drag **HypnoMix AI Chat** from the User Library (Presets, Audio Effects, Max Audio Effect) onto Master or any audio or return track. Audio passes through bit for bit. A resizable window opens by itself and hosts the assistant.

## Options

- `--out FOLDER` writes the device into a folder you choose instead of your Live User Library. Use it to try the command without touching your own library.
- `--template` names a blank **Max Audio Effect** file to start from. The default is the one inside your Live.
- `--port` is the port of the HypnoMix app that the window talks to (the default is HYPNOMIX_PORT, or 8791).

## Changes and Undo Turn

- The assistant shows each change to your set as a card. Press **Apply** to run it, or **Skip**. The menu above the chat decides which changes ask first: all of them, only the bigger ones, or none. In the middle setting, level moves of 3 dB or less, mute, solo and adding tracks or clips go ahead on their own. Tempo changes, arming a track, device knobs, bigger level moves, replacing a clip and launching on an armed track still ask.
- Only the newest answer to a message you sent in this session can run by itself. Cards from earlier answers, or from before you restarted the app, show **Not applied** with an Apply button, and cards you already applied stay marked after a restart.
- **Undo Turn** puts back what the last answer changed, one thing at a time: it deletes the tracks and clips the assistant added and restores old names and levels. It leaves your own edits alone, and tells you plainly what it undid and what it had to skip, for example "Undid 3 changes; 1 skipped: track was deleted".

**Writes into Live's User Library.** Without `--out` the command adds the device to the library Live reads, so run it on purpose. The window reads and writes your open set through Live's own API.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#z-chatdevice](https://hypnomix.bradfieldenterprises.org/wiki/#z-chatdevice)
