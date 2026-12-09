---
marp: true
paginate: true
---

<!-- _class: lead -->

# Data: Laptop vs Cloud
### The same podcast data, as files on your Mac and as documents in Firestore

<img src="../images/data_laptop_vs_cloud_title.svg" width="760" alt="A data/ folder (files on your laptop) and Firestore (documents in the cloud)">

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

---

## A word on names: `filename`

Every episode needs a name that **never changes**: it's in the path of its transcript, its chunks and its documents.

```python
filename = hashlib.blake2b(guid.encode("utf-8"), digest_size=8).hexdigest()   # e.g. "3f9a0c1d2e4b5a67"
```

- The RSS `guid` never changes, so neither does `filename`: same name on every run, on every laptop, in the cloud
- Never Python's `hash()`: it changes each time Python starts
- **In these slides** the real examples come from the instructor's solution, which named episodes by their title (`jesus-as-the-psalm-2-royal-son-of-god`). Titles can change, and a re-released episode once took an old episode's name. That's why yours use the guid.

---

## The map

<img src="../images/data_laptop_vs_cloud_map.svg" width="760" alt="Six rows: show, episode, transcript, chunk, embedding, prompts">

- **Solid arrows:** `backfill.py` (or `set_prompts.py`) copies it once
- **Dashed:** the embeddings are **not copied**. A different model makes them again in the cloud.

---

## All six at a glance

| Data | Laptop | Cloud | What changed |
|---|---|---|---|
| Show | `data/{p}/show.json` | `podcasts/{p}` | + `feed_url`, `enabled`, `order`, `episodes` |
| Episode | one list per show | one doc per episode | + `indexed`, `status`, `chunk_count` |
| Transcript | `{filename, source, text, segments}` | `{segments}` | dropped the duplicates |
| Chunk | a list in one file per episode | one doc per chunk | + `index`, + `lines` |
| Embedding | ChromaDB, MiniLM, 384 | on the chunk, Vertex, 768 | new model, new home |
| Prompts | `.txt` files | `prompts/system`, `prompts/user` | edit with no deploy |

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
```

- On the laptop, **`podcasts.json`** decides which shows exist
- In the cloud, **the show document** decides. To add a podcast, add a document with `feed_url` and `enabled` in the console; no deploy needed.

---

## Episode: one big list → one document each

```
data/bibleproject/episodes.json      podcasts/bibleproject/episodes/{filename}
[ { podcast, filename, guid,         podcast, filename, guid, title, description,
    title, description, published,  published, duration_s, audio_url, image, link,
    duration_s, audio_url, image,    indexed: true          ← the Episode List query uses this
    link, transcripts: [] },         status: "indexed"      ← the pipeline uses this
  ... 554 more ]                     chunk_count: 73        ← backfill --force deletes leftovers
                                     embed_model: "gemini-embedding-001"
```

- A file is **rewritten whole**; a document is **updated alone**. The pipeline changes one episode at a time, so one document each.
- `transcripts: [...]` (the feed's links) is dropped: the transcript is already stored
- `embed_model` records which model made the vectors. If we ever switch models, we can tell which episodes are stale.

---

## Transcript: keep only what's read

```
data/{p}/transcripts/{filename}.json   215 KB      podcasts/{p}/transcripts/{filename}
{ filename: "…",                                   { segments: [ 1,140 lines ] }
  source:   "faster-whisper large-v3-turbo",
  text:     "<the whole transcript again>",
  segments: [ {start, end, speaker, text}, … ] }
