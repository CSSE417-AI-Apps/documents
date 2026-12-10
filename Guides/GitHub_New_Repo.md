# GitHub Setup: Making a New Repo

Do this **every time your team starts a lab or project**. One person on the team creates the repo; everyone helps check it. It takes about 10 minutes.

You set up the repo yourselves, including the rules that protect `main`, because knowing how to do it is part of the course. That means you'll be an admin of your repo and GitHub will let you turn those rules off. **Don't.** Dr. Fisher trusts you to leave them on and will spot-check.

1. [Pick the repo name](#1-pick-the-repo-name)
2. [Create the repo in the org](#2-create-the-repo-in-the-org)
3. [Give your team access](#3-give-your-team-access)
4. [Protect `main`](#4-protect-main)
5. [Use squash merging for PRs](#5-use-squash-merging-for-prs)
6. [Clone it](#6-clone-it)
7. [Add a CLAUDE.md](#7-add-a-claudemd)

Before this, finish [joining the course org](GitHub_Org_Setup.md).

Next guides:
- [GitHub MCP setup](GitHub_MCP_Setup.md): let Claude Code read PRs and issues
- [The pull request workflow](GitHub_PR_Workflow.md): the branch → PR → review → merge loop you'll use all term

---

## 1. Pick the repo name

Every repo uses the same naming pattern:

```text
<Term>-<Project-Name>-Team-<NN>
```

- `<Term>` is the quarter and school year. This term is **`W2627`** (Winter 2026-2027). The prefix keeps this year's repos apart from other years' in the org.
- `<Project-Name>` comes from the project instructions, with words joined by hyphens.
- `<NN>` is your **two-digit team number**, with the leading zero (`03`, not `3`). Dr. Fisher puts you on a team in the org (for example, `W2627 Team 03`); use its number. You can see your team at [github.com/orgs/CSSE417-AI-Apps/teams](https://github.com/orgs/CSSE417-AI-Apps/teams).

Here's how that plays out for Team 03 this term:

| Level | Name |
|---|---|
| The pattern | `<Term>-<Project-Name>-Team-<NN>` |
| Every Team 03 repo this term | `W2627-<Project-Name>-Team-03` |
| A real repo | `W2627-Search-Podcast-Transcripts-Team-03` |

You can optionally add your team name to the end if you'd like. So the two choices for a team with a name (Team 01, "Jarvis") would be:

- `W2627-Search-Podcast-Transcripts-Team-01`
- `W2627-Search-Podcast-Transcripts-Team-01-Jarvis`

## 2. Create the repo in the org

1. Go to [github.com/organizations/CSSE417-AI-Apps/repositories/new](https://github.com/organizations/CSSE417-AI-Apps/repositories/new).
2. **Owner:** CSSE417-AI-Apps (not your personal account).
3. **Repository name:** the name from step 1.
4. **Visibility:** **Public**.
5. Turn **Add README** **On**. The repo needs a first commit on `main` before you can protect `main`.
6. **Add .gitignore:** pick the template for your language (for example, **Python**), if the instructions name one.
7. **Add license:** **MIT License**. It's a short, standard open-source license that lets anyone reuse your code as long as they keep your copyright notice.
8. Click **Create repository**.

Before you click **Create repository**, the Configuration section should look like this. **Make sure Add README is On.** It's the step teams miss most often.

<img src="images/new_repo_add_readme_on.png" width="600" alt="New repository Configuration section: visibility Public, no template, Add README toggled On (marked with a red arrow), .gitignore set to Python, and MIT License">

If you already made the repo without a README, add any file to `main` (for example, **Add file → Create new file → README.md** on the repo page) before step 4.

## 3. Give your team access

The person who created the repo is its admin. Give the rest of your team access by adding your org team:

1. On the repo page: **Settings → Collaborators and teams → Add teams**.
2. Pick your team (for example, `W2627 Team 03`) and give it the **Write** role.

Your teammates are already in the org, so there's no invitation to accept. They can push branches right away.

## 4. Protect `main`

This turns the course rule "every change to `main` goes through an approved PR" into something GitHub enforces.

1. On the repo page: **Settings → Rules → Rulesets → New ruleset → New branch ruleset**.
2. **Ruleset name:** `protect main`.
3. **Enforcement status:** **Active**.
4. **Bypass list:** leave it **empty**. Nobody, not even an admin, skips review.
5. **Target branches:** **Add target → Include default branch**.

   The top of the page should look like this (with `protect main` as the name):

   <img src="images/new_branch_ruleset.png" width="700" alt="New branch ruleset page with the name filled in, enforcement Active, an empty bypass list, and the Add target button for branch targeting">

6. Scroll down to **Rules** and make sure these are checked:
   - **Restrict deletions**
   - **Block force pushes**
   - **Require a pull request before merging**. Expand it and set:
     - **Required approvals:** `2`, so both of your teammates review every PR. (On a two-person team, use `1`.)
     - Check **Require conversation resolution before merging**
     - Leave **Require an additional approval for unattributed Copilot pull requests** as it is (checked). It doesn't affect this course.
     - Leave the rest of the boxes under it unchecked. In particular, leave **Dismiss stale pull request approvals** off, so you can keep pushing fixes to a PR without losing its approvals.
     - **Allowed merge methods:** open the dropdown and leave only **Squash** checked (see [section 5](#5-use-squash-merging-for-prs)).
   - Leave the other rules unchecked.

   The **Require a pull request before merging** settings should look like this:

   <img src="images/ruleset_require_pr_settings.png" width="700" alt="Require a pull request before merging, expanded: Required approvals 2, Require conversation resolution before merging and Require an additional approval for unattributed Copilot pull requests checked, other boxes unchecked, Allowed merge methods dropdown open with only Squash selected">

7. Scroll to the bottom and click **Create**.

To check it worked, look for `protect main` with status **Active** under **Settings → Rules → Rulesets**. In [Lab 0](../Labs/Lab_0_Git_Workflow.md) you'll prove it by trying to commit straight to `main` and watching GitHub Desktop stop you.

## 5. Use squash merging for PRs

When a PR merges, GitHub squashes all of its commits into **one commit on `main`**, and that commit's message is the PR's title and description. Your `main` history then reads as one clear entry per PR, instead of every "fix typo" and "try again" commit from the branch.

Your `protect main` ruleset already *requires* squash merges into `main`. These settings make **Squash and merge** the only button on a PR and set the commit message it uses.

1. On the repo page: **Settings → General**.
2. Scroll down to the **Pull Requests** section.
3. Uncheck **Allow merge commits**.
4. Leave **Allow squash merging** checked, and set **Default commit message** to **Pull request title and description**.
5. Uncheck **Allow rebase merging**.

GitHub saves each of these as soon as you click it; there's no Save button. It should look like this:

<img src="images/pr_squash_merge_settings.png" width="700" alt="Pull Requests settings: Allow merge commits unchecked, Allow squash merging checked with default commit message Pull request title and description, Allow rebase merging unchecked">

Now the green button on every PR says **Squash and merge**. Since the PR title and description become the commit on `main`, write them well.

## 6. Clone it

Everyone on the team:

1. In GitHub Desktop: **File → Clone repository → GitHub.com**, then pick your new repo. (If it isn't listed yet, click the refresh button in that dialog.)
2. **Repository → Open in Visual Studio Code**.

## 7. Add a CLAUDE.md

One person, on a branch (see the [PR workflow](GitHub_PR_Workflow.md)), adds a `CLAUDE.md` at the top of the repo. Claude Code reads this file at the start of every conversation, so it's where you tell Claude who you are and how to work with you.

The easy way is to let Claude make the file. Copy the text below, then in Claude Code say something like *"Create a CLAUDE.md at the top of this repo with exactly these contents:"* and paste it in.

```markdown
# <repo name>

<One or two sentences on what this project is.>

## Who you're working with

I'm a student in CSSE 417 (Designing and Building AI Systems) at Rose-Hulman, working on a team. We're building this project to **learn**. My understanding matters more than the finished product: I need to be able to explain every part of our code to my teammates and my professor. Work with me the way a senior engineer works with a junior teammate on a real software team.

## How to help me

- **New features: design with me first.** Don't build a whole feature from a one-line request like "set up the search page." Ask what I have in mind, suggest two or three approaches with their tradeoffs, and let me choose. Then build it in small steps I can read and run.
- **Decisions are mine, mechanics are yours.** Involve me in design choices: architecture, data model, prompts, chunking, retrieval, evaluation. Boilerplate, config, renames and formatting you can just do. Tell me what you did in a sentence or two.
- **Explain why, not just what.** Point out the lines worth understanding. If I ask for something that's a bad idea, say so.
- **Add a little friction before big steps.** Before you build something significant, make sure I understand the plan. Ask me to confirm it, or to say what I expect to happen. I can push back and ask you to just do it, and then you can. But briefly check that I could explain the approach first, and afterwards summarize what changed and how to test it.
- **Be honest.** Say when you're unsure. Don't invent APIs or options; check the docs or the installed version. Don't say something works unless you ran it.
- **Stay in scope.** Change only what the task needs. Don't rewrite teammates' code unless I ask. Flag anything that affects them.
- **No secrets in the repo.** API keys and credentials go in a gitignored `.env`. This repo is public.

## Code style

- Every Python script has a `main()` function and ends with `if __name__ == "__main__": main()`. Helper functions get short docstrings. Use this layout unless there's a good reason not to.

## Git rules (CSSE 417)

- `main` is protected. Every change goes on a **branch** and reaches `main` through a **pull request** that my teammates approve (two approvals on a team of 3). If I'm about to work on `main`, remind me to make a branch first.
- Never try to get around these rules: no force-pushing, no pushing to `main`, and never suggest turning off or editing the ruleset.
- Never run `git commit` or `git push`, and never create, approve or merge pull requests. The humans on this team do those in GitHub Desktop and on github.com.
- Read-only git commands (`status`, `diff`, `log`, `fetch`) are fine.
- You may resolve merge conflicts by editing the conflicted files. If you start a merge yourself, use `git merge --no-commit` so a human makes the merge commit.
- When asked to review a pull request, write the review comments in chat for a human to edit and post. Do not post them.
```

That `CLAUDE.md` change is your team's first pull request.

You can adjust the wording to fit how your team works. Just remember that Dr. Fisher can see every version of this file in your git history, so keep your changes within the spirit of it: Claude is there to help you learn.

This file will grow significantly once you start planning real projects.

---

## Next →

[GitHub MCP setup](GitHub_MCP_Setup.md): let Claude Code read PRs and issues
