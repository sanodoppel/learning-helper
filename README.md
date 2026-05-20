# Learning Helper

A Claude Code scaffold that turns any technology + project idea into a structured, Socratic learning loop.

You describe what you want to learn and what you want to build. Claude generates a step-by-step plan, walks you through each task one at a time, and marks your progress automatically.

---

## Prerequisites

- [Claude Code](https://claude.ai/code) installed and authenticated.

---

## Quick Start

**1. Describe your learning goal.**

Edit `PROJECT_DESCRIPTION.md`:

```
technology: <the tool/language/framework you want to learn>

project description: <a concrete, scoped project to build>
```

**2. Generate your learning plan.**

```
/plan:generate
```

Claude reads your description, checks what code already exists, and writes a dated checklist to `plans/`.

**3. Run the learning loop.**

```
/task:current   →  see the next task + approach hint
/task:help      →  get Socratic coaching through the task
/task:verify    →  check your code and tick the task when done
```

Repeat until the plan is complete. Run `/plan:generate` again to plan the next milestone.

---

## Skills Reference

| Command | What it does |
|---|---|
| `/plan:generate` | Analyzes your code and `PROJECT_DESCRIPTION.md`, writes a fresh dated plan to `plans/`. Safe to re-run at any time — produces a new file, never overwrites. |
| `/task:current` | Finds the first unchecked task in the latest plan and gives a brief high-level approach hint (no code). |
| `/task:help` | Coaches you through the current task Socratically: questions, hints, concept explanations. Will write code only if you explicitly ask it to. |
| `/task:verify` | Checks whether the current task is satisfied by the existing code. Ticks `- [x]` in the plan if done; lists concrete gaps if not. Never modifies your code. |

---

## File Layout

```
learning-helper-skills/
├── PROJECT_DESCRIPTION.md      ← edit this to set your learning goal
├── CLAUDE.md                   ← operating instructions for Claude
├── README.md                   ← this file
├── plans/                      ← auto-generated learning plans live here
│   
└── .claude/
    └── commands/
        ├── plan/
        │   └── generate.md     ← /plan:generate prompt
        └── task/
            ├── current.md      ← /task:current prompt
            ├── help.md         ← /task:help prompt
            └── verify.md       ← /task:verify prompt
```

Your actual project code lives alongside these files (or in a subdirectory — Claude will discover it automatically).

---

## Customizing

**Switching to a different technology or project:**
Edit `PROJECT_DESCRIPTION.md`, then run `/plan:generate`. Claude will analyze any code you've already written and produce a plan that starts from your current state.

**Changing the teaching style:**
Edit the operating principles in `CLAUDE.md` or the relevant command file under `.claude/commands/`. For example, to make `/task:help` less Socratic and more direct, edit `.claude/commands/task/help.md`.

**Adding new commands:**
Create a Markdown file under `.claude/commands/<namespace>/<command>.md`. It becomes available as `/<namespace>:<command>` in Claude Code automatically.
