# Project 0: Git Workflow

> **DRAFT.** These instructions are still being written.

## Overview

Before you build AI systems as a team, you need a team workflow that works. In this short project your team of 3 sets up a repo in the course org, protects `main`, and practices the full loop: branch, commit, pull request, code review, merge, plus one merge conflict on purpose.

You'll also start on Project 1: each of you proposes podcasts your team could build [Search Podcast Transcripts](Project_1_Search_Podcast_Transcripts.md) around.

**Team size:** 3. Sign up your team in the team sign-up spreadsheet on Moodle.

**Repo name:** `W2627-Git-Workflow-Team-<NN>` (see [picking the repo name](../Guides/GitHub_New_Repo.md#1-pick-the-repo-name)).

**Assigned:** Day 1 (Monday, Nov 30). **Due:** Day 3 (Thursday, Dec 3).

## Learning objectives

- Set up a protected GitHub repo where every change to `main` needs an approved pull request
- Use GitHub Desktop to branch, commit, push and open pull requests
- Review a teammate's code with help from Claude Code and the GitHub MCP, and write review comments in your own words
- Resolve a merge conflict with Claude Code's help

---

## Part 1: Individual setup (everyone)

1. [Join the course org](../Guides/GitHub_Org_Setup.md) and install GitHub Desktop.
2. [Set up the GitHub MCP](../Guides/GitHub_MCP_Setup.md) in Claude Code.

## Part 2: Create the team repo (one person, everyone watches)

Follow [Making a new repo](../Guides/GitHub_New_Repo.md) to create `W2627-Git-Workflow-Team-<NN>`: public, with a README, your org team given Write access, and the `protect main` ruleset on.

Then **everyone** clones it in GitHub Desktop.

## Part 3: Prove `main` is protected (everyone)

1. In GitHub Desktop, **on `main`**, make a small edit to `README.md` and commit it to `main`.
2. Click **Push origin**. GitHub should **reject** the push, because `main` requires a pull request.
3. Take a screenshot of the error for your team's README (see Part 7).
4. Undo your local commit: **History** tab → right-click the commit → **Undo Commit**. Then discard the change.

If the push **succeeds**, your ruleset isn't working. Go back to [Protect `main`](../Guides/GitHub_New_Repo.md#4-protect-main) and fix it.

## Part 4: Your first PRs (everyone)

Follow [the PR workflow](../Guides/GitHub_PR_Workflow.md) for each of these.

### 4a. Add the CLAUDE.md (one person)

Add the `CLAUDE.md` from [Making a new repo](../Guides/GitHub_New_Repo.md#5-clone-it-and-add-a-claudemd) on a branch, open a PR, and have both teammates review and approve it before it's merged.

### 4b. Podcast proposals (each person)

Each of you, on your own branch:

1. Create `podcasts/<your-github-username>.md` with **2 podcasts** your team could use for Project 1. For each, give:
   - The name and a link
   - Why its transcripts would be interesting to search and ask questions about
   - Where transcripts could come from (published transcripts, YouTube captions, or audio you'd transcribe yourself)

   Use Claude to research, but check its claims: make sure the podcast exists and the transcript source is real.
2. Commit, push and open a PR.
3. **Lead reviewer rotation:** each person is the lead reviewer on the next person's PR (A leads on B, B leads on C, C leads on A). The third teammate also reads it and approves, because `main` needs two approvals.
4. Lead reviewers: use Claude and the GitHub MCP to draft comments, as in [Review a teammate's PR](../Guides/GitHub_PR_Workflow.md#4-review-a-teammates-pr). Then post **at least two comments in your own words**. Request at least one change.
5. Authors: reply to each comment, push a fix, get the lead reviewer's approval (their **Request changes** blocks the merge until they approve), and merge.

## Part 5: A merge conflict on purpose (everyone)

1. Add a `## Our pick for Project 1` section to `README.md` through a PR, with one placeholder line: `TBD`. Merge it.
2. **Two** teammates each make a branch from that `main` and replace the `TBD` line with a *different* podcast choice. Both open PRs.
3. Review and merge the first PR.
4. The second PR now has a conflict. Its author resolves it with Claude, following [Merge conflicts](../Guides/GitHub_PR_Workflow.md#7-merge-conflicts). Make the resolved text show the team's real final pick, then push, have a teammate check the resolution, and merge.

## Part 6: Improve the course documents (everyone)

The course documents repo is also yours. Every team has Write access to [CSSE417-AI-Apps/documents](https://github.com/CSSE417-AI-Apps/documents), and you'll help keep it clear all term. This is your first contribution. It's a PR to a repo your team doesn't own, reviewed and merged by your team, with no instructor approval.

Each of you makes **one small PR**, and **reviews your teammates' PRs**:

1. In GitHub Desktop, open your clone of `documents` (from [GitHub setup, step 5](../Guides/GitHub_Org_Setup.md#5-clone-the-course-documents-repo)). Click **Fetch origin**, then **Pull origin** if it appears, so you start from the latest `main`.
2. Make a branch named `<your-github-username>-docs-fix`.
3. Open it in VS Code and ask Claude to find something worth improving. A great place to start is [the PR workflow guide](../Guides/GitHub_PR_Workflow.md): you just used it all week, so you know which parts were confusing. For example:

   ```text
   Read @Guides/GitHub_PR_Workflow.md and suggest three small wording changes that would make it clearer for a student. Don't edit anything yet.
   ```

   Pick one suggestion and make the change (or have Claude make it, then read the diff). **Small is good:** one sentence or one step, in one file. Nearly every line in these docs could be a little clearer.
   - Keep the meaning the same. Don't change dates, due dates or requirements; ask Dr. Fisher about those instead.
   - Pick a different file or section than your teammates, so you don't fight over the same lines.
   - No real names. This repo is public.
4. Commit, push and open a PR into `main` of `CSSE417-AI-Apps/documents`. In the description, say what was unclear and why your version is better.
5. **Both teammates review and approve it.** Check that the meaning didn't change and that the Markdown still renders (open the file in the PR's **Files changed** tab and use the rich-diff view).
6. The author merges. If someone else's merge caused a conflict, resolve it the same way as in Part 5.

## Part 7: Wrap up (one person, through a PR)

Update `README.md` so it contains:

- Your team number. Use GitHub usernames, not real names; the repo is public.
- The screenshot from Part 3, in an `images/` folder
- A list of your merged PR links, with the author and the reviewer(s) of each. Include your team's `documents` PRs from Part 6.
- 2-3 sentences: what did Claude's review drafts catch, and what did they miss or get wrong?

## Deliverables

Submit your repo URL *(TODO: add link)*. By the due date, your repo should have:

- [ ] The `protect main` ruleset, active, with an empty bypass list
- [ ] A `CLAUDE.md` with the three required sections (who you are, how to help, git rules), merged through a PR
- [ ] One `podcasts/<username>.md` PR per teammate, each approved by both teammates, each with at least two review comments from its lead reviewer and a follow-up fix
- [ ] A PR with a resolved merge conflict
- [ ] One merged `documents` PR per teammate, each approved by the other teammates
- [ ] The wrap-up README from Part 7
- [ ] No commits pushed straight to `main`. Every change arrived through a merged PR.

## Grading

- *(TODO)*
