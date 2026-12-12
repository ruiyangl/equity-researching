# The equity-researching skill

This file provides guidance to coding agents when working in `skills/equity-researching/`. The repository's own `AGENTS.md`, at the top, still applies.

The skill writes buy-side equity research: single-ticker memos, peer comparisons, and portfolio or watchlist updates.

## Layout

```
equity-researching/
  AGENTS.md                         this file: how to change the skill
  SKILL.md                          entry point: workflow, report modes, reading order
  references/
    fundamental-playbook.md         research process, sources, scoring
    memo-standard.md                report templates, completeness contract, pre-emit checklist
    valuation-framework.md          Value Lock (price-blind) and the market read (reverse DCF)
    entry-exit-framework.md         buy and sell levels, sizing, tranches, exit rules
```

When `SKILL.md` and a reference disagree, the reference owns its domain, as `SKILL.md` states.

The documents cite each other by section number (for example "valuation-framework 1.9", "valuation-framework Module 4", "memo-standard section 9"). If you renumber or move a section, grep for its old number and update every reference to it.

## The DCF code

`code/valuation/` at the top of the repository holds `dcf.py`, the DCF and reverse DCF of *Expectations Investing*.

**Status:** the skill's documents do not reference `dcf.py` yet. Wiring it into the workflow (gathering its inputs, and using it for the Value Lock and/or the reverse DCF) is an open decision for the owner. Do not make that change without asking.

## Rules for the skill's method

- **Value is worked out without the share price.** The Value Lock and the buy and sell levels must not move when the quote moves, and should stay roughly constant from one earnings period to the next. The price is only ever compared against the value; the reverse DCF is the one place that starts from it.
- **Levels must be reachable.** Values are central estimates; do not stack conservatism until the levels never trigger.
- **Explain gaps to the Street.** Where the value differs from consensus targets, the report says why.
- **Test method changes on real data, point in time.** Walk forward on a real ticker at several past earnings dates, using only what was known at each date. Synthetic cases are not enough.
