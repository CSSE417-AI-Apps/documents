# Lab 2: Search Your Own Corpus

## Overview

In Lab 1 we built a website together in class to search podcast transcripts and ask questions about them. In Lab 2 your team builds the same kind of site **on your own, outside of class**, for a different kind of text. Class time during Lab 2 goes to Lab 3, which we build together.

Choose one of these:

- **Song lyrics:** one or more artists' catalogs
- **Books:** a series, an author's complete works, or a genre collection
- **TV shows or movies:** scripts or subtitles for one or more series or film franchises
- **YouTube videos:** a channel's lectures, talks or tutorials (you can't run Whisper on YouTube videos, but you might be able to get the transcripts another way)
- **Rose-Hulman courses:** course descriptions from the [course catalog](https://catalog.rose-hulman.edu/catalog/courses/), plus any syllabus information you can collect
- Something else that is a large body of text people would want to search

The pipeline is the one you already know: get the text, chunk it, embed the chunks into a vector database, then build a website with search and RAG answers from Gemini. It's still **not** an agent: your code decides what to retrieve, and each answer is one stateless model call.

The interesting part is what *doesn't* carry over from podcasts. A song is shorter than one podcast chunk. A novel has no timestamps. A script has speakers and scenes. You'll decide how to handle each of these, and explain why.

## Team and repo

- **Team size:** 3.
- **Repo name:** `<Term>-Search-<Corpus>-Team-<NN>`, using your team number and a short name for your source; for example `W2627-Search-Song-Lyrics-Team-03` or `W2627-Search-Star-Trek-Scripts-Team-05`. See [picking the repo name](../Guides/GitHub_New_Repo.md#1-pick-the-repo-name).
- Set up the repo with [Making a new repo](../Guides/GitHub_New_Repo.md): public, in the CSSE417-AI-Apps org, with `main` protected.
- Every change goes through [the PR workflow](../Guides/GitHub_PR_Workflow.md), with your teammates' approval.
- Reuse as much of your team's Lab 1 code as you like. That's the point: you already have a working pipeline. Say what you reused in your `README.md`.

## Learning objectives

By the end of this lab you should be able to:

1. Apply a retrieval pipeline (chunk, embed, search, RAG answer) to a new kind of data without step-by-step instructions.
2. Choose a chunking strategy that fits the structure of your source, and back up the choice with search results.
3. Use metadata (artist, album, author, chapter, season, episode, character, ...) to filter and display results.
4. Get text out of a messy source: scraping, parsing, or transcribing audio and video.
5. Handle copyright responsibly when the data isn't yours.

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

> [!CAUTION]
> **Copyright.** Your repo is public, and most lyrics, scripts and recent books are copyrighted.
> - **Never commit the corpus to your repo.** Add your local data folder to `.gitignore` on day one. Store the corpus however you choose; we recommend doing it the way you did in Lab 1.
> - Public-domain text (such as Project Gutenberg) is the safest choice. If you transcribe audio or video, use media that you own or that is freely available.
> - Your website should show **short excerpts** with a source citation (song, book and chapter, episode), not whole songs, chapters or scripts.
> - Follow each site's terms of use. Many lyrics and script sites forbid scraping.

## Requirements

Your website must let a user:

1. **Search** the corpus and see the best matching passages, each with where it came from (the metadata) and a way to jump to it.
2. **Filter** by at least one kind of metadata (for example, only one album, one book, or one season).
3. **Ask a question** and get an answer from Gemini that is grounded in retrieved passages and cites them.

Your repo's `README.md` must explain:

- What your corpus is, where it came from, and how big it is (items and chunks).
- How you turned it into clean text.
- Your chunking strategy: what you tried, what you picked, and **why**, with at least one example query where your choice made the results better.
- What was harder than with podcasts.

## Milestones

See the [course calendar](../README.md#calendar) for any due dates or milestone deliverables. Since none of it happens in class, plan your own schedule. A suggested order:

| Step | Description |
|---|---|
| 1. Proposal | Agree on your corpus, where the text comes from, its rough size, and your copyright plan. Write it in your `README.md`. |
| 2. Searchable corpus | Clean text, chunks and a vector database. Command-line search returns good results. |
| 3. Website | Search, filtering and RAG answers, deployed on Google Cloud. |
| 4. Wrap-up | `README.md` complete. |

## Deliverables

Grading happens in Moodle. Each of you completes the Lab 2 quiz on Moodle, which records your grade. Complete it when **all** of these are true:

1. Your team's `<Term>-Search-<Corpus>-Team-<NN>` repo is public in the CSSE417-AI-Apps org, with `main` protected.
2. No copyrighted corpus text is committed to the repo, in any branch or in the history.
3. Your website is deployed and a user can search, filter by metadata, and ask questions with cited answers.
4. Your `README.md` covers the corpus, how you got the text, your chunking strategy and why, and what was harder than podcasts.
5. You personally made at least one PR that your teammates approved and that was merged, and you reviewed at least 2 of your teammates' PRs that were merged.
6. Applied in your own way to your own data choice, your site has all the same features that Lab 1 had for podcasts (with flexibility where your data needs it).
