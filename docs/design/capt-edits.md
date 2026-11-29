# CAPT with edits — design notes

Status: draft for the owner. Nothing here is implemented. CAPT 1 is `docs/capt.md`; this note
uses its words (block, piece, mark, span, cut point).

Three questions:

1. How does a CAPT file hold edits: changed words, removed and added sentences?
2. What operations change a CAPT file, and how does each make the new file from the old one?
3. How does a subtitle file edited elsewhere (SRT, ADR, …) come back into CAPT, with its text
   exactly and the recogniser's times wherever they still hold?

## The idea in five sentences

- A file holds two layers. **Heard** is what the recogniser gave, frozen at the first edit and
  never changed. **Body** is the text as it is now, written exactly as CAPT 1 writes it, so every
  output keeps working without knowing about edits.
- Time is what joins the two layers. A body piece that keeps a heard piece's time *is* that
  piece. Nothing like "word 7 became word 8" is stored: it would go stale after the next edit.
- Every edit times the new text against **heard**, not against the previous edit, so edit 2, 3, …
  never drift, and typing the old text back gives the old file byte for byte.
- An import is a diff. Render the CAPT to the same format with the same settings, compare that
  with the file that came back, and apply only the differences. A file nobody changed means no
  changes, whatever the format loses. That gives the round-trip rule by construction.
- One function, the **aligner**, times new text against heard. Edits typed by hand, imports and
  merges all go through it.

## 1. The file

### An example

The recogniser's file:

```
CAPT 1
id:7f3c2e10-5a4b-4c1d-9e8f-0a1b2c3d4e5f
lang:en
speaker:1 name:Anna
speaker:2 name:Boris

00:00:01.000 --> 00:00:02.750 id:a1b2c3 speaker:1
{0}We{20} {25}tes{45}ted{60} {70}the{80} {110}new{125} {130}sub{145}ti{160}tles.{175}
{25..45} conf:0.62

00:00:03.500 --> 00:00:03.900 id:d4e5f6 speaker:2
{0}Gr{20}ate.{40}
{0..40} conf:0.41

00:00:05.000 --> 00:00:06.000 id:g7h8j9 speaker:1
{0}Um,{30} / {40}let{55}'s{60} {65}go.{100}
```

Someone makes five edits: "tested" becomes "texted", "brand" goes before "new" (it was said
quietly in the pause and the recogniser missed it), "Grate." becomes "Great!", "Um, let's go." is
removed, and Boris's "See you." is added at 7–8 s (the recogniser missed it too). The file after
these edits:

```
CAPT 2
id:7f3c2e10-5a4b-4c1d-9e8f-0a1b2c3d4e5f
lang:en
speaker:1 name:Anna
speaker:2 name:Boris

00:00:01.000 --> 00:00:02.750 id:a1b2c3 speaker:1
{0}We{20} {25}tex{45}ted{60} {70}the{80} {82}brand{108} {110}new{125} {130}sub{145}ti{160}tles.{175}
{82..108} time:est

00:00:03.500 --> 00:00:03.900 id:d4e5f6 speaker:2
{0}Gr{20}eat!{40}

00:00:07.000 --> 00:00:08.000 id:k2m4n6 speaker:2
See you.

HEARD

00:00:01.000 --> 00:00:02.750 id:a1b2c3 speaker:1
{0}We{20} {25}tes{45}ted{60} {70}the{80} {110}new{125} {130}sub{145}ti{160}tles.{175}
{25..45} conf:0.62

00:00:03.500 --> 00:00:03.900 id:d4e5f6 speaker:2
{0}Gr{20}ate.{40}
{0..40} conf:0.41

00:00:05.000 --> 00:00:06.000 id:g7h8j9 speaker:1
{0}Um,{30} / {40}let{55}'s{60} {65}go.{100}
```

What each part says:

- `tex{45}ted`: the text changed, but the times are the recogniser's: the sound is where it was.
  The `conf` span is gone, because a person has read this piece and confidence no longer applies.
- `{82}brand{108}` with `time:est`: no heard piece supports this time. The aligner put the word in
  the pause between "the" and "new".
- `Gr{20}eat!`: the piece boundary is carried across by matching letters (`Gr` = `Gr`).
- The removed block is simply not in the body. Heard still has it, so it can be restored.
- `See you.` has no marks. CAPT 1 already allows that (a hand-written line spreads over its
  block by length). The block line's times are the person's.

### The rules

- **`HEARD`**, alone on a line after the last body block and a blank line, starts the heard
  layer: blocks in CAPT 1 grammar, up to the end of the file. It is the body as it was before the
  first edit, copied byte for byte, and no operation changes it after that. The header is not
  repeated: speakers, language and `id` are the file's.
- **Version.** A file with a heard layer starts `CAPT 2`. A CAPT 1 reader would otherwise either
  fail on `HEARD` or, if lenient, show the heard blocks as speech, which is the misreading the
  version number exists to prevent. A file with no edits is still written as `CAPT 1`, byte for
  byte as today, so old readers and existing fixtures are unaffected.
- **`time:` span option** (new, per piece): `est` means estimated by the aligner, `set` means put
  there by a person. A piece without it is *measured*: its marks are a heard piece's own (through the
  block's `heard:` map if it has one; see "Block times"). The aligner never moves a measured or `set` mark to
  make room; estimates bend around them.
- **Unmarked words in a marked line** (CAPT 2 only; in CAPT 1 they are an error). A person editing
  the file in a text editor may type `{70}the{80} brand {110}new{125}`. A reader accepts it and
  times `brand` with the minimum rule: spread the unmarked words, by length, over the time between
  their marked neighbours. sonisub runs the aligner instead and writes marks with `time:est`.
  This makes the file editable by hand without breaking it, and any reader can still render it.
  It is a tolerance on input only: sonisub never writes an unmarked word into a marked line.
- **The text line keeps CAPT 1's grammar exactly.** Everything new in this note is a key
  (`time`, `heard`, `show`, `cut`), so a CAPT 1 reader given an edited body without its `HEARD`
  section reads it and only skips what it doesn't know.
- **What changed is derived, never stored.** Compare body with heard by time:
  - a body piece with heard marks and the same text → unchanged;
  - with heard marks and other text → *changed*, and "what it was" is the heard piece;
  - `time:est` → *new* words, and "what it replaced" is whatever heard pieces lie in their time;
  - `time:set` → *moved by a person*. Compared by text with the heard pieces in its time, it is
    either a moved word or a new one;
  - heard pieces under no body word → *removed*.

  A tool shows, for example:

  ```
  00:00:01.250  tested → texted       times kept
  00:00:01.820  + brand               times estimated (pause)
  00:00:03.500  Grate. → Great!       times kept
  00:00:05.000  − Um, let's go.       removed
  00:00:07.000  + See you.            added, times by hand
  ```

