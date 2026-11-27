---
name: end-session
description: Wrap up a learning session and update all tracking files (progress, notes, interview prep, DSA, project, roadmap). Run AUTOMATICALLY as soon as the day's lesson is complete (completion criteria met), or when the user stops ("bye", "done for today", "stop here", "not today"). Also for "end session", "update all" or "wrap up".
---

# End a session

1. Summarise what happened this session from the conversation:
   - topics, exercises and their results;
   - the DSA problem(s) solved;
   - project work;
   - struggles;
   - what's still pending.
2. Hand the summary to the **`tracker-updater`** agent with the instruction "update all trackers". Include the date, day number and time spent if known (ask the user if you don't know).
3. When it returns, show the user:
   - the files that changed (one line each);
   - **tomorrow's task**;
   - any topic that is **not** marked done, and why.
4. If the user is behind schedule, mention it and the buffer plan.
5. **Next step to mention:**
   - If tomorrow is a **"Project kickoff"** day in the roadmap, say that a template will be created at the start of the next session.
   - If the phase has just finished and no phase assessment has been done yet, run `assess` (phase) now, or offer it if the user is stopping.
   - Weekly quizzes run on Sunday, during that day's lesson. Don't add an extra one here.
