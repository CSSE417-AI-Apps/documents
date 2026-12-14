---
marp: true
paginate: true
---

<!-- _class: lead -->

# Phase 0: Command Line Podcast Search
### Discovery → Audio/VTT Download → Transcripts → Chunks → Embeddings → Vector Search

<img src="../images/phase0_logo.svg" width="560" alt="Podcasts → Vector Database → Search">

CSSE 417 · Lab 1: Search Podcast Transcripts

<!--
Running examples: Tech Won't Save Us (371 episodes) and Practical AI (383 episodes),
about 640 hours of audio together. Everything on these slides comes from a working
solution, so the numbers are real.
-->

---

## The plan: we're doing Phase 0

<img src="../images/project1_phases.svg" width="900" alt="Phase 0 → Phase 1 → Phase 2 → Phase 3, with Phase 0 highlighted">

- **Phase 0:** Vector Database to Command Line Search
- **Phase 1:** Local Web App with Generative Text
- **Phase 2:** Deployed Equivalent of Phase 1
- **Phase 3:** Pipeline enabled, production AI App

<!--
Every later phase is built on the search from Phase 0. If retrieval is bad,
a nicer UI, Gemini, or the cloud won't fix it. That's why we start here.
-->

---

## Details of Phase 0

<img src="../images/phase0_stages.svg" width="1000" alt="Discovery → Audio/VTT Download → Transcripts → Chunks → Embeddings → Vector Search">

- **Discovery:** read the podcast's RSS feed: every episode, its mp3, maybe a transcript
- **Audio/VTT Download:** the feed's transcript (VTT) if it has one, otherwise the mp3
- **Transcripts:** always the same JSON: converted from the VTT, or Whisper on the mp3
- **Chunks:** about a minute of conversation each
- **Embeddings:** each chunk becomes a vector of numbers
- **Vector Search:** your question becomes a vector too; find the nearest chunks

