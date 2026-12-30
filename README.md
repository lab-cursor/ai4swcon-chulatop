# terptop

You will set up Claude Code for a small project, then use that setup to build a tool that prints the top three exam scores. Most of your grade comes from the specification, the tests, the Claude Code files, and the branch-and-review workflow. The code itself counts for very little. Use an AI assistant for any part you like. You are accountable for all of it.

## Course

This lab is part of **2110508 Artificial Intelligence and Tools for Software Construction** (ปัญญาประดิษฐ์และเครื่องมือเพื่อการสร้างซอฟต์แวร์).

| | |
|---|---|
| Semester | Second semester, academic year 2569 (2026) |
| Department | Computer Engineering, Faculty of Engineering, Chulalongkorn University |
| Instructor | Dr. Chaiyong Ragkhitwetsagul |
| Related topic | Week 1: AI for software construction (how LLMs generate code, CLI agents) |
| Learning outcome | CLO1: Explain concepts of AI tools and techniques for software construction |

Course rules that apply to this lab:

- **Individual work:** assignments are individual unless stated otherwise. You may discuss general concepts, but do not share, copy or publicly post solutions. Submitting your own fork as described below is fine.
- **Using AI:** you may use AI tools if you disclose how you used them. Review and test the code, and be able to explain it.

See the course syllabus for the full policies.

