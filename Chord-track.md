# Chord Track: the song's chords on the timeline

*a lane at the top of the Arrangement that holds your chord progression · start from a genre, read chords from audio, send them to a MIDI track*

The Chord Track is a lane that runs along the top of the Arrangement, under the ruler. Each chord is a block with its name on it, lined up with the bars below, so you can see which chord is playing under any vocal line or instrument part. It scrolls and zooms with the timeline and snaps to the grid like everything else.

## Show it

Choose **View, Chord Track**. The lane appears at the top of the Arrangement, next to the Tempo lane. It is off for a new song and comes back on by itself when a session that has chords is opened. Choosing the same menu item again (or **Hide Chord Track** in the lane's menu) hides it; your chords are kept.

## Put chords on the lane

- **Double-click an empty spot** on the lane to add a chord there. It starts as the key's main chord, up to one bar long (shorter if the next chord is close), and a small picker opens.
- **Start from a genre…** in the lane's **⋯** menu fills the lane with a typical progression for the style: Pop / Ballad, Uplifting Trance, House / EDM, Lo-Fi Chill and more. Pick the genre, your key (major or minor), how long each chord lasts (half a bar, one bar or two bars) and how many times to play the loop, then press **Create chords**. The progression is written in your key, and it replaces the chords on the lane. It does not change your session's tempo; the typical tempo for the style is shown as a hint.
- **Detect from selected audio clip** listens to the audio clip you have selected and writes the chords it hears, one chord every half bar, merging neighbours that are the same. It needs the HypnoMix app and a saved session. Only the part of the lane under that clip is replaced. Detection is a good first guess, not a transcription: listen, and fix any block that sounds wrong. A very short clip (a few hundredths of a second) now reads the same every time (2.2.0; before, it could give a different answer, or none, from one try to the next). The scan's guess at a track's instrument from its sound got the same fix.

## Edit a chord

- **Click** a block to select it and hear it: a short, soft chord plays (on the selected MIDI track's instrument when the engine is running, otherwise a small built-in tone). Choosing a different chord in the picker plays it too.
- **Double-click** a block to open the picker: **Root** (the chord's name note), **Quality** (Major, Minor, Dominant 7th, Major 7th, Minor 7th, Suspended 2nd or 4th, Diminished, Augmented, Add 9, Power chord, Diminished 7th, Half-diminished) and **Bass note**. Above them is a row of the seven chords that belong to the song's key (I ii iii IV V vi vii°, or i ii° III iv v VI VII in a minor key); click one to use it. Choosing a bass note other than the root makes a slash chord, such as F/A (an F chord with A in the bass). The name at the top of the picker updates as you choose. **Done**, Enter or Escape closes it; **Delete chord** removes the chord.
- **Drag** a block to move it, or **drag its left or right edge** to change its length. Blocks snap to the grid (hold ⌘ or Ctrl to drag freely) and stop at their neighbours, so chords never overlap.
- **Delete** (or Backspace) removes the selected chord. **⌘D** (Ctrl+D on Windows) duplicates it right after itself, if there is room.
- Every change is one step in Undo History: **⌘Z** brings back the chord you removed or the progression you replaced.
- While the song plays, the chord under the playhead is lit, and the lane's name area says **now:** and the chord.
- **From the keyboard:** Tab to the lane's name area (it shows a clear outline), then **→** and **←** move to the next or previous chord, **Enter** opens the picker for the selected chord, **A** adds a chord at the playhead and **Delete** removes the selected chord.
- When the song is zoomed out so far that blocks are too narrow to hold a name, the lane never shows a name that is not there. A stretch that repeats one progression is labelled once, for example **C–G–Am–F ×24**; point at any block to read its chord in the status line, or zoom in.

## The lane's ⋯ menu

| Item | What it does |
| --- | --- |
| Start from a genre… | Fills the lane with a style's typical progression in your key |
| Detect from selected audio clip | Writes the chords heard in the selected audio clip |
| Transpose… | Moves every chord up or down by up to an octave (and the key with them), keeping lengths. Undo brings the old chords back |
| Send to MIDI… | Opens a small window to choose how the chords become notes (see below), then makes a new MIDI track with one clip holding them. Put any synth or piano on that track to hear them |
| Clear | Removes every chord (undo brings them back) |
| Hide Chord Track | Hides the lane; the chords are kept |

Right-clicking the lane or its name on the left opens the same menu.

## Send to MIDI

Choose **Send to MIDI…** in the lane's **⋯** menu, set the options and press **Send to MIDI**. The Chord Track itself does not change. Your last choices are remembered for next time.

| Option | What it does |
| --- | --- |
| Voicing: Smooth voice-leading | Each chord uses the inversion closest to the chord before it, so the top notes barely move (the default) |
| Voicing: Close | Every chord stacked tightly from its root |
| Voicing: Root position | Every chord from its root, with a low bass note under it |
| Voicing: Open (spread) | Chord tones spread over two octaves for a wide, airy sound |
| Pattern: Block chords | All the notes together for the whole chord |
| Pattern: Pad (held, legato) | Notes held and joined into the next chord with no gap |
| Pattern: Strum | Notes land 10 to 25 thousandths of a second apart, low to high, like a guitar |
| Pattern: Arpeggio up, Arpeggio up and down | One note at a time, at eighth notes (1/8) or sixteenth notes (1/16) |
| Pattern: Rhythmic comp | Short chords on a rhythm: Pop, Reggae skank, House stabs or Bossa nova |
| Octave | Moves everything up or down by one or two octaves |
| Velocity | How hard the notes are played (1 to 127) |
| Humanise | On by default. Moves each note by a few thousandths of a second and a few velocity steps, so it never sounds quantised. Turn it off for exact timing |

## The Piano Roll follows the chords

When the song has a Chord Track, the Piano Roll softly shades the notes of the chord under each beat, with the chord's name at the top of its stretch, so you can see which notes fit. If the song's key is known and the Piano Roll's own **Scale** highlight is off, the notes of the key get a fainter shade. The **Chord tones** button in the Piano Roll's top bar turns it on or off (it is on by default and remembered). With no chords on the Chord Track the button is hidden and nothing is shaded.

When the song has no key of its own, the Chord Track's key (from **Start from a genre…**, chord detection, or a saved Chord Track) becomes the song's key, so the top bar and the Piano Roll's **Key** box show it too. A key you chose yourself in the top bar is kept.

## Where the chords are kept

The chords are saved with the session a moment after each change, in `hypnomix/chord-track.json` inside the session folder, and read back when the session opens. In Demo mode, or before a session has been saved, the chords stay on the page only. If saving fails, a message says so and the chords stay on the lane.

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#chord-track](https://hypnomix.bradfieldenterprises.org/wiki/#chord-track)