- **Ids.** A body block keeps the id of the block it was edited from; a split or added block
  gets a new one. Ids help people and tools, but they are not the join key.

### Alternatives and why not

| Idea | Why not |
|---|---|
| An edit log: `edit 1: replace …`, `edit 2: …` appended | Every reader must replay it to see the text, a log of 200 small edits outgrows the transcript, and the operations' meaning must stay frozen forever. The current text *is* the useful state. |
| Inline history: `{82..108} was:"{0}tes{20}ted{35}"` on the body, no heard layer | Fits in CAPT 1, but a removed sentence has nowhere to live, and after edit 2 the `was:` of edit 1 has to be merged into it. The heard layer says the same thing once. |
| Heard layer in a sidecar `clip.heard.capt` | Two files that must travel together. They get separated as soon as someone emails one. |
| Only `CAPT 1` + `time:est`, no heard layer | Edit 2 would align against edit 1's estimates, so errors pile up and removed words are lost for good. That is the drift the owner asked to avoid. |

The cost of the chosen design: an edited file is about twice the size of a plain one (2 KB → 4 KB
for the dialog fixture). It does not grow with the number of edits.

## 2. Operations

An operation is a function from a file to a file. Each one changes the body only, and each one that
touches text ends with the aligner on the blocks it touched.

| Operation | What it does |
|---|---|
| `set_text(block, text)` | The general edit: the block now reads `text`. A word, a syllable or a whole new sentence are all this. The aligner works out what was kept. |
| `add_block(start, end, speaker, text)` | A sentence nobody heard (or nobody kept). Heard pieces inside its time, if any, are used. |
| `remove_block(block)` | Gone from the body; heard keeps it. |
| `split_block(block, mark)`, `join_blocks(a, b)` | Marks are absolute times underneath, so they survive. Relative numbers are rewritten from the new block start. |
| `set_times(pieces, start, end)` | A person moved a word or a syllable: those marks become `time:set`. |
| `move_speech(block, start, end)` | The speech of the block is really at `start`–`end`: its heard times are stretched onto it (`heard:`, below). |
| `set_display(cue words, from, to)` | The subtitle should show at other times, while the speech stays where it is (`show:`, part 3). |
| `set_option(span or block, key, value)` | Speaker, `lang`, `style`, `pos`, `voice`, `sentence`: as in CAPT 1. |
| `restore(range)` | The heard text and times come back for that time range. |
| `conform(other file)` | Import (part 3): a list of the operations above, worked out from a diff. |
| `merge(base, a, b)` | Three-way merge (below). |

Properties every operation keeps. Each is a test:

- **Identity.** `set_text(b, text_of(b))` changes nothing, byte for byte.
- **No drift.** The body is a function of (heard, body text, `set` marks, `heard:` maps, options). Estimates are
  recomputed on every edit, never inherited. Typing back the heard text restores the heard
  times exactly.
- **Locality.** Measured marks outside the edited words do not move. Spans on other words stay,
  because spans are tied to marks.
- **Valid output.** After any operation the body passes the CAPT 1 reader with no problems
  (marks rise strictly, everything lies inside its block, …).

Spans on edited words: before the aligner runs they are pinned to the words they cover, and
afterwards turned back into marks. `style:italic` on "subtitles" survives "subtitles" →
"captions". `conf` and `alt` on a changed piece are dropped, because a person has decided.
Cut points (` / `) the person typed are kept. Where the new text has none, the CAPT 1 writer's rule
places them (punctuation, pauses of 0.4 s or more), the same rule that placed the originals.

### How the two layers are used

| Step | Body | Heard |
|---|---|---|
| Recognition | written (a `CAPT 1` file) | — |
| First edit | edited | created: a copy of the body before the edit |
| Render to any format | read (a reader that only renders may stop at `HEARD`) | not read |
| Any later edit | rewritten by the aligner | read: the times every edit is aligned against |
| "What changed" view | compared … | … with this |
| Restore a range | rewritten from heard | read |
| Import, merge | rendered and diffed (part 3) | read by the aligner |
| Every edit undone | equals heard again | dropped; the file is `CAPT 1` again |

The body is what the person owns: text, block times, options, set times. Heard is evidence: where
speech really is, with confidence and alternatives. Nothing writes heard after it is created.

### Block times: what changing a block's length means

A block line is where the block's speech is in the media. Unless a person sets it, it is the span
of the block's words: it starts with the first word and ends with the last, as the recogniser's
blocks do. Delete `Um,` from `Um, let's fix it.` and the block starts at `let's`.

"Make this block longer" can mean three different things, and each one is stored differently:

| The person means | Where it goes | Words |
|---|---|---|
| The subtitle should stay on screen longer, or appear earlier | `show:` on the subtitle's words (part 3) | not moved; karaoke, Premiere and ADR stay true to the audio |
| The recogniser put this sentence in the wrong place: it is really at 8.3–9.8 s | `heard:` on the block (below) | moved and stretched together |
| These words aren't said here | a text edit (remove them) | — |

An editor gives these two different handles. Dragging a subtitle's edge is `show:`, the common
case in subtitle editing. "Move speech" is a separate tool for fixing sync.

**`heard:` block option** (new): `heard:00:00:08.000,00:00:09.200` means "this block's words are
the heard words of 8.000–9.200, moved and stretched linearly onto this block line". Measured
marks are computed from heard through that map, never stored as their own facts, so the no-drift
rule still holds. The writer normalises: `heard:` covers exactly the heard times of the block's
words, and the block line is where they land.

Example: Anna's `Um, let's fix it.` was heard at 8.000–9.200. The person says it is really
8.300–9.800: 0.3 s later and 1.25 times as long.

```
00:00:08.300 --> 00:00:09.800 id:g7h8j9 speaker:1 heard:00:00:08.000,00:00:09.200
{0}Um,{38} / {50}let{69}'s{75} {81}fix{106} {113}it.{150}
```

Each mark is the heard mark × 1.25, rounded to the nearest hundredth. Then the person deletes `Um,`.
The block's words are now the heard words of 8.400–9.200, which the same map puts at 8.800–9.800:

```
00:00:08.800 --> 00:00:09.800 id:g7h8j9 speaker:1 heard:00:00:08.400,00:00:09.200
{0}Let{19}'s{25} {31}fix{56} {63}it.{100}
```

Now the other order. Delete `Um,` first, which gives `00:00:08.400 --> 00:00:09.200` and
`{0}Let{15}'s{20} {25}fix{45} {50}it.{80}`. Then move the speech to 8.800–9.800. The map is the same
(×1.25, +0.4 s), and every mark is computed from heard, not from the previous marks, so rounding
doesn't build up. The file comes out byte for byte the same.

