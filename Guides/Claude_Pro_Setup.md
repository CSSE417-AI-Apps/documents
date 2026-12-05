# Claude Pro Setup

In CSSE 417 we all use the same AI coding assistant, **Claude Code**, inside VS Code. This guide walks you through:

1. [Signing up for Claude Pro](#1-sign-up-for-claude-pro)
2. [Installing the Claude Code extension in VS Code](#2-install-the-claude-code-extension)
3. [Signing in](#3-sign-in)
4. [Learning to use Claude in VS Code](#4-learning-to-use-claude-in-vs-code)
5. [Practice: explore this course repo with Claude](#5-practice-explore-this-course-repo-with-claude)

**Finish this before Day 2.**

---

## Why everyone uses Claude Pro

A large part of this course is learning to build software *with* an AI agent, not just learning to build AI software. When everyone uses the same tool:

- Instructions, demos and in-class examples work the same on every laptop.
- We can share tips, prompts, project rules files (`CLAUDE.md`) and skills that work for everyone.
- Dr. Fisher builds the course materials with this same setup, so what you see in class is what you'll use.

### Cost

- **Claude Pro costs $20/month** if you pay monthly.
- Choose **monthly**, not annual. The annual plan is cheaper per month ($17) but bills $200 up front for the year.
- You need it for the length of the term (Nov 30 – Feb 25), about 3 months or **roughly $60 total**. You can cancel after the term, or keep it if you find it useful.
- If the cost is a hardship, please talk to Dr. Fisher privately.

---

## 1. Sign up for Claude Pro

1. Go to [claude.ai](https://claude.ai) and create an account, or log in if you already have one.
   - Use an email you'll keep. Your Rose-Hulman email is fine, but a personal email keeps working after you graduate.
2. Open the plan options at [claude.com/pricing](https://claude.com/pricing) (or **Settings → Billing** in claude.ai) and choose **Pro**.
3. Select **monthly** billing and complete the checkout.
4. Confirm your plan shows **Pro** under **Settings → Billing**.

> Already on Claude Max? That also works, but a free account does **not** include Claude Code.

---

## 2. Install the Claude Code extension

The guides use the VS Code extension. If you'd rather work in a terminal, Claude Code also has a command line version that does exactly the same things; you'll install it in [GitHub MCP setup](GitHub_MCP_Setup.md#1-install-the-claude-code-command-line). Use whichever you like.

1. Open VS Code.
2. Click the **Extensions** icon <img src="images/vscode_extensions_icon.svg" width="18" alt="Extensions icon"> in the left sidebar.
3. Search for **Claude Code**.
4. Install **Claude Code for VS Code** by **Anthropic** (ID: `anthropic.claude-code`). There are lookalike extensions, so check the publisher.
5. When the install finishes, look for the orange Claude spark <img src="../images/claude_spark.svg" width="16" alt="Claude spark icon"> in the left sidebar, next to the Extensions icon. That's where you'll open Claude Code.
   - Don't see the spark? Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`) and run **Developer: Reload Window**.
6. VS Code may also have a **Copilot Chat** panel open on the right side of the window. VS Code ships with Copilot built in, and this course uses Claude instead. Close that panel with its **X** so it doesn't get confused with Claude Code.

---

## 3. Sign in

1. Open Claude Code using any of these:
   - The **✻ Claude Code** item in the bottom-right status bar (works even with no file open)
   - The **spark icon** in the top-right of the editor (appears when a file is open)
   - The **spark icon** in the left Activity Bar
2. Click **Sign in** on the first-run screen.
3. Your browser opens. Log in to the Claude account you set up with Pro and approve the connection.
4. Go back to VS Code. You should see a prompt box ready for your first message.

You **don't** need an API key. Your Pro subscription covers Claude Code.

If you see **"Not logged in · Please run /login"**, the sign-in screen should reopen on its own. If it doesn't, run **Developer: Reload Window**.

---

## 4. Learning to use Claude in VS Code

### The basics

- **Open a folder, not just a file.** Claude works on the folder (project) you have open in VS Code, and it can read, search and edit files in it.
- **Type your request in plain English** and press Enter. Use `Shift+Enter` for a new line.
- **Claude sees what you select.** Highlight some code in the editor and the prompt box shows how many lines are selected. Ask "what does this do?" and Claude knows what "this" is.
- **Switch between the editor and Claude** with `Cmd+Esc` (Mac) or `Ctrl+Esc` (Windows/Linux).

### Point Claude at files with `@`

Type `@` followed by a file or folder name to hand Claude that content:

```text
Explain the logic in @app.py
What's in @Labs/ ?
Why does @app.py#20-35 crash when the list is empty?
```

- `Option+K` (Mac) / `Alt+K` (Windows/Linux) inserts an `@` reference to your current selection, line numbers included.
- `@terminal:<name>` gives Claude a terminal's output, so you don't have to copy and paste error messages. To make it reliable:
  1. Right-click the terminal's tab, choose **Rename**, and give it a unique name (e.g. `forclaude`). The default `zsh` or `bash` name often matches the wrong terminal, or opens a new empty one.
  2. Type `@terminal:forclaude` in your prompt. The popup will say **No files found**. Ignore it and send your message anyway.
- You can paste screenshots straight into the prompt box.

### Permission modes: how much Claude does on its own

The mode shows at the bottom of the prompt box. Click it to change it.

| Mode | What happens | When to use it |
|---|---|---|
| **Manual** | Claude asks before editing files and before most commands. Edits appear as a diff you **accept** or **reject**. | When you're learning, or in code you care about. **Start here.** |
| **Plan** | Claude describes what it will do and waits for your approval before changing anything. Type `/plan` to switch. | Bigger changes, where you want to agree on the approach first |
| **Edit automatically** | Claude edits files without asking. | Small, low-risk tasks you'll review afterward |
| **Auto** | A safety classifier approves most actions so Claude can keep working. | When you're comfortable and checking results with tests or git |

> **You are responsible for code you submit.** Read the diffs. If you can't explain a change, ask Claude to explain it, or reject it.

### Slash commands

Type `/` in the prompt box to see the commands. A slash command must be the **only thing in the prompt**: type it and press Enter, with nothing else in the message.

**Try these four now:**

- `/usage`: see how much of your Pro usage limit you've used.
- `/model`: switch which Claude model you're using.
- `/btw`: ask a quick side question. The question and answer stay out of your main conversation, so they don't clutter it or use up its context.
- `/clear`: wipe the conversation and start fresh. Use it whenever you switch to a new task. Old, unrelated conversation confuses Claude and burns through your usage limit.

Good to know about, but you won't need it in this class:

- `/init`: Claude reads a project's code and writes a `CLAUDE.md` file describing it (see below). It's useful when you join an existing codebase that has no `CLAUDE.md` yet. That won't happen in this course, because every repo you work in here will already have one or you'll write it yourself.

### `CLAUDE.md`: give Claude standing instructions

A `CLAUDE.md` file at the top of a project is read at the start of every conversation. It's where you record what the project is, how it's organized, and the rules to follow. This course's documents repo has one, and every project you build this term should too. We'll spend real class time on writing good ones.

### Skills: reusable procedures

A **skill** is a set of instructions for a task you do over and over, saved in `.claude/skills/<name>/SKILL.md`. You run one by typing `/<name>`, and Claude can also use it on its own when your request matches. For example, this repo has a `/calendar-edit` skill that Dr. Fisher uses to update the course calendar.

### Undo and history

- **Rewind:** hover over any of your earlier messages and choose **Rewind code to here** to undo Claude's changes after that point.
- **Fork:** **Fork conversation from here** tries a different direction without losing the original.
- **Session history:** the history button at the top of the Claude panel lets you resume past conversations.
- **Use git anyway.** Commit before asking for big changes, so `git diff` shows exactly what Claude did.

### Usage limits

Pro has a usage limit that resets every few hours, and a weekly limit on top of that. `/usage` shows both. To make them last:

- Start a **new conversation** (or `/clear`) for each new task. Long conversations use more of your limit.
- Be specific: point at files with `@` instead of saying "look through everything."
- Check `/usage` if you're about to start a big task.

---

## 5. Practice: explore this course repo with Claude

1. Clone this repo and open it in VS Code. There are several ways to clone (the `git` command line, VS Code, GitHub Desktop). Use **GitHub Desktop** here so you get used to it, because this course uses it to start pull requests, review diffs and more.
   - Install it from [desktop.github.com](https://desktop.github.com) and sign in (full setup is in [GitHub org setup, step 4](GitHub_Org_Setup.md#4-install-github-desktop)).
   - **File → Clone repository → URL**, paste `https://github.com/CSSE417-AI-Apps/documents`, choose where to save it, and click **Clone**.
   - **Repository → Open in Visual Studio Code**.
   - Already cloned it during GitHub setup? Just open it from GitHub Desktop.

2. Open Claude Code and make sure you're in **Manual** mode.
3. Try these prompts:
   - `What is this repo for? Read @CLAUDE.md`
   - `Using @README.md, how many class meetings are there, and which days have no class?`
   - `What do I need to do for Lab 1? @Labs/Lab_1_Search_Podcast_Transcripts.md`
   - Select a few rows of the calendar table in `README.md` and ask: `Explain the Markdown syntax in my selection.`
4. Ask Claude to make a small change, such as `Add my name to the end of README.md`. Look at the diff, then **reject** it. (Don't push changes to the course repo. This is just practice.)

You're done when Claude answers questions about the repo and you've seen an edit diff.
