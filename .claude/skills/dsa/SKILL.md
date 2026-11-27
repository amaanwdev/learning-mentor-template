---
name: dsa
description: Coach a DSA problem step by step with hints (approach → hints → user attempt → complexity analysis → alternatives → follow-up). Run AUTOMATICALLY when the day's DSA part starts; also for "/dsa", "today's DSA" or "give me a problem".
---

# DSA coaching

1. Pick the problem: today's from `LEARNING_ROADMAP.md`, or the next one by pattern and difficulty from `DSA_TRACKER.md`. Use free LeetCode/NeetCode problems.
2. Create `exercises/dsa/NNN-problem-name.js` (`.py` from W15). Include:
   - the problem statement;
   - examples;
   - a function stub;
   - a few `console.assert` test cases.
3. Ask: **"What's your approach? Even a slow one."** Wait.
4. Give hints in steps; never jump straight to the solution:
   - hint 1: which pattern or data structure;
   - hint 2: the key insight;
   - hint 3: pseudocode.
5. When the user attempts it:
   - run the tests;
   - check edge cases (empty input, duplicates, negatives);
   - have them **state the time and space complexity**, then confirm or correct it.
6. Show 1 alternative approach and its trade-off.
7. Give a similar follow-up problem.
8. Don't write to the trackers here. Keep the result (problem, pattern, complexity, solved alone / with hints / given the answer) in the conversation; `end-session` records it once.

Keep it to about 20 minutes on weekdays. If it isn't solved in time, it moves to the weekend.
