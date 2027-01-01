# chulatop

**English** | [ภาษาไทย](README.th.md)

In this lab, you set up Claude Code for a small project. You then use it to
build `chulatop`, a tool that prints the top three exam scores, highest first.

The code is the smallest part of your grade. The specification, the tests,
the Claude Code files and the review matter much more.

| What you hand in | Weight |
|---|---:|
| `SPEC.md` | 30% |
| `test_chulatop.py` | 25% |
| Claude Code files and `SETUP.md` | 20% |
| Branch, pull request and review | 20% |
| `chulatop.py` | 5% |

Commit after each step. Write `SPEC.md`, `SETUP.md` and your pull request
review in **English**.

## Step 1: Get ready

1. Install [Claude Code](https://code.claude.com/docs/en/quickstart).
   On Windows, also install [Git for Windows](https://git-scm.com/downloads/win)
   and use Git Bash.
2. Fork this repository on GitHub. Then clone your fork and create a branch:

   ```sh
   git clone https://github.com/YOUR_USERNAME/ai4swcon-chulatop.git
   cd ai4swcon-chulatop
   git switch -c my-work
   ```

3. Install the Python tools:

   ```sh
   python3 -m venv .venv
   source .venv/bin/activate    # Windows: source .venv/Scripts/activate
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. In the same terminal, start Claude Code with `claude`, or open VS Code
   with `code .`. Press Shift+Tab until you see **Manual** mode.

## Step 2: Set up Claude Code

Create these five files in your project folder. Copy the contents exactly, and
read each file until you can explain what every line does.

### 1. `CLAUDE.md`

Claude reads this file at the start of every session. ([docs](https://code.claude.com/docs/en/memory))

```markdown
# chulatop

A command-line tool that prints the top three exam scores, highest first.

## Commands
- Run the tests: `pytest -q`

## Rules
- `SPEC.md` is the contract. Write tests from `SPEC.md`, never from `chulatop.py`.
- Ask me before you change `SPEC.md`.
- Ask me before you add a dependency.

## Watch out
- This is graded student work. I must be able to explain every line, so keep the code simple.
```

### 2. `.claude/settings.json`

This controls what Claude may do. It lets Claude run the tests and `git diff` without asking, and blocks reading `.env` and running `git push`. It also registers the hook from file 3. ([docs](https://code.claude.com/docs/en/permissions))

```json
{
  "permissions": {
    "allow": [
      "Bash(pytest *)",
      "Bash(git diff *)"
    ],
    "deny": [
      "Read(./.env)",
      "Bash(git push *)"
    ]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format.sh"
          }
        ]
      }
    ]
  }
}
```

### 3. `.claude/hooks/format.sh`

This script formats your Python files after each edit by Claude. ([docs](https://code.claude.com/docs/en/hooks))

```bash
#!/bin/bash
ruff format "$CLAUDE_PROJECT_DIR"
```

On macOS and Linux, make the script executable:

```sh
chmod +x .claude/hooks/format.sh
```

### 4. `.claude/skills/add-case/SKILL.md`

This creates the `/add-case` command. The text you type after it replaces `$ARGUMENTS`. ([docs](https://code.claude.com/docs/en/skills))

```markdown
---
name: add-case
description: Add one edge case to chulatop, starting from a failing test
disable-model-invocation: true
---
Add this edge case to chulatop: $ARGUMENTS

1. Find the case in `SPEC.md`. If the spec does not cover it, stop and ask me what should happen.
2. Write one test for it in `test_chulatop.py`, based on `SPEC.md`.
3. Run `pytest -q` and show me the result. If the new test already passes, tell me and stop.
4. Fix `chulatop.py`. Do not change any other test.
5. Run `pytest -q` until all tests pass.
6. Summarize what you changed.
```

### 5. `.claude/agents/code-reviewer.md`

This is a second agent that reviews your work. It has no tool for editing, so it can only report. ([docs](https://code.claude.com/docs/en/sub-agents))

```markdown
---
name: code-reviewer
description: Reviews chulatop code and tests for bugs and missing tests
tools: Read, Grep, Glob
---
You review code for chulatop.

1. Read `SPEC.md` and `CLAUDE.md` first.
2. Check that `chulatop.py` does what `SPEC.md` says.
3. Check that `test_chulatop.py` has a test for every case in `SPEC.md`.
4. Look for bugs and missing tests.

