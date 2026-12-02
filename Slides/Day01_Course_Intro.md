---
marp: true
paginate: true
---

<!-- _class: lead -->

<img src="../images/csse417_banner.svg" width="900" alt="CSSE 417: Designing and Building AI Systems, Rose-Hulman, Dr. Fisher">

## Course Introduction

<!-- Speaker notes go in HTML comments like this one. GitHub hides them. -->

---

## Today

1. What this course is about
2. A live demo: where AI shows up in one app (Lab 1)
3. How the prompt shapes the answer
4. The Self-Selected Team Project and the Friday Lectures
5. Syllabus (in Moodle) and Daily Quiz 01
6. Team sign-up (teams of 3)
7. Introductions

---

## What this course is about

You've built apps for the web, iOS, Android, and Flutter.

**In this course we build apps the same way, but now they have AI features.**

- Build real AI applications with modern agentic frameworks
- Work through the full lifecycle: problem → architecture → deployment → evaluation
- Use AI tools to help write the code
- Platform: Google Cloud (GCP), Vertex AI, and Gemini

<!--
Frame it with courses they've already taken: same kind of app, new kind of feature.
-->

---

## Live demo: Search Podcast Transcripts

[search-podcast-transcripts.web.app](https://search-podcast-transcripts.web.app/)

One ordinary-looking web app uses AI in **8 places**, from only **3 models**:

| Model | Job | Used for |
|---|---|---|
| **1. Speech to text** (Whisper) | Audio → timestamped transcript | 1 place |
| **2. Embeddings** (MiniLM locally, `gemini-embedding-001` in the cloud) | Text → a vector that represents its meaning | 6 places |
| **3. Generative LLM** (Gemini) | Prompt → written reply | 2 places (RAG + follow-ups) |

<!--
Check that the live site works before class.
Model 2 does most of the work: 6 of the 8 places.
-->

---

## Preparation: once per episode

1. **Whisper** (model 1): turn the audio into a timestamped transcript of short lines (skipped if the feed already publishes a transcript)
2. **Build the vector database** (model 2): cut each transcript into ~1,000-character chunks (about a minute of talk) and store a vector for each one

<!--
Chunks overlap by 150 characters. Only chunks are stored as vectors, not lines.
ChromaDB on disk for Phases 0 and 1; Firestore with a vector index in the cloud.
-->

---

## The search page

3. **Vector search, all episodes** (model 2): embed the question, find the 80 closest chunks, keep the best one per episode → **8 result cards**
4. **Best line** (model 2 + numpy): embed the ~10 lines inside each card's chunk and keep the closest one. That line is the quote and the timestamp you can play.

<!--
A 1,000-character chunk is too long to quote, and its start time can be a minute
away from the good part. So we narrow each chunk to its best line on the fly.
The "N moments" count on a card = how many of the 80 chunks came from that episode.
-->

---

## The episode page

5. **Vector search, this episode only** (model 2): the 6 best chunks are the **moments**
6. **Best line per moment** (model 2 + numpy): the ticks on the timeline and the highlighted transcript lines
7. **RAG** (model 3): Gemini answers using the system prompt, the moments plus their neighboring chunks, nearby episode titles, and your question
8. **Follow-ups** (model 3): the whole conversation is resent every time (Gemini remembers nothing), with fresh retrieval for the new question

<!--
RAG = Retrieval-Augmented Generation: *we* retrieve the relevant text,
and the model writes a reply grounded in it. Any [mm:ss] in the reply becomes a play button.
-->

---

## Whoever writes the prompt slants every answer

The app shows the **full prompt** next to every reply. Let's read it.

- The system prompt makes Gemini a **librarian, not an answer machine**
- It tells you *where to listen and why*, not what the answer is
- It points to at most 3 moments and limits Gemini to the episode material

**Discuss:** Is that the right choice? Who benefits? Why show the prompt at all?

<!--
A deliberate choice to send people to the original voices instead of replacing
them with a summary. Prompts are a design decision with ethical weight.
Showing the prompt is one way to be honest about it. Give this discussion real time.
-->

---

## Lab 1: Search Podcast Transcripts

You'll build that app, in phases:

- Pick 3 or more podcasts
- Build a vector database from their transcripts
- Build a website to search them and answer questions about them (RAG)
- Deploy it on GCP

Details: [Lab 1 instructions](../Labs/Lab_1_Search_Podcast_Transcripts.md)

---

## Self-Selected Team Project

- Your team designs and builds its own AI app over the term
- The same full lifecycle: problem → architecture → deployment → evaluation

Details: [Self-Selected Team Project](../LargerAssignments/SelfSelectedTeamProject.md)

---

## Friday Lectures (5%)

- Each lab team teaches the class for **15 minutes** about an AI tool or topic **they** want to learn
- Include a live demo, an activity, and your own short quiz
- Fridays from Week 2 through Week 10, up to 3 teams per day
- Sign up with a **pull request to the calendar**: first come, first served, no approval needed

Details: [Friday Lecture](../LargerAssignments/FridayLecture.md)

---

## Syllabus and Daily Quiz 01

- Syllabus: in Moodle
- **Daily Quiz 01:** we'll fill it in together when we get to daily quizzes

<!--
Print Daily Quiz 01 ahead of time. Hand it out when the syllabus reaches daily quizzes.
-->

---

## Team sign-up

- **All work in this course is team work**
- Teams of 3
- Sign up today, so teams exist before Lab 0

<!--
After class: add the students to their GitHub org teams from the sign-up.
-->

---

## Introductions

- Name
- Year
- Major
- Hometown (wherever you consider home)
- Something interesting about you

<!--
Leave room for this. It got cut for time in W2627.
Tell them what you want, then do it yourself, then it's their turn.
-->

---

## About Me

**Dave Fisher**

- Student at Rose from 1996 to 2000
- Graduated in Mechanical Engineering, with a minor in Computer Science
- PhD at Stanford, with the goal of coming back to teach at Rose

A few fun facts:

- I have four kids
- In '96, when I first sat down on the couch of my RA in BSB, my RA was Erik Hayes
- After graduating from Rose in 2000, I rode a bicycle across the country, from Oregon to Virginia

---

## Your Turn

<img src="images/your_turn_intro.svg" width="300" align="right" alt="A cartoon person pointing at themself, surrounded by question marks">

- Name
- Year
- Major
- Hometown (wherever you consider home)
- Something interesting about you

---

## Next time

- The Git workflow for this course
- Lab 0: Git Workflow ([instructions](../Labs/Lab_0_Git_Workflow.md))

See the [course calendar](../README.md) for dates.
