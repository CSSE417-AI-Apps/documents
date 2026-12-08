---
marp: true
paginate: true
---

<!-- _class: lead -->

# Data: Laptop vs Cloud
### The same podcast data, as files on your Mac and as documents in Firestore

<img src="../images/data_laptop_vs_cloud_map.svg" width="640" alt="data/ files on the left, Firestore documents on the right, one row per kind of data">

CSSE 417 · Lab 1: Search Podcast Transcripts

<!--
A deep dive that goes with the Phase 2 deck ("Where the data lives: files become documents").
Every example is real: one chunk of one BibleProject episode, read from both places on 2026-12-08.
-->

---

## Why look at this again?

In Phases 0–1, **your files are the truth**. Each stage reads files and writes files, and you can open any of them in VS Code.

In the cloud app, **Firestore is the truth**. The daily pipeline adds episodes there that never touch your laptop, so the two copies drift apart over time, and that's fine:

| | Laptop `data/` | Firestore |
|---|---|---|
| Episodes | 1,535 | 1,540 |
| Chunks (1000 chars) | 92,201 | 92,938 |

The question for every kind of data: **where does it live, what shape is it, and why did the shape change?**

---

## The map

<img src="../images/data_laptop_vs_cloud_map.svg" width="760" alt="Eight rows: show, episode, transcript, chunk, embedding, summaries, prompts, pipeline state">

- **Solid arrows:** `backfill.py` (or `set_prompts.py`) copies it once
- **Dashed:** same job, but **not copied**. Embeddings are made again by a different model, each app keeps its own summaries, and pipeline state only exists in the cloud.

---

## All eight at a glance

| Data | Laptop | Cloud | What changed |
|---|---|---|---|
| Show | `data/{p}/show.json` | `podcasts/{p}` | + `feed_url`, `enabled`, `order`, `episodes` |
| Episode | one list per show | one doc per episode | + `indexed`, `status`, `chunk_count` |
| Transcript | `{slug, source, text, segments}` | `{segments}` | dropped the duplicates |
| Chunk | a list in one file per episode | one doc per chunk | + `index`, + `lines` |
| Embedding | ChromaDB, MiniLM, 384 | on the chunk, Vertex, 768 | new model, new home |
| Summaries | `data/cache/summaries/` | `summaries/{hash}` | same key idea |
| Prompts | `.txt` files | `prompts/system`, `prompts/user` | edit with no deploy |
| Pipeline state | "does the file exist?" | `status` + `pipeline_runs` | new |

---

## Show: from a file to a settings panel

```
data/bibleproject/show.json          podcasts/bibleproject
  podcast, title, image,               podcast, title, image,
  link, author, description            link, author, description
                                       feed_url:  "https://feeds.simplecast.com/3NVmUWZO"
                                       enabled:   true
                                       order:     3
                                       episodes:  551          (searchable count)
                                       feed_transcripts: false
```

- On the laptop, **`config.PODCASTS`** in Python decides which shows exist
- In the cloud, **the show document** decides. To add a podcast, add a document with `feed_url` and `enabled` in the console; no deploy needed.
- `feed_transcripts: false` tells the pipeline not to wait for transcripts: BibleProject goes straight to Whisper

---

## Episode: one big list → one document each

```
data/bibleproject/episodes.json      podcasts/bibleproject/episodes/jesus-as-the-psalm-2-royal-son-of-god
[ { podcast, slug, title,            podcast, slug, title, description,
    description, published,          published, duration_s, audio_url, image, link, guid,
    duration_s, audio_url, image,    indexed: true          ← the Episode List query uses this
    link, guid,                      status: "indexed"      ← the pipeline uses this
    transcripts: [] },               chunk_count: 73        ← backfill --force deletes leftovers
  ... 554 more ]                     embed_model: "gemini-embedding-001"
```