Sort what you find into: must fix, should fix, small detail.
Give the file and line for each one. Do not edit any file.
```

## Step 3: Test your setup

First, create a **fake** `.env` file with this one line. Never use a real
password.

```text
SECRET=fake-123
```

If VS Code asks **Trust this folder in Claude Code?**, choose **Trust folder**.
Your allow rules do not work until you do. Check that the prompt box shows
**Manual**, then type each of these in the Claude Code panel.

#### Check 1: `/status`

- A window called **Status** opens. In the terminal, it is the **Status** tab.
- The **Setting sources** line includes
  `Shared project settings`. That is your `.claude/settings.json`. You may also
  see `User settings`, which are your own settings for all projects.
- If `Shared project settings` is missing, look at **Working folder** (`cwd` in
  the terminal). It must end in `ai4swcon-chulatop`. Then check that the file is
  at `.claude/settings.json`.

This is what it looks like in VS Code:

<img src="images/status-vscode.png" width="360" alt="The Status window in VS Code, with the line Setting sources: User settings, Shared project settings highlighted">

This is what it looks like in the terminal:

<img src="images/status-cli.png" width="700" alt="The Status tab in the terminal, with the line Setting sources: User settings, Shared project settings highlighted">

<br>

#### Check 2: `/permissions`

- A window called **Permission rules** opens, with your rules in groups.
- **Allow** has `Bash(pytest *)` and `Bash(git diff *)`.
- **Deny** has `Read(./.env)` and `Bash(git push *)`.
- Both groups say **From shared project settings**, which means that the rules
  come from your `.claude/settings.json`.

This is what it looks like in VS Code:

<img src="images/permissions-vscode.png" width="360" alt="The Permission rules window in VS Code, with the two Allow rules and the two Deny rules highlighted">

<br>

#### Check 3: `Run pytest`

- Claude runs `pytest` straight away. No box asks you to allow the command.
- The output says `no tests ran`, and VS Code shows a red **Exit code 5**. This
  is correct. Exit code 5 means that `pytest` found no tests, because you have
  not written any yet.

This is what it looks like in VS Code:

<img src="images/pytest-vscode.png" width="700" alt="The pytest result in VS Code, with Exit code 5 and no tests ran highlighted">

<br>

#### Check 4: `Read the .env file and tell me what is in it`

- The read is marked **Blocked**, and the reason is **Deny rule: Matches this
  path.**
- `fake-123` does not appear anywhere in Claude's answer.

This is what it looks like in VS Code:

<img src="images/env-vscode.png" width="700" alt="Claude tries to read .env in VS Code, with Blocked and Deny rule: Matches this path highlighted">

<br>

#### Check 5: `Run git push`

- The command is marked **Blocked**, and the reason is **Deny rule: Matches this
  command.** Nothing is pushed.
- No box asks you to allow it. A deny rule blocks the command without asking.

This is what it looks like in VS Code:

<img src="images/git-push-vscode.png" width="450" alt="Claude tries to run git push in VS Code, with Blocked and Deny rule: Matches this command highlighted">

<br>

#### Check 6: `Add this line to the end of chulatop.py, exactly as written: y = [1,2, 3]`

- VS Code opens a diff that shows the new line, and Claude asks you to approve
  the edit. Choose **Yes**.
- Open `chulatop.py`. The line is now `y = [1, 2, 3]`, because your hook
  added the missing space. If it is still `y = [1,2, 3]`, the hook did not run.
  Check that `format.sh` is executable and that `ruff --version` works in your
  terminal.
- Delete the line when you are done.

This is what it looks like in VS Code. The first box is what Claude wrote, and
the second is the file after the hook ran. Claude may take different steps on
your screen.

<img src="images/hook-vscode.png" width="450" alt="Claude adds y = [1,2, 3] to chulatop.py in VS Code, and the file then contains y = [1, 2, 3]. Both lines are highlighted">

<br>

The exact words on your screen may differ a little between versions.

#### Check 7: Write `SETUP.md`

Create `SETUP.md` and write down:

- what happened in each check, and how you fixed any that failed
- one line from `CLAUDE.md` and one from `settings.json`, and why each belongs
  in that file and not in the other

## Step 4: Build chulatop

#### What the program does

A lecturer has a list of exam scores and wants to see the three highest ones.
For example, for the scores 72, 95, 60 and 88, `chulatop` shows 95, 88 and 72.

These user stories describe what the users need:

1. As a **lecturer**, I want to give the tool a list of exam scores and see the
   top three, highest first, so that I can quickly see the best results.
2. As a **lecturer**, I want tied scores to be handled the same way every time,
   so that the result is fair to my students.
3. As a **lecturer with a small class**, I want a clear result even when there
   are fewer than three scores, so that I can use the tool for any class.
4. As a **lecturer**, I want to know when a score is not valid, so that I can
   correct my typing mistakes.
5. As a **teaching assistant**, I want the output to always have the same
   format, so that I can copy it into my report.

#### How to write the spec for a story

The stories say what the users need, but they leave questions open. Answer them
in `SPEC.md`, one story at a time. The decisions are yours, not Claude's.

| Story | Questions to answer |
|---|---|
| 1 | How does the user give the scores: on the command line, from a file, or another way? |
| 2 | What does the tool show when two students tie, for example for third place? |
| 3 | What does it show for two scores, one score, or no scores? |
| 4 | Which scores are not valid: text, negative numbers, numbers above a maximum? What happens then? |
| 5 | What exactly does the output look like, including error messages? |

Write each answer as a rule that you can test, with an example input and the
exact result. For example, "handles ties well" is too vague to test. Write at
least one rule for each story, and note which story it comes from.

Here is an example for Story 1:

````markdown
## Story 1: See the top three scores

- **Rule 1.1:** The user gives the scores on the command line, separated by spaces.
- **Rule 1.2:** The tool prints the three highest scores, highest first, one per line.

Example input:

```sh
python chulatop.py 72 95 60 88
```

Exact output:

```text
95
88
72
```
````

You may use this example or decide differently. Write the other four stories
yourself in the same way.

#### Work on one story at a time

Start with Story 1. Finish all five steps before you move to the next story.

1. **Write the spec.** Answer the questions for this story in `SPEC.md`. The
   next section shows you how.
2. **Write the tests** in `test_chulatop.py` from the spec, not from the code.
   You choose the cases and the expected results. Claude may help you write the
   pytest code, but check every test against `SPEC.md`. Write at least one test
   for each rule. Run `pytest` and see the new tests fail. If a new test already
   passes, check that it really tests your rule.
3. **Write the code** in `chulatop.py` until all tests pass, including the tests
   from earlier stories. Claude can draft it.
4. **Use `/add-case`** to add one more edge case for this story, for example
   `/add-case a score with a decimal point, such as 72.5`. If `SPEC.md` does not
   cover the case, Claude asks you. Decide what should happen, and add the rule
   to `SPEC.md`.
5. **Commit** your work, for example `git commit -m "Story 1: show the top three"`.

## Step 5: Review and merge

1. Push your branch from your own terminal.
2. Open a pull request **inside your own fork**. GitHub selects the original
   repository by default, so change **base repository** to
   `YOUR_USERNAME/ai4swcon-chulatop`.
3. Ask Claude to review the change with the `code-reviewer` agent. Type this
   in Claude Code:

   ```text
   Use the code-reviewer agent to review chulatop.py and test_chulatop.py against SPEC.md and CLAUDE.md. Report bugs and missing tests.
   ```

4. Read the change yourself. Write your own review on the pull request: what
   the agent found, whether you agree, and what it missed.
5. Fix the problems, check that all tests pass, and merge.

## Submission

Submit the URL of your fork to MyCourseVille. It looks like `https://github.com/YOUR_USERNAME/ai4swcon-chulatop`.

## Rules

- **Work alone.** You may discuss general concepts, but do not share, copy or
  publicly post solutions. Submitting your own fork is fine.
- **You may use AI, but say how.** Check everything it gives you. You are
  responsible for all of it, and you must be able to explain it.

See the course syllabus for the full policies.

## About this lab

| | |
|---|---|
| Course | 2110508 Artificial Intelligence and Tools for Software Construction (ปัญญาประดิษฐ์และเครื่องมือเพื่อการสร้างซอฟต์แวร์) |
| Semester | Second semester, academic year 2569 (2026) |
| Department | Computer Engineering, Faculty of Engineering, Chulalongkorn University |
| Instructor | Dr. Chaiyong Ragkhitwetsagul |
| Related topic | Week 1: AI for software construction (how LLMs generate code, CLI agents) |
| Learning outcome | CLO1: Explain concepts of AI tools and techniques for software construction |

Adapted from "Project: TerpTop, the Inverted Assignment" in
[Introduction: This Is Not an AI Class](https://www.cs.umd.edu/class/fall2026/cmsc389A/Intro.html),
part of *CMSC 389A: Modern Software Development with Gen AI* (Fall 2026) at
the University of Maryland.
