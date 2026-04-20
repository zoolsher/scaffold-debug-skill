# scaffold-debug-skill

A [Claude Code](https://claude.com/claude-code) skill that generates a project-specific `<project>-debug` self-verification skill for the current repo.

## What it does

Claude writes code, then tells you "done" without actually running it. A `<project>-debug` skill fixes that: after any code change, Claude walks through a scripted verification flow — clean dev server, typecheck, exercise the affected API routes, click through the UI, report ✅/⚠️/❌ — before handing back to you.

The methodology is the same across projects. The specifics (which dev command, which DB, whether there's auth/UI/etc.) are not. This skill does the per-project tailoring once:

1. **Detect** — probes the repo for capabilities (dev-server, typecheck, DB schema, API routes, auth, UI, tests, monorepo, …).
2. **Confirm** — shows you a checklist of what was detected so you can trim or add.
3. **Generate** — writes `<repo>/.claude/skills/<project>-debug/SKILL.md`, filled in with commands that actually exist in your `package.json`.

Run it once per repo. The generated skill then auto-triggers on future changes to that repo.

## Install

Drop `SKILL.md` into a skills directory Claude Code will discover:

```bash
# user-level (available in every repo)
mkdir -p ~/.claude/skills/scaffold-debug-skill
cp SKILL.md ~/.claude/skills/scaffold-debug-skill/

# or project-level (travels with a specific repo)
mkdir -p <repo>/.claude/skills/scaffold-debug-skill
cp SKILL.md <repo>/.claude/skills/scaffold-debug-skill/
```

## Use

In the target repo, ask Claude:

> make a verify skill for this project

Claude will detect capabilities, show you a checklist, and — after you confirm — write the tailored skill to `<repo>/.claude/skills/<project>-debug/SKILL.md`.

## License

MIT
