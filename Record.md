# Record mode

*one input per track, big clock, meter bridge, soundcheck and virtual soundcheck in HypnoMix Studio*

Open **Record** in the top bar of HypnoMix Studio (or press `⌘5`) when you are tracking a band or a live show. It puts the controls you need during a take on one screen without changing your existing session settings.

## Set up from inputs

Click **Set up from inputs** to list your hardware inputs, tick the ones you want, and create one numbered audio track per input, already armed for recording. Each track row has a record-arm button (named for its track, for screen readers) and lets you choose input monitoring (**In**, **Auto**, or **Off**, the same words as the Mixer; Off plays from disk). Press `⌘,` to open **Studio Preferences** to configure your audio interface, buffer size, sample rate, headphone cue monitoring, and **Low-Latency Monitoring Mode** (temporarily bypassing high-latency mastering suites or lookahead limiters while tracking and monitoring).

## Big clock and disk time

The big clock switches between **Bars:Beats** and **Min:Sec** and can be resized (**S**, **M**, **L**, or by dragging its corner). While recording, it shows the elapsed record timer and the estimated recording time left on your disk from Disk care (based on 32-bit float WAV across the armed tracks, the format new sessions record in).

## Meter bridge

Every armed track appears in one horizontal meter bridge with peak-hold readouts and a latching **CLIP** light. A clip light stays lit until you click it (or click **Clear clips**) so you never miss an overload during a take.

## Soundcheck

Click **Check level** on any track while playing or singing the loudest part. HypnoMix Studio runs the same level rules as `hypnomix soundcheck` on the live input meter and gives plain gain advice (for example, how many dB to turn the preamp up or down, or if the noise floor is high). When nothing reaches the input at all it says **No signal** and what to check (cable, input, preamp gain, phantom power), instead of a gain change.

## Recording format

Takes are recorded in the session's own file format: 32-bit float WAV in a new session, with short de-click fades on each recorded clip. The **File Type**, **Bit Depth** and **Create Fades** choices in **Settings → Record & Launch** are saved but not applied by the engine yet; their descriptions say so, and so does the note under the Record view's buttons. **Count-In** in Settings shows and sets the same count-in as the top bar.

Setting up from inputs, the monitoring menus and the virtual soundcheck need an engine with input routing tools. With an engine that does not list them yet, those controls stay greyed out and their hover text says why; the clock, the timer, the meters and Check level still work.

## Virtual soundcheck

Toggle **Play the recording through the inputs’ strips** to switch all armed tracks to **Off** monitoring (play from disk) and play from the start. You can dial in EQ, compression, and balance without the band playing; switching it off stops playback and restores each track’s previous monitoring mode. Turn **Record** off first: the virtual soundcheck only plays the recording back, it never records over it.

## Scan after recording

When you stop after recording a take, a one-line banner asks **Scan this take?**. Click **Scan** to open the Review view, which asks **Save and scan?** first (the scan reads the saved session), or **Dismiss** to keep tracking.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#record](https://hypnomix.bradfieldenterprises.org/wiki/#record)
