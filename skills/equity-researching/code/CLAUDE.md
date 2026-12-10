# The skill's code

This file provides guidance to Claude Code (claude.ai/code) when working in `skills/equity-researching/code/`. The repository's own `CLAUDE.md`, at the top, still applies.

## Layout

```
code/
  CLAUDE.md                 this file: tooling and checks for all the code
  pyproject.toml            the `lint` group (complexipy, ruff), [tool.ruff] and [tool.complexipy]
  uv.lock                   the exact versions uv installs
  Makefile                  lint, complexity check and tests (`make help` lists them)
  check_complexity.py       fails a change that makes a function's cognitive complexity worse
  agent_docs/
    complexity.md           how to fix a function check_complexity.py reports
  valuation/
    CLAUDE.md               the DCF's method, commands, tests and rules: read it before changing anything there
    dcf.py                  DCF and reverse DCF from "Expectations Investing"
    tests/                  pytest tests against the book's own numbers, one file per group
      conftest.py           pytest setup: makes dcf importable; lists the groups
      util.py               shared tolerances, helpers, and the tests' log
      figures.py            the published numbers the tests compare against
```

This directory is the code's own project, with `valuation/` as its first module. A new module is a folder beside `valuation/`; add it to `paths` in `[tool.complexipy]` so the complexity check covers it.

## Checking a change

Run `make` from this directory before calling a change done. Every command here (make, uv, ruff, `check_complexity.py`) runs from this directory, where `pyproject.toml` is. `make` runs, in order:

- `make lint`: `ruff check` over this directory, with the rules in `[tool.ruff]`.
- `make complexity`: `check_complexity.py --base HEAD`, every changed Python file under the `paths` in `[tool.complexipy]` against the last commit, untracked files included. `make complexity BASE=main` checks a whole branch; `make complexity-staged` checks only what is staged.
- `make test`: the `dcf.py` tests.

uv installs the tools from `uv.lock` on first use; `make install` does it up front.

When the complexity check fails, follow `agent_docs/complexity.md`: split the function, never change what it computes. Functions already over the limit pass until a change makes them worse. The check compares a function with its version before the change, so a function moved between files in an uncommitted change looks new: commit a move on its own first.

## Rules

- Python cache files are ignored (`.gitignore`); run Python with `python3 -B` to avoid creating them.
- `ruff format` is not adopted: it would re-lay out most of the code, including the hand-aligned published numbers in `valuation/tests/figures.py`. Do not run it over the code without asking.
- A refactor must not change behaviour. In `valuation/`, the tests compare against published figures to 1e-12, so they must pass unchanged.
