# terptop

You will build the top-three-scores tool. You'll not be graded from the code, but the specification, the tests, and the branch-and-review workflow. Use an AI assistant for any part you like. You are accountable for all of it.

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
>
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

## Grading weight

| Piece                           | Weight |
|----------------------------------|-------:|
| `SPEC.md` (requirements)         |   35%  |
| `test_terptop.py` (test suite)   |   30%  |
| Branch / PR / review workflow    |   30%  |
| `terptop.py` (implementation)    |    5%  |

## Workflow

1. Create a branch for your work.
2. Write `SPEC.md` first, covering the edge cases above.
3. Write `test_terptop.py` against the spec -- before, or independent of,
   the implementation.
4. Implement `terptop.py` (AI assistance is fine) until the tests pass.
5. Open a PR. All tests must pass locally before merging.
6. Get the PR reviewed before merging.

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
terptop/
├── README.md                  what this is, how to run it
├── SPEC.md                    the requirements -- written by YOU
├── requirements.txt           pytest
├── terptop.py                 the code (AI-drafted is fine)
└── test_terptop.py            the contract, derived from SPEC.md
```
