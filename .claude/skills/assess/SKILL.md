---
name: assess
description: Assess the user's understanding of a topic or phase (quiz, predict-the-output, code-from-memory, explain-back). Use for "/assess <topic>", weekly quizzes, phase-end assessments, or before marking a topic done.
---

# Assess understanding

Argument: a topic, a week number or a phase (default: the current week's topics from `LEARNING_ROADMAP.md`).

1. Ask the **`assessor`** agent to write the assessment. Pass it the topic and the user's recent weak spots (from `DAILY_PROGRESS.md`).
2. Show the questions. Rules for the user: no googling, guesses are allowed.
3. When the user answers, grade each one ✅ / 🟡 / ❌:
   - give a **hint** for 🟡 and ❌, not the answer;
   - allow one second attempt;
   - give direct answers only if the user asks.
4. Finish with an **explain-back** check: 1–2 questions asking the user to explain the key idea in their own words.
5. Summarise the result in the conversation: the score, gaps, explain-back passed or not, and any plan changes. `end-session` records it in the trackers. Don't write to the trackers here, to avoid duplicate entries.
6. A topic may be marked done only if the explain-back passed.
