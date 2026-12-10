# CSSE 417 Course Plan (working notes)

Instructor-facing planning doc. It changes often, and students aren't expected to read it.

## Projects

Naming (decided Nov 30, 2026): the guided, canned assignments are **Labs** (`Labs/Lab_N_*.md`, 20%). "The project" is the **Self-Selected Team Project** (25%) in `LargerAssignments/`, alongside the **Friday Lecture** (5%). Renumbered Dec 7, 2026: Lab 2 is now Search Your Own Corpus (Lab 1's pipeline on a non-podcast source), and the CSSE120 AI TA moved to Lab 3. Lab 3 is a smaller canned lab like Lab 1; its weeks 6-10 timing is a placeholder.

- Friday Lecture: first slot Dec 11, last Feb 19 (no class Dec 18). Teams sign up by PR to the calendar, first come first served, no topic approval. Each team writes its own short quiz (not checked in); up to 3 quizzes that day, together worth the usual 10 points. Dr. Fisher grades and returns them. Slides in any format; optional check-in as `Slides/Friday_Lectures/W2627_Team_NN_Topic`.
- Team project: no scope limits (any AI topic, any platform), no approval, no real users required. Final presentations in Week 10, not finals week. Milestone dates TBD.

### Lab 1: Search Podcast Transcripts website (first lab; gets students started with AI tools)
- Renamed from "Podcast Agent" (Nov 30, 2026): Lab 1 has no agent. It is stateless RAG: our code retrieves chunks, then one prompt to Gemini. Agents (model chooses tools) are Lab 3.
- Each team picks 3 or more podcasts (hundreds of episodes in total; mix shows whose feeds publish VTT transcripts with audio-only shows that need Whisper).
- They build a vector database from their transcripts.
- They build a website that lets people search the podcasts and ask questions about them (RAG answers).
- Platform: GCP / Vertex AI / Gemini.
- The implementation lives in a separate repo; this repo holds only the instructions.
- Lab doc rewritten Dec 10, 2026: a map of the four phases that links to the slide decks (and reuses their images from `Slides/images/`), with every deliverable gathered at the bottom.
- Grading (decided Dec 10, 2026): three Moodle quizzes, one per milestone: Phase 0, Phase 1, Phases 2 and 3. Their source text is in the private `notes` repo (`Deliverables/`). Each quiz has team requirements and individual requirements.
- Whisper (decided Dec 10, 2026): each team member owns at least 1 podcast. Only that person downloads its audio and runs Whisper, then merges the transcripts. Every member also runs `s1` → `s6` on their own computer, because ChromaDB isn't committed.
- The Chunk and Rank Challenge is decoupled from Lab 1 (Dec 10, 2026). The Lab 1 doc only gives its big picture and a link. The Phase 0 "5 questions + misses" work moved to the challenge.
- To-do:
  - Copy the Phases 2 and 3 deliverables into the lab doc after review.
  - Copy the split Chunk and Rank deliverables into its doc.
  - Write Phase 3 slides, then check that quiz's Phase 3 items against them.
  - Change "2+ podcasts" to "3+" in the instructors' team repo's two `CLAUDE.md` files.
  - Decide whether "at least one podcast without transcripts" in the lab doc should become "one per team member," now that every member runs Whisper.

### Lab 2: Search Your Own Corpus (started Dec 7, 2026)
- Student doc: [Lab_2_Search_Your_Own_Corpus.md](Labs/Lab_2_Search_Your_Own_Corpus.md). Linked from the calendar (Day 5) and the Quick Links.
- Same idea as Lab 1 (vector DB + search + RAG website), on a non-podcast source: song lyrics, books, or TV/movie scripts. Teams of 3.
- Decided Dec 7, 2026:
  - Lab 1 is built together in class; Lab 2 is done entirely outside class. It runs in Weeks 4-5, due Friday of Week 5, overlapping the start of Lab 3 (which is done together in class). Exact timings still to be set.
  - Some Whisper transcription is preferred but not required.
  - Teams may reuse their Lab 1 code freely.
- The learning is in what *doesn't* carry over from podcasts: getting the text (some sources need transcribing), chunking that fits the source (verse, paragraph, scene), metadata and filters, and what "jump to the moment" means without timestamps.
- Copyright matters more here than in Lab 1: lyrics and scripts are copyrighted and student repos are public. The doc steers teams to public-domain or self-transcribed text, keeps the corpus out of git, and asks for short excerpts with attribution on the site.
- Decided Dec 10, 2026 (doc rewritten to match, awaiting review):
  - Same phases as Lab 1, but **no Phase 3**: Lab 2 ends with a deployed site loaded once by the backfill. The scheduled pipeline is Lab 1 only.
  - Three Moodle quizzes: Phase 0, Phase 1, Phase 2. Their source text is in the private `notes` repo (`Deliverables/`). The proposal is part of the Phase 0 quiz.
  - Copyright rule: don't commit copyrighted text, because the repo is public and connected to Rose-Hulman. Otherwise commit clean text the way Lab 1 commits transcripts. Copyrighted text is gitignored; teammates rebuild it with the committed scripts.
  - Each teammate owns part of the corpus (like owning a podcast's Whisper run in Lab 1).
  - Teams need a `CLAUDE.md`, adapted from Lab 1's, in a new repo made with the New Repo guide.
  - Payment is the same as Lab 1: if the teaching credits don't come through, each team splits its bill, and billing is closed at the end of the quarter.
- Open questions:
  - Same teams as Lab 1?
  - Should a retrieval eval set (the Phase 0 "misses" list) be required here, as a bridge to Lab 3's evals?

### Lab 3: CSSE120_AI_TA (draft instructions written Nov 11, 2026; was Lab 2 until Dec 7)
- Student docs: [Lab_3_CSSE120_AI_TA.md](Labs/Lab_3_CSSE120_AI_TA.md), plus a [help policy template](Labs/Lab_3_Help_Policy_Template.md), an [evaluation guide](Labs/Lab_3_Evaluation_Guide.md), and a [pilot guide](Labs/Lab_3_Pilot_Guide.md). Not yet linked from the calendar.
- Tentative schedule: was Weeks 6–10 (M1 Week 6 → M6 Week 10). Now that Lab 2 (outside class, Weeks 4-5) overlaps Lab 3 in class, Lab 3 starts around Week 4, so Lab 1 has to finish by about the end of Week 3. Rework the milestone weeks and confirm before putting it on the calendar.
- Dr. Fisher to-dos before launch:
  - Collect the CSSE120 corpus (slides, readings, homework specs, solutions, unit tests) and put it in a **private** GCS bucket that the students' projects can read. Student repos are public, so solutions must never be committed.
  - Choose the pilot homework, and make the buggy starting files for it.
  - Recruit CSSE120 volunteers for the pilot (through the CSSE120 instructors). Check whether Rose-Hulman needs any approval for collecting chat logs and surveys from students in another course.
  - Fill in the TODO links (bucket name, support resources, learning center).
  - Build a quick reference prototype over break, to test the scope and the timing of each milestone.
- Load in the course material from CSSE120 (lectures, homeworks, etc.).
- Design and build an AI TA bot that CSSE120 students can use freely.
- The bot limits how much it helps and uses sound learning techniques (hints, Socratic questions), so it doesn't hand out solutions.
- Ways it builds on Lab 1, rather than repeating it:
  - Guardrails and a help policy (how much help is too much?)
  - Evals: a test set of student questions, including attempts to get the bot to give away the answer
  - Possibly agentic tools, such as running or checking student code
  - Production concerns: Rose-Hulman login, rate limits and cost caps, logging and privacy
- Decisions so far:
  - Proof of concept only. Dr. Fisher will talk to the CSSE120 instructors, but nobody expects them to adopt it.
  - Pilot: CSSE120 students work through a *prior* homework with the bot as a guided exercise (no live coursework, so no integrity risk).
  - Labs 1 and 2 are the retrieval labs. Lab 3 is about agent behavior and evaluation.
- Draft architecture:
  - Course knowledge: try long context (load the whole CSSE120 corpus into Gemini with context caching) instead of RAG. This contrasts with Lab 1, and the question "RAG vs. long context, when?" is a lesson on its own.
  - Help policy as an explicit hint ladder: (0) ask what they've tried → (1) Socratic question → (2) point to the relevant lecture/concept → (3) a worked example on a *different* problem → never the solution. The bot tracks which level each student is on.
  - The bot sees the instructor solutions (hidden from students) so it can find the student's actual bug.
  - Output guardrail: a second check (LLM judge and/or similarity to the solution code) blocks any reply that leaks the solution.
  - Agent tools: run the student's code in a sandbox, run the unit tests, look up a lecture or slide.
  - Framework: probably Google ADK on GCP (fits the Vertex/Gemini platform).
  - Evals: simulated students (an LLM playing a confused student, a lazy student, a jailbreaker) chat with the TA. An LLM judge scores each chat for leaks, correctness, and helpfulness. Then the human pilot plus a survey.
- Draft milestones: (1) help policy doc + test set → (2) baseline bot (long context + system prompt) → (3) hint ladder + guardrail → (4) tools → (5) automated eval report → (6) pilot with CSSE120 students + final report
- Still open: one shared bot vs. one per team; which CSSE120 materials and homeworks to load

### Chunk and Rank Challenge (started Dec 9, 2026)
- Student doc: [ChunkAndRankChallenge.md](LargerAssignments/ChunkAndRankChallenge.md) (marked DRAFT). Linked from the Quick Links and from Dec 17 and 18 on the calendar (the asynchronous activity, still to be written).
- Repo: [Chunk-and-Rank-Challenge](https://github.com/CSSE417-AI-Apps/Chunk-and-Rank-Challenge), for the queries, corpus list, submissions, scoring code and a local Flask leaderboard. Its `CLAUDE.md` is the full implementation spec; the code isn't built yet.
- Builds on Lab 1 Phase 0. Teams' code goes in a `chunk_and_rank_challenge/` folder of their Lab 1 repo (no new repo). Every team searches *Tech Won't Save Us* (about 370 episodes) for the same 5 questions. Each team's humans submit a top 5 per question (the gold standard), and its system submits a top 10 (the run). Runs are scored with NDCG@10 (pytrec_eval) against the other teams' pooled picks: rank points 5 to 1, summed, with the scored team's own picks left out. Team 01 judges too, and its unchanged Lab 1 search is the baseline.
- It gives every team a shared retrieval eval set, which bears on Lab 2's open question above.
- Decided Dec 9, 2026:
  - Corpus cutoff: one week before the gold-standard deadline, then frozen.
  - Team 01 judges like any team, and its run is the baseline.
  - A question is scored once 2 teams have judged it.
  - Dates go on the calendar, not in the doc.
  - The challenge is scored on a leaderboard, but the doc says nothing about score and grade: it's for fun.
  - Two surprise questions, held back and added after the final runs, to show overfitting. Their text stays out of the public repos until then.
- The two surprise questions were drafted Dec 9, 2026 in the private `notes` repo (`ChunkAndRankChallenge/`). Never put their text in a public repo before release.
- Still open: dates (Lab 2 already fills Weeks 4-5 outside class).
- Planned Dec 10, 2026:
  - **Presentation day:** each team presents its Chunk and Rank work. On the calendar as a placeholder on Day 18 (Thu Jan 14, Week 5). Add it to the student doc (milestones and maybe deliverables) once the format is set.
  - **Asynchronous activity for Dec 17 and 18** (no physical class): an extensive lecture Dr. Fisher will write in a separate session. Both days on the calendar say "details coming soon."

### Later projects
- TBD

## Weekly topic outline
- TBD (39 meetings: see CLAUDE.md for the date structure)

## Git and GitHub policy (decided Nov 2026)
- Every project is team work: teams of 3 (2 at minimum). There are no solo assignments, so every PR has a teammate who can review it.
- All code lives in a **public** repo in the [CSSE417-AI-Apps](https://github.com/CSSE417-AI-Apps) org. No GitHub Education or paid plan; public repos get rulesets for free.
- Repo names follow `<Term>-<Project-Name>-Team-<NN>`, optionally with a team name at the end (e.g. `W2627-Git-Workflow-Team-03`, `W2627-Search-Podcast-Transcripts-Team-01-Jarvis`). Team numbers are assigned: Dr. Fisher creates org teams `W2627 Team 01`–`09` (Team 01 is the three instructors) and invites students onto them.
- `main` is protected by a per-repo ruleset that each team creates: PR required, 2 approvals (1 for a two-person team), conversations resolved. Stale approvals are **not** dismissed, so students can push fixes to a PR without restarting reviews. Starting strict on purpose; easier to relax later. Students are repo admins and are trusted not to turn it off (spot-check). Students do this in [GitHub_New_Repo.md](Guides/GitHub_New_Repo.md).
- Humans commit, push and open PRs in GitHub Desktop. Claude Code may resolve conflicts and use read-only git. This is enforced with words (each repo's `CLAUDE.md`), not `.claude/settings.json` deny rules, for now.
- GitHub MCP: read-only fine-grained token (resource owner: the student, "Public repositories"), so no org token-approval step for Dr. Fisher. Claude **drafts** review comments; students post them. Consider loosening this after Lab 1.
- Lab 0 (git workflow) introduces all of this. It also collects podcast proposals for Lab 1.

### One-time org setup (Dr. Fisher)
- Invite students by GitHub username, taken from the team sign-up spreadsheet on Moodle.
- Org **Settings → Member privileges**: allow members to create **public** repositories; base permission **No permission**. Public repos are readable by everyone anyway, and this keeps any private instructor repo in the org hidden from students.
- `documents`: every student team gets **Write** so students can improve course docs (Lab 0, Part 6: one small PR each, reviewed and merged by teammates, no instructor approval). Needs a ruleset on `documents` (PR + 1 approval) with **Organization admin** on the bypass list, so Dr. Fisher can still push directly. Other instructor repos (demos, starter code) have no ruleset. Solutions live outside the course org, in one private repo under Dr. Fisher's personal account, with a folder per project.
- Next year: same org; the term prefix (`W2728`, ...) and new `W2728 Team NN` org teams keep years apart.

## Open decisions
- Grading breakdown
- Google Cloud Teaching Credits: applied several times, no answer yet. Decided Dec 10, 2026: until credits come through, one student per team puts a personal credit card on the team's project (Blaze), with a $10 budget and the kill switch at $8. Lab 1 Phase 2 says so under "Who pays."
