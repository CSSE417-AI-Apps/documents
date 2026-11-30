---
name: daily-quiz
description: Write a printable daily paper quiz for a CSSE 417 class day, as a Markdown file in DailyQuizzes/. Use whenever Dr. Fisher asks for a daily quiz, a quiz for Day N, or "today's quiz".
---

# Writing a daily quiz

Every class day has a short **paper** quiz. It's partly an attendance tool and partly a learning exercise: easy questions about the day's material (or the material just before it), filled in during class. Students do it alone first, then with their team, then with anyone.

## 1. Ask before writing

Ask Dr. Fisher these (use AskUserQuestion when it helps), unless the request already answers them:

1. **Which Day?** The Day number (1..39) from the calendar in the root `README.md`. Read that day's row and any slides or labs it links, so the questions match what's actually taught.
2. **Title:** a short name for the quiz (usually the day's main topic).
3. **Focus:** which ideas, steps or facts students should walk away with. Anything to avoid?
4. **Special items:** e.g. "Moodle word of the day" blanks, team-specific fill-ins, a diagram to label.

Then draft, and show the questions in chat before polishing if the content is uncertain.

## 2. File

- Path: `DailyQuizzes/Daily_Quiz_<NN>_<Short_Title>.md`, where `NN` is the two-digit **class Day** number (not the week).
- If Dr. Fisher already created the file (even empty), fill that file in; don't rename it without asking.

## 3. Template

Every quiz starts with this header and the Moodle question, exactly:

```markdown
<div align="right" style="float: right;">Grade __________ / 10</div>
CSSE 417 – AI Apps<br>
Rose-Hulman Institute of Technology
<div align="right">Name __________________________________</div>

## Daily Quiz <NN> - <Title>

**Did you go to Moodle to mark that you are here?** &emsp;&emsp; ☐ Yes &emsp;&emsp; ☐ No (then go do it)

---
```

Then the questions. Mix these formats:

- **True/False** as a table (prints cleanly, keeps T and F lined up):

  ```markdown
  Circle True (T) or False (F) for each statement below.

  | Statement | | |
  |---|:-:|:-:|
  | Each day in this class you have a short **paper** quiz. | T | F |
  ```

- **Fill in the blank:** `The ______________________ is ...`
- **Short answer:** the question, followed by `<br><br><br>` for writing space.
- **Check all that are true:** a `- [ ]` list, and say how many are true when that helps ("3 are true, 1 is false").
- **Pick one:** `metal pins up &emsp; or &emsp; metal pins down` style, for circling.

## 4. Rules

- **One printed page.** Roughly 6-10 short items. Scored out of 10.
- **Easy and fair:** a student who was in class (or did the reading) should get nearly everything. Questions check attention and key takeaways, not trivia.
- Use the course's real terms (teams of 3, GitHub Desktop, Claude Code, Search Podcast Transcripts, etc.). Don't carry over another course's details.
- **No answers in the file.** This repo is public and students can see it. Give Dr. Fisher an answer key in chat instead.
- Don't link quizzes from the calendar unless asked.
- Don't guess private Moodle links; use `*(TODO: add link)*`.

## 5. Printing

The file is meant to be printed. From VS Code: open the Markdown preview, then use a Markdown-to-PDF extension or open the preview in a browser and print. Check it fits on one page.
