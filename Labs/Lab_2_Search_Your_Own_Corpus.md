# Lab 2: Search Your Own Corpus

In Lab 1 we built a website together in class to search podcast transcripts and ask questions about them. In Lab 2 your team builds the same kind of site **on your own, outside of class**, for a different kind of text. Class time during Lab 2 goes to Lab 3, which we build together.

This page is the map: what's the same as Lab 1, what's different, and what you should have at the end of each phase. For the *how*, go back to Lab 1:

- 🛠️ [Lab 1: Search Podcast Transcripts](Lab_1_Search_Podcast_Transcripts.md) and its slide decks
- 👀 **The instructors' Lab 1 repo**, [W2627-Search-Podcast-Transcripts-TEAM-01-Jarvis](https://github.com/CSSE417-AI-Apps/W2627-Search-Podcast-Transcripts-TEAM-01-Jarvis): its `CLAUDE.md` is a full project plan you can adapt
- 🛠️ **Guides:** [Making a new repo](../Guides/GitHub_New_Repo.md) and [the PR workflow](../Guides/GitHub_PR_Workflow.md)
- 📅 **The [course calendar](../README.md#calendar)**, for when each milestone is due

## Contents

- [Overview](#overview)
- [Team and repo](#team-and-repo)
- [Learning objectives](#learning-objectives)
- [Milestones](#milestones)
- [Pick your corpus](#pick-your-corpus)
- [Copyright](#copyright)
- [Getting started: the repo and `CLAUDE.md`](#getting-started-the-repo-and-claudemd)
- [Phase 0: Command line search](#phase-0-command-line-search)
- [Phase 1: Local Flask app](#phase-1-local-flask-app)
- [Phase 2: Deploy on Google Cloud](#phase-2-deploy-on-google-cloud)
- [Your `README.md`](#your-readmemd)
- [Deliverables](#deliverables)
  - [Phase 0 deliverables](#phase-0-deliverables)
  - [Phase 1 deliverables](#phase-1-deliverables)
  - [Phase 2 deliverables](#phase-2-deliverables)

## Overview

Choose one of these:

- **Song lyrics:** one or more artists' catalogs
- **Books:** a series, an author's complete works, or a genre collection
- **TV shows or movies:** scripts or subtitles for one or more series or film franchises
- **YouTube videos:** a channel's lectures, talks or tutorials (you can't run Whisper on YouTube videos, but you might be able to get the transcripts another way)
- **Rose-Hulman courses:** course descriptions from the [course catalog](https://catalog.rose-hulman.edu/catalog/courses/), plus any syllabus information you can collect
- Something else that is a large body of text people would want to search

The pipeline is the one you already know: get the text, chunk it, embed the chunks into a vector database, then build a website with search and RAG answers from Gemini. It's still **not** an agent: your code decides what to retrieve, and each answer is one stateless model call.

The interesting part is what *doesn't* carry over from podcasts. A song is shorter than one podcast chunk. A novel has no timestamps. A script has speakers and scenes. You'll decide how to handle each of these, and explain why.

### Three phases

Lab 2 has Lab 1's first three phases. It has **no Phase 3**: your site is loaded once, from your laptop, and doesn't need a pipeline that adds new items by itself.

| Phase | What you build | Where it runs | Code folder |
|---|---|---|---|
| **0** | Clean text → chunks → embeddings → **command-line search** | your laptop (ChromaDB) | `phase_0_command_line_search/` |
| **1** | A **local web app** with search, filters and Gemini answers | your laptop (Flask) | `phase_1_local_flask_app/` |
| **2** | The **same app, deployed** on Google Cloud | Firebase Hosting, Cloud Functions, Firestore, Vertex AI | `app/` |

## Team and repo

- **Team size:** 3.
- **Repo name:** `<Term>-Search-<Corpus>-Team-<NN>`, using your team number and a short name for your source; for example `W2627-Search-Song-Lyrics-Team-03` or `W2627-Search-Star-Trek-Scripts-Team-05`. See [picking the repo name](../Guides/GitHub_New_Repo.md#1-pick-the-repo-name).
- Set up the repo with [Making a new repo](../Guides/GitHub_New_Repo.md): public, in the CSSE417-AI-Apps org, with `main` protected.
- Every change goes through [the PR workflow](../Guides/GitHub_PR_Workflow.md), with your teammates' approval.
- Reuse as much of your team's Lab 1 code as you like. That's the point: you already have a working pipeline. Say what you reused in your `README.md`.
- Your repo is public. Never commit an API key, a `.env` file, anything else secret, or [copyrighted text](#copyright).

## Learning objectives

By the end of this lab you should be able to:

1. Apply a retrieval pipeline (chunk, embed, search, RAG answer) to a new kind of data without step-by-step instructions.
2. Plan a project with Claude Code on your own: adapt a `CLAUDE.md` to a new problem, then work one small goal at a time.
3. Choose a chunking strategy that fits the structure of your source, and back up the choice with search results.
4. Use metadata (artist, album, author, chapter, season, episode, character, ...) to filter and display results.
5. Get text out of a messy source: scraping, parsing, or transcribing audio and video.
6. Handle copyright responsibly when the data isn't yours.

## Milestones

Lab 2 has three milestones. Each one has its own Moodle quiz (see [Deliverables](#deliverables)). Due dates are on the [course calendar](../README.md#calendar). Since none of this happens in class, plan your own schedule within them.

| Milestone | What you have when it's done | Moodle quiz |
|---|---|---|
| **Phase 0: Command line search** | A proposal in your `README.md`, clean text, chunks in ChromaDB, and a command-line search that every teammate has run on their own computer | Lab 2 Phase 0 |
| **Phase 1: Local Flask app** | A local website: search with a metadata filter, an item page that jumps to the moment, Gemini answers with citations, and follow-up chat | Lab 2 Phase 1 |
| **Phase 2: Deployed app** | The same site on Google Cloud, with cost safety, and your `README.md` complete | Lab 2 Phase 2 |
| ~~Phase 3~~ | **No Phase 3 in Lab 2.** The pipeline that adds new items by itself is Lab 1 only. | None |

---

## Pick your corpus

Choose a corpus big enough that search is useful: roughly **hundreds of songs, several books, or a few seasons of a show**. Things to think about:

| | Song lyrics | Books | TV / movie scripts |
|---|---|---|---|
| **Where the text comes from** | Transcribe the songs yourself (Whisper on audio you own), or published lyrics | [Project Gutenberg](https://www.gutenberg.org/) (public domain), or e-books you own | Subtitle files (`.srt`, `.vtt`), fan transcripts, published screenplays, or transcribe the audio yourself |
| **Natural chunk** | A verse or chorus; maybe a whole song | A few paragraphs; never across a chapter break | A scene, or a run of lines |
| **Useful metadata** | Artist, album, year, track | Author, book, chapter | Show, season, episode, scene, character |
| **"Jump to the moment"** | Song + line (and a timestamp if you transcribed the audio) | Book + chapter + paragraph | Episode + timestamp (subtitles) or scene |
| **Watch out for** | Repeated choruses crowding out search results; Whisper mishearing sung words | Chapters much longer than a chunk; front matter and license text | Stage directions; who is speaking; subtitle lines split mid-sentence |

At least part of your corpus should need real processing to become clean text, such as parsing subtitle files or stripping out headers and stage directions. Downloading a pile of `.txt` files and calling it done isn't enough. Transcribing some of it yourself with **Whisper** is preferred, but not required.

**Split the corpus up.** Give each teammate a part to own (an artist, a book, a season). That person gets its text and cleans or transcribes it, the way each of you owned a podcast's Whisper run in Lab 1.

## Copyright

> [!CAUTION]
> **Please don't commit any copyrighted text.** Your git repo is public, and it lives in a space that is connected to Rose-Hulman. Please don't become a source of illegal content that is connected to Rose-Hulman.

That is the #1 rule. Everything else works the way it did in Lab 1:

- **Commit your clean text the way Lab 1 commits transcripts**, if you're allowed to share it: public-domain books (such as Project Gutenberg), Rose-Hulman's public course catalog, or anything else whose license lets you redistribute it. Teammates share the slow work instead of redoing it.
- **Copyrighted text never goes in the repo**, in any branch or in the history: most lyrics, scripts, subtitles and recent books. That includes your own Whisper transcripts of copyrighted songs or shows. A transcript of a copyrighted song is a copy of its lyrics. Put its folder in `.gitignore` on day one, before anyone downloads anything. Commit the **scripts** that fetch and clean it, so each teammate can build their own copy.
- If you transcribe audio or video, use media that you own or that is freely available.
- **Follow each site's terms of use.** Many lyrics and script sites forbid scraping.
- **On your website, show short excerpts** of copyrighted text with a source citation (song, book and chapter, episode), not whole songs, chapters or scripts.

Not sure whether something is copyrighted? Assume it is, or ask Dr. Fisher.

---

## Getting started: the repo and `CLAUDE.md`

Your `CLAUDE.md` is how Claude learns what you're building, just like in [Lab 1](Lab_1_Search_Podcast_Transcripts.md#getting-started-the-repo-and-claudemd). This time there's no class session to set it up, so your team does it on its own:

1. **Make the repo.** One person follows [Making a new repo](../Guides/GitHub_New_Repo.md). Everyone clones it in GitHub Desktop.
2. **Do a PR with just the required `CLAUDE.md` text** from [Add a CLAUDE.md](../Guides/GitHub_New_Repo.md#7-add-a-claudemd).
3. **Add the big picture**, starting from your Lab 1 `CLAUDE.md` (or the instructors'). Use one prompt per topic, and read and fix what Claude writes:
   - **The project overview:** the end goal (a public site that searches your corpus, filters by metadata, and gives cited Gemini answers), "not an agent," the three phases, and your corpus.
   - **The copyright rule:** which of your text may be committed and which may not, so Claude never commits copyrighted text for you.
   - **The data layout:** where each stage's files go, and what you commit.
   - **The code layout:** one folder per phase, one script per stage.
   - **Ask before anything that spends money or creates cloud resources.**
4. **Merge it through a PR** that your teammates approve. As in Lab 1, you can each draft on your own branch and then combine the best parts.

---

## Phase 0: Command line search

The same six stages as [Lab 1 Phase 0](Lab_1_Search_Podcast_Transcripts.md#phase-0-command-line-search), with new insides. Reuse your Lab 1 scripts and change what your source needs:

| Stage | Script | What it does for your corpus |
|---|---|---|
| 1. Discovery | `s1_discover.py` | Lists the items (songs, books, episodes, videos) with their metadata |
| 2. Download | `s2_download.py` | Gets each item's raw source: an HTML page, a subtitle file, a book file, or audio |
| 3. Clean text | `s3_clean.py` | Turns each raw source into one clean JSON format: parse subtitles, strip headers and stage directions, or run Whisper |
| 4. Chunks | `s4_chunk.py` | Splits the clean text into chunks that fit your source |
| 5. Embeddings | `s5_index.py` | Turns each chunk into a vector and stores it in ChromaDB, with its metadata |
| 6. Vector search | `s6_search.py` | Embeds your question and finds the nearest chunks |

Rename, merge or add stages if your source needs it. The design rule from Lab 1 still holds: **each stage reads the previous stage's output, writes its own, and skips work that's already done**, so a rerun only does what's new.

### Chunking that fits your source

This is the heart of the lab. Lab 1 cut transcripts into chunks of about half a minute. Your source has its own structure, so use it:

- **Try at least 2 chunking strategies**, in two ChromaDB collections, and compare them on the same questions. For example: a whole song vs. one verse or chorus; 1000 characters vs. a few paragraphs that never cross a chapter break; a run of lines vs. a whole scene.
- **Read the results**, not just the similarity scores. Write down a query where one strategy clearly wins. That example goes in your `README.md`.
- **Watch for near-duplicates.** A chorus repeated 4 times can fill the top 5 results with the same lines. Drop repeated chunks when you index, or keep only the best one when you search.
- **Copy the metadata onto every chunk** (artist, album, book, chapter, season, episode, character, ...), along with whatever "jump to the moment" needs: a line number, a paragraph number, a timestamp or a scene. A search result should have everything it needs to print its source.
- **Put a little context in front of each chunk** before you embed it, such as the song title or the book and chapter, so a chunk that says "she" or "it" still knows what it's about.

The [Chunk and Rank Challenge](../LargerAssignments/ChunkAndRankChallenge.md) is full of ideas to try here.

### What to commit

| | What | Why |
|---|---|---|
| **Commit** | Your scripts, and small metadata files (lists of items, `show.json`-like files) | The whole team needs them |
| **Commit, if it isn't copyrighted** | Clean text (the output of stage 3) | Slow to recreate, especially with Whisper. Teammates share it, as in Lab 1. |
| **Never commit** | Copyrighted text, raw or clean | Your repo is public. See [Copyright](#copyright). |
| **Ignore** | Raw downloads, audio, `chunks/`, `chromadb/` | Big, or quick to rebuild |

### Deliverables for Phase 0

See the [Phase 0 deliverables](#phase-0-deliverables) below.

---

## Phase 1: Local Flask app

The same architecture as [Lab 1 Phase 1](Lab_1_Search_Podcast_Transcripts.md#phase-1-local-flask-app): plain HTML, CSS and JavaScript in `public/`, and a Flask API that answers only `/api/*` routes with JSON. That way Phase 2 is a move, not a rewrite.

What changes for your corpus:

- **Search page:** result cards show where each passage came from (song and album, book and chapter, show and episode) and a short excerpt of the best match. As in Lab 1, no AI on this page.
- **A filter:** let the user limit a search by at least one kind of metadata (one album, one book, one season). ChromaDB filters on metadata with `where`.
- **Item page:** the song, chapter or episode a result came from, jumping to the moment: the line, the paragraph, or the timestamp or scene. Most sources have no audio player, so the "moment" is a place on the page, such as an anchor link that scrolls to and highlights a paragraph. Show the other places the question comes up, each with its citation.
- **Gemini answers with citations:** retrieve passages, send them to Gemini in one prompt, and have the answer cite them, so the user can check each claim. Make the citations links that jump to the moment. You decide where the answer lives: on the item page, like Lab 1's summary, or on its own page that searches the whole corpus.
- **Everything else carries over from Lab 1:** the prompt in files, a "View full prompt" link, a follow-up chat whose length, count and output the server caps, no conversation history from the browser, and the Gemini key in a gitignored `.env` file.

### Deliverables for Phase 1

See the [Phase 1 deliverables](#phase-1-deliverables) below.

---

## Phase 2: Deploy on Google Cloud

Follow [Lab 1 Phase 2](Lab_1_Search_Podcast_Transcripts.md#phase-2-deploy-on-google-cloud): the same app on Firebase Hosting and a Cloud Function, Firestore vector search with Vertex AI embeddings, the Gemini key in Secret Manager, and **cost safety first**.

- **Cost safety, again.** Your Lab 2 site can use your Lab 1 Google Cloud project or a new one. Either way, it has a budget and a tested kill switch before anything can spend money. A new project needs its own.
- **Who pays:** the same as [Lab 1](Lab_1_Search_Podcast_Transcripts.md#cost-safety-first). Dr. Fisher has applied to the Google Cloud Teaching Credits Program and hopes to hear back. If that doesn't work out, your team splits the bill, and billing gets closed at the end of the quarter.
- **Filters in Firestore.** A vector search with a metadata filter needs a **composite vector index** that includes the filter field. Firestore's error message tells you the exact index to create.
- **The backfill** copies your local data into Firestore once. It prints an estimated cost, waits for a `yes`, and skips items that are already loaded.
- **Copyrighted text in Firestore is fine**, since its rules deny all client access and only your function reads it. The public site still shows only short excerpts.
- **No Phase 3.** Your deployed site doesn't need to add new items by itself, and no scheduled function is needed. That pipeline is Lab 1 only.
- Keep a **cost log** in your `README.md`, as in Lab 1.

### Deliverables for Phase 2

See the [Phase 2 deliverables](#phase-2-deliverables) below.

---

## Your `README.md`

By the end of Phase 2, your repo's `README.md` explains:

- What your corpus is, where it came from, and how big it is (items and chunks). (Start this as your **proposal** in Phase 0.)
- Which parts are copyrighted, and how you kept them out of the repo.
- How you turned it into clean text.
- Your chunking strategy: what you tried, what you picked, and **why**, with at least one example query where your choice made the results better.
- What you reused from Lab 1.
- Your prompt experiment (Phase 1) and your cost log (Phase 2).
- The URL of your deployed site.
- What was harder than with podcasts.

---

## Deliverables

Lab 2 has three Moodle quizzes, one per milestone.

### Phase 0 deliverables

Grading happens in Moodle. Each of you completes the Lab 2 Phase 0 quiz on Moodle, which records your grade. Complete it when **all** of these are true:

#### Team deliverable requirements

1. Someone on your team created your team's `<Term>-Search-<Corpus>-Team-<NN>` repo as a public repo in the CSSE417-AI-Apps org, added the `protect main` ruleset, and gave your team Write access. You cloned it, and so did everyone else on your team.
2. Your `CLAUDE.md` has the required course text, plus the project overview for your corpus (the end goal, "not an agent," and the three phases), the copyright rule, the data layout and the code layout. It was merged through a PR that your teammates approved.
3. Your `README.md` has your **proposal**: what your corpus is, where the text comes from, its rough size, whether any of it is copyrighted and how you'll handle that, and which of your Lab 1 code you reused.
4. Your corpus is big enough that search is useful: roughly **hundreds of songs, several books, or a few seasons of a show**. At least part of it needed real processing to become clean text, such as parsing subtitle files, stripping headers and stage directions, or transcribing audio with Whisper.
5. `phase_0_command_line_search/` has one script per stage (for example: discover, download, clean or transcribe, chunk, index, search). Each stage reads the previous stage's output, writes its own, and skips work that's already done, so a rerun only does what's new.
6. Your clean text is committed, the way Lab 1 commits transcripts, **unless it's copyrighted**. No copyrighted text is in your repo, in any branch or in the history. Raw downloads, audio, chunks and the ChromaDB folder are gitignored and are not in the repo.
7. You tried **at least 2 chunking strategies** that fit your source (for example, a whole song vs. a verse or chorus, or a fixed size vs. paragraphs that never cross a chapter break). Your `README.md` says which one you picked and **why**, with at least one example query where your choice made the results better.
8. Your chunks are in ChromaDB with their metadata (such as artist, album, book, chapter, season, episode or character), and the command-line search prints, for each result, that metadata, the similarity and where to jump to (song and line, book, chapter and paragraph, or episode and timestamp or scene). Near-duplicates, such as a repeated chorus, don't crowd out the other results.

#### Individual contribution requirements

1. You personally ran the pipeline all the way through on your own computer and then ran the command-line search. You built your own chunks and ChromaDB, from the committed text, or, for copyrighted text, from the copy your own scripts fetched.
2. You personally owned part of the corpus. Your team split it up (for example, by artist, book or season), and for your part only you got the text, cleaned it (or transcribed it with Whisper), and merged the code that does it in a PR.
3. You personally made at least one PR to your team's repo during Phase 0 that your teammates approved and that was merged, and you approved at least 2 of your teammates' PRs that were merged.

When all of these are true, mark **True** in the quiz.

### Phase 1 deliverables

Grading happens in Moodle. Each of you completes the Lab 2 Phase 1 quiz on Moodle, which records your grade. Complete it when **all** of these are true:

#### Team deliverable requirements

1. `phase_1_local_flask_app/` has a Flask app that answers only `/api/*` routes with JSON, and a `public/` folder of plain HTML, CSS and JavaScript pages (no server-side templates).
2. **Search page:** a search returns result cards. Each card shows where the passage came from (its metadata, such as artist, album and song, book and chapter, or show, season and episode) and a **short excerpt** of the best matching passage. Clicking a card opens that item's page.
3. **Filter:** the user can limit a search by at least one kind of metadata (for example, only one album, one book, or one season).
4. **Item page:** it jumps to the matching moment (the line in the song, the paragraph in the chapter, or the timestamp or scene in the episode) and shows the other places where the search question comes up, each with its source citation. For copyrighted text it shows short excerpts, not whole songs, chapters or scripts.
5. **Gemini answer:** the user can ask a question and get an answer built from the retrieved passages (RAG), and the answer cites them. The prompt text lives in prompt files, not in your Python code.
6. **Follow-up chat:** the user can ask follow-up questions. The server caps the question length, the number of follow-ups and the output tokens, and it never accepts conversation history from the browser.
7. **Visible prompt:** a "View full prompt" link (or a log) shows exactly what was sent to Gemini.
8. Your Gemini API key is in a gitignored `.env` file. No key or other secret is in the repo, in any branch or in the history.
9. Your team changed one thing in your prompt, asked 5 questions of your own before and after the change, and wrote in your `README.md` how the answers changed.

#### Individual contribution requirements

1. You personally ran the app on your own computer and used every page, including a filtered search.
2. You personally made at least one PR to your team's repo during Phase 1 that your teammates approved and that was merged, and you approved at least 2 of your teammates' PRs that were merged.

When all of these are true, mark **True** in the quiz.

### Phase 2 deliverables

Grading happens in Moodle. Each of you completes the Lab 2 Phase 2 quiz on Moodle, which records your grade. Complete it when **all** of these are true:

#### Team deliverable requirements

1. **Cost safety came first.** Before anything that could spend money, the Google Cloud project for your Lab 2 site had a budget and a kill switch that unlinks billing, and you tested the kill switch with fake budget messages.
2. Your project uses only services that bill by use and scale to zero. No Vertex AI Vector Search endpoints, VMs, Cloud SQL or AlloyDB, and no functions with `min_instances` above 0.
3. Your Phase 1 site is deployed: `public/` on Firebase Hosting, and your API in a Cloud Function. Its public URL is in your `README.md`, and anyone can search, filter by metadata, and ask questions with cited answers. Like the local site, it shows only short excerpts of copyrighted text, with source citations.
4. Your corpus text and chunks are in Firestore with their metadata, the chunks are embedded with Vertex AI, and the deployed search uses Firestore vector search, with your metadata filter working. Your Firestore rules deny all direct client access.
5. Your backfill script prints an estimated cost and waits for a yes before it runs, and it skips items that are already loaded.
6. Your Gemini key is in Secret Manager. Nothing secret, and no copyrighted text, is in the repo, in any branch or in the history.
7. Your `README.md` has a **cost log**: every paid step, its estimate, and the real charge from Billing → Reports.
8. Your `README.md` is complete. It covers what your corpus is, where it came from, and how big it is (items and chunks); how you turned it into clean text; your chunking strategy and why, with an example query; what you reused from Lab 1; and **what was harder than with podcasts**.

#### Individual contribution requirements

1. You personally used the deployed site at its public URL: you searched, filtered by metadata, opened a result, asked a question, and asked a follow-up.
2. You personally made at least one PR to your team's repo during Phase 2 that your teammates approved and that was merged, and you approved at least 2 of your teammates' PRs that were merged.

When all of these are true, mark **True** in the quiz.