That is the rule: **a resize and a text edit give the same file in either order**. Later edits on
the block align the new text against heard *through the map*: anchors land at mapped times, and
estimates fill in around them. Moving the speech back to 8.400–9.200 removes `heard:`, and the
block is plain measured again.

**Hand edits to the text file.** A person can change a block line or marks in a text editor.
CAPT 1 marks are relative to the block start, so changing the start moves every word in the
block. That is CAPT 1's meaning and it stays. On reading, sonisub compares each piece without
`time:` with heard:
- equal (through `heard:` if present) → measured;
- every measured piece off by the same shift and stretch → written back as a `heard:` map;
- otherwise → `time:set` on the pieces that differ.

The file the person saved therefore keeps its meaning, and the next save states it explicitly.

**Tests** this adds: resize then edit equals edit then resize, byte for byte; resizing back
removes `heard:`; a block line edited by hand comes back as `heard:` or `time:set`, as above;
`show:` never moves a mark.

## The aligner

Input: the heard pieces in a time window (the block's, widened by its neighbours' pauses), the
new text, and any `set` marks. Output: marks for every new piece.

1. **Words.** Split the new text the way CAPT splits a text line. For comparison, each word is
   normalised: NFKC, lowercase, punctuation stripped (`Hi,` = `hi` = `Hi!`).
2. **Word alignment.** Run Needleman–Wunsch over the heard words and the new words:
   - an equal word costs 0, and so does a word equal to an `alt` reading of the heard word
     (the recogniser offered it);
   - substitution costs the normalised edit distance between the letters. It is cheaper when the
     heard word had low `conf`, since those are the words people correct;
   - insertion and deletion cost a fixed price.

   Equal words become **anchors**. A one-to-many or many-to-one group (`gonna` ↔ `going to`,
   `New York` ↔ `NewYork`) is a run of substitutions between two anchors.
3. **Times, in order of trust:**
   - *Equal word* (punctuation or case may differ): every heard mark is copied. Piece boundaries
     move across a letter alignment inside the word (`Gr|ate.` → `Gr|eat!`). Measured.
   - *Substituted word, one for one, similar* (`tested` → `texted`, at least half the letters
     align): the word's start and end are the heard word's, and inner piece boundaries are carried
     where letters match, else spread by length. Measured: the sound really is there, only the
     spelling changed.
   - *Substituted word, one for one, not similar* (`wonderful.` → `ABRAKADABRA`): the word takes
     the heard word's place, the same start and end, as **one piece** (no syllable boundaries are
     invented). Marked `est`: the slot is real, but what is said inside it is unknown. Between two
     anchors, one heard word against one new word is always paired like this, never read as a
     deletion plus an insertion, so the replacement can't drift into a pause.
   - *Group* (n heard words ↔ m new words between anchors): the new words are laid over the
     **speech** of the heard group, meaning the union of its pieces' times with the pauses between
     them left out. Each word gets a share by weight. Marked `est`.
   - *Inserted word with no heard counterpart*: it fills the pause between its neighbours, less
     20 ms on each side. If the pause is shorter than the word needs (weight × 150 ms), it takes
     the whole pause with no margins, down to 10 ms per piece. Measured neighbours are never moved.
     Marked `est`.
   - *A sentence with nothing in common* (the owner's "something that doesn't even look like the
     initial"): there are no anchors. If the word counts are equal and the lengths similar, words
     map one for one with substituted-word times. Otherwise it is one group over the block's
     speech. Marked `est`.
   - *Removed heard words*: their time is left as silence in the body. The sound is still in the
     media; the subtitles just don't show it.
4. **Weight** of a word is its syllables: vowel groups in Latin, Cyrillic and Greek scripts, one
   per character in CJK, and at least 1. This is close enough for subtitle timing and needs no
   dictionary.
5. **Constraints** last: piece starts rise by at least 10 ms, everything stays inside the block,
   and `set` marks are fixed points the rest is fitted between.

Cost: O(n·m) on one block, which is microseconds. An import aligns cue by cue (part 3), so the
whole-file case does not come up.

## 3. Import (conform)

```
sonisub conform clip.capt edited.srt     # sketch, not a promise of the CLI
```

### The rule: diff against our own export

A format loses things: SRT has no confidence, LRC has no line breaks, ADR rounds to frames, and
cue times are not speech times (cues get minimum lengths and gaps). Comparing `edited.srt` with
the CAPT directly would turn every one of those losses into a fake edit.

So:

1. `X0` = render the CAPT to the same format with the same settings (layout, speaker labels,
   frame rate).
2. Parse `X0` and `X` (the file that came back) with the same reader, so line ends, BOM,
   numbering and spacing don't count.
3. Pair the cues of `X0` and `X` by time overlap and text similarity. Each `X0` cue knows which
   body words it was made from, because the layout made it from them.
4. Every difference becomes an operation on those words:

| Difference in a cue | Operation |
|---|---|
| text | `set_text` on the words the cue was made from |
| cue removed | those words removed; a block left empty is removed |
| cue added | `add_block` at the cue's times, speaker from a label if the format has one |
| two cues joined / one split, or a line break moved | a forced cut or line break (below) |
| start or end moved by more than the format's precision | a display time (below) |
| italic, position, speaker label, language, sound label | `set_option` |

5. No differences means no operations, so the CAPT comes back unchanged, byte for byte.

### Formats as the importer reads them

The importer of a format reads what our writer of that format writes, plus what common editors do
to such a file on save. That is a contract a test can check.

| Format | What comes back |
|---|---|
| SRT, SBV | text, cue times (ms), cue and line cuts; italic and `{\anN}` in SRT; `Name:` / `- ` labels when exported with them |
| WebVTT | as SRT, plus `<lang>` and cue settings |
| ASS | text, times (cs), `\N` lines, styles = speakers, `\i1`, alignment; **word times** from karaoke `\k` |
| TTML / IMSC | text, times, agents = speakers, italic and `xml:lang` spans, regions |
| YTT | text, times, pen italic, window position |
| LRC | text and line start times only |
| Transcript `.txt` | text per paragraph, speaker headings, paragraph start times, sound and voice labels |
| ADR `.adr.csv` | text per row, In/Out to the frame, character = speaker, `[whispering]` directions |
| Premiere JSON | **word times**, speakers, languages |

Sound and voice labels are written in the output's language, so the importer maps them back
through the same table (`labels`). A removed `[phone ringing]` removes that sound block.

### What CAPT needs for a round trip of a layout edit

When someone joins two SRT cues, re-rendering cuts them again by length and the edit is lost.
Two span options, used only when an import or a person asks for them. Both are keys, so the text
line and its `{}` marks stay exactly as in CAPT 1:

- **`cut:`** on a span of whole words, like `sentence:`, applies after the last covered word.
  `cut:subtitle` means a subtitle ends there; `cut:line` means a line break inside the subtitle.
  If a block has any `cut:subtitle`, the subtitle layout cuts that block only there: the person
  has decided its cues. This is not the inline ` / `, which stays a preference ("cut here first")
  that the layout may ignore when the sentence fits.
- **`show:from,to`** on the subtitle's words sets its **display times** (hundredths,
  block-relative), for when the person moved a cue's edge (to snap it to a shot change, say)
  without meaning the speech moved. Speech marks stay measured, which keeps the karaoke and
  Premiere outputs true to the audio.