- A file is **rewritten whole**; a document is **updated alone**. The pipeline changes one episode at a time, so one document each.
- `transcripts: [...]` (the feed's links) is dropped: the transcript is already stored
- `embed_model` records which model made the vectors. If we ever switch models, we can tell which episodes are stale.

---

## Transcript: keep only what's read

```
data/{p}/transcripts/{slug}.json   215 KB        podcasts/{p}/transcripts/{slug}
{ slug:     "jesus-as-…",                        { segments: [ 1,140 lines ] }
  source:   "faster-whisper large-v3-turbo",
  text:     "<the whole transcript again>",
  segments: [ {start, end, speaker, text}, … ] }
```

- The **document ID** already says the slug; `text` was a second copy of every word
- Firestore's limit is **1 MiB per document**. Dropping `text` roughly halves every transcript.
- In both places it starts with the **header lines** (`speaker: "Episode info"`, `start = end = 0`): title and description, searchable like speech
- Transcripts get **their own subcollection** so listing episodes never drags in 200 KB of text

---

## Chunk 015: one chunk, three shapes

<img src="../images/data_chunk_three_shapes.svg" width="1000" alt="ChromaDB record, chunk JSON file, Firestore document for the same chunk">

Same text, same times (748.31–823.67 s). Orange = what's different.

<!--
The episode: BibleProject, "Jesus as the Psalm 2 Royal Son of God" (2026-03-16), 73 chunks.
Chunk 015 starts "Being the son of God. Birthed by God on that day, that enthronement day."
-->

---

## In the console

<img src="../images/data_firestore_chunk_015.png" width="1000" alt="Firestore console: chunks > bibleproject__jesus-as-the-psalm-2-royal-son-of-god__015, showing embedding, end, index and lines">

`chunks` → `bibleproject__jesus-as-the-psalm-2-royal-son-of-god__015`: the `embedding` (768 numbers), `end`, `index`, and `lines` (16 transcript lines, each `{start, end, text}`)

<!--
TODO screenshot: Firebase console > Firestore Database > Data > chunks >
bibleproject__jesus-as-the-psalm-2-royal-son-of-god__015, with embedding, end, index and lines expanded.
Save as Slides/images/data_firestore_chunk_015.png.
-->

---

## IDs: `/` became `__`

| | Chunk 015's ID |
|---|---|
| Chunk file and ChromaDB | `bibleproject/jesus-as-the-psalm-2-royal-son-of-god/015` |
| Firestore | `chunks/bibleproject__jesus-as-the-psalm-2-royal-son-of-god__015` |

- In Firestore, `/` **is** the path: `a/b/c/d` means collection `a`, document `b`, subcollection `c`, document `d`
- So the chunk ID uses `__`, and the chunk also stores `index: 15` as a number, because you can't sort or filter on part of an ID
- **The ID is predictable:** given podcast, slug and index, `store.chunk_id()` builds it, so the app reads a chunk directly with no query

---

## Why every chunk carries its own `lines`

Each search card shows **the one best line** in the chunk, with its exact time.

| | Where the lines come from | Cost |
|---|---|---|
| Laptop | read `transcripts/{slug}.json`, slice `segment_first..segment_last` | a file read: free |
| Cloud, the obvious way | read the 200 KB transcript **document** for each of 8 hits | 8 more reads, 1.6 MB moved |
| **Cloud, what we did** | the 16 lines are **copied onto the chunk** | 0 extra reads |

- **Trade storage for reads.** Every line is now stored about 1.15 times (chunks overlap ~15%), plus once in the transcript.
- That's fine because lines **never change** after transcription. Copy data that's read often and never edited.
- `segment_first` / `segment_last` are still kept: the episode page uses them to highlight the full transcript

---

## Copy vs join: the episode fields

| | ChromaDB (laptop) | Firestore (cloud) |
|---|---|---|
| `title`, `published`, `audio_url` | **copied onto all 73 chunks** | on the **episode** only |
| How a search hit gets its title | already in the metadata | `store.episodes()`: one `get_all()` for all 8 hits |
| Fix a typo in a title | rewrite 73 records | update 1 document |

Two rules that sound opposite but agree:

- **Lines are copied** because they never change and are needed on every hit
- **Episode fields are joined** because they can change (the feed edits a title) and one batched read is cheap

---

## Embeddings: MiniLM vs Vertex

| | MiniLM (`all-MiniLM-L6-v2`) | Vertex `gemini-embedding-001` |
|---|---|---|
| Runs | in your process (ONNX), free | an API call, $0.15 per 1M tokens |
| Numbers per vector | **384** | 3,072, cut to **768** |
| Questions vs chunks | the same | `RETRIEVAL_QUERY` vs `RETRIEVAL_DOCUMENT` |
| Unit length? | yes | only after we **normalize** (shortened vectors aren't) |
| Chunk 015 starts | `[-0.0455, 0.0860, 0.0659, …]` | `[0.0317, 0.0004, 0.0394, …]` |

- **768, not 3,072:** Firestore allows at most **2,048**, and Google says shorter loses little quality
- **Vectors from two models can't be compared.** Same text, unrelated numbers, different lengths. That's why the embeddings were made again instead of copied, and why `embeddings.py` is one file shared by the app and the pipeline.

---

## Vector search: ChromaDB vs Firestore

<img src="../images/data_vector_search_compare.svg" width="1000" alt="Laptop lane: question, MiniLM, HNSW graph, hits; cloud lane: question, Vertex AI, flat index, chunk docs, get_all, cards">

- **ChromaDB** builds an **HNSW** graph: hop toward the answer, check a small fraction of the vectors, **approximately** best. Speed doesn't depend much on size.
- **Firestore** uses a **flat** index: compare against **every** chunk that passes the filter, **exactly** best. Work grows with the number of chunks.

---

## Is a flat index a good choice? We measured.

**Flat is the only vector index Firestore (Standard) offers.** Google's docs: "The index type must be `flat`." So the real questions are filters and cost.

Billing: 1 read per **100 vector entries checked**, plus 1 per document returned. Using `explain` on real queries:

| Query | Entries checked | Billed reads |
|---|---|---|
| Search page: all 5 shows, 80 nearest | 92,938 | **~1,010** |
| BibleProject only | 32,732 | ~380 |
| Moments: one episode, 6 nearest | 73 | **7** |

- Free tier: 50,000 reads a day = **~50 searches a day**; after that, about **$0.0003 per search**
- **Filters cut the cost:** leaving shows out scans fewer chunks, and moments (filtered to one episode) cost almost nothing
- **Watch it grow:** 10× the chunks means 10× the reads per search. At ~1M chunks, look at ANN options (Vertex Vector Search, or a different database).

<!--
Measured 2026-12-08 with find_nearest(...).stream(explain_options=ExplainOptions(analyze=True)),
using chunk 015's own stored vector as the query (no embedding cost). It returned chunk 015 itself
at distance 0, then 016 and 014: exact search finds the true nearest.
Docs: https://firebase.google.com/docs/firestore/vector-search and https://firebase.google.com/docs/firestore/pricing
-->

---

## Our indexes vs Google's advice

| Google's docs say | We do | |
|---|---|---|
| Filtering before `find_nearest` needs a **composite** vector index | `(podcast, embedding)` and `(podcast, slug, embedding)` | ✅ |
| An unfiltered search needs a single-field vector index | every search filters by `podcast`, so we skip it | ✅ |
| `dimension` must match the vectors, at most 2,048 | 768 | ✅ |
| For unit-length vectors, `DOT_PRODUCT` is "mathematically equivalent [to COSINE] with better performance" | `COSINE` | ⚠️ tiny |

- The last one: our vectors are normalized, so `DOT_PRODUCT` would rank results the same way and run slightly faster. Google calls the difference "negligible in most cases." It's an easy change later; not worth it now.
- Also in `firestore.indexes.json`: **turn off normal indexes** on big fields we never filter on (`text`, `lines`, `embedding`, `segments`, `prompt`, `summary`). Every indexed field costs storage and makes writes slower.

---

## Summaries: the same cache, a new home

```
data/cache/summaries/{p}/{slug}/{hash16}.json       summaries/{hash20}
{ created, model, prompt, query, summary }          { podcast, slug, created, model,
                                                      prompt, query, summary }
```

- **Key in both:** episode + question (lowercased, trailing `?` dropped) + **a hash of the prompt text**
- Edit a prompt and the hash changes, so old answers are never served for the new prompt
- The laptop's **folders** say which episode; the cloud's flat collection needs `podcast` and `slug` **in the document**
- Not copied by `backfill.py`: each app keeps its own cache (24 summaries in the cloud so far)

---

## Prompts: from files to documents

| | Laptop | Cloud |
|---|---|---|
| Where | `phase_1_local_flask_app/prompts/system.txt`, `user.txt` | `prompts/system`, `prompts/user`, field `text` |
| Read | fresh on **every request** | fresh on **every request** |
| Edit | save the file | **Firebase console**: no deploy |
| Seeded by | you | `python set_prompts.py --cloud` from `app/prompts/*.txt` |

- Prompts are **content, not code**. Putting them in the database lets you tune the librarian's voice while the site is live.
- `set_prompts.py` **never overwrites** without `--force`, so it can't undo an edit you made in the console
- The cost: the "real" prompt now lives in the cloud. Copy good edits back into `app/prompts/*.txt` so git has them.

---

## Pipeline state: from "does the file exist?" to `status`

<img src="../images/data_episode_status.svg" width="900" alt="RSS feed → pending → indexed; pending → needs_audio → Whisper → indexed; pending → failed; feed → backlog">

On a laptop **you** are the scheduler: you see what broke and rerun it. In the cloud, nobody is watching, so every episode **records where it is** and every failure **records why** (`attempts`, `pipeline_error`).

---

## `pipeline_runs`: a log you can query

One document per run, ID = start time. Two real ones from 2026-12-08:

```
pipeline_runs/2026-12-08T11:00:51Z                  pipeline_runs/2026-12-08T14:47:59Z-whisper
  trigger: "schedule"   seconds: 4.6                  trigger: "whisper"   execution: "local"
  podcasts: { bibleproject: {new: [], indexed: [],    whisper: { indexed: [ 8 episodes, incl.
    needs_audio: [], failed: [], …}, … }                "bibleproject/peace-wholeness-…-2" ] }
  embedded_chars: 0     est_cost_usd: 0.0              embedded_chars: 400,504   est_cost_usd: 0.015
```

- Answers "**did it run? what did it do? what did it cost?**" without opening Cloud Logging
- Logs expire; documents don't. 11 runs so far, a few KB each.
- The laptop's equivalent is `data/logs/*.txt`: fine for you, invisible to anyone else

---

## Changing the shape later needs a plan

Firestore has **no schema**. Each document has whatever fields its writer gave it. Today:

| Episodes | `status` |
|---|---|
| 1,525 | `"indexed"` |
| 15 | **missing**: the first `--limit 3` deploy (3 per show, e.g. BibleProject's Psalms 3–5), written before `status` existed |

- Harmless here: the pipeline only looks for `status == "pending"`, and the app uses `indexed`
- But a query like `where("status", "==", "indexed")` would **silently skip** those 15. No error, just missing results.
- When you add a field: **(1)** code that reads it handles "missing", **(2)** backfill the old documents, or **(3)** both. Decide before you deploy.

<!--
Also why both `indexed` and `status` exist: `indexed` came first (Phase 2) and the Episode List's
composite index is built on it. `status` came with the pipeline (Phase 3). Keeping both was cheaper
than migrating the index; the cost is two fields that must agree.
-->

---

## Naming episodes: use the guid

An episode's name (its slug) is in every path: transcript, chunks, summaries. **It must never change.**

- Our Phase 0 made slugs from **titles** and recomputed them every run. When BibleProject re-released "Peace: Wholeness, Completion, and Flourishing" (2026-12-06), the new episode took the old one's slug, and the laptop no longer matched the cloud. Fixed the same day.
- **Your teams:** name each episode by a **hash of its RSS `guid`**

```python
hashlib.blake2b(guid.encode("utf-8"), digest_size=8).hexdigest()   # e.g. "3f9a0c1d2e4b5a67"
```

Same guid → same name, every run, with no saved state. (Never Python's `hash()`: it changes each time Python starts.)

---

## Takeaways

1. **Find the source of truth.** On the laptop, files; in the cloud, Firestore. Copy once, then let the cloud lead.
2. **Shape the data for how it's read.** One doc per episode and per chunk, because the pipeline updates them one at a time.
3. **Copy what never changes** (lines onto chunks); **join what can** (episode titles).
4. **Vectors belong to their model.** Switching models means embedding everything again.
5. **Know what a query costs.** A flat index checks every chunk in the filter; `explain` tells you the bill.
6. **A schemaless database still has a schema:** it lives in your code. Plan field changes.
7. **Keep state where it can be seen:** `status` on each episode, one `pipeline_runs` doc per run.
