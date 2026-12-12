# The plugin's code

This file provides guidance to coding agents when working in `code/`, the Python code every skill in the plugin may use. The repository's own `AGENTS.md`, at the top, still applies.

## Layout

```
code/
  AGENTS.md                 this file: tooling and checks for all the code
  pyproject.toml            [project] (the Python version only), the `lint` group (complexipy, ruff), [tool.ruff] and [tool.complexipy]
  uv.lock                   the exact versions uv installs
  Makefile                  lint, complexity check and tests (`make help` lists them)
  check_complexity.py       fails a change that makes a function's cognitive complexity worse
  git-hooks/                pre-commit and pre-push hooks that run the checks (`make hooks` installs them)
  agent_docs/
    complexity.md           how to fix a function check_complexity.py reports
  valuation/
    AGENTS.md               the DCF's method, commands, tests and rules: read it before changing anything there
    dcf.py                  DCF and reverse DCF from "Expectations Investing"
    tests/                  pytest tests against the book's own numbers, one file per group
      conftest.py           pytest setup: makes dcf importable; lists the groups
      util.py               shared tolerances, helpers, and the tests' log
      figures.py            the published numbers the tests compare against
```

This directory is the code's own project, with `valuation/` as its first module. A new module is a folder beside `valuation/` with its own `tests/` folder; add it to `paths` in `[tool.complexipy]` so the complexity check covers it. The Makefile finds it by its `tests/` folder.

**Modules never import each other.** Code that more than one module uses lives in `lib/`, beside the modules (add it to `paths` too when you create it). Modules may import from `lib/`; `lib/` imports from no module.

## Checking a change

Run `make` from this directory before calling a change done. Every command here (make, uv, ruff, `check_complexity.py`) runs from this directory, where `pyproject.toml` is. `make` checks what the change touches, and runs, in order:

- `make lint`: `ruff check` over this directory, with the rules in `[tool.ruff]`.
- `make complexity`: `check_complexity.py --base HEAD`, every changed Python file under the `paths` in `[tool.complexipy]` against the last commit, untracked files included. `make complexity BASE=main` checks a whole branch; `make complexity-staged` checks only what is staged.
- `make test`: the tests of each module changed since `HEAD` (untracked files included). A change to anything shared (`lib/`, `pyproject.toml`, `uv.lock`, `Makefile`) tests every module. A change to documentation alone tests none. `make test MODULE=valuation` tests one module.

uv installs the tools from `uv.lock` on first use; `make install` does it up front.

`make hooks` installs the git hooks in `git-hooks/`: before a commit, `make lint complexity-staged`; before a push, `make all` against `origin/main`. Never skip them with `--no-verify` (the repository's `.claude/settings.json` denies it); fix what they report instead. CI (`.github/workflows/checks.yml` at the top of the repository) runs ruff, the complexity check and every module's tests on each pull request, and `main` accepts only changes that pass.

When the complexity check fails, follow `agent_docs/complexity.md`: split the function, never change what it computes. Functions already over the limit pass until a change makes them worse. The check compares a function with its version before the change, so a function moved between files in an uncommitted change looks new: commit a move on its own first.

## Rules

- Python cache files are ignored (`.gitignore`); run Python with `python3 -B` to avoid creating them.
- `ruff format` is not adopted: it would re-lay out most of the code, including the hand-aligned published numbers in `valuation/tests/figures.py`. Do not run it over the code without asking.
- A refactor must not change behaviour. In `valuation/`, the tests compare against published figures to 1e-12, so they must pass unchanged.