A renderer that doesn't know them skips them and lays the block out as before. Formats whose
units are not subtitles (transcript paragraphs, ADR rows) are a separate question; see the open
questions.

### The editor's timing is a choice, and it is kept

Subtitle editors change times on purpose. They end a subtitle on a shot change, keep a word on
screen longer, or split a phrase so one word lands on its own:

> But it it was wonderful. → `But it was` / `Wonderful.`

None of this is noise, and none of it moves the speech. Conform keeps all of it exactly, so the
next render gives the editor's file back.

**The recogniser's block:**

```
00:00:10.000 --> 00:00:11.600 id:w1x2y3 speaker:1
{0}But{20} {25}it{35} {40}it{50} {55}was{70} {90}won{110}der{125}ful.{160}
```

Our export (`X0`) is one subtitle, `00:00:10,000 --> 00:00:11,600  But it it was wonderful.`

**The editor's SRT.** The duplicated "it" is removed, the phrase is split into two subtitles, the
first ends a little after "was", and the second stays on screen 1.9 s after the word ends:

```
1
00:00:10,000 --> 00:00:10,800
But it was

2
00:00:10,900 --> 00:00:13,500
Wonderful.
```

**Conform, in this order:**

1. **Text.** `set_text(w1x2y3, "But it was Wonderful.")`. The second `it` is removed and its time
   becomes silence. `wonderful.` ↔ `Wonderful.` is an equal word (case is ignored when matching),
   so all its marks stay measured.
2. **Cuts.** The person made two subtitles, so `cut:subtitle` goes after `was`.
3. **Render again** with the new text and cuts (`X1`), and only now compare times, `X` against
   `X1`. Comparing against `X0` would be wrong: `X0` had one subtitle, so its times don't apply
   to two.

| Subtitle | `X1` (from the words) | `X` (the editor) | Result |
|---|---|---|---|
| But it was | 10.000 – 10.700 | 10.000 – 10.800 | `show:0,80` |
| Wonderful. | 10.900 – 11.600 | 10.900 – 13.500 | `show:90,350` |

**The new body:**

```
00:00:10.000 --> 00:00:11.600 id:w1x2y3 speaker:1
{0}But{20} {25}it{35} {55}was{70} {90}Won{110}der{125}ful.{160}
{0..70} cut:subtitle show:0,80
{90..160} show:90,350
```

- The speech marks are untouched, so karaoke, Premiere and the aligner still follow the audio.
- `show:` holds display times. They may lie outside the block (`350` is past its end at `160`),
  because a subtitle can stay after the speech ends. Marks still may not.
- Rendering it to SRT gives the editor's file byte for byte. Another subtitle format (VTT, ASS,
  TTML) shows the same two subtitles at the same times.
- If the editor had kept one subtitle on two lines (`But it was` / `wonderful.`), step 2 would be
  `cut:line` and there would be nothing to compare in step 3.

