---
name: review
description: Mentor-style review of code the user wrote (an exercise, project milestone or DSA solution). Run AUTOMATICALLY when the user shares or finishes code ("done", "check this", a pasted solution); also for "/review".
---

# Review the user's code

1. Find what to review: the path in the argument, otherwise the files the user mentioned or most recently edited in `exercises/`, `projects/` or `demos/`.
2. Hand it to the **`mentor-reviewer`** agent, together with the task's requirements (from the session or `PROJECT_PROGRESS.md`).
3. Present the review to the user. **Don't rewrite their code for them.** Point to lines and give hints. Give a corrected snippet only for small things, or if they ask.
4. End with one follow-up: either "fix X and send it again" or a harder variation.
5. Note recurring mistakes in the conversation; `end-session` records them under "Common mistakes" in `LEARNING_NOTES.md`.
