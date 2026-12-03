# GitHub Setup: The GitHub MCP for Claude Code

The GitHub **MCP** (Model Context Protocol) server lets Claude Code read pull requests on GitHub. You'll use it for two things:

- **Reviewing** a teammate's PR: Claude reads the changes and helps you draft comments.
- **Responding** to reviews of your PR: Claude reads your teammates' comments and helps you fix what they found.

1. [Install the Claude Code command line](#1-install-the-claude-code-command-line)
2. [Create a read-only GitHub token](#2-create-a-read-only-github-token)
3. [Add the GitHub MCP server](#3-add-the-github-mcp-server)
4. [Check that it works](#4-check-that-it-works)

Before this, finish [Claude Pro setup](Claude_Pro_Setup.md) and [joining the course org](GitHub_Org_Setup.md).

Next guides:
- [The pull request workflow](GitHub_PR_Workflow.md): the branch → PR → review → merge loop you'll use all term

---

## Why read-only?

The course rule is that **humans** create, review, approve and merge PRs. Claude can read anything and draft review comments, but you edit and post them yourself. We'll make the token read-only, so the MCP couldn't post or merge even if Claude tried.

Read-only also means Dr. Fisher doesn't need to approve anything: a read-only token for public repos works on every course repo right away.

## 1. Install the Claude Code command line

The VS Code extension doesn't add the `claude` command to your terminal, and you need it to add MCP servers. Install it:

- **Mac/Linux** (Terminal):
  ```bash
  curl -fsSL https://claude.ai/install.sh | bash
  ```
- **Windows** (PowerShell):
  ```powershell
  irm https://claude.ai/install.ps1 | iex
  ```

Close and reopen your terminal, then check that `claude --version` prints a version number. It uses the same Claude Pro login as the extension. If it asks, run `claude` once and sign in.

> **Extension or command line? Your choice.** They're the same Claude Code underneath, with the same models, `CLAUDE.md`, skills, slash commands and MCP servers. If you'd rather work in a terminal, run `claude` from inside your repo folder (VS Code's built-in terminal works great) and use it instead of the extension, for this course or any part of it. The guides show the extension, but everything works in both.

## 2. Create a read-only GitHub token

1. Go to [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new). (That's your personal settings: profile picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.)
2. **Token name:** `csse417-mcp`.
3. **Expiration:** **Custom**, set to **Mar 1, 2027** (after the term ends). Don't choose **No expiration**: the course org blocks tokens that last more than a year, and you'll get a `403 ... token's lifetime is greater than 366 days` error.
4. **Resource owner:** your own account.
5. **Repository access:** **Public repositories**. This gives read-only access to every public repo on GitHub, including all course repos. That sounds broad, but it can only *read* what anyone on the internet can already read, and it can't see any private repos. Don't pick **All repositories** or **Only select repositories**: with your own account as the owner, those cover your personal repos, not the course org's.
6. **Permissions:** leave this section empty. Don't click **Add permissions**. Public-repo read access is all the MCP needs.
7. Click **Generate token** and copy it. It starts with `github_pat_`. You won't be able to see it again.

> **Treat the token like a password.** Never paste it into a file in a repo, a chat with a classmate, or a commit. If it leaks, delete it on the same GitHub page and make a new one.

## 3. Add the GitHub MCP server

In the same terminal you used in [step 1](#1-install-the-claude-code-command-line) (**PowerShell** on Windows, **Terminal** on Mac), run this as **one line**, with your token in place of `YOUR_TOKEN`. The command is the same on every system:

```bash
claude mcp add --transport http --scope user github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_TOKEN" --header "X-MCP-Readonly: true"
```

- `--scope user` makes the MCP available in every project on your laptop. It's saved in your home folder, not in any repo.
- `X-MCP-Readonly: true` hides GitHub's write tools from Claude. The token is read-only anyway, so this just keeps Claude from trying.

Run `claude mcp list` to confirm `github` shows as connected.

## 4. Check that it works

1. Reload VS Code so Claude Code picks up the new MCP server. It only reads its MCP list when it starts.
   - Open the Command Palette: `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux).
   - Type `reload window` and pick **Developer: Reload Window**.
   - The window flickers and reopens with your files where they were. Then open Claude Code again (the spark icon). Your earlier conversations are still in its session history.
   - Using the command line instead? Just quit `claude` and start it again.
2. Type `/mcp` and check that **github** is listed and connected.
3. Try these prompts:
   - `Use the GitHub MCP to list the repos in the CSSE417-AI-Apps org.`
   - `Use the GitHub MCP to show the most recent pull requests in CSSE417-AI-Apps/documents.`
   - `Summarize the last 5 commits on main in CSSE417-AI-Apps/documents.`

The first time Claude uses a GitHub tool, it asks permission. Read the request and approve it.

You're done when Claude can list the org's repos through the MCP.

## Need a new token?

Make a new token if you:
- set the wrong expiration (for example, **No expiration**, which gets a `403 ... 366 days` error from the course org),
- picked the wrong repository access,
- pasted your token somewhere it shouldn't be, or
- your token expired.

1. Go to [github.com/settings/personal-access-tokens](https://github.com/settings/personal-access-tokens) and click your `csse417-mcp` token.
   - **Wrong expiration or it expired:** click **Regenerate token**, set the expiration to **Mar 1, 2027**, and copy the new token.
   - **Leaked or wrong access:** click **Delete**, then make a fresh one by following [step 2](#2-create-a-read-only-github-token) again.
2. There's no command to edit a saved MCP server, so remove the old one and add it again with the new token:

   ```bash
   claude mcp remove github --scope user
   claude mcp add --transport http --scope user github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_NEW_TOKEN" --header "X-MCP-Readonly: true"
   ```

3. Run `claude mcp list` to confirm `github` is connected, then reload VS Code and test it as in [step 4](#4-check-that-it-works).

---

## Next →

[The pull request workflow](GitHub_PR_Workflow.md): the branch → PR → review → merge loop you'll use all term, including [how to use the MCP to review a teammate's PR](GitHub_PR_Workflow.md#4-review-a-teammates-pr).
