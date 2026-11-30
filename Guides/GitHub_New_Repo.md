# GitHub Setup: Making a New Repo

Do this **every time your team starts a project**. One person on the team creates the repo; everyone helps check it. It takes about 10 minutes.

You set up the repo yourselves, including the rules that protect `main`, because knowing how to do it is part of the course. That means you'll be an admin of your repo and GitHub will let you turn those rules off. **Don't.** Dr. Fisher trusts you to leave them on and will spot-check.

1. [Pick the repo name](#1-pick-the-repo-name)
2. [Create the repo in the org](#2-create-the-repo-in-the-org)
3. [Give your team access](#3-give-your-team-access)
4. [Protect `main`](#4-protect-main)
5. [Clone it and add a CLAUDE.md](#5-clone-it-and-add-a-claudemd)

Before this, finish [joining the course org](GitHub_Org_Setup.md).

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
5. Check **Add a README file**. The repo needs a first commit on `main` before you can protect `main`.
6. **Add .gitignore:** pick the template for your language (for example, **Python**), if the project instructions name one.
7. Click **Create repository**.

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
     - Check **Dismiss stale pull request approvals when new commits are pushed**
     - Check **Require conversation resolution before merging**
   - Leave the other rules unchecked.
7. Scroll to the bottom and click **Create**.

To check it worked, look for `protect main` with status **Active** under **Settings → Rules → Rulesets**. In [Project 0](../Labs/Project_0_Git_Workflow.md) you'll prove it by trying to push straight to `main` and watching GitHub refuse.

## 5. Clone it and add a CLAUDE.md

Everyone on the team:

1. In GitHub Desktop: **File → Clone repository → GitHub.com**, then pick your new repo. (If it isn't listed yet, click the refresh button in that dialog.)
2. **Repository → Open in Visual Studio Code**.

One person, on a branch (see the [PR workflow](GitHub_PR_Workflow.md)), adds a `CLAUDE.md` at the top of the repo with the course git rules. Start with this and add project details below it as you go:

```markdown
# <repo name>

<One or two sentences on what this project is.>

## Git rules (CSSE 417)

- Never run `git commit` or `git push`, and never create, approve or merge pull requests. The humans on this team do those in GitHub Desktop and on github.com.
- Read-only git commands (`status`, `diff`, `log`, `fetch`) are fine.
- You may resolve merge conflicts by editing the conflicted files. If you start a merge yourself, use `git merge --no-commit` so a human makes the merge commit.
- When asked to review a pull request, write the review comments in chat for a human to edit and post. Do not post them.
```

That `CLAUDE.md` change is your team's first pull request.
