---
name: project-template
description: Scaffold a starter template for a phase project (folder structure, config, README, milestones, TODO stubs) without implementing the core logic. Run AUTOMATICALLY on a roadmap "Project kickoff" day, or when a phase's project starts; also for "/project-template <phase>", "set up the project" or "create starter repo".
---

# Project template

1. Read the phase's project requirements from `LEARNING_ROADMAP.md` and `PROJECT_PROGRESS.md`.
2. Confirm the stack and project name with the user in 1–2 lines, then hand it to the **`template-builder`** agent. Output goes to `projects/<name>/`.
3. After it finishes, run the install and build/test commands to check the template works.
4. Explain to the user:
   - the architecture (a short diagram);
   - what each folder is for;
   - which files they will write (the TODOs);
   - milestone 1.
5. Update `PROJECT_PROGRESS.md` with the requirements, architecture and the milestone table. This is the only skill that writes to a tracker directly: the project's structure is set up once here, and `end-session` only updates statuses.
