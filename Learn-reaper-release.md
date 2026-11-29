# Releasing

*teacher mode · REAPER · 6 lessons*

The files, the metadata, the cover, a distributor, your rights and an archive. 6 lessons, in REAPER. In the app, the **Teacher** tab teaches the same lessons, with audio examples and quizzes.

## The files you need

Releasing a song takes more than the song. Before you start, collect a small set of files in one folder: the **master** (the finished, mastered song as a WAV), an **MP3** for sending a preview to a friend or a playlist curator, the **instrumental** (the same master without the vocal), a **lyric sheet** as plain text, and the **cover art**.

Ask your distributor what format it wants for the master. Most want a **16-bit / 44.1 kHz WAV**; many also take **24-bit** WAV at your session's sample rate. If the distributor says one thing and this lesson says another, follow the distributor. Do not send an MP3 as the master: it has already thrown away some of the sound, and the service will encode it again.

Keep the **mix** and the **master** as separate files in separate folders. If you later need a different master (a quieter one for vinyl, say), you go back to the mix. Name every file the same way: `Artist - Title (Master).wav`, `Artist - Title (Instrumental).wav`, `Artist - Title (Preview).mp3`. A name with the artist, the title and the version tells you what the file is in two years' time.

Before you send anything, run `hypnomix qc` on the master. Its help describes it as the release checks a mastering engineer runs before a file goes to a distributor: PASS, WARN or FAIL per check, and it exits with code 1 if anything fails. You pass it the file, and you can give a loudness target with `--target` or a destination with `--for streaming`, `--for cd` or `--for vinyl`. Run `hypnomix qc -h` to see the options. HypnoMix proposes, you decide: it only reads the file and writes nothing over your original.

- **Master**: the finished, mastered stereo file you release. Keep it apart from the mix.
- **Instrumental**: the song with no vocals at all. Used for playlists, videos, and as a backup if someone wants to sing over it.
- **Lyric sheet**: the words of the song as plain text, checked for spelling.
- **Preview**: a small MP3 of the song for sharing before release. Never the file you deliver.

| Control | Where to start | Why |
| --- | --- | --- |
| Master WAV | 16-bit / 44.1 kHz, or 24-bit at your session's sample rate: whichever the distributor asks for | most services accept both; the distributor's page is the rule |
| Preview MP3 | 320 kbps, or 256 kbps if the file must be small | good enough to judge the song; small enough to send |
| Instrumental | same length, same start point and the same master chain as the full master | it lines up exactly with the full version |
| File names | Artist - Title (Master).wav | the same pattern for every file, so nothing is mistaken for another version |
| Folder | one release folder with Master, Instrumental, Preview, Art and Lyrics inside | everything in one place when you upload |

**In REAPER**

1. File → **Render**: Source **Master mix**, Bounds **Entire project**, WAV, the bit depth and sample rate the distributor asks for.
2. For the instrumental, mute the vocal tracks and render again with a new file name.

> **Listen:** Play the final files once from start to end, in the order you will deliver them. Listen for an early cut-off, a missing ring-out, or the vocal still audible in the instrumental.

**Common mistakes**

- Sending the mix instead of the master (or an old master). Name the final file with (Master) and move older ones to an Old folder.
- Sending an MP3 as the master. Always send WAV; the MP3 is only for previews.
- A master that starts or ends mid-sound. Export from the very start to the end of the last ring-out, and listen to both ends.

**Try it:** Make a release folder for one finished song. Export the master WAV in the format your chosen distributor asks for, a 320 kbps MP3 preview and an instrumental, and name them with the `Artist - Title (Version)` pattern. Run `hypnomix qc` on the master and read each line of its report. *You'll know it worked when: The folder holds one master, one instrumental and one preview with matching names, and you can say what each line of the qc report means.*

<details>
<summary>Check yourself: Which file should you deliver to a distributor as the song itself?</summary>

- a) The master as a WAV
- b) A 128 kbps MP3 of the mix
- c) The session file

Answer: The master as a WAV. A distributor wants the finished master in a lossless format. An MP3 is for previews, and the session file is for you.

</details>

<details>
<summary>Check yourself: Why keep the mix and the master as separate files?</summary>

- a) It saves disk space
- b) So you can make another master later without a mix that was already processed
- c) Distributors require two folders

Answer: So you can make another master later without a mix that was already processed. The mix is the source for every future master. If you overwrite it with the master, you can never go back.

