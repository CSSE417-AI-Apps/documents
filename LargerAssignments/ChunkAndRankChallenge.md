# Chunk and Rank Challenge

> **DRAFT.** These instructions are still being written.

**Team:** your lab team. **Your code:** a new folder in your team's Lab 1 repo. **Your submissions:** pull requests to the [Chunk-and-Rank-Challenge](https://github.com/CSSE417-AI-Apps/Chunk-and-Rank-Challenge) repo.

## Overview

At the end of Lab 1 Phase 0, you tried two chunk sizes on 5 questions of your own and decided which one won by reading the results. That's how most people "evaluate" search: they eyeball it. In this challenge, we **measure** it.

Every team searches the same podcast, *Tech Won't Save Us*, for the same 5 questions. Your team plays two roles:

1. **Judges.** As humans, you pick the 5 best episodes for each question. Every team's picks are pooled into the **gold standard**.
2. **Builders.** Your search system ranks the 10 best episodes for each question. That ranking is your **run**. A leaderboard scores it against the other teams' picks with **NDCG@10**, a standard metric for evaluating search.

Then make your system better: chunking, embedding models, keyword and hybrid search, query rewriting, reranking. You'll see every change on the leaderboard.

**Team 01 is the instructors.** Our run is the Lab 1 Phase 0 search, unchanged (`all-MiniLM-L6-v2`, 1000-character chunks, best chunk per episode). That's the baseline to beat.

## Team and repo

- **Team size:** 3, your lab team.
- **Your code:** a new `chunk_and_rank_challenge/` folder in your team's Lab 1 repo (`<Term>-Search-Podcast-Transcripts-Team-<NN>`). It reuses Lab 1's data but keeps your challenge work separate from the in-class Phase 0 code:

  ```text
  data/tech-wont-save-us/          episodes.json and transcripts/ from your Lab 1 s1–s3, as usual
  phase_0_command_line_search/     the in-class work: leave it alone
  chunk_and_rank_challenge/
    README.md                      your experiment log
    s4_chunk.py                    your own chunking (start from a copy of Phase 0's)
    s5_index.py                    your own index
    s6_search.py                   your own search: a question in, ranked episodes out
    s7_make_run.py                 writes runs/<experiment>/run_query1.json … run_query5.json
    runs/<experiment>/             one folder per experiment (commit them: they're tiny)
    data/                          your chunks and indexes (add this folder to .gitignore)
  ```

  That layout is a starting point. Rename, change or add scripts as you need (a BM25 index, a reranker), and follow Lab 1's rules for what to commit.
