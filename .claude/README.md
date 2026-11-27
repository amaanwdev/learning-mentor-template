# Learning automation

The full rules are in `CLAUDE.md` → "Automatic lesson lifecycle".

## Skills (run automatically; also available as slash commands)
| Skill | Runs when |
|---|---|
| `start-session` | A chat starts with a learning message |
| `dsa` | The day's DSA part starts |
| `review` | You share or finish code |
| `demo` | You're confused, or miss a concept twice |
| `assess` | Sunday weekly quiz, or the end of a phase |
| `project-template` | A "Project kickoff" day |
| `end-session` | The lesson is complete, or you stop |

## Agents (helpers the skills hand work to)
| Agent | Used by | Does |
|---|---|---|
| `tracker-updater` | end-session | Updates all 7 tracking files, with no duplicates; the **only** writer except for project setup |
| `assessor` | assess | Writes quizzes aimed at your weak spots, with a hidden answer key |
| `mentor-reviewer` | review | Runs your code, then reviews it with hints rather than rewrites |
| `template-builder` | project-template, mid-lesson | A practice sandbox (`exercises/dayNN-*`) or a full project (`projects/*`) |

## Hook
A `SessionStart` hook in `settings.json` reminds Claude at the start of every chat to check `DAILY_PROGRESS.md` and run start-session.
