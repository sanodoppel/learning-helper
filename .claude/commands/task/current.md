---
description: Show the next unchecked task from the latest plan, with a brief approach hint.
---

Find and present the current task. Follow these steps:

1. **Find the latest plan.** List files in `plans/`. Sort lexicographically and take the last one. If `plans/` is empty, tell the user there is no plan yet and suggest running `/plan:generate`.

2. **Find the current task.** Scan the plan file top-to-bottom for the first line matching `- [ ]` (unchecked checkbox). That line is the current task.
   - If no unchecked tasks exist, the plan is complete. Congratulate the user and suggest running `/plan:generate` to create a plan for the next milestone.

3. **Present the task.** Output exactly this structure (no extra commentary):

   ---
   **Current task:** <full task text, including the learning note>

   **Approach (high level):**
   <2–4 sentences explaining the general strategy for tackling this task. No code. No spoilers — describe the direction, not the solution.>
   ---

4. Do not read any source code files. Do not suggest implementation details beyond the high-level approach.
