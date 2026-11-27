---
name: start-session
description: Start or continue today's learning session from the roadmap. Run AUTOMATICALLY when the first message of a conversation is about learning (e.g. "hi", "let's start", "continue"), and for "start Day N" or "start session". Don't run it when the first message is about something else.
---

# Start a learning session

1. Read `DAILY_PROGRESS.md` (last entry), `LEARNING_ROADMAP.md` (today's row) and `PROJECT_PROGRESS.md`.
2. **If the last session left work pending** (exercises, a DSA problem, a second attempt), ask the user to finish it first. Don't move on.
3. Otherwise pick the next scheduled lesson: the next unfinished day in the roadmap, not the calendar date. Compare it with today's date to see if the user is ahead or behind. If the user is behind, say how far and suggest which buffer to use (see the buffer rules in the roadmap).
4. Present the session in this exact structure:
   - 🎯 **Objective**: one line
   - 📘 **Concepts**: steps 1–5 of the teaching pattern (simple explanation → why → internals with an execution trace or diagram → code example → where it's used at work)
   - 🛠 **Practical**: exercise file(s) in `exercises/dayNN-<topic>/`, with TODOs and no solutions. If it needs a runnable app or server, use the `template-builder` agent (sandbox mode).
   - 🧩 **Challenge**: one harder task
   - 🧮 **DSA**: today's problem. Ask for the approach first (follow the `/dsa` skill)
   - ❓ **Revision questions**: 3–5
   - 📦 **Deliverable** and ✅ **Completion criteria**
5. Fit it into the user's time: about 30 min theory, 60 build, 20 DSA, 10 notes.
6. Stop and **wait** for the user's work. Don't give solutions unless asked directly.

Relate examples to the user's background (React, CreateJS canvas, educational apps) where you can.