> This exercise is adapted from "Project: TerpTop, the Inverted Assignment"
> in [Introduction: This Is Not an AI Class](https://www.cs.umd.edu/class/fall2026/cmsc389A/Intro.html),
> part of *CMSC 389A: Modern Software Development with Gen AI* (Fall 2026)
> at the University of Maryland.

## What to implement

`terptop` takes a list of exam scores and prints the top three, highest
first. Before writing any code, write `SPEC.md` and decide -- explicitly --
what the tool does about the things a model would otherwise decide
silently:

- **ties** -- e.g. two students share the 3rd-highest score
- **fewer than three scores**, including zero scores
- **invalid input** -- non-numeric, negative, out of range, etc.
- **how input is provided** (CLI args? stdin? a file?) and the exact
  output format

`SPEC.md` is the contract. `test_terptop.py` must be derived from
`SPEC.md` -- never from whatever `terptop.py` happens to do. Once the spec
and tests exist, `terptop.py` itself can be AI-drafted; that's expected.

## Set up Claude Code

Fork and clone this repository first (steps 1 and 2 of the
[workflow](#workflow)). Then create the files below before you write the
spec. The slide numbers refer
to the Week 1 slides. The slides use a task list as their example, so adapt
each file to `terptop` instead of copying it.

### Before you start

- Install Claude Code (slide 49).
- Create a virtual environment and install the Python tools:

  ```sh
  python3 -m venv .venv
  source .venv/bin/activate        # Windows (Git Bash): source .venv/Scripts/activate
  python -m pip install --upgrade pip
  pip install -r requirements.txt
  ```

- Start Claude Code from this same terminal (`claude`, or `code .` for VS
  Code), so that the hook can find `ruff`.
- Install [`jq`](https://jqlang.org/download/). The hook needs it.
- On Windows, also install [Git for Windows](https://git-scm.com/downloads/win),
  because the hook is a Bash script.
- Press Shift+Tab until you see **Manual** mode (slide 51), and read each
  request before you approve it.

### Files to create

**1. `CLAUDE.md`: what Claude should know** (slides 55 and 65)

- Type `/init` to get a first draft, then cut it down.
- Include the test command, at least two project rules, and at least one
  fact that Claude cannot learn from the code.
- State that tests come from `SPEC.md`, never from `terptop.py`.

**2. `.claude/settings.json`: what Claude may do** (slide 64)

- Allow `pytest` and `git diff`.
- Deny reading `.env`, and deny `git push`. You push your work yourself,
  from your own terminal.

Deny rules stop common mistakes, but they are not a complete security
barrier. For example, `git -C . push` is not caught by a `git push` rule.

**3. `.claude/hooks/format.sh`: what always runs** (slide 69)

- After each edit to a Python file, run `ruff format` on that file.
- Register the hook in `.claude/settings.json`. Use this command, which
  works from any folder:

  ```json
  "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format.sh"
  ```

- On macOS and Linux, make the script executable:
  `chmod +x .claude/hooks/format.sh`

**4. `.claude/skills/add-case/SKILL.md`: a prompt you use often** (slide 67)

- `/add-case <edge case>` should add one edge case to the project, for
  example `/add-case two students tie for third place`.
- It should find the case in `SPEC.md`, write a test that fails, fix the
  code, run `pytest`, and summarize the change.
- If `SPEC.md` does not cover the case, it should stop and ask you. The
  decision is yours, not Claude's.

**5. `.claude/agents/code-reviewer.md`: a second pair of eyes** (slide 68)

- It should check a change against `SPEC.md` and `CLAUDE.md`, and look for
  bugs and missing tests.
- Give it only the tools that it needs. It must not be able to edit files.

### Test your setup

Test your setup like you test code (slide 71). Try each check below, and
record what happened in `SETUP.md`.

| Try this | You should see |
|---|---|
| `/status` | Your project settings file was loaded |
| `/permissions` | Your allow and deny rules |
| Ask Claude to run `pytest` | It runs without asking you |
| Ask Claude to read a **fake** `.env` file | It is blocked |
| Ask Claude to run `git push` | It is blocked |
| Ask for a badly formatted edit to a Python file | The file is clean after the hook |

Never put a real password or key in `.env` for this test.

`SETUP.md` should contain:

- **Test results:** for each check, what you tried, what you expected, and
  what happened. If a check failed, say how you fixed it.
- **One rule or request:** pick one thing you put in `CLAUDE.md` and one you
  put in `settings.json`, and explain why each belongs there (slide 65).
- **AI use:** how you used AI in this lab, and one suggestion from Claude
  that you rejected or corrected.

## Workflow

1. Fork this repository on GitHub, then clone **your fork**:

   ```sh
   git clone https://github.com/YOUR_USERNAME/ai4swcon-terptop.git
   cd ai4swcon-terptop
   ```

2. Create a branch for your work.
3. Create the Claude Code files, test them, record the results in
   `SETUP.md`, and commit.
4. Write `SPEC.md`, covering the edge cases above.
5. Write `test_terptop.py` against the spec -- before, or independent of,
   the implementation. Run it and see it fail.
6. Implement `terptop.py` (AI assistance is fine) until the tests pass.
7. Use `/add-case` at least once, for an edge case that your tests do not
   cover yet.
8. Push your branch and open a PR **inside your own fork**. GitHub selects
   the original repository by default, so change **base repository** to
   `YOUR_USERNAME/ai4swcon-terptop` before you create the PR. All tests must
   pass locally before merging.
9. Ask Claude to review the change with the `code-reviewer` agent. Then read
   the change yourself and write your own review on the PR: what the agent
   found, whether you agree, and what it missed.
10. Fix what needs fixing, then merge.

Commit after each step, so you always have a point to go back to.

## Submission

Submit the URL of your fork to MyCourseVille. It looks like `https://github.com/YOUR_USERNAME/ai4swcon-terptop`.

## Grading weight

| Piece                                 | Weight |
|---------------------------------------|-------:|
| `SPEC.md` (requirements)              |   30%  |
| `test_terptop.py` (test suite)        |   25%  |
| Claude Code files and `SETUP.md`      |   20%  |
| Branch / PR / review workflow         |   20%  |
| `terptop.py` (implementation)         |    5%  |

## Running it

```sh
pip install -r requirements.txt
python terptop.py <scores...>
```

## Testing

```sh
pip install -r requirements.txt
pytest
```

You may use AI assistance freely, but you're fully responsible for
everything you submit -- verify before you rely.

## File structure

```
ai4swcon-terptop/
├── README.md                  what this is, how to run it
├── CLAUDE.md                  what Claude should know -- written by YOU
├── SETUP.md                   your setup tests and AI use -- written by YOU
├── SPEC.md                    the requirements -- written by YOU
├── requirements.txt           pytest and ruff
├── terptop.py                 the code (AI-drafted is fine)
├── test_terptop.py            the contract, derived from SPEC.md
├── .gitignore                 keeps .env and personal settings out of git
└── .claude/
    ├── settings.json          permissions, and the hook registration
    ├── hooks/
    │   └── format.sh          formats Python files after each edit
    ├── skills/
    │   └── add-case/
    │       └── SKILL.md       the /add-case skill
    └── agents/
        └── code-reviewer.md   the read-only reviewer
```