```

- The **document ID** already says the filename; `text` was a second copy of every word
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

<img src="../images/data_firestore_chunk_015.png" width="620" alt="Firestore console: chunks > bibleproject__jesus-as-the-psalm-2-royal-son-of-god__015, showing embedding, end, index and lines">

`chunks` → `bibleproject__jesus-as-the-psalm-2-royal-son-of-god__015`: the `embedding` (768 numbers), `end`, `index`, and `lines` (16 transcript lines, each `{start, end, text}`)

<!--
Firebase console > Firestore Database > Data > chunks > bibleproject__jesus-as-the-psalm-2-royal-son-of-god__015.
No `speaker` on these lines: Whisper transcripts don't know who's talking (feed VTTs often do).
-->

---

## IDs: `/` became `__`

| | Chunk 015's ID |
|---|---|
| Chunk file and ChromaDB | `bibleproject/{filename}/015` |
| Firestore | `chunks/bibleproject__{filename}__015` |

- In Firestore, `/` **is** the path: `a/b/c/d` means collection `a`, document `b`, subcollection `c`, document `d`
- So the chunk ID uses `__`, and the chunk also stores `index: 15` as a number, because you can't sort or filter on part of an ID
- **The ID is predictable:** given podcast, filename and index, the app builds it and reads the chunk directly, with no query

---

## Why every chunk carries its own `lines`

Each search card shows **the one best line** in the chunk, with its exact time.

| | Where the lines come from | Cost |
|---|---|---|
| Laptop | read `transcripts/{filename}.json`, slice `segment_first..segment_last` | a file read: free |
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
| How a search hit gets its title | already in the metadata | one `get_all()` for all 8 hits |
| Fix a typo in a title | rewrite 73 records | update 1 document |

Two rules that sound opposite but agree:

- **Lines are copied** because they never change and are needed on every hit
- **Episode fields are joined** because they can change (the feed edits a title) and one batched read is cheap

---

## What is a vector of 768 numbers?

Chunk 015's first numbers: `[0.0317, 0.0004, 0.0394, -0.1312, 0.0119, -0.0075, …]`

- **Not 0 to 1.** Each number is a signed decimal. In chunk 015: smallest −0.32, largest +0.25, 390 of the 768 are negative, a typical one is about ±0.02.
- **Length 1.** Square all 768 and add them up: exactly 1.0. (`embeddings.py` scales every vector that way.)
- **No single number means anything.** Together they are a **direction** in 768-dimensional space. Text with similar meaning points in a similar direction.
- **Similarity = the dot product:** multiply the two vectors number by number and add. With length-1 vectors that is the cosine of the angle between them: 1.0 = same direction.

`similarity = sum(a[i] * b[i] for i in range(768))`

---

## Similarity, with real numbers

Chunk 015 ("Being the son of God. Birthed by God on that day…") compared with:

| Chunk | Vertex (768) | MiniLM (384) |
|---|---|---|
| 016: the next minute of the same talk | **0.93** | **0.84** |
| 040: the same episode, half an hour later | 0.84 | 0.49 |
| Tech Won't Save Us: 15 years of the iPhone | 0.62 | 0.03 |

- **Both models agree on the order.** That's what search uses: the nearest chunks, best first.
- **The scores mean different things.** Vertex gives even an unrelated chunk 0.62; MiniLM gives it almost 0.
- So never hard-code a cutoff like "ignore anything below 0.5": it would keep everything in one model and drop good matches in the other.

---

## Embeddings: MiniLM vs Vertex

| | MiniLM (`all-MiniLM-L6-v2`) | Vertex `gemini-embedding-001` |
|---|---|---|
| Runs | in your process (ONNX), free | an API call, $0.15 per 1M tokens |
| Numbers per vector | **384** | 3,072, cut to **768** |
| Questions vs chunks | the same | `RETRIEVAL_QUERY` vs `RETRIEVAL_DOCUMENT` |
| Length 1? | yes | only after we **normalize** (shortened vectors aren't) |

- **768, not 3,072:** Firestore allows at most **2,048**, and Google says shorter loses little quality
- **Vectors from two models can't be compared.** Different lengths, unrelated numbers. That's why the embeddings were made again instead of copied, and why `embeddings.py` is one file shared by the app and the pipeline.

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
| Filtering before `find_nearest` needs a **composite** vector index | `(podcast, embedding)` and `(podcast, filename, embedding)` | ✅ |
| An unfiltered search needs a single-field vector index | every search filters by `podcast`, so we skip it | ✅ |
| `dimension` must match the vectors, at most 2,048 | 768 | ✅ |
| For unit-length vectors, `DOT_PRODUCT` is "mathematically equivalent [to COSINE] with better performance" | `COSINE` | ⚠️ tiny |

- The last one: our vectors have length 1, so `DOT_PRODUCT` would rank results the same way and run slightly faster. Google calls the difference "negligible in most cases." An easy change later; not worth it now.
- Also in `firestore.indexes.json`: **turn off normal indexes** on big fields we never filter on (`text`, `lines`, `embedding`, `segments`). Every indexed field costs storage and makes writes slower.

---

## Prompts: from files to documents

| | Laptop | Cloud |
|---|---|---|
| Where | `prompts/system.txt`, `user.txt` | `prompts/system`, `prompts/user`, field `text` |
| Read | fresh on **every request** | fresh on **every request** |
| Edit | save the file | **Firebase console**: no deploy |
| Seeded by | you | `python set_prompts.py --cloud` from `app/prompts/*.txt` |

- Prompts are **content, not code**. Putting them in the database lets you tune the librarian's voice while the site is live.
- `set_prompts.py` **never overwrites** without `--force`, so it can't undo an edit you made in the console
- The cost: the "real" prompt now lives in the cloud. Copy good edits back into `app/prompts/*.txt` so git has them.

---

## Changing the shape later needs a plan

Firestore has **no schema**. Each document has whatever fields its writer gave it. While making this deck we found:

| Episodes | `status` |
|---|---|
| 1,525 | `"indexed"` |
| 15 | **missing**: the first `--limit 3` deploy (3 per show), written before `status` existed |

- Harmless so far: nothing read `status` on those episodes yet
- But a query like `where("status", "==", "indexed")` would **silently skip** those 15. No error, just missing results.
- When you add a field: **(1)** code that reads it handles "missing", **(2)** backfill the old documents, or **(3)** both. Decide before you deploy.
- Our fix was (2): a one-off script set `status: "indexed"` on the 15 (15 writes, free). All 1,540 now match.

---

## Takeaways

1. **Find the source of truth.** On the laptop, files; in the cloud, Firestore. Copy once, then let the cloud lead.
2. **Name things by what never changes:** `filename` from the guid.
3. **Shape the data for how it's read.** One doc per episode and per chunk, because they're updated one at a time.
4. **Copy what never changes** (lines onto chunks); **join what can** (episode titles).
5. **Vectors belong to their model.** Compare rankings, not raw scores; switching models means embedding everything again.
6. **Know what a query costs.** A flat index checks every chunk in the filter; `explain` tells you the bill.
7. **A schemaless database still has a schema:** it lives in your code. Plan field changes.
