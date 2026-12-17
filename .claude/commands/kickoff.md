---
description: Plan a new project, fill CLAUDE.md, then clean up setup files
argument-hint: <one-line project idea>
---
Project idea: $ARGUMENTS

## Phase 1: Plan
Follow the Setup Rule in CLAUDE.md. Ask me up to 5 short clarifying
questions (stack, scope, deadline, deployment, must-haves). Then fill every
section of CLAUDE.md, break the Plan into milestones with small checkbox
tasks, and show me a summary. Don't write app code until I approve.

## Cleanup Step (run only after I approve the plan)
1. In CLAUDE.md, delete everything between `<!-- SETUP:START -->` and
   `<!-- SETUP:END -->`, including the markers.
2. Add a Changelog entry: "Project initialized from template".
3. Replace README.md with a short project README: name, one-line
   description, stack, and the commands from CLAUDE.md.
4. Delete `.claude/commands/kickoff.md` (this file).
5. Keep `.claude/settings.json` and `.claude/commands/sync.md`.
6. Show me `git status` and make one commit: "chore: initialize project".