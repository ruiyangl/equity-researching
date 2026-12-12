# AGENTS.md

This file provides guidance to coding agents when working in this repository.

## What this repository is

A single agent skill, `equity-researching`, packaged as a plugin. An agent loads it to write buy-side equity research: single-ticker memos, peer comparisons, and portfolio or watchlist updates.

The Markdown files are **instructions the agent follows**, not documentation. Editing them changes how reports are written and how stocks are valued. The local checkout may also be the live copy an agent loads, so a change takes effect on its next run.

## Layout

```
.claude-plugin/plugin.json          plugin manifest (name, description)
skills/equity-researching/
  SKILL.md                          entry point: workflow, report modes, reading order
  references/
    fundamental-playbook.md         research process, sources, scoring
    memo-standard.md                report templates, completeness contract, pre-emit checklist
    valuation-framework.md          Value Lock (price-blind) and the market read (reverse DCF)
    entry-exit-framework.md         buy and sell levels, sizing, tranches, exit rules
  code/                             the skill's Python code and its checks: see code/AGENTS.md
archive/dcf-v1-2026-11-11/          superseded DCF engine, kept for reference only
```

When `SKILL.md` and a reference disagree, the reference owns its domain, as `SKILL.md` states.

The documents cite each other by section number (for example "valuation-framework 1.9", "valuation-framework Module 4", "memo-standard section 9"). If you renumber or move a section, grep for its old number and update every reference to it.

The `description` in `plugin.json` is the `SKILL.md` frontmatter description cut off at 500 characters. If you change the frontmatter description, update `plugin.json` to match.

## The Valuation Framework

`code/valuation/` holds `dcf.py`, the DCF and reverse DCF of *Expectations Investing*, and its tests. Before changing any code, read `code/AGENTS.md` (layout, tooling, and the checks every change must pass) and, for the valuation, `code/valuation/AGENTS.md` (its method, tests and rules).

**Status:** the skill's documents do not reference `dcf.py` yet. Wiring it into the workflow (gathering its inputs, and using it for the Value Lock and/or the reverse DCF) is an open decision for the owner. Do not make that change without asking.

## Rules for the skill's method

- **Value is worked out without the share price.** The Value Lock and the buy and sell levels must not move when the quote moves, and should stay roughly constant from one earnings period to the next. The price is only ever compared against the value; the reverse DCF is the one place that starts from it.
- **Levels must be reachable.** Values are central estimates; do not stack conservatism until the levels never trigger.
- **Explain gaps to the Street.** Where the value differs from consensus targets, the report says why.
- **Test method changes on real data, point in time.** Walk forward on a real ticker at several past earnings dates, using only what was known at each date. Synthetic cases are not enough.

## Working here

- This repository is **public**. Do not commit portfolio holdings, account details, credentials, reports about the owner's positions, or local paths.
- Commit and push only when asked.
- Agent instructions live in `AGENTS.md` files. Beside each one is a `CLAUDE.md` holding only `@AGENTS.md`, so Claude Code (which reads `CLAUDE.md`) loads it too. Edit the `AGENTS.md`; give a new `AGENTS.md` the same `CLAUDE.md` beside it.
