---
description: Generate a dated learning plan based on PROJECT_DESCRIPTION.md and the current code state.
---

Generate a new learning plan for the project. Follow these steps precisely:

1. **Read the goal.** Read `PROJECT_DESCRIPTION.md` in full.

2. **Survey existing code.** List all files in the project tree, excluding: `plans/`, `.claude/`, `.idea/`, `CLAUDE.md`, `README.md`, `PROJECT_DESCRIPTION.md`. Read any source files you find. Build a clear picture of what has already been implemented.

3. **Check existing plans.** List files in `plans/`. If any exist, read the latest one (lexicographic max filename) to understand prior task structure and which items were already completed (`- [x]`).

4. **Design the new plan.** Produce a checklist of small, single-session tasks (~15–60 min each) that bridges the gap between the current code state and the final project goal. Rules:
   - Include only what is not yet done (do not re-list already-completed work unless it needs revision).
   - Each task line must follow this exact format:
     `- [ ] <task description> — learning: <concept being practiced>`
   - Group tasks under `## Phase N: <Name>` section headings for readability.
   - Order tasks so each one builds on the previous (no task should require knowledge from a later task).
   - If no code exists yet, generate the full plan from scratch.

5. **Determine the filename.** Today's date: !`date +%Y-%m-%d`. Derive a short kebab-case slug from the technology/project in `PROJECT_DESCRIPTION.md`. Filename: `plans/<date>-<slug>.md`.

6. **Write the file.** Write the plan to the filename determined in step 5. Start the file with:
   ```
   # Learning Plan — <project title>
   Generated: <today's date>
   ```
   followed by the task checklist.

7. **Report to the user.** Print the path of the new plan file and the first 5 tasks so the user can see what's coming next. Do not print the entire file.
