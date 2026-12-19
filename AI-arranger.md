# AI Arranger

*Add a part or redo a section with a free music model on your Mac, or with Google Lyria 4 · HypnoDAW*

The **AI Arranger** listens to the tracks you choose and writes one new part for them, in the song's tempo and key. It can also rewrite a section of one track.

It never changes your audio. Each result is a new file on a new track, and you decide what stays.

## Two engines

At the top of the panel, under **Engine**, pick which music model does the work:

- **On this Mac (free)** uses **ACE-Step 1.5**, a free, open-source music model that runs on your computer. Nothing is sent over the internet.
- **Google Lyria 4 (your key)** uses Google's newest music model on Google's servers. You need your own Gemini API key with billing turned on, and Google charges your account about \$0.10 per request. There is no free tier. Get a key at aistudio.google.com/apikey and paste it into the panel. It is saved only on this computer.

Before you press **Generate** with Lyria 4, the button shows what the run will cost. Adding a part takes two requests per variant (one to add the part, one to separate it onto its own track). Redoing a section takes one request per variant, so 3 variants cost about \$0.30. The finished run shows what it actually cost.

## Set up the free engine once

1. Open the **Tools** menu and choose **AI Arranger**, right under AI Stem Separation.
2. Under **Install the AI model**, press **Install**. The model needs about 20 GB of free disk space. The panel shows how much you have and will not start the install if there is not enough.
3. The install downloads all of the model's files, about 15 GB, so it takes a while: around half an hour on a fast connection. You can keep working while it runs.
4. The first time you generate, the model takes a minute or two to load. Later runs start faster.

## Add a part

1. Choose **Add a part**.
2. Pick the instrument: drums, bass, guitar, keyboard, synth, strings, brass, woodwinds, percussion, FX, vocals or backing vocals.
3. Describe the part in a few words, for example "warm analog bass, syncopated 16th notes, low register". Describe only the new part. The instrument button already tells the model what to write.
4. Under **The model hears**, tick the tracks it should listen to. Keep the drums ticked if you have them: the model follows their groove. Variants you have not kept or deleted yet are left out, so the model never copies its own earlier tries.
5. Choose 2, 3 or 4 variants, and press **Generate**.

If a loop range is set, the part covers the loop range. Otherwise it covers the whole song, up to 10 minutes (5 minutes with Lyria 4).

## Redo a section

Choose **Redo a section**, pick the track under **Track to redo**, set a loop range around the part you want rewritten, describe what you want, and press **Generate**. The model hears a few seconds on each side of the range, so the new take joins smoothly. The original track stays as it is.

## Choose the best take

Each variant arrives on its own track, named like **Bass (AI 1)** or **Bass (Lyria 1)** and placed at the start of the range. A redo take goes right under the track it redoes. Press **Play solo** to hear one against your song, then:

- **Keep** one: the other variants of that run are deleted. For a redo, the original clip is split at the edges of the range and only the part inside the range is muted. Nothing is deleted.
- **Delete** one you don't like.
- **Discard all** removes every variant of that run and unmutes anything Keep muted.

Each of these is one undo step. Undo brings the variants back with their audio, in the same place.

The model sometimes returns hiss instead of an instrument, or a copy of what it heard. The Arranger checks every variant for both. The free engine quietly tries again, up to two times. Lyria 4 does not retry on its own, because every try costs money. Either way, the panel tells you if a variant was dropped. Drums, percussion and FX are not checked for hiss, because noisy sounds are normal there.

## One model at a time

Music models use a lot of memory, so only one runs at a time. (Lyria 4 runs on Google's servers and uses no memory on your Mac, but its runs wait in the same queue.) While it runs, the top bar shows a chip with the memory it uses and an **Unload** button. It also unloads on its own after 10 minutes with nothing to do. Your runs wait in a queue that survives closing the page or restarting the app. Each run belongs to the song it was made for: its variants only ever land in that song.

## Good to know

- A generated part is a starting point. Edit it, chop it, or play your own version over it.
- **Lyria 4 only accepts instrumental audio.** If a ticked track has singing, Google refuses the request and doesn't charge for it. Untick the vocal tracks, or make an instrumental first with **Tools → AI Stem Separation**.
- With Lyria 4, the audio the model hears is sent to Google. Google adds an inaudible SynthID watermark and a content credential (C2PA) to everything it makes. Leave them in place when you share the file.
- ACE-Step 1.5's code and model are MIT-licensed. You are responsible for what you publish, and the model's makers warn that a result can resemble existing music by chance.
- The AI Arranger is in HypnoDAW only. REAPER mode does not offer it.

Credits: ACE-Step 1.5 by ACE Studio and StepFun. Lyria 4 by Google DeepMind. The idea of variants on their own lanes, and the hiss and copy checks, come from Remiqora by Nikolay Cherkashin (MIT).

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#ai-arranger](https://hypnomix.bradfieldenterprises.org/wiki/#ai-arranger)
