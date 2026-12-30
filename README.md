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

Create these five files. The linked pages show the format of each one.

| File | What it must do | Format |
|---|---|---|
| `CLAUDE.md` | Give the test command, two or more project rules, and one fact that Claude cannot learn from the code. One rule must say that tests come from `SPEC.md`, not from `chulatop.py`. | [Memory](https://code.claude.com/docs/en/memory) |
| `.claude/settings.json` | Allow `pytest` and `git diff`. Deny reading `.env` and deny `git push`. Register the hook below. | [Permissions](https://code.claude.com/docs/en/permissions) |
| `.claude/hooks/format.sh` | After each edit by Claude, format all Python files with `ruff format "$CLAUDE_PROJECT_DIR"`. | [Hooks](https://code.claude.com/docs/en/hooks) |
| `.claude/skills/add-case/SKILL.md` | `/add-case <edge case>` finds the case in `SPEC.md`, writes a failing test, fixes the code and runs `pytest`. If the spec does not cover the case, it stops and asks you. | [Skills](https://code.claude.com/docs/en/skills) |
| `.claude/agents/code-reviewer.md` | Check a change against `SPEC.md` and `CLAUDE.md`, and report bugs and missing tests. It must not be able to edit files. | [Subagents](https://code.claude.com/docs/en/sub-agents) |

For the hook, use this command in `settings.json`, so that it works from any
folder:

```json
"command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format.sh"
```

On macOS and Linux, also run `chmod +x .claude/hooks/format.sh`.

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
- one thing you put in `CLAUDE.md`, one you put in `settings.json`, and why
  each belongs there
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