</details>

**Read next:** [Check it and export](Learn-reaper-master) · [File types: WAV, AIFF, FLAC, MP3 and AAC](Learn-reaper-digital) · `hypnomix qc`

## Titles, credits and other metadata

**Metadata** is the information that travels with a song: the title, the artist, who wrote it and who played on it. Services, playlists, search and royalty reports all use it. A typo or an inconsistent name can send your credit and your money to the wrong place.

Gather it before you upload, in one text file: **title**, **artist**, **album** (or single), **track number**, **year**, **genre**, **songwriters**, **producers**, **performers**, **language** and the **explicit** flag (yes if the lyrics contain strong language). Spell every name the same way each time, and use the **same artist name** on every platform; a second spelling creates a second artist page.

**Credits matter for being paid.** Royalties are paid to the people named against a recording. If a co-writer or the producer is missing or misspelt, nobody can tell who to pay. Write down real names and roles now, with the agreed shares (see the copyright step).

Two codes you will meet. An **ISRC** is a code that identifies one recording. Your distributor, or a national agency, issues it; it belongs to that recording and does not change, even if you move to another distributor or re-release the song. A **UPC** (a barcode number) identifies the release as a whole, a single or an album. Do not invent codes, and do not reuse one from another song: ask your distributor for them.

- **Metadata**: the information that goes with a song: title, artist, credits, codes.
- **ISRC**: the code that identifies one recording. Issued to you by your distributor or a national agency; it stays with that recording for good.
- **UPC**: the barcode number that identifies a whole release (a single or an album).
- **Credits**: the list of who wrote, produced and performed a song, and in what role.
- **Explicit flag**: the mark that tells services the lyrics contain strong language.

| Control | Where to start | Why |
| --- | --- | --- |
| Title and artist | typed exactly as you want them shown, the same on every upload | a second spelling creates a second artist page or a split report |
| Songwriters, producers, performers | full legal names, with roles | the credits decide who is paid |
| Genre | one main genre, one optional second | used for playlists and search |
| Language | the language of the lyrics (or instrumental) | services route and label by language |
| Explicit flag | yes if there is strong language; no if there is not | labelling it wrongly can get a release held or removed |
| ISRC | one per recording, from your distributor or national agency | never invent one; it is how plays and money find your song |

> **Listen:** Read the whole metadata file out loud, slowly, as if you were reading it to someone checking it against a form. Typos jump out when you hear them.

**Common mistakes**

- Writing the artist name three ways across three platforms. Pick one spelling and copy it every time.
- Leaving a co-writer or producer off the credits to save time. Add everyone now; fixing credits after release is slow.
- Making up an ISRC or UPC. Always use codes issued to you.

**Try it:** Write a plain text file for one finished song with the title, artist, album or single, track number, year, genre, songwriters, producers, performers, language and explicit flag. Add the codes if your distributor has given you them. *You'll know it worked when: Every field is filled, every name is spelt exactly as you want it published, and a friend can read it and tell who made the song.*

<details>
<summary>Check yourself: What does an ISRC identify?</summary>

- a) One recording, for good
- b) The whole album
- c) The artist's account

Answer: One recording, for good. An ISRC belongs to one recording and does not change when you move distributor or release it again. A UPC is the code for the release.

</details>

<details>
<summary>Check yourself: Why use the same artist name on every platform?</summary>

- a) It saves typing
- b) Services reject long names
- c) Different spellings can create separate artist pages and misdirect credits and royalties

Answer: Different spellings can create separate artist pages and misdirect credits and royalties. Services match names as text. A different spelling is a different artist to them.

</details>

**Read next:** [The files you need](Learn-reaper-release) · [Copyright, splits and samples](Learn-reaper-release)

## Cover art sizes

The **cover art** is the first thing a listener sees, usually as a small square next to your song. It has to look good at that small size, and it has to meet the services' rules, or the upload is refused.

The common target is a **square image, 3000 × 3000 pixels**. Many services accept less, but at least **1400 × 1400 pixels** is the usual minimum, so make the largest square you can and shrink it if needed. Use **RGB** colour (not CMYK) and save as **JPG** or **PNG**. Specifications change, so check your distributor's current specification before you finish the art.

Rules of thumb: no blurry or stretched art (start from a big enough picture, never enlarge a small one); no web addresses, prices, social handles or the logos of other companies on the picture; keep the title and artist readable when the image is the size of a thumbnail on a phone. Do not use other people's photos or artwork unless you have the right to: that needs clearance, and it is not legal advice here, so ask a qualified person if unsure.

