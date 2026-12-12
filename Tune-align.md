# Tune & Align: gentle pitch and level fixes for a clip

*HypnoMix Studio listens to a sung clip, shows every note on a pitch grid and suggests small, human-sounding fixes. You can also drag, split, join and nudge notes yourself*

Tune & Align is for the small stuff: a note that is a touch sharp, a word that is a little quieter than the rest. It keeps the singer's vibrato, slides and feel. It never snaps notes to a grid, and it never changes your original recording.

## How to use it

1. Right-click an **audio clip** (usually a vocal) in the Arrangement and choose **Tune & Align…**. You can also select the clip, open the **Clip** tab at the bottom and click **Tune…**.
2. A panel opens at the bottom and shows **Listening to the notes…** while the app reads the clip. The first time after you start the app it can take a little longer. Drag the panel's top edge to make it taller or shorter (or Tab to it and use **↑** and **↓**); the app remembers the height, and a double-click on the edge goes back to the default. Note names follow the song's key: flats in keys such as D♭ major, sharps in keys such as E major.
3. Each sung note appears as a bar on a pitch grid, with the pitch line the singer actually sang running through it. Click a note to see what the app heard in the panel on the right.
4. Press **Play** and use **Original** and **Tuned** to compare. **▶ As sung** and **▶ With fixes** in the note panel play just that note.
5. When you like it, click **Apply gentle fixes**.

## What the colours mean

| Look | Meaning |
| --- | --- |
| Green | In tune enough (within 20 cents). Left exactly as sung. |
| Amber, with a white line | A gentle fix is ready. The white line shows where the note will sit after the fix. The label (for example **-13 c**) is how many cents it moves. |
| Yellow **?** | The note clashes with the chord playing under it (needs your Chord Track). Nothing moves until you choose **Nudge toward** the chord tone, or leave it. |
| Red **!** | More than 45 cents off, so a different note may have been meant. It waits for your decision: choose **Nudge toward** the lower or the upper neighbouring note. The note only goes **partway** (25 cents at most), so it is a gentle push, not a jump. |
| Grey | Very short notes and slides, left alone. Breaths and consonants show as small marks at the bottom. |
| Dashed outline | You chose **Leave as sung**. |

## The controls

- **Gentle / Natural**: how far a note is moved toward in tune, 25% or 35% (Natural is the default and the recommended choice).
- **Accept fix / Leave as sung / Nudge toward…**: your decision for the selected note. **Backspace** leaves it as sung, **Enter** accepts, **←** and **→** move to the previous or next note, **Space** plays and stops.
- **Pitch move** and **Level** sliders: fine-tune one note, always within the limits below. The pitch slider is there for every amber, yellow and red note.
- **♫ Play with mix**: with the engine connected, plays your song from the note you are on while you hear the tuned clip. The original clip is muted for that time and put back when you stop. It needs the engine (the button is greyed out, with a tooltip, without it) and is roughly in time, so judge the tuning, not the timing.
- Switching between **Original** and **Tuned** while playing keeps your place.
- **Fix out-of-tune notes gently** and **Even out levels gently**: switch either kind of fix off for the whole clip.
- **Keep voice character**: keeps the singer's tone when a note moves (uses Rubber Band when it is installed; otherwise a very small shift is made, too small to hear).
- **Undo** (or ⌘Z while the panel is focused) steps back through your choices in the editor. **Esc** closes the panel.

## Edit the notes yourself

Every note is a handle. Nothing here snaps to a grid, and every move stays within the same gentle limits, so the singer still sounds like the singer.

- **Drag up or down** to move a note's pitch. It is a smooth move (about 2 cents for every pixel), never a jump to the nearest note. Hold **Shift** while dragging for a fine move (a fifth of that). When you let go, the app plays just that note so you hear it at once.
- **Drag left or right** to nudge where a note starts, up to **80 ms** earlier or later. Only that note's lead-in and body are stretched a little (with Rubber Band when it is installed), so the notes around it stay where they were.
- **Split**: double-click a note where you want the cut, or select it, point at the spot and press **S**, or right-click and choose **Split here**. A note can't be shorter than 30 ms. Each half can then be moved on its own.
- **Join**: select a note, **Shift-click** its neighbour (or press **Shift** + **→**), then press **J** or click **Join**. The joined note takes the average of the two moves.
- **Keyboard**: **↑** and **↓** move the pitch by 5 cents (hold Shift for 1), **Alt** + **←** or **→** move the start by 5 ms (Shift for 1). The **Pitch move** and **Start time** sliders in the note panel do the same.
- **Allow bigger moves** (off by default): the gentle limit is 25 cents a note. Turn this on only when you really want more; the limit becomes 100 cents. Turning it off again brings every move back within 25 cents.
- **Align to…**: choose another audio clip in your session (a lead vocal, drums) and each note start that is already within **60 ms** of one of its onsets is pulled **halfway** toward it. Starts further away are left alone, and nothing is ever snapped onto the guide or a grid. Check the result with the nudge labels, then change any note by dragging it.
- All of it is undoable with **Undo** (⌘Z) inside the panel, in both the Dark and Light themes.

## The limits (shown in the panel, never exceeded)

- Only notes more than **20 cents** out of tune are moved by the automatic fixes, and only part of the way (25% or 35%), by **25 cents at most**. Your own drags follow the same 25-cent limit unless you turn on **Allow bigger moves**.
- A note's start moves **80 ms at most**, and a note is never shorter than **30 ms**. A note needs a little room in front of it (it can't be pushed into the note before it or before the clip's start) and a note that touches the one before it, as a split half does, can't start earlier. The panel stops the drag at the limit and tells you, so what you see is what is rendered.
- **Join** only joins notes that touch or nearly touch (within about 150 ms), so a breath or a rest is never bridged. **Reset to as sung** in the note panel puts a dragged note back.
- Level evening changes a note by **4 dB at most**, and only notes clearly louder or quieter than the rest (at most one note in five).
- Only the middle of a note moves, with a smooth glide in and out, so vibrato, scoops and falls keep their shape. Nothing is quantised.
- Notes that clash with the chord, and notes far off, are always your call.

## Apply: what happens to your files

Apply writes a new file called `<clip name> (tuned).wav` next to your original. It never replaces a file: if the name is taken, the next one is `(tuned 2)`, `(tuned 3)` and so on, so you can tune a tuned clip again. Your original file is never changed. Only the part of the recording your clip actually plays is written, so a trimmed clip lines up where it was. The tuned file is added to the session as a **new track** and the original clip is **muted**, so you can unmute it any time to compare in the mix. One **Undo (⌘Z)** takes both back. The app checks the result for clicks and for lost vibrato and tells you if anything looks off.

If the engine is not connected, the tuned file is still written next to the original, and you can import it later.

## Chords and key

If the session has a saved Chord Track, its chords and key are used, so a note that would fight the chord is asked about instead of moved. Without one, notes are judged only by how far they are from the nearest note.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#tune-align](https://hypnomix.bradfieldenterprises.org/wiki/#tune-align)
