# AGENTS.md

This file provides guidance to coding agents when working in this repository.

## What this repository is

`fintools`, a plugin of financial agent skills and the Python code they share.

The skills' Markdown files are **instructions the agent follows**, not documentation. Editing them changes how the agent works. The local checkout may also be the live copy an agent loads, so a change takes effect on its next run.

## Layout

```
.claude-plugin/plugin.json          plugin manifest: the name `fintools` and what the plugin holds
skills/                             one folder per skill; the plugin finds each one by its SKILL.md
  equity-researching/               buy-side equity research: see skills/equity-researching/AGENTS.md
code/                               Python code every skill may use, and its checks: see code/AGENTS.md
```

Before changing a skill, read its own `AGENTS.md`. Before changing any code, read `code/AGENTS.md` (layout, tooling, and the checks every change must pass) and the `AGENTS.md` of the module you change, such as `code/valuation/AGENTS.md`.

A new skill is a folder in `skills/` with its own `SKILL.md` and `AGENTS.md`. When you add or remove one, update the description in `plugin.json`, which lists the skills. Code a skill needs goes in `code/`, never inside the skill's folder, so other skills can use it too.

## Working here

- This repository is **public**. Do not commit portfolio holdings, account details, credentials, reports about the owner's positions, or local paths.
- Commit and push only when asked.
- Agent instructions live in `AGENTS.md` files. Beside each one is a `CLAUDE.md` holding only `@AGENTS.md`, so Claude Code (which reads `CLAUDE.md`) loads it too. Edit the `AGENTS.md`; give a new `AGENTS.md` the same `CLAUDE.md` beside it.
