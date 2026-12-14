# Lab 1: Search Podcast Transcripts

<img src="../Slides/images/phase0_logo.svg" width="480" alt="Podcasts → Vector Database → Search">

We build this lab **together in class**, one stage at a time. This page is the map: what you're building, what you should have at the end of each phase, and where to find the details. Most of the details for Lab 1 can be found in the various slide decks:

- 🎞️ [Phase 0: Chunking and Vector Search](../Slides/P1_Podcast_Search/Phase_0_Chunking_and_Vector_Search.md)
- 🎞️ [Phase 1: Flask App and Generative Text](../Slides/P1_Podcast_Search/Phase_1_Flask_App_and_Generative_Text.md)
- 🎞️ [Phase 2: Firebase App Using GCP](../Slides/P1_Podcast_Search/Phase_2_Firebase_App_Using_GCP.md)
- 🎞️ [Data: Laptop vs Cloud](../Slides/P1_Podcast_Search/Data_Laptop_vs_Cloud.md) (the same data as files on your laptop and as documents in Firestore)

Also useful:

- 👀 **The instructors' team repo**, [W2627-Search-Podcast-Transcripts-TEAM-01-Jarvis](https://github.com/CSSE417-AI-Apps/W2627-Search-Podcast-Transcripts-TEAM-01-Jarvis): the code we write in class. Its `CLAUDE.md` shows a full project plan, and its `PROMPTS.md` has the exact prompts Dr. Fisher gave Claude.
- 🛠️ **Guides:** [Making a new repo](../Guides/GitHub_New_Repo.md) and [the PR workflow](../Guides/GitHub_PR_Workflow.md)
- 📅 **The [course calendar](../README.md#calendar)**, for what we do each day and when each milestone is due

## Contents

- [Overview](#overview)
- [Team and repo](#team-and-repo)
- [Learning objectives](#learning-objectives)
- [Milestones](#milestones)
- [Getting started: the repo and `CLAUDE.md`](#getting-started-the-repo-and-claudemd)
- [Phase 0: Command line search](#phase-0-command-line-search)
- [Phase 1: Local Flask app](#phase-1-local-flask-app)
- [Phase 2: Deploy on Google Cloud](#phase-2-deploy-on-google-cloud)
- [Phase 3: Keep it current](#phase-3-keep-it-current)
- [Deliverables](#deliverables)
  - [Phase 0 deliverables](#phase-0-deliverables)
  - [Phase 1 deliverables](#phase-1-deliverables)
  - [Phases 2 and 3 deliverables](#phases-2-and-3-deliverables)

## Overview

Pick **3 or more podcasts**. Turn their transcripts into a vector database, then build a website that lets users search the podcasts and ask questions about them. Answers use **retrieval-augmented generation (RAG)**: your code finds the most relevant transcript chunks, then sends them to Gemini in a single prompt.

Try the instructors' version: [search-podcast-transcripts.web.app](https://search-podcast-transcripts.web.app).

### Four phases

<img src="../Slides/images/project1_phases.svg" width="900" alt="Phase 0 → Phase 1 → Phase 2 → Phase 3">

| Phase | What you build | Where it runs | Code folder |
|---|---|---|---|
| **0** | Transcripts → chunks → embeddings → **command-line search** | your laptop (ChromaDB) | `phase_0_command_line_search/` |
| **1** | A **local web app** with search pages and Gemini answers | your laptop (Flask) | `phase_1_local_flask_app/` |
| **2** | The **same app, deployed** on Google Cloud | Firebase Hosting, Cloud Functions, Firestore, Vertex AI | `app/` |
| **3** | A **pipeline** that adds new episodes by itself | a scheduled cloud function | `app/` |

Every phase builds on Phase 0's search. If retrieval is bad, a nicer UI, Gemini or the cloud won't fix it. That's why we start there.

## Team and repo

- **Team size:** 3.
- **Repo name:** `<Term>-Search-Podcast-Transcripts-Team-<NN>`, with an optional team name at the end. For example, `W2627-Search-Podcast-Transcripts-Team-01-Jarvis` (see [picking the repo name](../Guides/GitHub_New_Repo.md#1-pick-the-repo-name)).
- Set up the repo with [Making a new repo](../Guides/GitHub_New_Repo.md): public, in the CSSE417-AI-Apps org, with `main` protected.
- Every change goes through [the PR workflow](../Guides/GitHub_PR_Workflow.md), with your teammates' approval.
- Your repo is public. Never commit an API key, a `.env` file, or anything else secret.

## Learning objectives

By the end of this lab you should be able to:

1. Plan a multi-phase AI project with Claude Code: give it the big picture once in `CLAUDE.md`, then one small goal per session.
2. Build a data pipeline in stages you can rerun: RSS feeds, VTT transcripts and Whisper, chunking, embeddings, a vector database.
3. Explain how vector search works: embeddings, similarity, chunk size and overlap.
4. Build a RAG feature: retrieve the right excerpts, write the prompt as a file, and cap what a chat can cost.
5. Tell apart one model call, a chat and an agent.
6. Deploy an AI web app on Google Cloud with cost safety built in first: a budget, a kill switch, least privilege, and secrets out of git.
7. Keep a deployed app current with a scheduled pipeline, where new podcasts are data, not code.

## Milestones

Lab 1 has three milestones. Each one has its own Moodle quiz (see [Deliverables](#deliverables)). Due dates are on the [course calendar](../README.md#calendar).

| Milestone | What you have when it's done | Moodle quiz |
|---|---|---|
| **Phase 0: Command line search** | Transcripts for 200+ episodes, chunks in ChromaDB, and a command-line search that every teammate has run on their own computer | Lab 1 Phase 0 |
| **Phase 1: Local Flask app** | A local website: search page, episode page with player and transcript, Gemini summary and follow-up chat | Lab 1 Phase 1 |
| **Phases 2 and 3: Deployed app** | The same site on Google Cloud, with cost safety, and a pipeline that adds new episodes by itself | Lab 1 Phases 2 and 3 |

---

## Getting started: the repo and `CLAUDE.md`

Your `CLAUDE.md` is how Claude learns what you're building. Every session starts by reading it, so give it the **big picture once**, and give each prompt **one small goal**.

1. **Make the repo.** One person follows [Making a new repo](../Guides/GitHub_New_Repo.md). Everyone clones it in GitHub Desktop.
2. **Do a PR with just the required `CLAUDE.md` text** from [Add a CLAUDE.md](../Guides/GitHub_New_Repo.md#7-add-a-claudemd). One team member can drive through steps 1 and 2 while the others support, but afterward everyone on the team should be ready to do the next step (really the first step) on their own.
3. **Each of you adds the big picture on your own branch**, named something like `initial-claude-md-<your-name>` (Dr. Fisher's is `initial-claude-md-dave`). Use one prompt per topic, so each one gets Claude's full attention:
   - **The project overview:** the end goal (a public site that finds the best episodes and the moments in them, with Gemini answers), "not an agent," the four phases, and your podcasts.
   - **The data layout:** where each stage's files go, and what you commit (below).
   - **The code layout:** one folder per phase, one script per stage.

   Read what Claude wrote and fix it. Push your branch, but don't open a PR for it.
4. **Combine your ideas.** Make a new branch called `initial-claude-md-combined`. Use Claude to help you combine the ideas from each team member's branch into one unified `CLAUDE.md`, then do a PR from that branch. Once the combined PR is squashed and merged, delete the other temporary branches.

---

## Phase 0: Command line search

🎞️ Slides: [Phase 0: Chunking and Vector Search](../Slides/P1_Podcast_Search/Phase_0_Chunking_and_Vector_Search.md)

<img src="../Slides/images/phase0_stages.svg" width="1000" alt="Discovery → Audio/VTT Download → Transcripts → Chunks → Embeddings → Vector Search">

| Stage | Script | What it does | Output (in `data/`) |
|---|---|---|---|
| 1. Discovery | `s1_discover.py` | Saves each podcast's RSS feed, then lists its episodes | `feed.xml`, `show.json`, `episodes.json` |
| 2. Download | `s2_download.py` | Downloads the feed's VTT transcript, or the audio if there isn't one | `raw_transcripts/*.vtt` or `audio/*.mp3` |
| 3. Transcripts | `s3_transcribe.py` | Converts the VTT (seconds), or runs Whisper on the audio (minutes) | `transcripts/*.json` |
| 4. Chunks | `s4_chunk.py` | Groups transcript lines into chunks of about half a minute to a minute | `chunks/{size}/*.json` |
| 5. Embeddings | `s5_index.py` | Turns each chunk into a vector and stores it in ChromaDB | `chromadb/` |
| 6. Vector search | `s6_search.py` | Embeds your question and finds the nearest chunks | results in the terminal |

### Build it in stages you can rerun

This is a design requirement for the whole lab, not just Phase 0. Transcribing takes hours; indexing takes minutes. A bug in stage 5 should never make you rerun stage 3.

- Each stage is its own script. It reads the previous stage's folder and writes its own.
- Each stage **skips work that's already done**, so a crash halfway costs nothing: just rerun it.
- Useful flags: `--limit 10` to try 10 episodes first, `--force` to redo work, `--podcast NAME` for one show.
- Run every script from the repo root, for example `python phase_0_command_line_search/s4_chunk.py`.
- When something looks wrong, open the JSON files between stages and read them.

### Pick your podcasts

Start from your team's proposals in Lab 0. You need **3 or more podcasts** with **200 or more episodes** in total, and at least one of them should have no published transcripts, so you run Whisper yourself.

- Look up a feed's RSS URL with [Find My Feed](https://rss.com/tools/find-my-feed/), and put your shows in `data/podcasts.json`.
- Check each feed for `<podcast:transcript type="text/vtt">`. Shows with VTT transcripts (like *Tech Won't Save Us*) cost almost nothing to add. Audio-only shows need Whisper.
- Ask Claude to fetch each feed and count its episodes and transcripts **before** you commit to a show.

### Getting the data: stages 1-3

<img src="../Slides/images/two_ways_to_transcript.svg" width="800" alt="A VTT file (convert, seconds) and an mp3 (Whisper, minutes) both become the same transcript JSON">

There are two ways to get a transcript, but stage 3 turns both into **one** JSON format. From stage 4 on, nothing knows or cares which path an episode took.

- **Episode filenames** come from a hash of the episode's RSS `guid`, which never changes. Each stage adds its own extension. See `episode_filename()` in the instructors' repo.
- **Whisper** is OpenAI's open speech-to-text model, and it runs on your own computer: free, but slow. We use `faster-whisper` with the `large-v3-turbo` model. On Dr. Fisher's laptop GPU it runs about **12× realtime** (a 45-minute episode in about 4 minutes), and about 4.5× on the CPU, so 200 audio-only episodes can take most of a day, and longer without a GPU. **Start early and run it overnight.**
- **Split the Whisper work: one podcast per person.** Assign each team member at least 1 podcast they're responsible for. Only that person downloads its `.mp3` files and runs Whisper on them, then commits the transcripts and merges them through a PR. After that, everyone else's run of `s1` → `s6` skips the episodes that already have transcripts. Every team member sets up and runs Whisper this way.
- **Keep the computer awake** during long runs. On a Mac, put `caffeinate -i` in front of the command. On Windows, set **Settings → System → Power → Sleep** to *Never* while it runs. Stopped anyway? Rerun: the stage skips what's done.
- **Every transcript starts with a header:** the episode's title and description, as lines at 0:00. That way a search for an episode's title or topic can find it even when nobody says the title out loud.

### Making it searchable: stages 4-6

- **Why chunks?** One vector for a whole hour-long episode averages everything together. A chunk of about half a minute to a minute is specific enough to find, and it tells you **when** in the episode to start listening.
- **Chunks group whole transcript lines**, never splitting one, so every chunk has an exact start and end time. Chunks **overlap** a little, so an idea that falls on a boundary is in at least one chunk.
- **Try at least 2 chunk sizes** (we used 500 and 1000 characters, in two ChromaDB collections). Small chunks are sharper for specific questions; big ones read better on their own. Open the output and read a few chunks.
- **Embeddings** turn text into a vector of numbers, so text with similar meaning ends up close together. Phases 0 and 1 use the small local model `all-MiniLM-L6-v2` through ChromaDB (free, on your laptop). Phase 2 switches to Vertex AI.
- **Show similarity** (1 is identical), not ChromaDB's raw distance.
- **One episode shouldn't fill the results.** Ask ChromaDB for more results than you need, then keep the best chunk per episode.
- Copy each episode's title, date and audio URL onto every chunk, so a search result has everything it needs to print a link.

### What to commit

| | Folder / file | Why |
|---|---|---|
| **Commit** | `podcasts.json`, `feed.xml`, `show.json`, `episodes.json` | Small, and the whole team needs them |
| **Commit** | `transcripts/` | Whisper takes hours. Teammates share transcripts instead of rerunning it. |
| **Ignore** | `audio/` | About 60 MB per hour of audio: far too big for GitHub |
| **Ignore** | `raw_transcripts/` | Already converted into `transcripts/` |
| **Ignore** | `chunks/`, `chromadb/` | Quick to rebuild from `transcripts/` |

**Rule of thumb:** commit what's small or slow to recreate. Ignore what's big or quick to rebuild.

### Chunk and Rank Challenge side project

The [Chunk and Rank Challenge](../LargerAssignments/ChunkAndRankChallenge.md) is a mini project that branches off Phase 0, where you try more advanced chunking and ranking strategies. It's separate from Lab 1 and never needs to be part of the Lab 1 process: it lives in its own `chunk_and_rank_challenge/` folder in your repo.

The big picture: every team searches the same podcast for the same questions. Your team judges the best episodes by hand, those picks are pooled from all the teams, and a leaderboard scores each team's search against them.

### Deliverables for Phase 0

See the [Phase 0 deliverables](#phase-0-deliverables) below.

---

## Phase 1: Local Flask app

🎞️ Slides: [Phase 1: Flask App and Generative Text](../Slides/P1_Podcast_Search/Phase_1_Flask_App_and_Generative_Text.md)

<img src="../Slides/images/phase1_search_home.png" width="380" alt="The search page before a search"> <img src="../Slides/images/phase1_episode_page.png" width="500" alt="The episode page: player and transcript on the left, chat on the right">

Two pages:

- **Search page:** type a topic or question, and get episode cards with **the moment** it comes up. No AI on this page: 8 cards would be 8 model calls per search, and most summaries would never be read. Put each model call behind a user action.
- **Episode page:** an audio player, the transcript and the moments on the left, and a conversation with Gemini on the right.

### Architecture: static pages and a JSON API

<img src="../Slides/images/phase1_architecture.svg" width="700" alt="Web pages ⇄ Flask API ⇄ ChromaDB and data files, and Gemini">

- `public/` holds plain HTML, CSS and JavaScript, with **no server-side templates**.
- Flask answers only `/api/*` routes, with JSON (`/api/search`, `/api/episode/...`, `/api/moments/...`, `/api/summary`, `/api/chat`, ...).
- Why: in Phase 2, `public/` moves to Firebase Hosting and the API moves to a Cloud Function, and the pages don't change at all. Building it this way now makes Phase 2 a move, not a rewrite.

### Two searches

<img src="../Slides/images/phase1_two_searches.svg" width="850" alt="Search page: all chunks → 8 episodes → best line. Episode page: 6 moments in 1 episode → excerpts → Gemini">

The search page searches **every** chunk to pick episodes. The episode page searches again, **only inside that episode**, to find the moments. Those moments become ticks under the player, highlighted lines in the transcript, and the excerpts Gemini reads.

### RAG: a librarian, not an answer shop

For each moment, Gemini gets the chunk plus a little before and after, in time order, with `[mm:ss]` timestamps. That's about 15,000 characters per summary, far less than a whole transcript.

Our first prompt asked Gemini to answer the question from the episode. People read the answer and closed the tab. So we changed the AI's job to a **librarian**: say which episode to listen to and where to start, point to the moments with timestamps, and don't give away the answer. That's a product decision, made in the prompt. Make your own.

- **The prompt is a file** (for example `prompts/system.txt` and `prompts/user.txt`), not a string in your Python code, so you can change it without touching code.
- **Make the prompt visible:** a "View full prompt" link (or a log) that shows exactly what was sent. Prompt engineering is guesswork if you can't see the prompt.
- **Timestamps become play buttons:** a `[12:34]` in Gemini's answer jumps the player there.
- **Treat model output as untrusted:** build DOM elements from it; never put it into `innerHTML`.

### One call, a chat, or an agent?

| | What it is | In this lab? |
|---|---|---|
| **One call** | Prompt in, text out | The summary |
| **Chat** | One call per turn, resending the whole conversation. The model remembers nothing. | The follow-up questions |
| **Agent** | The model runs in a loop and chooses which tools to call | Lab 3 |

**A chat that can't run up your bill:** the server rebuilds the conversation itself and caps the question length, the number of follow-ups and the output tokens. Never accept conversation history from the browser: someone could paste in 100,000 tokens.

### Which model?

Your Claude Pro plan covers Claude Code, **not** API calls from your own app. Use **Gemini through [Google AI Studio](https://aistudio.google.com/)**: it has a free tier, and the same SDK works on Google Cloud in Phase 2.

- Put the key in a gitignored `.env` file (`GEMINI_API_KEY=...`), and load it with `python-dotenv`.
- Model names and limits change often. List the models your key can use (`client.models.list()`) instead of guessing, and keep the model name in one place.
- Free-tier prompts may be used by Google to improve its models. That's fine for public podcasts, but don't type anything private into your app.

### Deliverables for Phase 1

See the [Phase 1 deliverables](#phase-1-deliverables) below.

---

## Phase 2: Deploy on Google Cloud

🎞️ Slides: [Phase 2: Firebase App Using GCP](../Slides/P1_Podcast_Search/Phase_2_Firebase_App_Using_GCP.md) and [Data: Laptop vs Cloud](../Slides/P1_Podcast_Search/Data_Laptop_vs_Cloud.md)

<img src="../Slides/images/phase2_architecture.svg" width="760" alt="Browser ⇄ Firebase Hosting ⇄ Cloud Function (Flask) ⇄ Vertex AI, Firestore and Gemini">

**No new features.** Phase 2 is the same app on the internet, and every hard problem of running in the cloud:

| Phase 1 (your laptop) | Phase 2 (Google Cloud) |
|---|---|
| `public/` served by Flask | `public/` on **Firebase Hosting**, unchanged |
| `python app.py` | a **Cloud Function** running the same Flask routes |
| `data/` files | **Firestore** documents |
| ChromaDB and MiniLM | Firestore **vector search** and **Vertex AI** embeddings |
| `GEMINI_API_KEY` in `.env` | **Secret Manager** |
| free | **real money**, so cost safety comes first |

**If you'll need it eventually, build it that way now.** You *could* copy ChromaDB and the MiniLM model into a container and deploy it quickly, but Phase 3 would make you undo all of it. A hack is built once and then undone once.

### Cost safety first

Dr. Fisher once ran half of a Google tutorial notebook. It had already started a Vertex AI Vector Search endpoint, which bills **every hour it exists**, used or not. Nobody ever queried it. Three months later the bill was **$1,832**. (Google refunded it after a month of support emails. Don't count on that.)

| Bills **by the hour**, used or not: **don't use** | Bills **by the use**: what we use |
|---|---|
| Vertex AI Vector Search endpoints | Cloud Functions that scale to zero |
| VMs (Compute Engine) | Firestore reads, writes and storage |
| Cloud SQL and AlloyDB instances | Vertex AI embedding calls |
| Functions with `min_instances` above 0 | Gemini calls |

A budget only **sends email**; it doesn't stop spending. So, **before anything that can cost money**:

<img src="../Slides/images/phase2_kill_switch.svg" width="800" alt="Budget → Pub/Sub topic → stop_billing function → billing unlinked">

1. Set a budget with email alerts.
2. Build a **kill switch**: the budget publishes the month's cost to Pub/Sub, and a small function unlinks billing from the project when the cost reaches 80% of the budget. Costs show up hours late, so stop early.
3. **Test the kill switch with fake budget messages** before you trust it.
4. Give your API's service account only the roles it needs (least privilege).

**Who pays:** Dr. Fisher has applied to the Google Cloud Teaching Credits Program for free student credits, but no answer has come yet. Until one does, **one person on each team puts a personal credit card** on the team's Google Cloud project (the Blaze plan). Your team splits the bill, and we'll close billing at the end of the quarter. Sorry! That's why we're so careful: a **$10 budget**, and a kill switch that stops billing at $8. A careful team spends a few dollars for the whole lab.

### Data and search in the cloud

- **Firestore** holds the podcasts, episodes, transcripts and chunks. Each chunk has its own embedding, and Firestore's vector search finds the nearest ones. See the [Data: Laptop vs Cloud](../Slides/P1_Podcast_Search/Data_Laptop_vs_Cloud.md) slides for how each file becomes documents.
- **Vertex AI embeddings** replace MiniLM. An API call means no model in your function, so it starts fast. Re-embedding everything costs money, so **test on a few episodes before the full backfill**.
- **The backfill** copies your local `data/` into Firestore. It should print an estimated cost and wait for a `yes`, and skip episodes that are already loaded. (Ours: about $3.40 for about 1,500 episodes.)
- **Firestore rules deny all client access.** Only your function reads the database. Never use "test mode."
- **Test locally first** with the Firebase Emulator Suite: Firestore and Functions on your laptop, for free.

### Deploy

- Your Gemini key goes in **Secret Manager** (`firebase functions:secrets:set GEMINI_API_KEY`).
- Hosting **rewrites** every `/api/**` request to your function, so the pages' URLs don't change.
- **Ask before anything that spends money or creates cloud resources.** Put that rule in your `CLAUDE.md` so Claude asks too.
- After you deploy, check **Billing → Reports** the next morning (it lags by up to a day), and keep a **cost log**: every paid step, its estimate and the real charge.

### Deliverables for Phase 2

Phases 2 and 3 share one Moodle quiz. See the [Phases 2 and 3 deliverables](#phases-2-and-3-deliverables) below.

---

## Phase 3: Keep it current

*(Slides coming.)*

<img src="../Slides/images/project1_phases_phase3.svg" width="900" alt="Phase 0 → Phase 1 → Phase 2 → Phase 3, with Phase 3 highlighted">

A new episode comes out. Your app should pick it up **by itself**. Once the pipeline runs, **Firestore is the source of truth**, not your laptop's `data/` folder.

- A **scheduled function** checks the feeds every day. A new episode with a feed transcript is chunked, embedded and **upserted** into Firestore (cents). One without a transcript is marked to be transcribed.
- **Whisper** transcribes the marked episodes: on your laptop (free, reading the list from Firestore), or as a Cloud Run job on a GPU (about $1 an hour while it runs, nothing when idle). New projects are often denied GPU quota at first, so plan on the laptop.
- You can also **start the pipeline by hand**, and see what it would do with a dry run.
- **A new podcast is data, not code:** add it to Firestore, and the next run picks it up with no redeploy.

### Deliverables for Phase 3

Phases 2 and 3 share one Moodle quiz. See the [Phases 2 and 3 deliverables](#phases-2-and-3-deliverables) below.

---

## Deliverables

Lab 1 has three Moodle quizzes, one per milestone.

### Phase 0 deliverables

Grading happens in Moodle. Each of you completes the Lab 1 Phase 0 quiz on Moodle, which records your grade. Complete it when **all** of these are true:

#### Team deliverable requirements

1. Someone on your team created your team's `<Term>-Search-Podcast-Transcripts-Team-<NN>` repo as a public repo in the CSSE417-AI-Apps org, added the `protect main` ruleset, and gave your team Write access. You cloned it, and so did everyone else on your team.
2. Your `CLAUDE.md` has the required course text, plus the project overview (the end goal, "not an agent," and the four phases), the data layout and the code layout. It was merged through a PR that your teammates approved.
3. `data/podcasts.json` lists **3 or more podcasts** with **200 or more episodes** in total.
4. Your repo has a timestamped transcript in `transcripts/` for every one of those episodes. Some came from the feeds' VTT transcripts, and some came from running Whisper on the audio.
5. `phase_0_command_line_search/` has one script per stage (discover, download, transcribe, chunk, index, search). Each stage reads the previous stage's output, writes its own, and skips work that's already done, so a rerun only does what's new.
6. Your transcripts are committed. Audio, raw VTT files, chunks and the ChromaDB folder are gitignored and are not in the repo.
7. Your chunks are in ChromaDB in **at least 2 chunk sizes**, and the command-line search prints, for each result, the podcast, the episode, the similarity and a timestamp link that plays the audio at that moment. One episode doesn't fill the results: each episode appears once.

#### Individual contribution requirements

1. You personally ran the pipeline, `s1` through `s6`, all the way through on your own computer. Since your team doesn't commit the ChromaDB folder, each team member builds their own chunks and ChromaDB from the committed transcripts, and then runs the command-line search.
2. You personally set up Whisper and ran it to contribute transcripts to your team's repo. Your team assigned each team member at least 1 podcast to be responsible for. For your podcast, only you downloaded the `.mp3` files and ran Whisper to make its transcript files, and you committed them in a PR that was merged. (After that, when your teammates run the pipeline, it skips the work that's already done.)
3. You personally made at least one PR to your team's repo during Phase 0 that your teammates approved and that was merged, and you approved at least 2 of your teammates' PRs that were merged.

When all of these are true, mark **True** in the quiz.

### Phase 1 deliverables

Grading happens in Moodle. Each of you completes the Lab 1 Phase 1 quiz on Moodle, which records your grade. Complete it when **all** of these are true:

#### Team deliverable requirements

1. `phase_1_local_flask_app/` has a Flask app that answers only `/api/*` routes with JSON, and a `public/` folder of plain HTML, CSS and JavaScript pages (no server-side templates).
2. **Search page:** a search returns episode cards. Each card shows the podcast, the episode title, the date, a short description, and the best matching line with its timestamp. Clicking a card opens that episode's page.
3. **Episode page:** an audio player that starts at the matching moment, the full transcript (click a line to play from there), and the moments where the search question comes up.
4. **Gemini summary:** the episode page shows an AI summary built from the retrieved transcript excerpts (RAG), with timestamps you can click to play. The prompt text lives in prompt files, not in your Python code.
5. **Follow-up chat:** the user can ask follow-up questions about the episode. The server caps the question length, the number of follow-ups and the output tokens, and it never accepts conversation history from the browser.
6. **Visible prompt:** a "View full prompt" link (or a log) shows exactly what was sent to Gemini.
7. Your Gemini API key is in a gitignored `.env` file. No key or other secret is in the repo, in any branch or in the history.
8. Your team changed one thing in your prompt, asked 5 questions of your own before and after the change, and wrote in your `README.md` how the answers changed.

#### Individual contribution requirements

1. You personally ran the app on your own computer and used every page.
2. You personally made at least one PR to your team's repo during Phase 1 that your teammates approved and that was merged, and you approved at least 2 of your teammates' PRs that were merged.

When all of these are true, mark **True** in the quiz.

### Phases 2 and 3 deliverables

*(Coming soon.)*
