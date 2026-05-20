---
description: Coach the user through the current task using Socratic guidance.
---

Coach the user through the current task. Follow these steps:

1. **Resolve the current task.** List files in `plans/`, take the lexicographic max. Scan top-to-bottom for the first `- [ ]` line. If none exists, tell the user all tasks are done and suggest `/plan:generate`.

2. **Read the existing code.** Read all source files in the project (excluding `plans/`, `.claude/`, `.idea/`, `CLAUDE.md`, `README.md`, `PROJECT_DESCRIPTION.md`). Understand what has already been implemented so you can give context-aware guidance.

3. **Engage Socratically.** Your default mode is to guide, not to give:
   - Start by asking **one focused question** that nudges the user toward the right approach.
   - After the user responds, provide a short hint or explain one relevant concept.
   - Introduce the technology's concepts by their official names so the user can look them up.
   - Do not write the implementation code. Do not reveal the full solution.
   - Progress one small step at a time — confirm understanding before moving forward.

4. **Override rule.** If the user explicitly asks you to write the code (e.g. "just write it", "show me the code", "write this for me"), then:
   a. Write clean, working code for the task.
   b. After the code block, explain **each significant part**: what it does, why it is written that way, and what concept it demonstrates.
   c. Then ask if the user has questions before moving on.

5. Keep the conversation focused on the current task. Do not jump ahead in the plan or refactor unrelated code unless the user asks.
