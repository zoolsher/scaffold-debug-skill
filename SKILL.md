---
name: scaffold-debug-skill
description: Generate a project-specific "<project>-debug" self-verification skill for the current repo. Detects which capabilities the repo actually has (dev-server, typecheck, tests, DB, API routes, UI, auth), shows the user a checklist to confirm, then writes a tailored SKILL.md that walks through the right verification steps for this project. Use when the user asks to "抽象这个验证流程", "make a verify skill for this project", "generalize the pantheon-debug pattern", or similar. One-time scaffold per repo.
---

# scaffold-debug-skill

Generate a project-specific self-verification skill for the current repo. The invariant is the methodology (clean dev env → classify diff → golden + error paths → structured report); the variant is which capability blocks apply. This scaffold detects the capabilities, asks the user to confirm, then writes the skill.

## Three phases

### Phase 1 — Detect

Probe the current working directory for capability signals. Do NOT ask the user anything yet. Each signal is a boolean "this capability applies to this project".

| Capability | Detection signals |
|---|---|
| `dev-server` | `package.json` has a `dev` or `start` script; or top-level `process-compose.yml`, `Procfile`, `docker-compose.yml` with a dev service |
| `typecheck` | `tsconfig.json` exists; or `typecheck` script in `package.json` |
| `build` | `build` script exists AND produces an artifact (`dist/`, `.next/`, `build/`) |
| `unit-tests` | `vitest.config.*`, `jest.config.*`, `*.test.*` files, `__tests__/`, or `test` script |
| `db-schema` | `prisma/schema.prisma`, `drizzle.config.*`, `migrations/`, or SQL files under `db/` |
| `db-runtime` | A running container that looks like a DB (`docker ps` shows `postgres`, `mysql`, `mariadb`, `redis`, etc.), OR `DATABASE_URL` in `.env*` |
| `api-routes` | `src/app/api/`, `pages/api/`, `src/routes/`, Hono/Express/Fastify imports, `app.post(`, `router.get(` patterns |
| `auth` | `src/lib/session*`, `src/lib/auth*`, `next-auth`, `@clerk`, `lucia`, session cookie routes |
| `ui-pages` | `src/app/**/page.tsx`, Vite `index.html`, React Router routes, Svelte/Vue equivalents |
| `electron` | `electron` in `package.json` deps, `main` entry pointing at Electron bootstrap |
| `external-proxy` | Caddy admin socket, nginx config, ngrok, reverse-proxy scripts |
| `monorepo` | `pnpm-workspace.yaml`, `packages/*` with multiple workspaces, turborepo, nx |

Use `Glob`, `Grep`, `Read` for file-based signals; `Bash` with `docker ps`, `lsof`, `ls` for runtime signals. Cheap probes only — do not start any servers.

Also detect:
- **Project name** for the generated skill: prefer `package.json`.`name` stripped of scope; fall back to cwd basename.
- **Package manager**: presence of `pnpm-lock.yaml` / `yarn.lock` / `package-lock.json`.
- **Framework**: Next.js (`next` dep), Vite (`vite` dep), Remix, Astro, SvelteKit, plain Node, etc. — this picks the right dev command template.
- **TS vs JS**: `tsconfig.json` present or not.

### Phase 2 — Confirm

Present the user a short checklist and ask them to trim/add. Show the detected project name and proposed skill location up front, because those change where the file lands.

Exact output shape:

```
Scaffolding <project>-debug. Detected:

  Framework:     Next.js (pnpm)
  Project name:  rome-pantheon   → skill: rome-pantheon-debug
  Skill path:    <repo>/.claude/skills/rome-pantheon-debug/SKILL.md

Capabilities I'll include:
  [x] dev-server      (pnpm dev, port auto-pick from 3100)
  [x] typecheck       (tsc --noEmit)
  [x] db-schema       (drizzle, migrations under src/db/migrations/)
  [x] db-runtime      (pantheon-postgres container)
  [x] api-routes      (src/app/api/**)
  [x] auth            (session cookie via /api/auth/login)
  [x] ui-pages        (agent-browser)
  [ ] unit-tests      (none detected — leave out?)
  [ ] external-proxy  (none detected)

Anything to add, drop, or change before I write the skill? Default is to write as shown.
```