- **Repo for your submissions:** the shared [Chunk-and-Rank-Challenge](https://github.com/CSSE417-AI-Apps/Chunk-and-Rank-Challenge) repo. Your team owns two folders in it: `GoldStandard/Team<NN>/` and `RunSubmission/Team<NN>/`.
- Every change, in both repos, goes through [the PR workflow](../Guides/GitHub_PR_Workflow.md), with your teammates' approval.

## Learning objectives

By the end of the challenge you should be able to:

1. Explain how search is evaluated: relevance judgments, runs, and the metrics P@k, MRR and NDCG@k. Compute NDCG by hand.
2. Build a gold standard as a human judge, and describe how much human judges disagree.
3. Improve a retrieval pipeline with evidence: change one thing, measure it, keep what helps.
4. Compare chunking strategies, embedding models, and keyword, hybrid and reranking approaches on the same test set.
5. Recognize overfitting to a small test set.

## Milestones

See the [course calendar](../README.md#calendar) for the due dates.

| Milestone | What's merged in the challenge repo |
|---|---|
| 1. Gold standard | Your team's 5 gold-standard files |
| 2. First run | Any run at all. Your Lab 1 search, unchanged, is fine: it proves your pipeline works end to end. |
| 3. Final run | Your best run, and its `about.json` |
| 4. Surprise questions | After the final run deadline: your runs and gold standards for [two new questions](#two-surprise-questions) |

You can update your run as often as you like until the final deadline. The leaderboard always uses what's merged on `main`.

## The data

### The corpus

[*Tech Won't Save Us*](https://techwontsave.us/) is a weekly interview show, hosted by Paris Marx, that takes a critical look at the tech industry, AI included.

- The official list of episodes is [`corpus/episodes.json`](https://github.com/CSSE417-AI-Apps/Chunk-and-Rank-Challenge/blob/main/corpus/episodes.json): about 370 episodes and 340 hours of audio. It holds every episode published through **Jan 1, 2027**, minus a few duplicates (re-releases and short previews of full episodes, listed in `corpus/excluded.json`). Until that cutoff we may add new episodes to it, so pull the challenge repo now and then. After the cutoff, the list is frozen. It's in the same format as your Lab 1 `episodes.json`.
- Episodes are identified by their **guid**, the id from the podcast's RSS feed, such as `Buzzsprout-3471391`. Your Lab 1 `episodes.json` already has it. Two formats appear in this feed (`Buzzsprout-…` and long hex ids like `0a804580-…`). Treat them as plain strings.
- **Get the text with your Lab 1 pipeline.** If *Tech Won't Save Us* isn't one of your Lab 1 podcasts, add it to `data/podcasts.json` (folder name `tech-wont-save-us`, feed `https://rss.buzzsprout.com/1004689.rss`) and run s1–s3. The feed publishes a VTT transcript for all but one episode, so this takes minutes, not hours. The one exception needs Whisper (about an hour of audio), or you can skip it.
- **Index exactly the corpus.** The feed keeps adding episodes after the cutoff, so filter your episodes to the guids in `corpus/episodes.json`.

### The five questions

These are in [`queries.json`](https://github.com/CSSE417-AI-Apps/Chunk-and-Rank-Challenge/blob/main/queries.json). Your system must use each question **exactly as written**.

**Q1. AI and the environment** (`query1`)
> How big of a concern is AI usage to the environment? Based on my fairly heavy use of Claude to code, is that as bad as driving a car, say, 15 miles every day? I don't really know the impact of my usage. Can you help me find a podcast that will explain to me why I might change my behavior due to water or power usage?

**Q2. The cost of the AI boom** (`query2`)
> How much money does it cost to train and run today's AI models, and how fast is that spending escalating? Who is paying for all the chips and data centers, and is it a bubble that could pop? Find me a podcast to explain it to me.

**Q3. Will AI take my job?** (`query3`)
> I'm a computer science student. Will AI tools that write code take away software engineering jobs, or is that just hype? Find me a podcast that explains what AI automation really does to workers and what it could mean for my career.

**Q4. AI and my learning** (`query4`)
> Is it ethical to use Claude or ChatGPT to do my homework, write my code, or review my teammates' pull requests for me? Does relying on AI like that hurt my learning? Find me a podcast that will help me think it through.

**Q5. Do LLMs understand?** (`query5`)
> Do large language models like ChatGPT actually understand what they're saying, or are they just predicting the next word? Why do they confidently make things up, and how much should I trust what they tell me?

The questions are long and personal on purpose, because that's how people really ask. Some details (Claude, pull requests, driving 15 miles) describe the asker's situation, not topics the show covers. Your judges and your system both have to find what the person actually needs.

### Two surprise questions

After the final run deadline, we'll add **two new questions** that nobody has seen to `queries.json` (`query6` and `query7`). Your final system answers them **unchanged**: the same code, at the commit your `about.json` links to. Then your team judges them like the others. The leaderboard shows your mean on the five public questions and, separately, on the two surprise questions. If a system only works for the five, it will show.

## Part 1: The gold standard (humans decide)

### What to submit

For each question, your team's **5 best episodes, best first**, as a JSON list of guids:

```text
GoldStandard/Team<NN>/gs_query1.json
GoldStandard/Team<NN>/gs_query2.json
...
GoldStandard/Team<NN>/gs_query5.json
```

```json
[
  "Buzzsprout-10000001",
  "Buzzsprout-10000002",
  "00000000-0000-0000-0000-000000000003",
  "Buzzsprout-10000004",
  "Buzzsprout-10000005"
]
```

(Those are fake guids.) Exactly 5, all different, all from the corpus. **No comma after the last guid**: JSON doesn't allow one. You may add a `notes.md` with a line per pick explaining why you chose it and where in the episode the answer is. The scorer doesn't read it, but it helps your team agree.

### How to judge

1. **Picture the person asking.** For each question, write down what a great answer episode would give them.
2. **Find candidates.** Use any tools you like, AI included: your Lab 1 search with several phrasings, `grep` on the transcripts, the titles and descriptions in `corpus/episodes.json` (the leaderboard's Corpus page searches them for you), or the show's website. Make a shortlist of about 10 per question.
3. **Read or listen.** For each candidate, read the transcript around the matching moments, or listen to those minutes. Titles mislead in both directions: a perfect discussion can hide in an episode whose title is about something else.
4. **Rank on your own, then together.** Each teammate ranks their top 5, then the team meets and agrees on one order. The disagreements are the interesting part: talk them through.

What makes an episode relevant? Send the asker to the episode that answers their question best. One that spends real time on it beats one with a passing mention, but the whole episode doesn't have to be about it. Judge whether it **addresses the question**, not whether you agree with the guests.

### Rules for judging

- **Humans decide.** Use any tools you like, AI included, to find, summarize and compare candidates. But the final 5 and their order must be your team's own choice, not an AI's ranking copied in. The point of a gold standard is human judgment.
- Read or listen to the relevant part of every episode you pick.
- **Don't look at other teams' gold standards until yours is merged.** A consensus is only as good as its judges are independent.

## Part 2: Your run (your system)

### What to submit

For each question, your system's **10 best episodes, best first**, plus an `about.json`:

```text
RunSubmission/Team<NN>/run_query1.json      10 guids, best first
...
RunSubmission/Team<NN>/run_query5.json
RunSubmission/Team<NN>/about.json
```

```json
{
  "team_name": "Night Owls",
  "method": "Sentence chunks of ~800 characters; e5-base embeddings; best chunk per episode",
  "code": "https://github.com/CSSE417-AI-Apps/W2627-Search-Podcast-Transcripts-Team-05/tree/3f2c1ab/chunk_and_rank_challenge"
}
```

- `method`: one line, shown on the leaderboard so the class can see what worked.
- `code`: a link to your `chunk_and_rank_challenge/` folder at the commit that produced the run.
- `team_name`: optional.

Your code should write the run files itself. Roughly:

```python
import json

for query in json.load(open("queries.json")):        # the challenge repo's queries.json
    guids = search_episodes(query["text"])[:10]       # your system: 10 different episodes, best first
    with open(f"runs/my_experiment/run_{query['id']}.json", "w") as f:
        json.dump(guids, f, indent=2)
```

### Rules for runs

- **One system, five questions.** The same code and settings for every question, with the question text exactly as written. No per-question tuning, no special cases.
- **Your code writes the files.** No hand edits, no hard-coded guids.
- **Never feed the gold standard into your system:** don't boost the picked episodes, train on them, or use them as examples in a prompt. Comparing your experiments with `score.py` is fine, since that's what it's for, but read [Evaluate honestly](#evaluate-honestly).
- **LLMs and cloud APIs are allowed** inside your system (for example, to rewrite the question or rerank results), as long as they run automatically, with the same prompt for every question. Keep an eye on your Google Cloud credits.
- **Only corpus episodes**, and 10 different ones per question.
- **Surprise questions:** run your final code as it is. No changes after you've seen the questions.

## How scoring works

### From picks to points

Each team's gold picks earn points by rank: **#1 = 5, #2 = 4, #3 = 3, #4 = 2, #5 = 1.** An episode's points from all the judging teams are added up. That total is its **relevance**: the more teams that picked it, and the higher they ranked it, the more it's worth. Every team gets the same voting power (15 points per question).

For example, suppose three teams judged a question (the letters stand for episodes):

| Team | #1 (5 pts) | #2 (4) | #3 (3) | #4 (2) | #5 (1) |
|---|---|---|---|---|---|
| Team 02 | A | B | C | D | E |
| Team 03 | B | A | F | C | G |
| Team 04 | A | C | B | H | D |

The pooled relevance is **A 14, B 12, C 9, D 3, F 3, H 2, E 1, G 1**. Every other episode is 0.

### NDCG@10

NDCG@10 asks how close your top 10 is to the best possible top 10:

1. Each episode in your top 10 earns its points, **discounted by its position**: points / log₂(position + 1). Position 1 counts in full, position 3 counts half, position 10 counts 29%.
2. Add them up. That's the **DCG@10** (discounted cumulative gain).
3. Do the same for the **ideal** top 10: every pooled episode, sorted by points. That's the **IDCG@10**.
4. **NDCG@10 = DCG@10 / IDCG@10.** 1.0 is perfect. 0 means no judge picked any of your 10.

Say your run is `B, X1, A, F, X2, C, X3, E, X4, X5` (the X's are episodes nobody picked):

| Position | Episode | Points | Discount 1/log₂(pos + 1) | Points × discount |
|:---:|:---:|---:|---:|---:|
| 1 | B | 12 | 1.000 | 12.000 |
| 2 | X1 | 0 | 0.631 | 0 |
| 3 | A | 14 | 0.500 | 7.000 |
| 4 | F | 3 | 0.431 | 1.292 |
| 5 | X2 | 0 | 0.387 | 0 |
| 6 | C | 9 | 0.356 | 3.206 |
| 7 | X3 | 0 | 0.333 | 0 |
| 8 | E | 1 | 0.315 | 0.315 |
| 9 | X4 | 0 | 0.301 | 0 |
| 10 | X5 | 0 | 0.289 | 0 |
| | | | **DCG@10** | **23.81** |

The ideal order is A, B, C, D, F, H, E, G: 14 + 12(0.631) + 9(0.500) + 3(0.431) + 3(0.387) + 2(0.356) + 1(0.333) + 1(0.315) = **29.88**. So **NDCG@10 = 23.81 / 29.88 = 0.797**. Moving A up one place, ahead of the miss X1 (`B, A, X1, …`), would raise it to 0.858. Order matters.

The scorer uses [pytrec_eval](https://github.com/cvangysel/pytrec_eval), a Python wrapper for `trec_eval`, the standard tool in information retrieval research. This reproduces the example:

```python
import pytrec_eval    # pip install pytrec-eval-terrier

qrel = {"query1": {"A": 14, "B": 12, "C": 9, "D": 3, "F": 3, "H": 2, "E": 1, "G": 1}}
ranked = ["B", "X1", "A", "F", "X2", "C", "X3", "E", "X4", "X5"]
run = {"query1": {guid: float(len(ranked) - i) for i, guid in enumerate(ranked)}}

evaluator = pytrec_eval.RelevanceEvaluator(qrel, {"ndcg_cut.10", "recip_rank", "P.10"})
print(evaluator.evaluate(run))
# {'query1': {'recip_rank': 1.0, 'P_10': 0.5, 'ndcg_cut_10': 0.7968342955545881}}
```

If you use pytrec_eval in your own experiments, watch out for these:

- **Install `pytrec-eval-terrier`.** The older `pytrec_eval` package needs a C compiler. Both import as `pytrec_eval`.
- **Relevance must be an `int`.**
- **pytrec_eval ranks by score, not by list order.** It breaks ties by document id, so give every position its own score, as above.
- **Results are per question.** Average them yourself.

### Your own picks don't count for you

Your run is scored only against the **other** teams' gold standards ("leave-one-out"). In the example, if Team 03 submitted a run that was just its own 5 picks followed by 5 misses, it would score 0.890 if its own picks counted. Against Teams 02 and 04 alone, it scores 0.803. Since your own judgments can't raise your own score, there's no reason to vote for your system's favorites. Judge honestly.

### Your score

Your score is your **mean NDCG@10 over the five questions**. (The surprise questions get their own mean, shown next to it.) A missing or invalid run file scores 0 for that question. A question starts counting once at least 2 teams have merged gold standards for it.

The leaderboard also reports these, from the same judgments:

| Metric | What it asks |
|---|---|
| NDCG@5 | NDCG, but only your top 5 count |
| P@10 (precision) | What fraction of your 10 did at least one judge pick? |
| MRR (reciprocal rank) | 1 / the position of your first picked episode. Is the first good answer near the top? |
| MAP@10 | Average precision at each picked episode's position. It rewards putting all of them high. |
| Recall@10 | What fraction of the pooled episodes are in your 10? It can't reach 1 when more than 10 episodes were picked. |

Only NDCG uses the points: the others treat "picked by anyone" as relevant and everything else as not. [Weaviate's guide to retrieval metrics](https://weaviate.io/blog/retrieval-evaluation-metrics) explains each one with pytrec_eval examples. (It says pytrec_eval has no MRR. It does: `recip_rank`.)

## The leaderboard

Clone the challenge repo (in GitHub Desktop: **File → Clone repository**), then, in its folder:

```bash
python3 -m venv .venv              # Windows: python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py                      # then open http://127.0.0.1:8417
```

- **Leaderboard:** every team's mean NDCG@10 and its score on each question. Click a team to see its ranked episodes, each episode's points, and the picked episodes it missed.
- **Gold standard:** the pooled picks for each question, and how much the teams agreed.
- **Corpus:** search the episodes by title and description, and copy guids for your gold files.
- **Update:** re-scores whatever is in the folder. To get the other teams' newest submissions, **Fetch** and **Pull** in GitHub Desktop first.

From the command line:

```bash
python validate.py --team 05       # check your team's files before you open a PR
python score.py                    # the leaderboard, in the terminal
python score.py --team 05 --run ../W2627-Search-Podcast-Transcripts-Team-05/chunk_and_rank_challenge/runs/bm25_500 ../W2627-Search-Podcast-Transcripts-Team-05/chunk_and_rank_challenge/runs/hybrid
```

The last command is your experiment loop. It scores run folders from **your Lab 1 repo** exactly as your official run would be scored (leave-one-out for your team), side by side, without submitting anything. Keep each experiment's run files in its own folder under `chunk_and_rank_challenge/runs/`.

## Submitting

Submissions are pull requests to the challenge repo. The loop is the usual one from [the PR workflow](../Guides/GitHub_PR_Workflow.md):

1. In GitHub Desktop, switch the challenge repo to `main`, then **Fetch origin** and **Pull origin**.
2. Make a branch, for example `team05-gold` or `team05-run-hybrid`.
3. Add or replace files **only in your team's two folders**.
4. Run `python validate.py --team <NN>` and fix every error.
5. Commit, push, and **Create Pull Request**. Fill in the checklist in the PR description.
6. GitHub checks your files automatically. A red ✗ means the check failed: click **Details** to see why.
7. A teammate reviews and approves. Your team owns your folders, so the approval has to come from someone on your team.
8. **Squash and merge.**

Only your own team's folders are yours to change. A PR that touches anything else needs an instructor's approval.

## Ideas to try

**Start with your baseline.** Get your Lab 1 search running on the corpus and score it. Then **change one thing at a time**, score it with `score.py --run`, and write down the result. A change you didn't measure is a guess.

### Chunking

- **Size and overlap:** try 250, 500, 1000 and 2000 characters. Small chunks pinpoint a moment; big chunks hold a whole argument. Which do these questions need?
- **Boundaries:** split on sentences ([spaCy](https://spacy.io/usage/linguistic-features#sbd), NLTK, or `SpacyTextSplitter` from [langchain-text-splitters](https://pypi.org/project/langchain-text-splitters/)) or on speaker turns (the VTT transcripts label the speakers), instead of a character count.
- **Semantic chunking:** start a new chunk where the topic shifts, that is, where the embeddings of neighboring sentences stop being similar.
- **Context:** put the episode title (and maybe the description) in front of every chunk before you embed it, so a chunk that says "it" knows what "it" is. Anthropic calls this [contextual retrieval](https://www.anthropic.com/news/contextual-retrieval).
- **Small to big:** search small chunks, then score or rerank a bigger window around each hit.

### From chunks to episodes

Your run ranks episodes, but you search chunks. How should chunk scores become an episode score: the best chunk (as in Lab 1), the sum or mean of the top 3, or how many chunks pass a threshold? Does your choice favor long episodes (more chunks to get lucky with) or short ones? This decision can matter as much as the embedding model.

### Embedding models

- `all-MiniLM-L6-v2` is small and several years old. Compare others on the [MTEB leaderboard](https://huggingface.co/spaces/mteb/leaderboard). Its retrieval score is NDCG@10, the same metric as this challenge.
- Local models that run on a laptop, through [sentence-transformers](https://sbert.net/) or [fastembed](https://github.com/qdrant/fastembed): for example `BAAI/bge-small-en-v1.5`, `intfloat/e5-base-v2`, `nomic-ai/nomic-embed-text-v1.5`.
- Cloud models: [Vertex AI embeddings](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-text-embeddings) such as `gemini-embedding-001`. They cost credits, so embed the corpus once and save the vectors.
- **Read the model card.** Many models expect a prefix on the query, such as `query: ` for e5, or an instruction for bge. Forgetting it quietly costs you.

### Keyword and sparse search

- **BM25** ([rank_bm25](https://github.com/dorianbrown/rank_bm25), [bm25s](https://github.com/xhluca/bm25s)) rewards exact words, which is great for names and rare terms. Try it with and without stop words and stemming. Then look at what it does with these questions: what happens to a keyword search when a question mentions driving a car?
- **SPLADE** ([paper](https://arxiv.org/abs/2107.05720); fastembed supports it) is a learned sparse model. It adds related words to each chunk, so it can match words the chunk never says.

### Hybrid search

Run keyword and vector search, then fuse the two rankings. [Reciprocal rank fusion](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf) adds 1 / (k + rank) from each list (k = 60 is the usual default), so you never compare BM25 scores with cosine similarities. Or normalize the scores and take a weighted sum.

### The question itself

These questions are long and full of side details. Embedding all of it is only one choice:

- **Rewrite** the question with Gemini: one short search query, or several (multi-query) whose results you fuse.
- **HyDE** ([paper](https://arxiv.org/abs/2212.10496)): ask Gemini to write a passage that *would* answer the question, and search with that passage's embedding instead.
- **Split the job:** keywords for BM25, the full question for the reranker.

Whatever you choose, do the same thing for every question: one prompt, written before you look at the results.

### Reranking

Retrieve 50 to 100 candidates cheaply, then rerank them with a slower, smarter model:

- **Cross-encoders** read the question and the chunk together, for example [`cross-encoder/ms-marco-MiniLM-L6-v2`](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2) or [`BAAI/bge-reranker-base`](https://huggingface.co/BAAI/bge-reranker-base).
- [Google Cloud's ranking API](https://docs.cloud.google.com/generative-ai-app-builder/docs/ranking) or Gemini itself can rerank. Watch the cost, and check that the results are consistent from run to run.

### Evaluate honestly

Five questions is a tiny test set, and it's easy to tune a system to these five and nothing else. Write a few questions of your own, judge them quickly, and check that a change helps there too before you trust it.

## Deliverables

Grading happens in Moodle. Each of you completes the Chunk and Rank Challenge quiz on Moodle, which records your grade. Complete it when **all** of these are true:

1. Your team's gold standard (all 5 files) is merged into the challenge repo.
2. You personally judged at least two of the questions: you read or listened to the candidate episodes and helped choose your team's top 5. AI tools may have helped along the way, but the final picks and their order were your team's own human choice.
3. Your team's final run (all 5 files and `about.json`) is merged into the challenge repo. Your code produced it, with no hand edits, and `about.json` links to that commit in your Lab 1 repo.
4. Your team's runs and gold standards for the two surprise questions are merged, and the runs came from your final code, unchanged.
5. Your team's `chunk_and_rank_challenge/README.md` has an **experiment log**: your baseline and every change you tried, each with its mean NDCG@10 and per-question scores from `score.py`. It includes at least one idea that didn't help, and a short explanation of why your final system works.
6. You personally made at least one PR that your teammates approved and that was merged (in either repo), and you reviewed at least one teammate's PR that was merged.

The leaderboard is for fun: compete hard, and share what works.

## Resources

- [Weaviate: retrieval evaluation metrics](https://weaviate.io/blog/retrieval-evaluation-metrics): precision, recall, MRR, MAP and NDCG, with pytrec_eval code
- [pytrec_eval](https://github.com/cvangysel/pytrec_eval), and the [pytrec-eval-terrier](https://pypi.org/project/pytrec-eval-terrier/) package we install
- [MTEB leaderboard](https://huggingface.co/spaces/mteb/leaderboard) and [BEIR](https://github.com/beir-cellar/beir): how embedding and retrieval models are compared
- [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval): contextual chunks, BM25, and reranking, measured
- Papers: [Reciprocal rank fusion](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf) · [HyDE](https://arxiv.org/abs/2212.10496) · [SPLADE](https://arxiv.org/abs/2107.05720)