<!--
We always download something: a VTT when the feed publishes a transcript (Tech Won't Save Us),
otherwise the mp3. Then we always "transcribe", and the next stage can't tell which path was used.
The rest of this deck walks through these boxes from left to right.
-->

---

## The goal

```
$ python phase_0_command_line_search/s6_search.py "energy and water use of data centers"
```

| | Similarity | Podcast | Episode | Time ▶ |
|---|---|---|---|---|
| 1 | 0.694 | Tech Won't Save Us | Canada's Government is Rushing AI Adoption | [40:49](https://pscrb.fm/rss/p/www.buzzsprout.com/1004689/episodes/19345841-canada-s-government-is-rushing-ai-adoption-w-hadrian-mertins-kirkwood.mp3#t=2449) |
| 2 | 0.688 | Tech Won't Save Us | Time for a Butlerian Jihad?: A 'Dune' Chat | [1:21:39](https://pscrb.fm/rss/p/www.buzzsprout.com/1004689/episodes/19218316-time-for-a-butlerian-jihad-a-dune-chat-w-ed-ongweso-jr-brian-merchant.mp3#t=4899) |
| 3 | 0.668 | Tech Won't Save Us | Why Countries Must Fight For Digital Sovereignty | [16:38](https://pscrb.fm/rss/p/www.buzzsprout.com/1004689/episodes/19218226-why-countries-must-fight-for-digital-sovereignty-w-cecilia-rikap.mp3#t=998) |

The right episode **and the right minute**, from hundreds of hours of audio.
None of those titles mentions energy, water, or data centers.

<!--
All three are Tech Won't Save Us. #2 is a conversation about Dune that turns to
communities fighting Google data centers over water use.
Keyword search on titles or show notes would never find that minute.
The timestamps matter because the web app will jump the audio player to that moment.
LIVE DEMO: click a time. It opens the mp3 at that second: the mp3 URL plus "#t=2449"
(the W3C media fragment standard), which works for any podcast host.
The real CLI output also prints the passage text and that same link.
-->

---

## 1. Discovery

<img src="../images/phase0_stage1_discovery.svg" width="760" alt="Phase 0 stages with Discovery highlighted">

Every podcast publishes a free **RSS feed**: one XML file listing every episode and its mp3.
We list our podcasts in `podcasts.json`, then turn each feed into a clean `episodes.json`.

| Tech Won't Save Us | Practical AI | Open Circuit | BibleProject | My Strange Bible |
|---|---|---|---|---|
| 371 (339 h) | 383 (297 h) | 95 (86 h) | 550 (513 h) | 127 (108 h) |

```
data/
  podcasts.json                                  1. the podcast list (folder_name, title, feed URL)
  {folder_name}/episodes.json                    1. one dict per episode
```

<!--
podcasts.json is the one file we write by hand; s1 reads it.
Five podcasts, about 1,500 episodes and 1,340 hours of audio, from five small downloads.
We'll keep adding lines to this data layout as we go through the stages.
-->

---

## 2. Audio/VTT Download

<img src="../images/phase0_stage2_download.svg" width="760" alt="Phase 0 stages with Audio/VTT Download highlighted">

| Podcast | Download the VTT | Download the mp3 |
|---|---|---|
| Tech Won't Save Us | 370 | 1 |
| Practical AI | 77 (since 2025) | 306 (236 h, 15 GB) |
| Open Circuit, BibleProject, EMSB | 0 | all 772 |

```
data/
  {folder_name}/episodes.json                    1. one dict per episode
  {folder_name}/raw_transcripts/{filename}.vtt   2. the feed's VTT transcript, as published
  {folder_name}/audio/{filename}.mp3             2. only if there's no VTT (or .m4a: the feed's format)
```

<!--
Audio is about 60 MB per hour, so 30+ GB for our podcasts. That's why audio/ is gitignored.
podcasts.json, episodes.json and transcripts/ are committed, so teammates share transcripts
instead of rerunning Whisper. raw_transcripts/, audio/, chunks/ and chromadb/ are gitignored: big or quick to rebuild.
BibleProject and EMSB: we reused Whisper transcripts made for an earlier project,
so only the ~120 newer episodes needed audio downloads.
-->

---

## 3. Transcripts: the slow step

<img src="../images/phase0_stage3_transcripts.svg" width="760" alt="Phase 0 stages with Transcripts highlighted">

- **Feed transcript?** Convert it: about a second per episode
- **Only audio?** Run **Whisper**, OpenAI's open speech-to-text model, on your own machine
  - `faster-whisper` with `large-v3-turbo`: about **12× realtime** on an Apple silicon GPU, about **4.5×** on a CPU
  - 430 hours of audio ≈ **36 hours** of computing on the GPU. Start early; run it overnight.

```
  {folder_name}/transcripts/{filename}.json      3. {guid, title, source, segments}
```

<!--
Timed on an M4 Pro MacBook (2 minutes of audio): large-v3-turbo 12.3x realtime on the Apple GPU, 4.5x on the CPU.
A 45-minute episode takes about 4 minutes on the GPU, about 10 on the CPU.
Everything after this step takes minutes, which is why it's its own stage.
-->

---

## 4. Chunks

<img src="../images/phase0_stage4_chunks.svg" width="760" alt="Phase 0 stages with Chunks highlighted">

Cut each transcript into short pieces, so search can find **the moment**, not just the episode.

| | 500 characters | 1000 characters |
|---|---|---|
| Audio per chunk | ~25 seconds | ~55 seconds |
| Chunks (3 tech podcasts) | 86,668 | 38,762 |
| Best for | specific questions | broad topics, reading in context |

```
  {folder_name}/chunks/{size}/{filename}.json    4. {id, text, start, end, ...}
```

<!--
We'll come back to 500 vs 1000 with real search results later in the deck.
-->

---

## 5. Embeddings

<img src="../images/phase0_stage5_embeddings.svg" width="760" alt="Phase 0 stages with Embeddings highlighted">

- An embedding model turns each chunk into a **vector**: 384 numbers that capture its meaning
- Model: `all-MiniLM-L6-v2`, small and free, runs on your laptop's CPU
- **ChromaDB** stores each vector with its text and metadata (podcast, title, start time)
- About 70,000 chunks embedded in **10 minutes**

```
data/chromadb/                         5. one ChromaDB, one collection per chunk size
```

<!--
ChromaDB ships with all-MiniLM-L6-v2 built in (ONNX, so no PyTorch install).
In phase 2 we'll switch to Vertex AI embeddings in Google Cloud.
-->

---

## 6. Vector Search

<img src="../images/phase0_stage6_search.svg" width="760" alt="Phase 0 stages with Vector Search highlighted">

1. Embed the **question** with the same model
2. Find the chunk vectors pointing in the most similar direction: **cosine similarity**

| "data centers use a lot of water" vs. | cosine similarity |
|---|---|
| "cooling servers drains local rivers" | **0.46** (related meaning, no shared words) |
| "how to fine-tune a language model" | **0.00** (unrelated) |

1.0 = same direction, 0 = unrelated. Chroma reports distance: **similarity = 1 − distance**.

<!--
Cosine similarity is the cosine of the angle between two vectors. It ignores length and
only compares direction, which is what an embedding's "meaning" is.
-->

---

## Design requirement: build it in stages you can rerun

A **mindset** we'll follow all quarter, not just in Phase 0.

- Each stage is its own script: `python phase_0_command_line_search/s4_chunk.py`
- Reads the previous stage's folder, writes its own
- **Skips work that's already done**, so a crash halfway costs nothing
- `--limit 10`: try it on 10 episodes first · `--force`: redo it anyway

When something looks wrong, open the JSON in the folder between stages.

<!--
Transcription takes a day; indexing takes minutes. You don't want a bug in stage 5
to make you rerun stage 3.
Real example: Whisper ran for a day in the background while stages 4 and 5 were run
on the transcripts finished so far. Rerunning them later only processes the new episodes.
Ask Claude Code for this structure up front.
-->

---

<!-- _class: lead -->

## Now we transition from

<img src="../images/design_to_implementation.svg" width="760" alt="High Level Design (done) above a line, Implementation Details below it">

<!--
Everything so far was the map. From here on, we open each stage's script.
This is also a natural place to stop lecturing and start building.
-->

---

## The files: the podcast list

| Filename | Description | Output |
|---|---|---|
| `data/podcasts.json` | The podcasts we search: folder_name, title, RSS feed URL | No output. Written by hand, read by `s1_discover.py` |

<!--
The one input you write yourself. Set "enabled": false to skip a podcast without deleting it.
No shared config module: each phase folder stands alone.
-->

---

## The files: getting transcripts

| Filename | Description | Output |
|---|---|---|
| `s1_discover.py` | Saves each RSS feed, then collects podcast and episode details from it | `feed.xml`, `show.json`, `episodes.json` |
| `s2_download.py` | Downloads the feed's transcript, or the audio if there isn't one | `raw_transcripts/{filename}.vtt` or `audio/{filename}.mp3` |
| `s3_transcribe.py` | Converts the VTT, or the audio (Whisper), to timed text | `transcripts/{filename}.json` |

All in `data/{folder_name}/`.

<!--
All six scripts are in phase_0_command_line_search/. s3 is the slow one (Whisper).
-->

---

## The files: making it searchable

| Filename | Description | Output |
|---|---|---|
| `s4_chunk.py` | Groups transcript segments into chunks | `data/{folder_name}/chunks/{size}/{filename}.json` |
| `s5_index.py` | Embeds the chunks and stores them in ChromaDB | `data/chromadb/` (collection `chunks_{size}`) |
| `s6_search.py` | Searches ChromaDB from the command line | Results in the terminal |

<!--
Run each one from the repo root: python phase_0_command_line_search/s6_search.py
-->

---

## Part 1: Getting the data

<img src="../images/phase0_part1_data.svg" width="1000" alt="Phase 0 stages with Discovery, Audio/VTT Download, and Transcripts highlighted">

<!--
s1_discover, s2_download, s3_transcribe: from an RSS feed to timed transcripts.
-->

---

## s1_discover: two steps

`python phase_0_command_line_search/s1_discover.py`, run from the repo root

```python
def main():
    fetch_feeds()   # step 1: needs the network
    parse_feeds()   # step 2: no network; comment out fetch_feeds() to only re-parse
```

| Step | Reads | Writes (in `data/{folder_name}/`) |
|---|---|---|
| `fetch_feeds()` | `data/podcasts.json`, then each `feed_url` (`urllib`) | `feed.xml`: the server's exact bytes |
| `parse_feeds()` | each saved `feed.xml` (`xml.etree.ElementTree`) | `show.json`: the `<channel>` (the show)<br>`episodes.json`: one dict per `<item>` (episode) |

```json
{"title": "Tech Won't Save Us", "author": "Paris Marx", "link": "https://techwontsave.us/",
 "image": "https://storage.buzzsprout.com/...jpg", "description": "Silicon Valley wants to shape our future, ..."}
```

<!--
That JSON is show.json for Tech Won't Save Us, taken from the <channel> of its feed.xml.
Why save feed.xml first? git diff shows what changed in a feed, teammates parse identical input,
and you can rerun parsing without the network while you fix the parser.
Each download goes to feed.xml.part and is renamed when complete. A failed feed prints FAILED and the loop moves on.
show.json has no folder name: the folder already says it. The title appears in podcasts.json
(typed by hand, a label) and in show.json (from the feed), and that's fine.
To find a podcast's feed URL: Find My Feed (rss.com/tools/find-my-feed). Its search needs exact words: "jon stewart" works, "jon steward" finds nothing.
-->

---

## s1_discover: one episode in `episodes.json`

`parse_feeds()` keeps only what later stages need from each `<item>`:

```json
{"guid": "Buzzsprout-19345841",
 "filename": "8968926ee7e5f03c",
 "title": "Canada’s Government is Rushing AI Adoption w/ Hadrian Mertins-Kirkwood",
 "date": "2026-06-18T03:00:00-04:00",
 "description": "The Canadian government is going all in on AI, without ...",
 "audio_url": "https://pscrb.fm/rss/p/www.buzzsprout.com/.../19345841-....mp3",
 "audio_type": "audio/mpeg",  "duration_seconds": 3665,
 "vtt_url": "https://www.buzzsprout.com/1004689/19345841/transcript.vtt"}
```

<!--
filename is a 16-character hash of the guid:
hashlib.blake2b(guid.encode("utf-8"), digest_size=8).hexdigest(). Never Python's hash(), which changes every run.
It names every file for this episode in every later stage, and it comes out the same on every run with no saved state.
The cost: you can't tell which episode a file is from its name; look up filename in episodes.json.
Skip episodes with a missing or duplicate guid, with a warning.
vtt_url comes from the Podcasting 2.0 tag <podcast:transcript type="text/vtt">; it's null when there's no VTT.
audio_type matters: Story@Rose's audio is .m4a, not .mp3.
This stage is cheap, so it always rewrites show.json and episodes.json.
-->

---

## Two ways to get a transcript: overview

<img src="../images/two_ways_to_transcript.svg" width="900" alt="raw_transcripts/{filename}.vtt (convert, seconds) and audio/{filename}.mp3 (Whisper, minutes) both become transcripts/{filename}.json">

s3 turns both paths into **one** format, so every later stage sees the same JSON.

<!--
s2 always downloads something: the VTT if the feed has one, otherwise the audio.
s3 always produces a transcript: a quick conversion, or a slow Whisper run.
From s4 on, nothing knows or cares which path an episode took.
-->

---

## Two ways to get a transcript: details

**The feed publishes one.** Tech Won't Save Us links a VTT file for 373 of 374 episodes:

```
00:00:07.040 --> 00:00:13.519
<v SPEAKER_02>But it's part of this narrative of AIs are separate autonomous ...
```

We keep the times and the words, and drop the `<v SPEAKER_02>` tag.

**Or run Whisper yourself.** Good Hang and The Weekly Show have no transcripts:
`faster-whisper` with `large-v3-turbo` runs about **12× realtime** on a laptop GPU, so a 45-minute episode takes about 4 minutes.

Check your podcast's RSS feed for `<podcast:transcript type="text/vtt">` before you transcribe anything.

<!--
Buzzsprout and Transistor hosts publish transcripts; Megaphone and Simplecast feeds didn't.
We only use VTT. Feeds may also offer SRT (VTT's older cousin), JSON (layout differs by host),
HTML, or plain text (no timestamps). A team whose podcast only has SRT can add a converter.
Whisper at 12x realtime is still about a day and a half for 400 hours of audio. Start it early and let it run overnight.
On a CPU-only laptop (about 4.5x), try one episode with --limit 1 first, to see how long yours takes.
-->

---

## s2_download

`python phase_0_command_line_search/s2_download.py`, for each episode:

| If... | Then |
|---|---|
| `transcripts/{filename}.json` exists | skip it: a teammate made it |
| it has a `vtt_url` | save the VTT to `raw_transcripts/` |
| otherwise | save the audio to `audio/` (`.mp3`, `.m4a`) |

- Downloads go to a `.part` file, renamed only when complete: after a crash or Ctrl-C, just run it again
- No VTT and no `audio_url`? Count it and move on: don't crash

<!--
Files are named {filename}.vtt and {filename}.mp3 (or the extension from audio_type).
Options: a podcast's folder_name (only that podcast), --limit N (N downloads in total, newest first,
taking turns between podcasts), --force (download again).
The transcript check comes first because transcripts are committed but audio isn't:
checking only for the audio would download a teammate's whole podcast again for nothing.
Raw transcripts are kept unchanged so stage 3 can convert them again later without downloading again.
-->

---

## s3_transcribe

`python phase_0_command_line_search/s3_transcribe.py` → `transcripts/{filename}.json`

- **VTT** (about a second): parse the cues, drop `<v ...>` tags, one segment per cue
- **Audio** (minutes): Whisper (next slides)

| Add | To run |
|---|---|
| `story-at-rose` | only the podcast you own |
| `--limit 1` | one new transcript: test your speed |

Ctrl-C any time: rerun to continue.

<!--
Ctrl-C loses only the episode in progress, never leaves a half-written transcript (it's written to a .part file, then renamed).
Episodes that already have a transcript are skipped, so a rerun only does what's left.
Each Whisper episode prints its speed, e.g. "45 min of audio in 3.9 min (11.6x realtime)".
-->

---

## Whisper: which model?

Whisper is OpenAI's open speech-to-text model. It runs on **your** machine: free, but slow.

| Model | Parameters | Notes |
|---|---:|---|
| `tiny`, `base` | 39 M, 74 M | Fast, but makes many mistakes |
| `small`, `medium` | 244 M, 769 M | `.en` versions are English-only |
| `large-v3` | 1,550 M | The most accurate, and the slowest |
| **`large-v3-turbo`** | **809 M** | `large-v3` with 4 decoder layers instead of 32: much faster, nearly as accurate |

The **same models** come in several packages: `openai-whisper` (the original, PyTorch), **`faster-whisper`** (CTranslate2: faster, less memory, no PyTorch), `whisper.cpp`, `mlx-whisper` (Apple).

**We picked `faster-whisper` + `large-v3-turbo`:** close to the best accuracy, at a speed a laptop can handle.

<!--
Timed on an M4 Pro MacBook (2 minutes of audio): large-v3-turbo 12.3x realtime on the Apple GPU, 4.5x on the CPU.
small was 16.6x on the GPU, only a little faster and less accurate, so turbo is worth it.
Our team's 211 episodes without VTT are roughly 240+ hours of audio:
about 20 hours at 12x, about 53 hours at 4.5x. On a CPU-only laptop, test with --limit 1 first,
and consider fewer episodes.
-->

---

## Whisper: load the model

```python
compute_type = "int8" if device == "cpu" else "float16"
model = WhisperModel("large-v3-turbo", device=device, compute_type=compute_type)
```

| Laptop | `device` | `compute_type` |
|---|---|---|
| Apple silicon Mac | `"mps"` (the Apple GPU) | `"float16"` |
| Windows, Intel Mac | `"cpu"` | `"int8"` |

- GPUs are fast with **16-bit floats**. On a CPU, float16 is converted to slow float32, so we use **8-bit integers**: much faster, nearly the same text.

<!--
The first load downloads the model (1.6 GB). @functools.cache loads it once per run, not once per episode.
The Apple GPU backend (mps) is experimental in ctranslate2, which is why it prints a warning.
check_whisper.py falls back to the CPU if mps fails.
-->

---

## Whisper: the call

```python
segments, info = model.transcribe(audio_path,
                                  language="en",
                                  beam_size=5,
                                  vad_filter=True,
                                  condition_on_previous_text=False)
result = [{"start": round(s.start), "end": round(s.end), "text": s.text.strip()}
          for s in segments if s.text.strip()]
```

- `transcribe()` returns a **generator**: nothing happens until the list comprehension loops over it, so that's where the minutes go
- Times are rounded to **whole seconds** (the player jumps to a whole second anyway), the text is **stripped**, and **empty segments are dropped**
- The transcript's `source` is `"Whisper"` (or `"VTT"`), so you can tell later which transcripts came from Whisper

The four options are on the next slide.

<!--
info has the audio's duration (info.duration), which s3 uses to print the realtime speed.
-->

---

## Whisper: the four options

| Option | Default → ours | Why |
|---|---|---|
| `language` | guess → `"en"` | A wrong guess ruins the **whole episode** |
| `beam_size` | `5` → `5` | Already the default: written so you see it |
| `vad_filter` | `False` → `True` | Skip silence and music: **fewer made-up lines** |
| `condition_on_previous_text` | `True` → `False` | One mistake can't **repeat** for minutes |

The last two fight the same problem: Whisper sometimes **makes things up**.

<!--
language: the default (None) guesses from the first 30 seconds. Every show is English, and a guess
made during a music intro can pick the wrong language for the whole episode.
beam_size: 1 is greedy decoding: faster, a little less accurate (two slides on).
vad_filter also makes it faster: Whisper skips the parts with no speech.
Defaults are from faster-whisper 1.2.1's WhisperModel.transcribe(). Check them yourself:
help(WhisperModel.transcribe), or ask Claude to read the installed source.
Skipping language detection also saves a little time on every episode.
In the original openai-whisper Python API the default is greedy decoding; its command line uses beam size 5.
-->

---

## How Whisper makes things up

Whisper is a language model for speech: it always writes the **most likely text**, even when nobody is talking.

**Silence and music → invented lines.** Whisper learned from huge amounts of captioned web audio, so in a quiet stretch it may "hear" a line like *"Thanks for watching!"*
→ `vad_filter=True`: a small separate model (Silero **VAD**, voice activity detection) finds the speech first, and Whisper only hears those parts.

**One mistake feeds the next → a loop.** Whisper works in 30-second windows. With `condition_on_previous_text=True`, each window is given the previous window's text as a hint. A bad line can be copied into the next window, then the next...
→ `False`: each window starts fresh. The cost: names may be spelled less consistently from window to window.

<!--
After VAD, faster-whisper maps the times back onto the original audio, so the timestamps still match the mp3.
VAD is why onnxruntime is installed: Silero VAD runs on ONNX Runtime.
faster-whisper also has its own safety nets: if a window's text compresses too well (compression_ratio_threshold=2.4,
a sign of repetition) or the model is unsure (log_prob_threshold=-1), it tries that window again at a higher temperature.
-->

---

## Beam search: 5 guesses at once

Whisper writes the text one **token** (a word or a piece of one) at a time.

- **Greedy** (`beam_size=1`): take the single most likely next token, every time. Fast, but an early wrong turn can't be undone.
- **Beam search** (`beam_size=5`): keep the **5 best partial texts**, extend each one, keep the best 5 again... At the end, pick the best **whole** text.

```
The audio says: "it's hard to recognize speech"

greedy:  "it's hard to wreck"  → "...wreck a nice"     → "...wreck a nice beach"    stuck with "wreck"
beam 5:  "...recognize" and "...wreck" both stay alive → "it's hard to recognize speech" scores best overall
```

Wider beams are slower and only a little more accurate. 5 is the usual choice.

<!--
The example is the classic speech-recognition joke ("wreck a nice beach"), made up to show the idea, not real Whisper output.
An experiment a team could try: time one episode with beam_size=1 and with 5, and compare the transcripts.
-->

---

## What a transcript looks like

Both paths produce the same shape: **timed segments** of what was said.

```json
{
  "guid": "Buzzsprout-12640803",
  "title": "ChatGPT Is Not Intelligent w/ Emily M. Bender",
  "source": "VTT",
  "segments": [
    {"start": 5, "end": 7, "text": "Like that doesn't mean anything."},
    {"start": 7, "end": 14, "text": "But it's part of this narrative of AIs are ..."},
    {"start": 14, "end": 16, "text": "And so we have to nurture them and raise them right."}
  ]
}
```

- `title` is only there so a person opening the file can tell which episode it is
- **No speakers.** Tech Won't Save Us only says `SPEAKER_02`, and Whisper gives none, so every transcript has the same shape
- About **470 segments** per VTT episode (about 120 characters each). Whisper makes shorter ones: about 960 (75 characters).

Keep the timestamps. Every later stage depends on them.

<!--
The file is tech-wont-save-us/transcripts/1ea9774160a0e83b.json. A Whisper transcript looks the same,
with "source": "Whisper". Both round times to whole seconds: the VTT said 5.12 --> 6.799.
If your podcast's VTT names its speakers, keeping them is a team decision: then the Whisper transcripts won't have them.
If your podcast publishes transcripts without timestamps, you can still search,
but you can't jump the player to the right moment. That's a real tradeoff for your team.
-->

---

## Part 2: Vectorizing the data

<img src="../images/phase0_part2_vectors.svg" width="1000" alt="Phase 0 stages with Chunks, Embeddings, and Vector Search highlighted">

<!--
s4_chunk, s5_index, s6_search: from transcripts to a searchable vector database.
-->

---

## Why not embed a whole episode?

An embedding turns a piece of text into **one vector**.

- One vector for a 60-minute episode averages **every topic in it** together
- Search could find the episode, but not the moment
- And models have a limit: `all-MiniLM-L6-v2` reads only **256 tokens** (about 1,000 characters), and ignores the rest

So we split each transcript into **chunks** and embed each one.

<!--
Two reasons to chunk: the model's input limit, and focus.
Students usually only think of the first one. The second one matters more (see the 500 vs 1000 slides).
-->

---

## Chunking: group whole segments

Add segments until the next one would push the chunk past the size limit:

```
segments:  [s0][s1][s2][s3][s4][s5][s6][s7][s8][s9] ...
chunk 0:   [s0 ................ s5]
chunk 1:                    [s4 ............... s9]
                             ↑ overlap
```

- A chunk never cuts a segment in half
- So `start` = first segment's start, `end` = last segment's end, **exactly**

<!--
The older approach: split text by characters with a library splitter, then try to find
which segments each chunk came from by substring matching. That guesses wrong on short
repeated lines like "Yeah." and cuts segments at boundaries. Grouping whole segments avoids
the guessing entirely, and it's about 20 lines of Python.
-->

---

## Why overlap?

A thought often crosses a chunk boundary.

Overlap repeats the last few segments at the start of the next chunk, so the thought appears **whole** in at least one chunk.

- 1000-character chunks: 150 characters of overlap (15%)
- 500-character chunks: 100 characters (20%), about 1 segment

(These shows' segments average about 100 characters.)

Shorter chunks get cut mid-thought more often, so they get a bit more overlap.

---

## The header: the title and description, "read out" at 0:00

Search finds what was **said**. But people also search for a **title** ("Psalm 3", "Ed Zitron"),
and a description summarizes the whole episode in a few sentences.

So **s4** starts every episode with **header lines**, from `episodes.json`, before it chunks:

- `Podcast episode title: ...` then `Podcast episode description: ...` (long descriptions: more lines of ≤300 characters)
- `start = end = 0`: as if someone read them out very quickly
- The **labels** tell the embedding model what each part is

The transcript files don't change: they hold only what was said.
Every later stage just treats the header as transcript: chunked, embedded, searched, shown, sent to Gemini.

<!--
Why s4 and not s3: if a description is edited in the feed, no committed transcript changes.
Rerun s1 (new episodes.json), then s4 and s5 with --force.
Measured with MiniLM, 1000-character chunks, all ~1,500 episodes (2026-11-25):
  "Psalm 3 A Deposed King": not in the top 5 without a header -> #3 with it
  "Psalm 3: A Deposed King's Desperate Plea" (full title) -> #1;  "Psalm 5: David Pleads His Case" -> #1 (0.737)
  "Episode titled Psalm 5" -> #5, behind the Psalm 1-2, 3 and 4 headers: a small model barely tells
  "Psalm 3" from "Psalm 5". Numbers and exact names are what keyword (hybrid) search is good at.
  "Ed Zitron" -> three headers that name him, top 3.
The pages show header lines without a timestamp.
-->

---

## s4_chunk

`python phase_0_command_line_search/s4_chunk.py --size 1000` → `chunks/1000/{filename}.json`

```python
def chunk_segments(segments, size, overlap):
    """Return (first, last) segment index pairs."""
    # add whole segments until the next one would pass `size` characters,
    # then back up about `overlap` characters of whole segments and repeat
```

- About 30 lines of plain Python, no libraries
- Runs in **seconds** for every podcast
- The **header** is chunked on its own, so chunk `000` starts with the title and never mixes it with the talk
- `--size 500` for the small chunks; overlap defaults to 100 for 500 and 150 for 1000

<!--
chunk_transcript() turns each (first, last) pair into a chunk dict: text joined from the
segments, start from the first segment, end from the last.
Because it's so fast, try several sizes and compare them with real searches.
-->

---

## One chunk

```json
{
  "id": "tech-wont-save-us/1ea9774160a0e83b/037",
  "podcast": "tech-wont-save-us",
  "filename": "1ea9774160a0e83b",
  "text": "And so then when we're looking at these kind of chatbots and ...",
  "start": 1704.72,
  "end": 1745.36,
  "segment_first": 294,
  "segment_last": 297
}
```

- `id` is stable: rebuilding gives the same IDs
- `segment_first`/`last` let you widen the context later

<!--
Stable IDs matter: the indexer checks "is this ID already in the database?" to skip finished episodes.
The podcast name is in the ID because a guid is only promised to be unique within one feed, so two shows could share a filename.
-->

---

## s5_index

`python phase_0_command_line_search/s5_index.py --size 1000` → collection `chunks_1000` in `data/chromadb/`

For each episode's chunks file:

1. **Skip** it if its first chunk ID is already in the collection
2. Look up the episode in `episodes.json` (title, date, `audio_url`)
3. `collection.add(...)`: Chroma embeds the text and stores the vector, text, and metadata

About **10 minutes** for 70,000 chunks on a laptop CPU. `--force` deletes the collection and rebuilds it.

<!--
The first run downloads the embedding model (~80 MB) to ~/.cache/chroma.
Each chunk size gets its own collection, so chunks_500 and chunks_1000 sit side by side in data/chromadb/.
-->

---

## Embeddings in one slide

An embedding model maps text to a point in space (384 numbers for MiniLM).
Texts that **mean** similar things land close together:

| | data centers use a lot of water |
|---|---|
| cooling servers drains local rivers | **0.46** |
| how to fine-tune a language model | **0.00** |

**Cosine similarity** measures closeness: 1.0 = same direction, 0 = unrelated.
Search = embed the question, then find the nearest chunk vectors.

<!--
The first pair shares no important words, but the meaning overlaps, so it scores well.
For phase 1 we use ChromaDB's built-in model (all-MiniLM-L6-v2). It runs on ONNX,
so you don't need to install PyTorch. In phase 2 we switch to Vertex AI embeddings,
which removes the model from your server entirely.
-->

---

## ChromaDB: adding chunks

```python
import chromadb

client = chromadb.PersistentClient(path="data/chromadb")
collection = client.get_or_create_collection(
    "chunks_1000", configuration={"hnsw": {"space": "cosine"}})

collection.add(
    ids=[c["id"] for c in chunks],
    documents=[c["text"] for c in chunks],      # Chroma embeds these
    metadatas=[{"podcast": c["podcast"], "filename": c["filename"],
                "start": c["start"], "end": c["end"],
                "title": ep["title"], "audio_url": ep["audio_url"]}
               for c in chunks],
)
```

<!--
No LangChain. The plain client is short enough to read in one screen.
"documents" is what gets embedded. "metadatas" comes back with search results.
One collection holds every podcast; the podcast field tells them apart.
-->

---

## Copy episode data onto every chunk

Each chunk's metadata includes the episode's `title`, `podcast`, `date`, `audio_url`.

- That's repeated about 60 times per episode
- But a search result can be **shown immediately**, without looking anything else up
- Metadata also lets you **filter**: `where={"podcast": "practical-ai"}`

Chroma metadata values must be simple: strings, numbers, booleans. No lists or dicts.

---

## s6_search.py

`python phase_0_command_line_search/s6_search.py "energy and water use of data centers"`

| Option | Meaning |
|---|---|
| `-k 5` | how many results |
| `--podcast practical-ai` | search one podcast |
| `--filename ...` | search inside one episode |
| `--size 500` | which chunk-size collection |
| `--no-distinct` | allow several chunks from the same episode |
| (no query) | interactive: keep asking questions |

The `search()` function returns plain dicts (text, similarity, title, start, `play_url`, ...), easy to print now and to send as JSON in Phase 1.

<!--
play_url is the mp3 URL plus #t=SECONDS, so a result can be played at the right moment.
-->

---

## ChromaDB: searching

```python
res = collection.query(query_texts=["energy and water use of data centers"],
                       n_results=5)

for doc, meta, dist in zip(res["documents"][0],
                           res["metadatas"][0], res["distances"][0]):
    print(round(1 - dist, 3), meta["title"], meta["start"])
```

Chroma returns **distance** (smaller = closer).
For cosine: **similarity = 1 − distance**. Show users similarity.

<!--
The results come back as lists of lists, one list per query, which is why there's a [0] everywhere.
Students mix up distance and similarity constantly. Pick one and label it.
-->

---

## Problem: one episode fills the results

> why do chatbots make things up

```
--no-distinct                                  default (distinct)
[1] 0.731 ChatGPT Is Not Intelligent           [1] 0.731 ChatGPT Is Not Intelligent
[2] 0.704 Chatbots Are Repeating Social...     [2] 0.704 Chatbots Are Repeating Social...
[3] 0.697 Chatbots Are Repeating Social...     [3] 0.634 The AI community building...
[4] 0.688 Chatbots Are Repeating Social...     [4] 0.633 Digital humans & detecting...
[5] 0.680 Chatbots Are Repeating Social...     [5] 0.629 How is AI shaping democracy?
```

Chroma can't group by episode, so **ask for 10× more results and keep the best chunk per episode**.

<!--
A small post-processing step that makes results much more useful.
For a boolean command-line flag, use argparse.BooleanOptionalAction:
it creates both --distinct and --no-distinct. Avoid type=bool: bool("false") is True.
-->

---

## When search misses

> how much water does AI use

```
[1] 0.513  Stanford's AI Index Report 2024
[2] 0.478  Building Durable AI Agents
[3] 0.463  Build a workspace of AI agents
```

In two AI podcasts, **"AI" is in almost every chunk**, so it doesn't help pick one.
Asking *"how much water do data centers use"* finds the data center episodes again.

Small embedding models lean hard on a few words. Try several phrasings, and write down the misses.

<!--
The embedding of "how much water does AI use" is almost as close to the single word "AI" (0.46)
as to "data centers use a lot of water" (0.52), so thousands of AI chunks compete with the right ones.
Ways to fix this later: a bigger embedding model (Vertex AI in phase 2), hybrid keyword + vector search,
or letting Gemini rewrite the question before searching.
Your list of misses becomes your evaluation set in Lab 3.
-->

---

## Chunk size: 500 vs 1000 characters

Same transcripts, two collections. A **specific** question:

> what is quantization

| 500 characters | 1000 characters |
|---|---|
| 0.728 Federated learning in production (20:05) | 0.661 Large models on CPUs (18:08) |
| 0.672 Large models on CPUs (18:33) | 0.538 Rise of the AI PC & local LLMs (27:38) |
| 0.651 Rise of the AI PC & local LLMs (28:40) | 0.420 Stellar inference speed via AutoNAS (13:47) |

The small chunk that **defines** the word wins. At 1000 characters, that definition is diluted by everything around it.

<!--
The 500-character winner is a 28-second chunk from an episode about federated learning
that happens to define the word: "Quantization being methods to limit the precision or the size
of the total parameter set..." In a 1000-character chunk, that one sentence is averaged
together with a minute of other conversation, and it doesn't make the top 3.
-->

---

## Chunk size: a broad question

> energy and water use of data centers

| 500 characters | 1000 characters |
|---|---|
| 0.758 Too Much Computer: Hyperscale (40:57) | 0.694 Canada's Government is Rushing AI… (40:49) |
| 0.755 Brazil's Battle to Rein In Big Tech (48:55) | 0.688 Time for a Butlerian Jihad? (1:21:39) |
| 0.703 Brazil's Data Center Boom… (44:54) | 0.668 Why Countries Must Fight… (16:38) |

Different episodes, but **all six are on topic**. For a broad topic, either size works.

**Don't compare scores across collections.** Compare whether the results are right.

---

## The tradeoffs

| | 500 characters (~25 s) | 1000 characters (~55 s) |
|---|---|---|
| Specific questions | sharper | blurred |
| Reads well on its own | often starts mid-thought | a full exchange |
| Jumps the player to | close to the moment | up to a minute early |
| Chunks (3 tech podcasts) | 86,668 | 38,762 |

A common pattern: **search with small chunks, show a bigger window** around the hit.

<!--
The segment_first / segment_last fields make the "bigger window" easy: grab a few
segments on either side of the hit. That's also what you'll send to Gemini in the RAG step.
-->

---

## What to commit, what to gitignore, and why

| | Folder / file | Why |
|---|---|---|
| **Commit** | `podcasts.json`, `episodes.json` | Small files, and the whole team needs them |
| **Commit** | `transcripts/` | Whisper takes hours; teammates share transcripts instead of rerunning it |
| **Ignore** | `audio/` | ~60 MB per hour of audio, 30+ GB in total: too big for GitHub |
| **Ignore** | `raw_transcripts/` | Already converted into `transcripts/` |
| **Ignore** | `chunks/`, `chromadb/` | Quick to rebuild from `transcripts/` |

**Rule of thumb:** commit what's small or expensive to recreate. Ignore what's big or cheap to rebuild.

---

## Your team's assignment

1. Pick **3 or more podcasts**
2. Get **text with timestamps** for **200+ episodes** (some via feed transcripts, some via Whisper)
3. Write the chunker; open the output and read a few chunks. Pick **2 (or more)** chunk sizes.
4. Load them into ChromaDB
5. Build a **command-line search**

Then: try your chunk sizes on **5 questions you write yourselves**. Which wins, and why?

<!--
Step 5 is deliberate: a CLI search lets you judge retrieval quality without UI bugs in the way.
The 5 questions are the first taste of evaluation; Lab 3 does it properly.
-->

---

## The plan: we're doing Phase 1 next

<img src="../images/project1_phases_phase1.svg" width="900" alt="Phase 0 → Phase 1 → Phase 2 → Phase 3, with Phase 1 highlighted">

Next: put this behind a Flask API with a podcast player.