- **Cover art**: the square picture that represents a song or release on services and stores.
- **Pixel**: one dot of an image. 3000 × 3000 means 3000 dots across and 3000 dots down.
- **RGB**: the colour mode of screens: red, green, blue. The right mode for cover art, unlike CMYK, which is for print.

| Control | Where to start | Why |
| --- | --- | --- |
| Shape | square, 1:1 | services crop or refuse anything else |
| Size | 3000 × 3000 px (never less than 1400 × 1400 px) | the common target; many services refuse smaller |
| Colour mode | RGB | screens use RGB; CMYK can look dull or be rejected |
| File type | JPG or PNG | the two formats services accept |
| Text | large and short: title and artist only | it must be readable at a thumbnail |
| Content | no URLs, prices, or other companies' logos | services reject them |

> **Listen:** Shrink the image to about the size of a stamp on your screen. If you can still read the title and tell what the picture is, it will work on a phone.

**Common mistakes**

- Enlarging a small image to reach 3000 px: it comes out blurry. Start with a bigger original.
- Saving in CMYK or leaving a border on the edge. Export as RGB, with the art filling the whole square.
- Putting a lot of small text on it. Small text turns to noise at thumbnail size.

**Try it:** Make or open a square cover image. Export it at 3000 × 3000 px in RGB as a JPG. Then view it at about 100 px wide on your screen. *You'll know it worked when: At 100 px you can still read the title and recognise the picture, and the exported file is exactly square at the size you chose.*

<details>
<summary>Check yourself: What is the common size target for cover art?</summary>

- a) 1000 × 500 px
- b) A4 at 300 dpi
- c) 3000 × 3000 px

Answer: 3000 × 3000 px. A 3000 × 3000 px square is the common target, with 1400 × 1400 px as a frequent minimum. Always check your distributor's current specification.

</details>

<details>
<summary>Check yourself: Which of these should not be on cover art?</summary>

- a) A web address or another company's logo
- b) The artist name
- c) A photo you took yourself

Answer: A web address or another company's logo. Services commonly refuse art with web addresses, prices and other companies' logos.

</details>

**Read next:** [The files you need](Learn-reaper-release) · [What a distributor does](Learn-reaper-release)

## What a distributor does

A **distributor** is the company that puts your song into the streaming services and the online stores for you. You upload the master, the cover art and the metadata; it delivers them in the form each service wants, collects the money the services pay, and passes it to you. It takes a **fee**, a **share** of the money, or both. You keep your masters: a distributor is delivering your recording, not buying it.

Choosing one is a comparison, not a ranking. Look at: the **fees** (a yearly charge, a per-release charge, a share of royalties); the **payouts** (how often, the minimum, and how you are paid); **splits support** (can it pay your co-writers directly, if you have them?); and **speed** (how long delivery takes). Read the terms yourself: what happens to your releases if you leave, and what happens if you stop paying. Terms change, so look again before every release.

Plan the **lead time**. Allow at least a week, and ideally two or more, before your release day. That time lets the services check the files, and lets you submit the song to playlist editors (many services have a pitch form that must be filled before release). A **pre-save** link lets fans ask the service to add the song to their library on the day it comes out.

- **Distributor**: a company that delivers your song to streaming services and stores and collects the money.
- **Royalties**: the money paid when a song is played or sold.
- **Payout**: the money the distributor pays you, usually monthly or quarterly.
- **Lead time**: the time between uploading a release and its release day.
- **Pre-save**: a link that lets fans ask a service to add your song to their library the moment it is released.

| Control | Where to start | Why |
| --- | --- | --- |
| Lead time | upload at least 1 week before release day; 2 or more is better | services check files, and you need time to pitch for playlists |
| Fees | compare yearly, per-release and per-royalty-share charges | the cheapest sticker price is not always the cheapest overall |
| Payouts | note the schedule, the minimum and the method | so you know when and how you get paid |
| Splits support | check if it can pay co-writers directly | saves you doing the sums by hand |
| Terms | read what happens if you leave or stop paying | your releases could be taken down |

> **Listen:** Read the terms page out loud once, slowly, and write down every sentence that mentions fees, ownership or removal. If a sentence says the distributor owns your recording, stop and ask.

**Common mistakes**

