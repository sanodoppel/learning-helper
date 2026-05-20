---
description: Check whether the current task is satisfied by the code and tick it in the plan if so.
allowed-tools: Edit
---

Verify whether the current task has been completed. Follow these steps precisely:

1. **Resolve the current task.** List files in `plans/`, take the lexicographic max filename. Scan it top-to-bottom for the first `- [ ]` line. Record: (a) the exact line text, (b) the line number, (c) the file path.
   - If no unchecked tasks exist, tell the user the plan is complete. Stop here.

2. **Read the code.** Read all source files in the project (excluding `plans/`, `.claude/`, `.idea/`, `CLAUDE.md`, `README.md`, `PROJECT_DESCRIPTION.md`). Focus on code relevant to the current task.

3. **Judge strictly.** Ask: does the existing code fully satisfy every requirement stated in the task description?
   - The task may require multiple things (e.g. "create a scene AND wire up the input"). All parts must be present.
   - Partial credit does not exist. If one part is missing, the task is not done.

4. **If the task IS complete:**
   - Edit the plan file: change that exact `- [ ]` line to `- [x]` (same text, only the brackets change).
   - Report: "Task ticked as complete: `<task text>`"
   - Show the next unchecked task (if any) so the user knows what comes next.
   - **Do not modify any code files.**

5. **If the task is NOT complete:**
   - List the specific gaps as a short bulleted report, e.g.:
     - "Missing: the node is not added to the scene tree"
     - "Missing: `_process()` does not move the head each frame"
   - **Do not modify the plan file. Do not modify any code files.**
   - End with: "Fix the gaps above and run `/task:verify` again."