**What "small" means.** A change by a person is never rounded away, even 40 ms: it might be a
shot change. Only one pattern is treated as noise: almost every subtitle moved by less than one
frame, in all directions. That is a tool snapping to frames, not a person (see the table in "When
the file's times are off").

**Text edits made only for display.** `Wonderful.` is capitalised because it now starts a
subtitle. Stored as text, the transcript and the ADR list say `But it was Wonderful.` The rule
that the CAPT holds 100% of the SRT's text wins, so this note stores it as written. A later
option is a span option that capitalises a word only where it starts a subtitle. See the open
questions.

**A word replaced by something unrelated.** Later the editor types `ABRAKADABRA` over
`Wonderful.`. There is no period, and no letters in common worth keeping.

```
00:00:10.000 --> 00:00:11.600 id:w1x2y3 speaker:1
{0}But{20} {25}it{35} {55}was{70} {90}ABRAKADABRA{160}
{0..70} cut:subtitle show:0,80
{90..160} show:90,350 cut:subtitle time:est
```

- **Where:** exactly where `wonderful.` was said (10.900–11.600). The editor typed it over that
  word, so it belongs to that sound. It is one piece: `won|der|ful.` had three, but none of them
  match the new letters. The syllable count (5 against 3) doesn't change the time: the word is
  not stretched into the pause after it.
- **On screen:** the subtitle doesn't change. `show:90,350` is tied to the mark 90, where the new
  word starts too, so the subtitle still shows 10.900–13.500. The SRT comes back byte for byte.
- **Karaoke:** the whole word lights up over 0.7 s, marked as an estimate.
- **The lost period.** Without `.` the sentence no longer ends there. By CAPT 1's rule it goes on
  into this speaker's next block, so the layout could pull the next sentence into this subtitle.
  The editor's file had the subtitle ending here, so step 3 of conform finds that and adds
  `cut:subtitle` after the word. The transcript does run the two sentences together, because
  that is what the text now says.
- **What changed:** `00:00:10.900  wonderful. → ABRAKADABRA  times estimated (in the old word's
  place)`. Heard still has `wonderful.`, so restoring it gives back the measured marks and three
  pieces.
- **`ABRA KADABRA`** (two words) would be a group over `wonderful.`'s speech, shared by syllables 2
  to 3: `{90}ABRA{118} {118}KADABRA{160}`, both `est`.

**Later edits keep these choices.** `show:` and `cut:` are spans, tied to their words like
`style:` is. Editing `was` → `is` keeps both. Deleting all of `Wonderful.` deletes its subtitle and
its `show:` with it.

### Guards

- A file that matches badly (most cues share no words with `X0`) is refused, not merged: it is
  probably another video's subtitles, or exported with other settings. The message suggests the
  settings that make `X0` match best.
- Settings: the importer takes the same flags as `render`. Where the format can carry them (a VTT
  `NOTE`, an ASS comment, TTML metadata), the export writes `capt-id` and settings into the file so
  the import needs no flags. In SRT it can't, so flags or defaults are used.

### When the file's times are off

The diff rule above assumes the file came from our export, so an untouched cue matches `X0` to
the millisecond. A file whose times are off, a little or a lot, needs a step first. **Pair cues by
text before trusting any time.**

1. **Pair by text only.** Align the sequence of `X` cues with the sequence of `X0` cues by text
   similarity, keeping their order and ignoring their times, so even a 30 s shift pairs correctly.
   Repeated short cues (`Okay.`) are placed by their neighbours. If too few cues pair, refuse:
   it's another video.
2. **Fit the time relation** over the confident pairs (identical or nearly identical text):
   `time in X = a × time in X0 + b`, then look at what is left over.

| What the fit shows | Likely cause | What conform does |
|---|---|---|
| a = 1, b = 0, nothing left over | our export, edited | the diff rule as above; a moved edge is a person's choice: `show:` |
| almost everything moved by less than one frame (40 ms at 25 fps), in all directions | the editor snapped times to frames or re-rounded them | ignore it: those differences fall under the format's precision (the frame) |
| a few cues moved, the rest exact | a person adjusted those cues | `show:` on those cues only |
| everything moved by the same `b` (say +2.000 s) | the video changed (an intro was added), or someone re-synced the subtitles | ask (below) |
| `a` is a known frame-rate ratio: 25/23.976 (+4.3%), 30/29.97 (+0.1%, 3.6 s an hour) | converted for another frame rate | ask (below) |
| a different `b` in different stretches | the video was re-cut (a scene removed or added) | report the stretches and their shifts; ask |
| loose times everywhere, 0.2–2 s each way, no pattern | subtitles timed by hand or by another tool, not our export | text-only mode (below) |

**"Ask"** is three choices, a `--timing` flag on the command line or a dialog in an editor:

- **`--timing media`**: the video changed and the speech is where the file says. Every time in
  the file moves, including `HEARD`, by the fitted map (per stretch for a re-cut), and the header's
  `media` and `duration` are updated. This is the one operation that rewrites heard, because it
  changes the timeline, not what was heard. Speech in a stretch that is gone from the video is
  removed from both layers, after a warning that lists it.
- **`--timing display`**: the speech didn't move; someone wants the subtitles shown at other times.
  The map is applied to display times only. One header option holds it (a single offset or
  stretch), not a `show:` on every subtitle.
- **`--timing ignore`**: the file's times are wrong; take its text. This is text-only mode.

**Text-only mode** is the owner's original wish for an imported SRT: "100% the text of the SRT,
the times of the CAPT".

1. Remove the fitted map (if any) so the file's times are roughly ours.
2. Join all the file's words in order and align them with all the heard words in order, the same
   aligner, but over the whole file and within a band: a word may only pair with heard words
   within ±10 s of where the file puts it. That keeps the work linear and stops "Okay." pairing
   with a different "Okay." a minute away.
3. Words that pair take heard times (measured), new words get estimates, heard words left unpaired
   are removed. The file's cue times serve only as hints for the band.
4. Blocks come from the CAPT 1 writer's rules (sentences, speakers, 2 s silences). The file's
   subtitle splits become `cut:subtitle` only if the person asks to keep them (`--keep-cues`).
   Otherwise the layout cuts again.

Text-only mode never reproduces an export byte for byte, because the file's times are thrown away.
That's why it's chosen only when the fit says the times can't be trusted, or the person says so.

A command line run without `--timing` doesn't guess on the risky rows. It stops with what the fit
found:

```
edited.srt: every cue is 2.000 s later than clip.capt.
  The video changed (2 s added at the start)?   --timing media
  The subtitles were shifted on purpose?         --timing display
  Only the text matters?                         --timing ignore
```

## Worked example: CAPT → SRT → edited SRT → CAPT

Times and cuts are what the default layout gives (`max_line` 50, no wrap, 0.5 s minimum cue).
The real implementation will be exact; the numbers here are worked out by hand.

### Step 1. The recogniser's file

```
CAPT 1
id:7f3c2e10-5a4b-4c1d-9e8f-0a1b2c3d4e5f
lang:en
speaker:1 name:Anna
speaker:2 name:Boris

00:00:01.000 --> 00:00:02.750 id:a1b2c3 speaker:1
{0}We{20} {25}tes{45}ted{60} {70}the{80} {110}new{125} {130}sub{145}ti{160}tles.{175}
{25..45} conf:0.62

00:00:03.500 --> 00:00:03.900 id:d4e5f6 speaker:2
{0}Gr{20}ate.{40}
{0..40} conf:0.41

00:00:04.500 --> 00:00:07.600 id:e5f6g7 speaker:2
{0}Th{10}eir{25} {30}is{40} {45}one{60} {65}prob{85}lem,{100} / {130}the{140} {145}tim{165}ing{175} {180}are{195} {200}off{220} {225}in{235} {240}the{250} {255}sec{275}ond{290} {295}part.{310}

00:00:08.000 --> 00:00:09.200 id:g7h8j9 speaker:1
{0}Um,{30} / {40}let{55}'s{60} {65}fix{85} {90}it.{120}

00:00:09.600 --> 00:00:10.400 id:h8j9k0 speaker:1
{0}Okay{30} {35}okay.{80}

00:00:12.000 --> 00:00:13.500 id:j9k0m1 speaker:2
{0}See{30} {40}you{60} {70}to{80}mor{100}row.{150}
```

### Step 2. `sonisub render clip.capt -t srt` (this is `X0`)

```
1
00:00:01,000 --> 00:00:02,750
We tested the new subtitles.

2
00:00:03,500 --> 00:00:04,000
Grate.

3
00:00:04,500 --> 00:00:07,600
Their is one problem, the timing are off in the second part.

4
00:00:08,000 --> 00:00:09,200
Um, let's fix it.

5
00:00:09,600 --> 00:00:10,400
Okay okay.

6
00:00:12,000 --> 00:00:13,500
See you tomorrow.
```

Cue 2 runs from 3.500 to 4.000, not to 3.900, because of the 0.5 s minimum.

### Step 3. Someone edits it in Subtitle Edit

```
1
00:00:01,000 --> 00:00:02,750
We texted the brand new subtitles.

2
00:00:03,500 --> 00:00:04,000
Great!

3
00:00:04,500 --> 00:00:05,500
There is one problem,

4
00:00:05,800 --> 00:00:07,600
the timings are off in the second part.

5
00:00:08,000 --> 00:00:09,200
Let's fix it.

6
00:00:10,600 --> 00:00:11,400
Thanks!

7
00:00:12,000 --> 00:00:13,500
See you on Monday.
```

| # | What the person did | Kind |
|---|---|---|
| 1 | `tested` → `texted`, `brand` put in | a syllable changed, a word added |
| 2 | `Grate.` → `Great!` | spelling and punctuation |
| 3 | `Their` → `There`, `timing` → `timings`, and the cue cut in two at the comma | grammar, and a change of cues |
| 4 | `Um,` removed, `let's` → `Let's` | a word removed, capital letter |
| 5 | `Okay okay.` removed | a cue removed |
| 6 | `Thanks!` at 10.6–11.4 s | a cue added |
| 7 | `tomorrow` → `on Monday` | one word becomes two |

### Step 4. Conform: pair the cues of `X0` and `X`

| `X0` cue | `X` cue(s) | Paired by | Becomes |
|---|---|---|---|
| 1 | 1 | same times | `set_text(a1b2c3, "We texted the brand new subtitles.")` |
| 2 | 2 | same times | `set_text(d4e5f6, "Great!")` |
| 3 | 3 + 4 | both lie inside 3's time | `set_text(e5f6g7, "There is one problem, the timings are off in the second part.")`, and `cut:subtitle` after `problem,` where the person split it |
| 4 | 5 | same times | `set_text(g7h8j9, "Let's fix it.")` |
| 5 | — | nothing overlaps 9.6–10.4 | `remove_block(h8j9k0)` |
| — | 6 | overlaps no `X0` cue | `add_block(10.600, 11.400, no speaker, "Thanks!")` |
| 6 | 7 | same times | `set_text(j9k0m1, "See you on Monday.")` |

Cue times 3 and 4 (5.500 and 5.800) fall exactly on the end of "problem," and the start of "the",
so they say nothing new and need no `show:`. If the person had typed, say, 5.700, cue 3's end
would get `show:`.

`Thanks!` gets no speaker because SRT has none. Exported with `-s`, the cue would read
`Anna: Thanks!` and the block would get `speaker:1`. No heard speech lies at 10.6–11.4 s, so the
line stays unmarked.

### Step 5. What the aligner does with each block

- **a1b2c3.** `We` `the` `new` `subtitles.` are equal, so they are anchors with their heard marks.
  `tested`→`texted` is substituted one for one: letters `tes|ted` ↔ `tex|ted` keep the piece
  boundary at 45, and the time is measured. `brand` is inserted: it goes into the 0.30 s pause
  between `the` (ends 80) and `new` (starts 110), minus 20 ms on each side, giving `{82}brand{108}`
  with `est`. `conf` on `tes` is dropped.
- **d4e5f6.** `Grate.` → `Great!` is substituted. `Gr` = `Gr` keeps the boundary at 20, and the
  time is measured. `conf` is dropped.
- **e5f6g7.** Both grammar fixes are one-for-one substitutions with measured times: `Th|eir` →
  `Th|ere` and `tim|ing` → `tim|ings`. The cut point ` / ` after `problem,` stays, and the
  span `{65..100} cut:subtitle` makes it a forced cut. This is still one sentence, so it stays one
  block; only its subtitles are cut.
- **g7h8j9.** `Um,` is deleted. `let's` = `Let's` (case is ignored when matching), so its marks are
  measured. The block now starts at its first word, 8.400, and the marks are rewritten from
  there. The cut point after `Um,` goes with it.
- **j9k0m1.** `See` `you` are anchors. `tomorrow.` ↔ `on Monday.` is a group: the 0.80 s of speech
  under `tomorrow.` is shared by syllables, 1 (`on`) to 2 (`Mon-day`). That gives `on` 70–97 and
  `Monday.` 97–150, both `est`.

### Step 6. The new file

```
CAPT 2
id:7f3c2e10-5a4b-4c1d-9e8f-0a1b2c3d4e5f
lang:en
speaker:1 name:Anna
speaker:2 name:Boris

00:00:01.000 --> 00:00:02.750 id:a1b2c3 speaker:1
{0}We{20} {25}tex{45}ted{60} {70}the{80} {82}brand{108} {110}new{125} {130}sub{145}ti{160}tles.{175}
{82..108} time:est

00:00:03.500 --> 00:00:03.900 id:d4e5f6 speaker:2
{0}Gr{20}eat!{40}

00:00:04.500 --> 00:00:07.600 id:e5f6g7 speaker:2
{0}Th{10}ere{25} {30}is{40} {45}one{60} {65}prob{85}lem,{100} / {130}the{140} {145}tim{165}ings{175} {180}are{195} {200}off{220} {225}in{235} {240}the{250} {255}sec{275}ond{290} {295}part.{310}
{65..100} cut:subtitle

00:00:08.400 --> 00:00:09.200 id:g7h8j9 speaker:1
{0}Let{15}'s{20} {25}fix{45} {50}it.{80}

00:00:10.600 --> 00:00:11.400 id:n3p5q7
Thanks!

00:00:12.000 --> 00:00:13.500 id:j9k0m1 speaker:2
{0}See{30} {40}you{60} {70}on{97} {97}Monday.{150}
{70..150} time:est

HEARD

(the six blocks of step 1, byte for byte)
```

Derived from it:

```
00:00:01.250  tested → texted                 times kept
00:00:01.820  + brand                         times estimated (pause)
00:00:03.500  Grate. → Great!                 times kept
00:00:04.500  Their → There                   times kept
00:00:05.500  subtitle cut after "problem,"
00:00:05.950  timing → timings                times kept
00:00:08.000  − Um,                           removed
00:00:09.600  − Okay okay.                    removed
00:00:10.600  + Thanks!                       added, times by hand, no speaker
00:00:12.700  tomorrow. → on Monday.          times estimated (in the old word's speech)
```

Of the 27 words on screen, 23 have the recogniser's own times. Only `brand`, `on` and `Monday.`
are estimated, and `Thanks!` has the person's times.

### Step 7. Render it again

`sonisub render clip.capt -t srt` gives the person's file back, with one difference: cue 5
starts at 8,400 instead of 8,000, because `Um,` is gone and the subtitle now appears when
"Let's" is said. Every other output (VTT, ASS, ADR, Premiere, …) shows the same edits.

That difference is open question 1 in practice. Conform the person's SRT again against the *new*
file and 8,000 ≠ 8,400 looks like a moved cue edge, so it would add a `show:` nobody asked for.
Conform it against the CAPT it was exported from (step 1) and there is no difference. This
example argues for keeping the exported version.

### Variant: a sentence rewritten from scratch

The same block `g7h8j9` (`Um, let's fix it.`), rewritten instead into words with nothing in
common with the original.

- **Same number of words**, `We will repair that.` The four new words map one for one onto `Um,`
  `let's` `fix` `it.`, word for word:
  `{0}We{30} {40}will{60} {65}repair{85} {90}that.{120}` with `{0..120} time:est`.
- **A different number of words**, `Let us repair this right away.` There are no anchors, so all
  six words are one group. The speech under the old words is 0–30, 40–60, 65–85 and 90–120:
  1.00 s with the pauses left out. The syllable weights are 1+1+2+1+1+2 = 8, so 0.125 s each. A
  word that would start inside a pause starts where the speech resumes:
  `{0}Let{12} {12}us{25} {25}repair{60} {65}this{78} {78}right{95} {95}away.{120}` with
  `{0..120} time:est`.

### Variant: the next round, and undo

Weeks later the person exports the new file to SRT, changes `on Monday` back to `tomorrow` and
conforms. The aligner works against **heard**, where `tomorrow.` is equal to the heard word, so
it gets `{70}to{80}mor{100}row.{150}` back exactly and the `time:est` span goes away. Nothing from
the first round's estimates survives to skew the second. If every edit were undone this way, the
body would equal heard again and the file would be written as `CAPT 1`.

## Building a subtitle editor on it

This is how an SRT-style editor (a list of subtitles, a video with the subtitle on it, a timeline)
uses the format. The person sees subtitles; the program keeps a CAPT file.

### Three layers in memory

```
keystrokes → draft (one subtitle's text box, UI only)
                │ commit
                ▼
           operation (edit_cue, split_cue, …)            pure function, microseconds
                │
                ▼
   Doc { heard (never changes), body }  ⇄  clip.capt on disk (autosave)
                │ render(body, layout)                  about 8 ms for an hour, release build
                ▼
   subtitle list (a view)  →  table rows, picture overlay, timeline
```

- **Doc** is the only truth: heard plus body. Nothing else is saved.
- **The subtitle list** is never edited directly. It is `render(body, layout)`, and each subtitle
  knows the words it was made from (block id and the marks of its first and last piece).
- **A draft** is the text of the one subtitle being typed in. It lives in the text box only.

### What happens when the person types

The person clicks subtitle 1, `We tested the new subtitles.`, and changes `tested` to `texted`
letter by letter.

1. **Every keystroke** changes only the draft. The text box and the subtitle on the picture show
   the draft at once, at the subtitle's current times. Nothing is aligned and nothing is saved.
   While this subtitle has focus, its edges are frozen, so it can't split or jump under the cursor.
2. **Commit**: when the person leaves the box, presses Enter, or stops typing for about 0.7 s.
   The editor calls `edit_cue(subtitle 1, "We texted the new subtitles.")`. This replaces only that
   subtitle's words inside its block (the rest of the block is untouched) and runs the aligner on
   that block against heard. If the file was `CAPT 1`, heard is created now.
3. **Re-render.** The new body is laid out again. The edited subtitle keeps its edges: a commit
   adds `cut:subtitle` where they were, because in an SRT editor a subtitle the person worked on
   is a unit. The person just sees the subtitle with its new text and its old times.
4. **Autosave** about 2 s after the last commit, plus on Ctrl+S and on closing. Commit any open
   draft first, write the whole file to a temporary file, then rename it over `clip.capt`. That
   takes milliseconds.

Because every alignment works against heard, intermediate commits can't do harm. Committing
`tex`, `texte`, then `texted` gives the same file as committing `texted` once. The commit timing
is about undo steps and a calm screen, not about correctness.

### Deleting characters and other edits

| The person… | Operation | What happens in CAPT |
|---|---|---|
| deletes a comma: `problem,` → `problem` | `edit_cue` | equal word (punctuation is ignored when matching): every mark stays measured. The comma-based cut point is placed again by the CAPT 1 writer's rule, unless the subtitle's edges are fixed |
| deletes letters: `subtitles` → `subtles` | `edit_cue` | the word is substituted: same start and end; piece boundaries kept where letters still match |
| deletes a whole word | `edit_cue` | the word leaves the body; its time becomes silence; the neighbours don't move |
| types a new word | `edit_cue` | `est` times in the nearest pause, or in the replaced word's speech |
| empties a subtitle / presses Delete on it | `delete_cue` | its words are removed; a block left empty is removed |
| Enter in the middle of a subtitle | `split_cue` | `cut:subtitle` after the word before the cursor |
| joins two subtitles | `join_cues` | removes the `cut:subtitle` between them. Two speakers can't share a subtitle, so the editor refuses that join |
| adds a subtitle in an empty stretch of the timeline | `add_cue` | `add_block` with an unmarked line; the person picks a speaker |
| drags a subtitle's edge | `set_cue_display` | `show:`; the words don't move |
| "Move speech" (a sync tool) | `move_speech` | `heard:` on the block |
| Find and replace across many subtitles | a batch of `edit_cue` | one commit, one undo step |

### Undo

Every commit pushes the previous body. Blocks are shared between versions, so a step costs only
the blocks it changed. Heard is never copied. Undo puts the previous body back, with no aligner
run. Redo works the same way.

### What is on screen

- **The picture.** At the playhead, find the subtitle in the list by its display times (a binary
  search). The focused subtitle shows its draft. Everything else shows the last render.
- **The list and timeline** are redrawn from the render after each commit. Rows are keyed by block
  id plus position in the block, so focus and scrolling stay put when a subtitle's text changes.
- **Marking edits.** `changes()` (body against heard) gives what to highlight: changed words, with
  "was: tested" on hover; words with estimated times underlined; removed speech as a ghost in the
  timeline that can be restored.
- **Karaoke and word highlighting** come from the marks, so they follow the audio, not the
  display times.

### Export and import from the editor

- **Export SRT** = `render(body, layout)` written out. The editor also keeps a copy of the body as
  exported, for the next import (open question 1).
- **Import SRT** = `conform`. Its operations go through the same path as typing: one commit, one
  undo step.

### What the `captions` crate (and `captions-wasm`) would offer the editor

`Doc::parse`, `Doc::write`, `Doc::cues(layout)` (each subtitle with its word range),
`edit_cue`, `split_cue`, `join_cues`, `delete_cue`, `add_cue`, `set_cue_display`,
`move_speech`, `conform`, `changes`. Each takes a `Doc` and returns a new one, with no I/O, so the
same code runs on the desktop and in the browser.

## Merging two CAPT files

Two people edit copies of the same file (same `id`, same heard layer). Run a three-way merge on the
bodies: base, A and B. Work out each side's operations against base, as in part 3. Operations on
time ranges that don't overlap combine. Overlapping ones are a conflict: reported, and resolved by
a policy the caller picks (A wins, B wins, keep both as separate blocks). Two different heard layers
(two recognitions of the same media) are not merged here; see the open questions.

## Tests

The fixtures already have every format next to `dialog.capt`, `marks.capt` and
`punctuation.capt`.

1. **Round trip.** For every fixture × every output format × the layouts in `tests/formats.rs`:
   `conform(c, render(c, F)) == c` byte for byte. This is the owner's core requirement.
2. **Round trip after edits.** Edit `c` into `c'`, render `c'` to F, then conform with `c'`: no
   change. Conforming the same file with `c` reproduces `c'` as far as F can carry the edit, and
   the test lists what F could not carry (an SRT can't remove `conf`).
3. **Re-saved files.** The SRT re-saved with CRLF, BOM, renumbering and ±1 ms rounding: no change.
   The ADR CSV re-saved by Resolve: no change.
4. **Identity and undo.** `set_text(b, text(b))` gives the same bytes. Edit then type the heard
   text back: the body equals heard exactly, and the file writes as `CAPT 1` again.
5. **No drift.** Edit 1 then edit 2 gives the same file as edit 2 alone (the result depends only
   on the final text).
6. **Locality.** After any `set_text`, every measured mark outside the edited words is unchanged.
7. **Valid output.** After every operation in these tests the body parses with no problems.
8. **Hand edits.** Unmarked words typed into a marked line parse in CAPT 2 and get times within
   their neighbours.
9. **Timing accuracy** (a benchmark, not pass/fail at first). Take a fixture's words as truth,
   corrupt some the way recognisers do (sound-alikes, merged and split words, dropped words) with
   the true times kept aside, then edit back to the truth. Report the mean start/end error and the
   share of words within 100 ms, for each class: substitution, group, insertion, rewrite.
10. **Merge.** Disjoint edits from A and B combine in either order. Overlapping edits are reported.
11. **Refusal.** Conforming `dialog.capt` with `punctuation.srt` is refused.
12. **Editorial timing.** The `But it was` / `Wonderful.` example, plus a subtitle ended 40 ms early
    on a shot change: conform, then render, gives the editor's SRT byte for byte, and no speech mark
    moved.
13. **Times off.** Render a fixture to SRT, then distort the times: +2 s everywhere, ×25/23.976,
    re-snapped to 25 fps frames, a stretch cut out of the middle, random ±1 s. For each one, the
    fit names the right row of the table, `--timing media` brings back the original CAPT shifted by
    exactly the map, and `--timing ignore` with the text unchanged gives back the original body.

## Is it good?

What it gets right:

- Every existing output keeps working on an edited file unchanged, because the body *is* CAPT 1.
- The round trip holds by construction, not by heuristics: an unchanged foreign file produces
  zero operations.
- Repeated edits cannot drift, because there is a single source of measured truth that never
  changes.
- The format stores facts (measured times, times a person set) and labels its estimates, so a
  better aligner later improves old files on their next edit.

Where it is weak:

- The file doubles in size once edited, and the heard layer is a second copy someone could edit by
  hand. The reader could warn when heard pieces break CAPT rules, but it cannot detect a plausible
  forgery. This is acceptable for a text format.
- Estimates are only as good as syllable counting. Real forced alignment against the audio
  (phonemes) would beat it, but that means an acoustic model and the media at edit time, and
  `captions` has neither. A later option: send the edited text back to Soniox with the audio as
  context and take its times for `est` words.
- `cut:` and `show:` make the body remember one layout's decisions. If someone imports an SRT and then
  renders a 20-character vertical-video layout, the forced cuts may be wrong for it. A fix: forced
  cuts apply only when the layout matches the one they came from. That is open below.
- Import needs the export settings. Without them in the file (SRT), a wrong guess shows up as many
  "layout" edits, and the guard has to catch it.

## Open questions for the owner

1. **Diff base.** An import should diff against the CAPT as it was *when exported*, not as it is
   now. Otherwise CAPT edits made after the export are reverted where the file overlaps them.
   Should the app keep the exported version (a `rev:` header and a history next to the file), or
   should we accept "import against the current file" for now?
2. **Forced cuts and layouts.** Should `cut:` apply to every subtitle layout, or only to the
   layout (and format) it was imported from?
3. **ADR rows and transcript paragraphs.** A person who regroups ADR rows is editing a different
   segmentation from subtitle cues. Store it (`row` breaks), or treat it as text-only?
4. **Capitalisation made only for display.** `wonderful` → `Wonderful` because it now starts a
   subtitle: store it as text (as now: the transcript says `Wonderful`), or as a span option that
   capitalises only in subtitles?

(Settled: a moved subtitle edge is `show:`, an editorial choice kept exactly; moving speech is
the separate `heard:` tool.)
5. **Second recognitions.** Re-transcribe the same media with a better model: replace heard,
   keeping the person's edits re-aligned? That is a merge of two heard layers and is not designed
   here.

## Not in scope

The editor UI, the CLI's final names, readers for formats we don't write, and acoustic forced
alignment. Where code would go: `captions::edit` (operations, aligner) and
`captions::read::{srt, vtt, …}`. Both are pure and work in `captions-wasm`, so a browser editor gets
the same behaviour.
