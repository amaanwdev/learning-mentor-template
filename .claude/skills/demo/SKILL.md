---
name: demo
description: Create a small, runnable demo that makes a concept visible (event loop order, closures, re-render counts, reconciliation, canvas hit testing, caching, etc.). Offer or run AUTOMATICALLY when the user is confused or misses a concept twice; also for "/demo <concept>", "show me" or "visualise this".
---

# Concept demo

1. Create `demos/<concept-slug>/`, keeping it **small**:
   - plain JS: a single `index.js` (run with `node`), or `index.html` for browser concepts;
   - React demos: one Vite app only if it's really needed.
2. The demo must **print or show what's happening**: console logs with step labels, render counters, timings, or a visual on the page.
3. Add numbered comments, `// 1.`, `// 2.` …, that match an execution trace.
4. Write a short `README.md` covering:
   - what it demonstrates;
   - how to run it;
   - **"Predict first"**: what the user should guess before running it;
   - 2 "try changing this" experiments.
5. Run it yourself to check it works and the output matches the README.
6. Tell the user: predict, then run, then do the experiments. Don't explain the output until they've predicted it.
