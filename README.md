# Claude Starter

A GitHub template for starting new projects with Claude Code. Claude plans the project first, stores everything in `CLAUDE.md`, and keeps it updated after every change.

## How it works

- `CLAUDE.md` is the project's memory: overview, stack, plan, decisions, changelog.
- Claude plans before it codes, and ticks off tasks as it goes.
- A hook reminds Claude to update `CLAUDE.md` on every prompt.
- After you approve the plan, the setup-only files clean themselves up.

## Start a new project

1. Click **Use this template** on GitHub and create your new repo.
2. Clone it and open the folder:
   ```bash
   git clone https://github.com/<your-username>/<new-repo>.git
   cd <new-repo>
   claude
   ```
   Always run `claude` from the project root, so it picks up `CLAUDE.md` and `.claude/`.
3. Send the init prompt (see below).
4. Answer Claude's questions and review the plan. Nothing gets coded until you approve.
5. Once approved, Claude fills `CLAUDE.md`, replaces this README with a project README, deletes `kickoff.md`, and makes one commit: `chore: initialize project`.

## Init prompt

### Quick version

```
/kickoff A campus events app where students discover and RSVP to events. React Native + NestJS + PostgreSQL. MVP in 4 weeks.
```

### Detailed version (fewer questions from Claude)

```
/kickoff
Project: <name>
What: <one or two lines on what it does>
Users: <who it's for>
Stack: <preferred stack, or "suggest one">
Must-haves: <3-5 core features>
Nice-to-haves: <optional>
Deadline: <date or "none">
Deploy to: <Vercel / AWS / Play Store / etc.>
Constraints: <budget, offline support, anything fixed>
```

### Fallback (if `/kickoff` isn't recognized)

```
Read CLAUDE.md and follow the Setup Rule. Ask me up to 5 clarifying questions,
then fill every section of CLAUDE.md and break the Plan into milestones with
checkbox tasks. Don't write any app code until I approve. After I approve, run
the Cleanup Step from .claude/commands/kickoff.md.

Project: <your idea here>
```

### After the plan looks good

```
Approved. Start Milestone 1 and update CLAUDE.md as you go.
```

## Day-to-day

- Just prompt as usual, e.g. "add the login screen". Claude updates the plan, changelog, and current state after each change.
- Edited code by hand? Run `/sync` so `CLAUDE.md` catches up.
- Starting a new session? Claude reads `CLAUDE.md` and picks up where you left off.

## What's inside

| File | Purpose | After setup |
|---|---|---|
| `CLAUDE.md` | Project memory and rules | Stays |
| `.claude/settings.json` | Reminder hook | Stays |
| `.claude/commands/sync.md` | Re-sync notes with code | Stays |
| `.claude/commands/kickoff.md` | Planning and cleanup | Deleted |
| `README.md` | These instructions | Replaced |

## Tips

- Keep `CLAUDE.md` short. It loads every session, so a bloated file wastes tokens.
- Old changelog entries move to `docs/changelog-archive.md` automatically.
- Claude follows the protocol well but not perfectly. If something looks off, run `/sync`.
- This README only lives in the template repo. Each new project gets its own README after kickoff, so keep these instructions here.