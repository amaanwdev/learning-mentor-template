# Claude Code learning-mentor template

A Claude Code setup that turns a repo into a mentored learning workspace: Claude teaches step by step, reviews your code, coaches DSA, quizzes you, and keeps your progress files up to date.

## Setup
1. Clone this repo and open it in Claude Code.
2. Copy the starter files to the root:
   ```sh
   cp templates/*.md .
   ```
3. Fill in `MY_PLANS.md` (your background, goals, schedule, curriculum).
4. Start a chat with "let's start". Claude will assess you and build `LEARNING_ROADMAP.md` from your plan.

Your personal files are gitignored, so your progress stays local.

## What's inside
- `CLAUDE.md`: the mentor rules and the automatic lesson lifecycle
- `.claude/skills/`, `.claude/agents/`, `.claude/settings.json`: see [.claude/README.md](.claude/README.md)
- `templates/`: blank tracker files
