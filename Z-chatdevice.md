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

**Writes into Live's User Library.** Without `--out` the command adds the device to the library Live reads, so run it on purpose. The window reads and writes your open set through Live's own API.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#z-chatdevice](https://hypnomix.bradfieldenterprises.org/wiki/#z-chatdevice)
