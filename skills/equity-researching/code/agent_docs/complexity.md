# Cognitive Complexity

> How to fix a function that `check_complexity.py` reports, in a way that fits this repo

**When to check**: Before committing a change to a Python file in `code/`, or before you add a branch to a function that is already over the limit

`check_complexity.py` scores functions with [complexipy](https://github.com/rohaquinlop/complexipy) and compares each one with its version before the change. The limit is `max-complexity-allowed` in `[tool.complexipy]` in the `pyproject.toml` at the top of the repository, and the check covers the directories listed in `paths` there. A change fails when it adds a function over the limit, takes a function over the limit, or makes a function that is already over the limit more complex. Functions already over the limit pass until a change makes them worse. A function moved under the same name is compared with the function it replaces. A renamed function passes when its score is unchanged, and counts as new when it also grew. So does a function moved in from outside the checked directories.

Run it from the top of the repository (uv installs complexipy from the `lint` group in `pyproject.toml`):

```
uv run --group lint skills/equity-researching/code/check_complexity.py --staged       # what you are about to commit
uv run --group lint skills/equity-researching/code/check_complexity.py --base HEAD    # everything changed since the last commit, untracked files included
```

## Failures

### New function

A function that did not exist before is over the limit. Split it before committing; pick the case below whose shape matches it.

### Crossed the limit

The function was under the limit and your change took it over. Take your addition out into its own function, or apply one of the cases below to the part you added.

### Existing debt

The function was already over the limit and your change made it worse. You do not have to fix the old debt, only stop adding to it: move the new logic into a helper function and call it, so the score does not grow.

## Cases

Do not change what a function computes to lower its score. 
For examplem in `dcf.py`, every refactor must leave `python3 -B -m pytest tests` passing exactly, since the tests compare against the book to 1e-12.

### Guard clauses

Nested `if`s around the main path. Return (or raise `InputError`) early for the cases you can rule out, so the main path sits at the top level. In a loop, skip unwanted items with `continue` at the top instead of wrapping the body in an `if`.

### Extract a method

A long block, or a compound condition, inside a larger function. Move the block into a private module-level function (`_name`) next to its caller and give it a name that says what it does. Name a compound condition as a small predicate function, `_is_...`. This repo uses plain functions, not classes, so "method" here means a helper function.

### Dispatch on type

A long `if`/`elif` chain choosing what to do by a value or a type. Turn it into `match`, or a dict from the value to a function, with one function per branch.

### Merge nested ifs

An `if` whose only body is another `if`. Merge them into one `if a and b:`.

### Flatten nested try

A `try` inside another `try`. Move the inner one into its own function.

### Fixes

A suggestion with a rule this guide does not cover: follow complexipy's own title for it, and keep to the rules above (behaviour unchanged, tests passing).

## Ignoring a function

Only when splitting would make the code harder to follow, for example a flat table of checks that reads best top to bottom. Put the marker on its own line directly above the function (above its first decorator), or at the end of its `def` line, with the reason in brackets right after it:

```python
# complexipy: ignore (one check per input, kept in order of the inputs file)
def check_everything(raw):
```

An ignore without a reason fails the check. A new ignore with a reason is printed as a warning so the reviewer sees it.
