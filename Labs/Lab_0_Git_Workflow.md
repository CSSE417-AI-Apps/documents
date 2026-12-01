# Lab 0: Git Workflow

This course has several [Guides](../Guides/) for setting up your environment and tools. A big part of Lab 0 is working through some of them, so you'll need this page **and** these guides:

- [Claude Pro setup](../Guides/Claude_Pro_Setup.md): sign up for Claude Pro and use Claude Code in VS Code
- [GitHub setup: join the course org](../Guides/GitHub_Org_Setup.md): get into the org and install GitHub Desktop
- [Making a new repo](../Guides/GitHub_New_Repo.md): what to do every time your team starts a project
- [GitHub MCP setup](../Guides/GitHub_MCP_Setup.md): let Claude Code read PRs and issues
- [The pull request workflow](../Guides/GitHub_PR_Workflow.md): the branch → PR → review → merge loop you'll use all term

## Overview

Before you build AI systems as a team, you need a team workflow that works. In this lab your team of 3 sets up a repo in the course org, protects `main`, and practices the full loop: branch, commit, pull request, code review, update from `main`, merge.

You'll also start on Lab 1: each of you proposes podcasts your team could build [Search Podcast Transcripts](Lab_1_Search_Podcast_Transcripts.md) around.

**Team:** 3 people. Team assignments are in the spreadsheet linked on Moodle. If you aren't on a team yet, get on one now.

