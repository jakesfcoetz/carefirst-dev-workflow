# CareFirst dev workflow plugin

A Claude plugin marketplace (`carefirst`) with one plugin, **`carefirst-dev-workflow`**: an AI-assisted development workflow that goes from designs to spec, dev flows, tasks, code and review. AI drafts each step; people answer its questions and decide when it's ready.

> This repo is published automatically from CareFirst's internal repo. Don't open pull requests here: changes made here are overwritten by the next release.

## Install

In Claude Code:

```bash
claude plugin marketplace add jakesfcoetz/carefirst-dev-workflow
```

```bash
claude plugin install carefirst-dev-workflow@carefirst
```

Start a new session, then run a skill by name.

## Skills

| Skill | What it does |
|---|---|
| `/carefirst-figma-spec-refinement` | Reads a feature's Figma designs (plus an optional short brief and meeting notes) and drafts a `spec.md` with a ranked list of plain-language questions for designers: design and logic flow, confusing behaviour, wording and responsive layout. Never invents business rules. A second pass turns the answers into business rules. Works in Claude Code and in claude.ai chat (needs the Figma connector). |

## Update

```bash
claude plugin update carefirst-dev-workflow@carefirst
```
