# Remote control and timecode

*hardware control surfaces (OSC, Mackie Control, Push, generic MIDI) and external sync (LTC, MTC, MMC, MIDI clock) in HypnoMix Studio*

HypnoMix Studio's audio engine can be driven by external hardware controllers, tablet apps, and studio sync clocks. You do not need any of these to record, edit, or mix in the app, but they are there if you want physical faders or need to lock playback to video gear, drum machines, or another recorder.

Right now, switches for control surfaces and sync are **not in Setup yet**. The engine itself already supports them, so today they are turned on through the engine's own configuration files. Setup will show switches for them in a later version.

## 1 · Remote control surfaces

A control surface lets you press Play and Record, move faders, and toggle mute, solo, or pan from outside the app window—using a physical mixer, a pad controller, or a phone or tablet running an OSC app on the same network.

| Option | What it is for | Status today |
| --- | --- | --- |
| **OSC (Open Sound Control)** | Network remote control over UDP. Good for phone or tablet control apps and custom scripts. Listens on UDP port `3819` by default. | Works in the engine; turn on in engine config. |
| **Mackie Control** | Motorised fader banks and transport controllers that speak the standard 8-channel control protocol (MCU / HUI) over USB MIDI or ipMIDI. | Works in the engine; turn on and wire MIDI ports in engine config. |
| **Push surface** | Grid pad and encoder control surface over USB and MIDI for transport, mixing, and clip control. | Works in the engine when connected over USB and MIDI; turn on in engine config. |
| **Generic MIDI** | Any ordinary MIDI keyboard, knob box, or fader controller, using a `.map` file that maps each knob or button to a mixer control. | Fixed `.map` bindings work in the engine; interactive MIDI Learn is not in the app yet. |
| **WebSockets remote** | Optional browser-based remote control on port `3818`. It listens on `127.0.0.1` only (this computer), not on all network interfaces, so a phone or tablet on your network cannot reach it. | On by default unless the engine is started with `--no-websockets`. |

**How to turn a control surface on today.** Until Setup has switches for control surfaces, open your engine configuration file (or the session's XML file) and add or edit the matching entry under `<ControlProtocols>` with `active="1"`. Every entry needs a `config` attribute, even an empty one (`config=""`); the engine skips an entry without it:

- **OSC:** `<Protocol name="Open Sound Control (OSC)" active="1" config=""/>` (default receive port is `3819`, set by `osc-port`).
- **Mackie Control:** `<Protocol name="Mackie" active="1" config="..."/>` with your device profile and MIDI port connections.
- **Push surface:** `<Protocol name="Ableton Push 2" active="1" config=""/>` (the name must be written exactly like this; the pads are detected over USB and MIDI).
- **Generic MIDI:** `<Protocol name="Generic MIDI" active="1" config="<device>"/>` where `<device>` is the name given inside one of the `.map` files in the engine's `midi_maps` folder.

The engine loads active surfaces automatically the next time HypnoMix Studio opens a session.

## 2 · Timecode and clock sync

Timecode and clock sync keep two machines playing at the same place and speed. HypnoMix Studio can either **send** timing out to external gear, or **chase** (follow) timing coming in from another device.

| Option | What it is for | Send or chase |
| --- | --- | --- |
| **LTC (Linear Timecode)** | Timecode carried as an audio signal. Used to lock to video cameras, broadcast decks, and stage playback rigs. | Send via the dedicated `LTC-Out` audio port, or chase from an audio input. |
| **MTC (MIDI Timecode)** | Frame-accurate timecode carried over MIDI. Used to sync with external sequencers, lighting desks, or a second recorder. | Send or chase over MIDI. |
| **MMC (MIDI Machine Control)** | Remote transport commands (Play, Stop, Record, Locate) over MIDI—like a wired remote control for the transport buttons. | Receiving MMC is on by default once a MIDI input is routed to the MMC input port; sending MMC can be turned on in config. |
| **MIDI clock** | A 24-pulses-per-quarter-note beat clock over MIDI. Keeps drum machines, synths, and arpeggiators locked to your session's tempo. | Send or chase over MIDI (with optional tempo following). |

**Frame rates.** Sessions support standard film, broadcast, and drop-frame timecode rates (23.976, 24, 25, 29.97, and 30 fps) along with custom start offsets. The default is 30 fps.

**How to turn sync on today.** Until Setup has timecode and clock switches, set these in the engine or session configuration:

1. **Choose your frame rate** with the session's `timecode-format` setting (default 30 fps).
2. **To send sync,** enable `send-ltc`, `send-mtc`, `send-mmc`, or `send-midi-clock` in the engine config, and route the matching output port (`LTC-Out`, MTC out, MMC out, or MIDI Clock out) to your audio or MIDI interface.
3. **To chase external sync,** enable `external-sync` in the session config, choose `LTC`, `MTC`, or `MIDI Clock` as the active sync source, and route your incoming audio or MIDI port to that sync input.

## 3 · What is not in the app yet

- **Setup page switches:** Turning control surfaces and sync on or off, picking a sync source or frame rate, and wiring the dedicated sync ports (`LTC-Out`, MTC, MMC, MIDI Clock) are not in Setup yet. They will appear in Setup in a later version.
- **Interactive MIDI Learn:** Binding a knob or fader by clicking a control and turning hardware is not in the app yet; Generic MIDI uses `.map` files for now.
- **Hardware checks:** These options are built into the engine, but have not yet been tested end to end in HypnoMix Studio with physical control surfaces or external timecode hardware.

Back to [Choose your setup](Setup) or [DAW mode](DAW).

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#remote-timecode](https://hypnomix.bradfieldenterprises.org/wiki/#remote-timecode)