- Uploading on the day you want it released. Services need time to check; plan at least a week.
- Choosing by headline price alone. Compare fees, share of money, payouts and what happens if you leave.
- Not reading the terms. A distributor should not take ownership of your recording; if it appears to, ask a qualified person.

**Try it:** Pick three distributors and write a four-row table: fee, share, payout schedule, splits support. Fill it from each one's own page. *You'll know it worked when: You can say which one fits your situation and why, from facts you read yourself, not from what anyone told you.*

<details>
<summary>Check yourself: What does a distributor do?</summary>

- a) Owns your songs and sells them
- b) Mixes and masters the song
- c) Delivers your song to services, collects the money and takes a fee or a share

Answer: Delivers your song to services, collects the money and takes a fee or a share. A distributor delivers and collects. You keep your masters.

</details>

<details>
<summary>Check yourself: How much lead time is a sensible minimum before release day?</summary>

- a) None
- b) At least about a week, and more if you want to pitch to playlists
- c) Six months

Answer: At least about a week, and more if you want to pitch to playlists. Services check files and you may want time to pitch. One week is a minimum; two or more is better.

</details>

**Read next:** [Titles, credits and other metadata](Learn-reaper-release) · [Copyright, splits and samples](Learn-reaper-release)

## Copyright, splits and samples

This is plain-words background, not legal advice; check with a qualified person for your situation.

In most countries **copyright** arises when you make the song: you do not have to register it. There are two things in a recorded song, and each has its own copyright. The **song** (the composition: melody and words) belongs to the writers. The **recording** (the master: this particular performance) belongs to whoever made it, often the artist or the producer who paid for it. Two people can own the two halves.

**Splits** are the agreed shares of who owns what. Agree them **in writing before release**: who wrote what, who produced, who gets what share of the song and the recording. A short email that everyone replies 'agreed' to is better than a memory. Disagreements after a song earns money are the most common and the most avoidable problem.

**Cover songs** (someone else's song, recorded by you) usually need a licence, often from the writers or their publisher (a 'mechanical licence' in some places). The rules differ by country and some distributors can arrange it, so check yours and ask a qualified person if unsure. **Samples** (a piece of someone else's recording) need clearance of **both** the recording and the song. **Royalty-free loops** and sample packs are not free of rules: read the licence for what you may do (usually it covers using them in a song, not reselling them as loops). A **collecting society** in your country collects some royalties for writers, and you register with it as a writer; ask your distributor or look up the society for your country.

- **Copyright**: the legal right of the maker of a song or a recording to decide how it is copied, shared and sold.
- **Composition**: the song itself: its melody and lyrics, apart from any one recording.
- **Split**: the agreed share of ownership or income that each person gets.
- **Cover song**: your recording of a song someone else wrote. It usually needs a licence.
- **Sample**: a piece of an existing recording used in a new song. It needs clearance.
- **Clearance**: permission, usually written, from the owners of a recording and a song to use them.
- **Collecting society**: an organisation that collects royalties for its members, in general from public performances and broadcasts.

| Control | Where to start | Why |
| --- | --- | --- |
| Splits | agreed in writing before release | avoids disputes once money arrives |
| Cover songs | get any licence you need before you release | releasing without one can get the song removed |
| Samples | clearance for both the recording and the song | each has a different owner |
| Royalty-free loops | read the licence for what you may do | 'free' rarely means 'unlimited' |
| Collecting society | register as a writer in your own country | so writer royalties can reach you |

> **Listen:** Before sending a release, read your own splits note as if you were a co-writer who was not in the room. Does it say clearly who gets what?

**Common mistakes**

- Leaving splits to 'sort out later'. Write them down before release, while everyone is still friends.
- Assuming a sample is fine because it is only a few seconds. Short does not mean cleared.
- Assuming royalty-free means free for everything. Read the licence.

**Try it:** Write a half-page splits note for one song: the people, their roles, the share of the song and the share of the recording for each, and the date. Send it to everyone who worked on it and ask for a reply. *You'll know it worked when: Every person has replied agreed, and the percentages for the song and for the recording each add up to 100.*

<details>
<summary>Check yourself: What are the two copyrights in a recorded song?</summary>

- a) Audio and video
- b) The song (composition) and the recording (master)
- c) Mix and master

Answer: The song (composition) and the recording (master). The song belongs to the writers; the recording to whoever made it. They can have different owners.

</details>