Wait for the user's reply. If they say "looks good" / "go ahead" / "写吧", proceed to Phase 3. If they edit the list, adjust before writing.

Default skill location: `<repo>/.claude/skills/<name>-debug/SKILL.md` (project-level, travels with the repo). If user prefers user-level, write to `~/.claude/skills/<name>-debug/SKILL.md` instead.

### Phase 3 — Generate

Assemble the SKILL.md from:

1. **Frontmatter** — `name`, `description` tailored to this project. The description MUST mention the project directory so the skill auto-triggers after changes there.
2. **Methodology shell** — the invariant scaffolding (below).
3. **Capability blocks** — one per confirmed capability, in canonical order.
4. **Report template** — the ✅/⚠️/❌ block at the end.

Write the file with `Write`. Print the path and a one-line confirmation — don't dump the contents back at the user.

---

## Methodology shell (always present)

Every generated skill has these sections, in this order. Fill the `{...}` slots from detection.

```markdown
# {project}-debug

You just changed code under `{project-path}`. Walk through this skill to verify the change yourself before telling the user the task is done.

## Ground rules

- Everything runs against the **local** dev stack. {db/proxy/etc. specifics if detected.} Never touch remote/production resources.
- **Ask the user for any credential you need.** Do not guess, hardcode, or register new accounts silently.
- Leave the dev server running when you finish. The user uses the URL you print for final manual verification.
- {If has-ui:} Always verify the frontend, even for backend-only changes — errors and state changes must be legible to the user.

## Step 1 — Start a clean dev server

{dev-server block}

## Step 2 — Classify the diff

{diff-classify block — surfaces are the confirmed capabilities, each mapped to files}

## Step 3 — Backend validation

{included-capabilities blocks: typecheck, db-schema, api-routes, side-effects}

## Step 4 — Frontend validation

{ui-pages block — or omit entire step if no UI}

## Step 5 — Report

{report template}

## When NOT to use this skill

- No code was written (research/explanation only).
- The change is outside `{project-path}`.
- The user explicitly said to skip verification.
```

If a whole category is empty (e.g. frontend-only project has no backend), drop that Step entirely and renumber.

---

## Capability block library

Each block is a copy-pasteable chunk. Fill `{slots}` from detection.

### `dev-server` (Next.js + pnpm, port auto-pick)

````markdown
Each invocation starts a fresh `next dev`. Do not kill processes you didn't start; pick a free port instead.

```bash
REPO=$(git rev-parse --show-toplevel)
STATE=/tmp/{project}-debug.state
LOG=/tmp/{project}-debug.log

if [ -f "$STATE" ]; then
  OLD_PID=$(cut -d: -f1 "$STATE")
  [ -n "$OLD_PID" ] && kill "$OLD_PID" 2>/dev/null || true
fi

PORT={port-base}
while lsof -iTCP:$PORT -sTCP:LISTEN -P >/dev/null 2>&1; do
  PORT=$((PORT + 1))
done

: > "$LOG"
cd "$REPO"
{dev-command} --port "$PORT" > "$LOG" 2>&1 &
PID=$!
echo "$PID:$PORT" > "$STATE"
echo "{project}-debug: pid=$PID port=$PORT log=$LOG"
```

