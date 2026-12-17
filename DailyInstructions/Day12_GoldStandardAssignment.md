# Day 12: Judge Your Gold-Standard Question

Today you're a **judge** in the [Chunk and Rank Challenge](../LargerAssignments/ChunkAndRankChallenge.md). You have been assigned a question. Find the **5 episodes of *Tech Won't Save Us* that best answer it**, rank them, and merge them into the challenge repo as one small JSON file.

Every team's picks are pooled into the gold standard that scores every team's search system. Your picks set the target the class aims at, so take care with them.

**Due:** Monday, Jan 4 (the first day back from break).

**You submit:** one file for your question, merged into the [Chunk-and-Rank-Challenge](https://github.com/CSSE417-AI-Apps/Chunk-and-Rank-Challenge) repo:

```text
GoldStandard/Team<NN>/gs_query<K>.json
```

For example, if you're on Team 05 and you have Q3, it's `GoldStandard/Team05/gs_query3.json`.

## 1. Get the challenge repo running

1. In GitHub Desktop, **File → Clone repository** and clone `CSSE417-AI-Apps/Chunk-and-Rank-Challenge`. If you cloned it before, switch to `main`, then **Fetch origin** and **Pull origin**. The corpus was updated, so pull even if you cloned it recently.
2. Open the folder in VS Code, open `app.py`, and make a `.venv` the same way you did for Whisper: [Whisper setup, step 4](../Guides/Whisper_Setup.md#4-make-a-venv). **Quick Create** installs everything in `requirements.txt`.
3. Run `app.py` (▶, top right of the editor), then open <http://127.0.0.1:8417> in your browser.
4. Open the **Corpus** page. It searches every episode's title and description, and it's where you'll copy guids from.

**The corpus is frozen.** It holds every episode published through **Dec 17, 2026** (367 episodes), minus a few duplicates. Only those episodes can go in your file.

## 2. Judge your question

Your question's exact text is in [the challenge doc](../LargerAssignments/ChunkAndRankChallenge.md#the-five-questions) and in `queries.json`. Then follow [How to judge](../LargerAssignments/ChunkAndRankChallenge.md#how-to-judge). In short:

1. **Picture the person asking.** Write down what a great answer episode would give them. Some details describe the asker (Claude, pull requests, driving 15 miles), not topics the show covers.
2. **Find about 10 candidates.** Use any tools you like: the Corpus page, your Lab 1 search with a few different phrasings, `grep` on your Lab 1 transcripts, the [show's website](https://techwontsave.us/), Claude.
3. **Read or listen** to the relevant part of every candidate. Titles mislead in both directions: a perfect discussion can hide in an episode whose title is about something else.
4. **Pick 5 and rank them, best first.** Send the asker to the episode that answers their question best. An episode that spends real time on the question beats one that only mentions it. Judge whether it **addresses the question**, not whether you agree with the guests.

**The rules:**

- **You decide.** AI can help you find and summarize candidates, but the final 5 and their order are your choice, not an AI's ranking copied in. (Claude in that repo is told not to pick for you.)
- **Read or listen to the relevant part of every episode you pick.**
- **Don't look at other teams' picks** until yours is merged. That means their files on `main` and their **open PRs** on GitHub. A consensus is only as good as its judges are independent.
- Talking it over with your teammates is fine. The final picks for your question are yours.

## 3. Write your file

Make a branch first (GitHub Desktop: **Current Branch → New Branch**, based on `main`), named for your team and question, such as `team05-gold-query3`.

Then create `GoldStandard/Team<NN>/gs_query<K>.json`: a JSON list of **exactly 5 guids, best first**.

```json
[
  "Buzzsprout-10000001",
  "Buzzsprout-10000002",
  "00000000-0000-0000-0000-000000000003",
  "Buzzsprout-10000004",
  "Buzzsprout-10000005"
]
```

(Those are fake guids. Use real ones.)

- Copy each **guid** from the Corpus page. Don't use the episode title, the transcript filename, or the mp3 link.
- The feed has two guid formats: `Buzzsprout-…` and long hex ids like `0a804580-…`. Both are fine. Copy them exactly.
- 5 different episodes. **No comma after the last guid**: JSON doesn't allow one.
- Only add the file for your own question.

## 4. Validate

In a VS Code terminal (**Ctrl+J**, or **Cmd+J** on a Mac), whose prompt starts with `(.venv)`:

```bash
python validate.py --team <NN>        # e.g. python validate.py --team 05
```

Fix every error. Your folder will say something like `1 of 5 files` until your teammates' files are merged too. That's expected, and it isn't an error.

## 5. Commit, PR, squash and merge

1. In GitHub Desktop, check that the **Changes** tab shows only your file(s). Commit (for example, "Team 05 gold standard for query3"), then **Publish branch**.
2. **Create Pull Request.** Check that it merges into `main`. Check the gold-standard boxes in the template.
3. Wait for the automatic **validate** check to pass (a green ✓). If it shows a red ✗, click **Details**, fix the problem on your branch, commit and push again.
4. **No reviewer is required in this repo.** Once the check is green, click **Squash and merge** yourself.
5. Back in GitHub Desktop, switch to `main` and **Pull origin**. Delete your branch.

## Done when

- [ ] Your `gs_query<K>.json` file is **merged** into `main` of the challenge repo.
- [ ] You read or listened to the relevant part of every episode you picked.

Once your team's five files are merged, open the app's **Gold standard** page to see how the teams agreed.