<details>
<summary>Check yourself: What does a sample need before release?</summary>

- a) Clearance of both the recording and the song
- b) Nothing if it is under ten seconds
- c) Only the artist's permission

Answer: Clearance of both the recording and the song. A sample uses someone's recording and someone's song, and each has its own owner.

</details>

<details>
<summary>Check yourself: When should splits be agreed?</summary>

- a) After the first payment
- b) Only if there is a dispute
- c) In writing, before release

Answer: In writing, before release. Agreed in writing before money arrives, splits stop most disputes.

</details>

**Read next:** [Titles, credits and other metadata](Learn-reaper-release) · [What a distributor does](Learn-reaper-release)

## Archiving the project and stems so you can open it in ten years

A song is not finished when it is released. In a few years, the plug-ins, the DAW version, even the computer may have changed, and the project may not open. An **archive** is a copy of the song kept so you can always come back to it: to remix it, make an instrumental, or fix a mistake.

First, **collect all the media into the project folder** so the project does not depend on audio files scattered around your disk. Then **bounce stems**: a WAV of every track, each starting at the same point (usually the very start of the project), at **24-bit**. Stems open in any DAW, forever. Also save the **final mix** and the **master**, and **export the MIDI** of any software instruments.

Add a text file noting the **tempo**, the **key**, the **DAW name and version**, and a list of the **plug-ins** you used. Plain WAV files and text are future-proof. Then keep **two copies on two kinds of storage** (for example an external drive and a cloud folder), and check once a year that they still open.

- **Stem**: a WAV of one track or one group (all the drums, say), bounced from the same start point as every other stem.
- **Archive**: a complete copy of a finished project, kept so you can reopen it later.
- **Collect and save**: copying every audio file a project uses into the project's own folder.
- **Bounce**: to render a track or a mix to an audio file.

| Control | Where to start | Why |
| --- | --- | --- |
| Stems | one WAV per track, 24-bit, all starting at the project start | they line up in any DAW, with no project file |
| Final files | the mix and the master, as WAV | the finished song in its original form |
| MIDI | export each software-instrument track as a MIDI file | the notes are still yours when the instrument is gone |
| Notes file | tempo, key, DAW and version, sample rate, plug-in list | tells you how to rebuild it |
| Copies | two, on two kinds of storage, in different places | one drive failing should not lose the song |
| Check | once a year: open it, play it | a backup you never opened may be broken |

**In REAPER**

1. File → **Save project as...**, with the option to copy all media into the project directory ticked, only if you are sure you want it there; the original is not changed.
2. For stems: File → **Render...**, Source **Selected tracks (stems)** with all tracks selected, Bounds **Entire project**, WAV, 24-bit.
3. Then copy the whole project folder, with the notes file, to your two storage places.

> **Listen:** Open the stems in a new, empty project, all at the same start point, and play them together. Do they sound like your master? If so the archive works.

**Common mistakes**

- Archiving the project file alone. If the audio lives elsewhere, the project opens with missing files. Collect the media first.
- Stems that start at different points. Bounce all from the same start so they line up.
- One copy, on one drive. Keep two, on two kinds of storage, and check them.

**Try it:** Pick a finished song. Collect its media, bounce its stems at 24-bit from the same start, write a notes file (tempo, key, DAW and version, plug-ins), and copy the folder to a second place. *You'll know it worked when: In a new, empty project you can import the stems, play them together, and hear the same song as the master.*

<details>
<summary>Check yourself: Why bounce stems from the same start point?</summary>

- a) It makes them louder
- b) They line up in any DAW without the project file
- c) They take less space

Answer: They line up in any DAW without the project file. Aligned stems drop into any project and play together, with no timing information needed.

</details>

<details>
<summary>Check yourself: What is the safest way to store the archive?</summary>

- a) One copy on your main drive
- b) Only in the cloud
- c) Two copies on two kinds of storage, checked once a year

Answer: Two copies on two kinds of storage, checked once a year. One failure should never lose the song. Two kinds of storage cover different risks, and checking proves they still open.

</details>

**Read next:** [Project folders, saving, backups and versions](Learn-reaper-digital) · [File types: WAV, AIFF, FLAC, MP3 and AAC](Learn-reaper-digital)

---

The same article on the site: [https://hypnomix.bradfieldenterprises.org/wiki/#learn-reaper-release](https://hypnomix.bradfieldenterprises.org/wiki/#learn-reaper-release)