**Repo name:** `<Term>-Git-Workflow-Team-<NN>`, with an optional team name at the end. For example, `W2627-Git-Workflow-Team-01-Jarvis` (see [picking the repo name](../Guides/GitHub_New_Repo.md#1-pick-the-repo-name)).

**Timing:** You'll start this lab together in class, but you won't finish it there. Finish it with your team outside class. The [Moodle quiz](#deliverables) is due at the end of the week.

## Learning objectives

- Set up a protected GitHub repo where every change to `main` needs an approved pull request
- Write a `CLAUDE.md` that tells Claude how to work with your team
- Use GitHub Desktop to branch, commit, push and open pull requests
- Bring the latest `main` into your branch before you merge your PR
- Review a teammate's code with help from Claude Code and the GitHub MCP, and write review comments in your own words
- Contribute a reviewed change to a shared repo your team doesn't own

---

## Part 1: Individual setup (everyone)

1. Finish [Claude Pro setup](../Guides/Claude_Pro_Setup.md) if you haven't already.
2. [Join the course org](../Guides/GitHub_Org_Setup.md), accept the invitation to your org team, and install GitHub Desktop.
3. [Set up the GitHub MCP](../Guides/GitHub_MCP_Setup.md) in Claude Code.

## Part 2: Create the team repo (one person, everyone watches)

Follow [Making a new repo](../Guides/GitHub_New_Repo.md) to create your `<Term>-Git-Workflow-Team-<NN>` repo: public, with a README, your org team given Write access, and the `protect main` ruleset on.

Then **everyone** clones it in GitHub Desktop.

## Part 3: Prove `main` is protected (everyone)

1. In GitHub Desktop, **on `main`**, make a small edit to `README.md`.
2. Look at the **Commit to main** button. It should be **disabled**, because `main` is protected and every change needs a pull request. (You could still commit from the command line, but GitHub would reject the push.)
3. Discard the change: right-click `README.md` in the **Changes** list → **Discard changes**.

If GitHub Desktop lets you commit and push to `main`, your ruleset isn't working. Undo the commit (**History** tab → right-click the commit → **Undo Commit**), go back to [Protect `main`](../Guides/GitHub_New_Repo.md#4-protect-main), and fix it.

## Part 4: Your first PRs (everyone)

Follow [the PR workflow](../Guides/GitHub_PR_Workflow.md) for each of these.

### 4a. Add the CLAUDE.md (one person)

Add the `CLAUDE.md` text that [Making a new repo](../Guides/GitHub_New_Repo.md#5-clone-it-and-add-a-claudemd) requires in every repo. Do it on a branch (for example, `initial-claude-md`), open a PR, and have both teammates review and approve it before it's merged.

### 4b. Podcast proposals (each person)

Each of you, on your own branch:

1. Create `podcasts/<your-github-username>.md` with **2 podcasts** your team could use for Lab 1. For each podcast, give details you can find with AI help, like:
   - The name and a link
   - Why its transcripts would be interesting to search and ask questions about
   - Where transcripts could come from, and in what form: published text transcripts, caption files (such as `.vtt`), or audio only, which you'd have to transcribe yourself
   - About how many episodes it has

   Use Claude to research, but check its claims: make sure the podcast exists, the transcript source is real, and the episode count is about right. Claude's knowledge has a cutoff date, so ask it to search the web, and open the links it gives you.

   Some advice as you pick: for Lab 1 your team will need **3 or more podcasts** with **hundreds of episodes** in total, some with caption files (such as `.vtt`) and some that are audio only, which you'll transcribe with Whisper. Running Whisper on your own computer is slow: 200 audio-only episodes can take most of a day on a fast laptop, and longer without a GPU. On Dr. Fisher's laptop, Whisper ran at about 17× realtime, so 430 hours of audio took about 26 hours, mostly in the background. Start early and run it overnight. Shows that publish caption files, like Tech Won't Save Us, cost nothing to add.
2. Commit, push and open a PR.
3. Review both of your teammates' PRs and approve them when they're ready. `main` needs two approvals, so every PR needs both of your teammates.
4. For at least one of your reviews: use Claude and the GitHub MCP to draft comments, as in [Review a teammate's PR](../Guides/GitHub_PR_Workflow.md#4-review-a-teammates-pr). Then post **at least two comments in your own words**. Request at least one change.
5. Authors: reply to each comment, push a fix, and get approval from anyone who clicked **Request changes** (it blocks the merge until they approve).
6. **Update from `main` before you merge.** Your three PRs are open at the same time, so once the first one merges, the other two branches are behind `main`. Before you merge, bring in your teammates' merged work:
   1. In GitHub Desktop, on your branch, click **Fetch origin**.
   2. **Branch → Update from main**. Your branch now has every PR merged so far.
   3. Click **Push origin**. Your PR on github.com updates.

   Your files don't overlap, so this usually merges cleanly. If GitHub Desktop does report a conflict, resolve it with Claude, following [Merge conflicts](../Guides/GitHub_PR_Workflow.md#7-merge-conflicts).
7. Merge your PR.

## Part 5: Improve the course documents (one person, everyone reviews)

The course **`documents`** repo is also yours. Dr. Fisher maintains it to guide the course along, but trusts you to help make it better. Every team has Write access to [CSSE417-AI-Apps/documents](https://github.com/CSSE417-AI-Apps/documents). This is your team's first contribution. It's a PR to a repo your team doesn't own, reviewed and merged by your team, with no instructor approval.

At least **one person on your team** makes **one small PR**, and **the other two review it**. More PRs are welcome: if a teammate also makes one, review theirs too.

1. In GitHub Desktop, open your clone of `documents` (from [GitHub setup, step 5](../Guides/GitHub_Org_Setup.md#5-clone-the-course-documents-repo)). Click **Fetch origin**, then **Pull origin** if it appears, so you start from the latest `main`.
2. Make a branch named `<your-github-username>-docs-fix`.
3. Open it in VS Code and ask Claude to find something worth improving. A great place to start is [the PR workflow guide](../Guides/GitHub_PR_Workflow.md): you just used it for this whole lab, so you know which parts were confusing. For example:

   ```text
   Read @Guides/GitHub_PR_Workflow.md and suggest three small wording changes that would make it clearer for a student. Don't edit anything yet.
   ```

   Pick one suggestion and make the change (or have Claude make it, then read the diff). **Small is good:** one sentence or one step, in one file. Nearly every line in these docs could be a little clearer or **much** more concise. Help with both!
   - Any edit that makes the docs better is welcome. If you aren't sure a change is OK (a date or a requirement, say), ask Dr. Fisher in class.
   - If more than one teammate makes a PR, pick different files or sections, so you don't fight over the same lines.
   - No real names. This repo is public.
4. Commit, push and open a PR into `main` of `CSSE417-AI-Apps/documents`. In the description, say what was unclear and why your version is better.
5. **Both teammates review and approve it.** Check that the meaning didn't change and that the Markdown still renders (open the file in the PR's **Files changed** tab and use the rich-diff view).
6. Other teams are editing this repo too. Before you merge, update from `main` the same way as in Part 4b, step 6. Then the author merges.

## Part 6: Wrap up (one person, through a PR)

Update `README.md` so it contains:

- Your team number. Use GitHub usernames, not real names; the repo is public.
- A list of your merged PR links, with the author and the reviewer(s) of each. Include your team's `documents` PR(s) from Part 5.
- Your team's early favorite for Lab 1 from the podcast proposals, or a short list if you haven't decided yet.
- 2-3 sentences: what did Claude's review drafts catch, and what did they miss or get wrong?

## Deliverables

Grading happens in Moodle. Each of you completes the Lab 0 quiz on Moodle, which records your grade. Complete it when **all** of these are true:

1. You set up Claude Pro through the Claude Code extension in VS Code and tried it out.
   - You should also install the Claude desktop app from the [Claude download page](https://claude.ai/download). You're paying for Claude Pro anyway, and the app is a bit nicer than the [claude.ai](https://claude.ai/) page.
2. You set up the GitHub MCP in Claude (probably with the `claude` CLI, its command-line interface).
3. You accepted the invitation to join your CSSE417-AI-Apps GitHub team.
4. Someone on your team created your team's `<Term>-Git-Workflow-Team-<NN>` repo as a public repo, added the `protect main` ruleset, and gave your team Write access.
5. You cloned that repo, and so did everyone else on your team.
6. One person on your team started the `CLAUDE.md` file with the required text on a branch. Its PR was approved by the other two and merged to `main`.
7. You personally made at least one PR to `<Term>-Git-Workflow-Team-<NN>` that your teammates approved and that was merged, and you approved at least 2 of your teammates' PRs that were merged.
8. Someone on your team made a PR to the `documents` repo that 2 people from your team approved and that was merged.

When all of these are true, mark **True** in the quiz.