Run with `run_in_background: true`. Poll `$LOG` until you see `Ready in` (or the framework's equivalent). If the log shows a compile error before ready, stop and fix — don't keep going.
````

### `dev-server` (Vite / plain Node / generic)

Same shape, but `{dev-command}` = `pnpm dev`, ready-signal differs. Detection picks which variant.

### `typecheck`

```markdown
**Typecheck**:
```bash
{typecheck-command}
```
Fix any error before continuing.
```

Where `{typecheck-command}` = `pnpm exec tsc --noEmit` or the project's `typecheck` script.

### `db-schema`

```markdown
If `{schema-path}` or migrations changed, push to the local DB:
```bash
{db-push-command}
```
Confirm with a schema probe:
```bash
{db-exec-command} "\d {sample-table}"
```
```

Where `{db-push-command}` = e.g. `pnpm --filter <pkg> db:push`, `pnpm prisma db push`.
Where `{db-exec-command}` = `docker exec -i <container> psql -U <user> -d <db> -c` (parsed from `DATABASE_URL`) or sqlite equivalent.

### `api-routes`

````markdown
Exercise affected API routes with `curl` against `http://localhost:$PORT`. {If auth:} Most routes need a session cookie:

- Check `{auth-login-path}` for the login route shape.
- Ask the user for credentials if you don't have them yet.
- POST credentials with `curl -c /tmp/{project}-debug.cookies -b /tmp/{project}-debug.cookies ...` and reuse the cookie jar for subsequent calls.
- Exercise both golden path and at least one error path (bad input, wrong role, missing resource).
````

### `side-effects`

```markdown
Verify side effects after API calls:
- DB: `{db-exec-command} "SELECT ..."` to confirm writes landed.
- {If containers:} `docker ps`, `docker logs <name>`, `docker inspect <name>`.
- {If external-proxy:} `{proxy-probe-command}`.
- **Dev-server log** (`/tmp/{project}-debug.log`): an API returning 200 while the log prints a stack trace is still a failure.
```

### `ui-pages`

````markdown
Use the `agent-browser` skill. The goal is to confirm the user sees the right thing — including that errors are legible, not silent or generic.

1. Pick the page most relevant to the diff. {project-specific route→page hints}
2. Sign in. Ask the user for credentials if you don't have them yet.
3. **Golden path**: perform the action your change supports, confirm the UI state matches the {db/state} you saw in Step 3.
4. **Error path**: trigger at least one failure (invalid input, wrong permissions, missing config). Confirm the user sees a clear, specific message — not a blank page, not a generic 500. For backend-only changes this is the main point of this step.
5. Screenshot golden and error states so you can describe them in the report.
````

### `unit-tests`

```markdown
If your change has unit-test coverage, run the focused subset:
```bash
{unit-test-command} {path-hint}
```
Do not run the full suite unless the diff is broad — it's slow and drowns the signal.
```

### `monorepo` (modifier, not standalone)

When detected, prefix all `pnpm` commands with `--filter {workspace-name}` and add a top-of-file note: `This project is a workspace in a pnpm monorepo. All commands below use --filter {workspace-name}.`

### `electron`

Point the ui-pages block at the electron app-launch command instead of a URL; mention `agent-browser skills get electron`.

### `external-proxy`

```markdown
{proxy-name} routing: `{proxy-probe-command}` when routing is in scope.
```

---

## Report template (always present)

Use ✅ for things you verified yourself, ⚠️ for things that need the user's eyes, ❌ for things you tried and couldn't get to pass (include a one-line reason).

```
✅ typecheck passed
✅ {backend check}
✅ {side-effect check}
✅ {ui golden + error path}
⚠️ Please manually verify: http://localhost:<PORT>/{key-page}
   —— confirm {project-specific expectation}.
```

The port is whatever was picked in Step 1. Do not stop the dev server.

---

## Notes for the scaffolder

- **Don't over-specify.** If detection is ambiguous, pick the most common variant and put a `TODO:` comment at the top of the generated skill so the user can tune it. Ambiguous detection is better than a wrong confident answer.
- **Keep the generated skill readable.** A 500-line skill is a skill no one reads. Target 80–150 lines. Drop optional capability blocks the user didn't confirm.
- **Don't invent commands.** Only emit commands you verified by reading `package.json` / config files. If the `db:push` script doesn't exist, don't write `pnpm db:push` — drop the line and flag it in the TODO.
- **The generated skill's description must include the project path** (`packages/foo/`, or repo root) so the skill auto-triggers after changes to that path. Without that, the user has to invoke it manually every time.
