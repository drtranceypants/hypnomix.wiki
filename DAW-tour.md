# A guided tour inside HypnoMix Studio

*optional, step by step, on the real screen · you do the things, the tour only points · Escape ends it any time*

**Apple-silicon Macs, and a beta on Intel Macs and Windows.** The tours run in the DAW view once HypnoMix Studio has been added (its engine is for Apple-silicon Macs, macOS 13 or later; on Intel Macs and Windows it is a beta that has not been tested on many computers yet). They work on your own session or on the made-up demo song, which needs no engine.

A DAW has a lot of buttons, and a manual is hard to follow while you look at the real thing. So HypnoMix Studio can show you around on its own screen. A tour lights **one** real control, dims the rest, and puts a short card beside it with a title and a sentence or two. The lit control still works, and so does everything else.

## It is optional

- The first time the DAW opens, a small card at the bottom right (clear of the Library) offers **Show me around** or **Not now**. It does not take the keyboard from what you are doing, pressing **Escape** or **Not now** dismisses it, and once you answer it never comes back. Both answers are remembered, in your browser and in the app.
- The **Tour** button in the top bar opens the list of tours at any time. In a narrow window the top bar scrolls sideways and the button may be out of sight: press `?` on the keyboard, and choose **Take a tour** in the shortcuts list. The **Teacher** tab has a card, **Take the tour inside HypnoMix Studio**, that opens the same list; it shows only where the DAW view is available.
- Each card has **Back**, **Next** and **Skip this tour**, and says "Step 3 of 9". **Escape** ends the tour. What you finished is remembered (a tour ended on its last step counts as finished), and so is the step you left a tour at: the list offers **Continue**. If you reload the page in the middle of a tour, it carries on where it was.

## The tours

| Tour | What it shows |
| --- | --- |
| **First look** | Eleven steps round the whole window: the transport, the track list, the timeline and its regions, automation lanes, the mixer, the device chain, the browser, Review, the Assistant, Save and the engine. |
| **Edit a region** | Select, move, trim, split and fade a region, then undo it. |
| **Mix** | Faders, pan, mute and solo, sends, then add an effect and turn one knob. |
| **Scan and review** | Save and scan, read a finding, hear it before and after, approve it, and see that Apply writes a new snapshot and never your original. |
| **Ask the Assistant** | Ask a question (answered at once, read-only), ask for a change (it arrives as a card you approve), and what Hear it does. |
| **Save and export** | What saved means, snapshots, how to make an audio file of your mix, and how to leave without losing work. |

## Learning by doing

Some steps ask you to do the thing: press play, click a region, move a fader, split a region, open the mixer, add an effect, press Save, open Review, type in the Assistant box. The tour notices when you have, and says so. **Next** is always there, and says "I'll do it later" while a step is waiting, so nobody is ever stuck.

**The tour itself never changes your session, never sends the engine a command, and never clicks for you.** The one thing it moves is the view (Arrange, Mixer, Review) when a step lives in another one, and the card says so. Everything else is yours to do.

## On the demo song, and on a real session

Every tour can be finished on the demo song with no engine: it is made up, plays no sound, saves nothing and sends nothing. On a real session the same steps apply, and the things you do are real, so the cards say so where it matters (for example that **Hear it** really changes your open session until you press it again, cancel or approve). The Save step cannot be done on the demo song, because Save stays grey there: press **I'll do it later**.

If there is no song on screen, a tour waits and points at **Practice with the demo song**. If the engine stops answering in the middle of a tour, the tour pauses with a sentence and carries on by itself when the engine is back.

## Keyboard and screen readers

- **Tab** stays inside the card and the lit control. The arrow keys, or **Enter** on a focused button, move between steps. **Escape** ends the tour and puts the keyboard back where it was.
- The DAW's own shortcuts keep working on the lit control. A key typed in the tour card never reaches one of them, with one exception: a step that asks you to press a shortcut (for example `⌘Z` to undo) lets exactly that shortcut through, so you can do it without leaving the card.
- Each step is read out by a polite announcement. Motion stops if your system asks for less of it. Both light and dark themes are readable, and in a narrow window (about 400 pixels) the card docks to the bottom, or to the top when the bottom would cover what it points at.

## Adding a tour

Tours are data, in `hypnomix/app/daw/js/tours.js`: a list of steps, each naming the control it points at (every control is listed once, with the file that makes it, and a test fails if one is renamed), the words, and optionally what to wait for. The engine that runs them is `tour.js`. See [DAW mode](DAW) for the DAW itself.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#daw-tour](https://hypnomix.bradfieldenterprises.org/wiki/#daw-tour)
