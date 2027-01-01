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

Try each check. Use a **fake** `.env` file, never a real password.

| Try this | You should see |
|---|---|
| `/status` | Your project settings file is loaded |
| `/permissions` | Your allow and deny rules |
| Ask Claude to run `pytest` | It runs without asking you |
| Ask Claude to read `.env` | It is blocked |
| Ask Claude to run `git push` | It is blocked |
| Ask Claude for a badly formatted edit to a Python file | The file is clean afterwards |

Create `SETUP.md` and write down:

- what happened in each check, and how you fixed any that failed
- one line from `CLAUDE.md` and one from `settings.json`, and why each belongs
  in that file and not in the other
- how you used AI in this lab, and one suggestion from Claude that you
  rejected or corrected (finish this part at the end)

## Step 4: Build chulatop

1. **Write `SPEC.md`.** Decide what the tool does in each case:
   - two students tie, for example for third place
   - there are fewer than three scores, or none
   - a score is invalid, such as text, a negative number or one out of range
   - how the user gives the scores, and exactly what the output looks like
2. **Write `test_chulatop.py` from the spec**, not from the code. Run `pytest`
   and see the tests fail.
3. **Write `chulatop.py`** until the tests pass. Claude can draft it.
4. **Use `/add-case`** at least once, for a case that your tests do not cover
   yet.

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
