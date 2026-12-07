# CLAUDE.md

Rules for AI coding agents working in this repository. Read this before planning any change.
Human-facing setup, deployment and API docs live in `README.md`; design trade-offs live in `docs/decisions/`.

## Project

Pulseboard is a multi-tenant operational analytics workspace: organizations collect events from data sources,
explore them, and watch them update in real time.

Stack: Next.js 16 App Router, React 19, TypeScript (strict), Tailwind CSS 4, shadcn/ui (Base UI), Supabase
(Auth, PostgreSQL with RLS, Realtime), Zod, pnpm, Vitest + Testing Library, Playwright, pgTAP.

## Commands

| Command | When |
| --- | --- |
| `pnpm typecheck && pnpm lint && pnpm test` | After every change |
| `pnpm test:e2e` | Any change to pages, routing, auth flows or layout (builds and serves on port 3100) |
| `pnpm exec supabase test db` | Any change to migrations, RLS policies, RPCs or roles (needs local Supabase) |
| `pnpm verify:backend` | Any change to API routes or dashboard RPCs (needs local Supabase + `pnpm dev`) |
| `pnpm db:start` / `pnpm db:reset` | Start local Supabase / rebuild the **local** DB from migrations (wipes local data) |
| `pnpm exec supabase migration new <name>` | Create a new migration file |

CI (`.github/workflows/ci.yml`) runs typecheck, lint, unit tests and e2e on every push to `main` and every PR.

## Workflow

1. **Plan first.** List the files you will touch and why, and which checks prove it works. For anything beyond a
   small fix, wait for approval of the plan before writing code.
2. **Small diffs.** One concern per change. No drive-by refactors, renames or formatting of unrelated files.
3. **Tests come with the change.** New logic gets a colocated `*.test.ts(x)`; API routes get a `route.test.ts`;
   authorization changes get a pgTAP test in `supabase/tests/`; user-visible flows get Playwright coverage in `e2e/`.
4. **Verify before saying done.** Run the checks from the table above that match the change and report what you ran
   and the result. Never claim a check passed without running it.
5. **Non-trivial design choices** (new table, new dependency, new realtime channel, caching strategy) get a short
   entry in `docs/decisions/` with the decision and its trade-offs, numbered after the last file.
6. **Stop and ask** when requirements are ambiguous, a change needs a new dependency, or a test fails for a reason
   you don't understand.

## Code layout

- `src/app/` — routes only: pages, layouts and route handlers. Keep them thin.
  - `(auth)/` login and signup, `(dashboard)/` protected workspace pages, `api/organizations/...` REST handlers.
- `src/features/<feature>/components/` — feature UI (`dashboard`, `sources`, `realtime`, `auth`). New features get
  their own folder.
- `src/components/ui/` — shared primitives (shadcn). `src/components/layout/` — app shell and navigation.
- `src/lib/api/` — request helpers: `authenticateApiRequest`, `authorizeOrganization`, `isAuthFailure`,
  `apiError`, `apiSuccess`, `readJsonBody`, `validationError`, `databaseError`. Reuse them; don't hand-roll responses.
- `src/lib/supabase/` — `client.ts` (browser), `server.ts` (request-scoped server), `proxy.ts` (session refresh).
- `src/lib/env.ts` — env access through Zod schemas. Read env through it, not `process.env` scattered in code.
- `supabase/migrations/` — ordered SQL. `supabase/tests/` — pgTAP authorization tests.

## API route rules

Every handler under `src/app/api/organizations/` follows the same order:

1. `authenticateApiRequest(request)` → return `auth.response` on failure.
2. Validate path params (`z.uuid()`) and `authorizeOrganization(auth, organizationId)` with the required role.
3. `readJsonBody` for writes, then a **`.strict()`** Zod schema → `validationError` on failure.
4. Query through `auth.supabase` (the request-scoped client, so RLS applies).
5. Respond with `apiSuccess` / `apiError` / `databaseError`. Error bodies are `{ error: { code, message } }`
   with an UPPER_SNAKE_CASE code. Never leak raw database errors to the client.

## Database and security rules

- **RLS is the tenant boundary.** Every tenant-owned table has `organization_id`, RLS enabled, deny-by-default
  policies, and indexes that support those policies. API role checks are for clear error messages, not for security.
- Roles are `admin`, `analyst`, `viewer`. Admins manage the org and sources; admins and analysts insert events;
  events are append-only through the API. Keep it that way unless the task says otherwise.
- Membership helpers are `SECURITY DEFINER` functions in the `private` schema with an empty `search_path` and fully
  qualified names. Any change to them needs extra review and pgTAP coverage.
- **Schema changes only through new migration files.** Never edit a migration that is already on `main`.
- **Never bypass RLS** in app code. The service-role key is only for local demo scripts and never reaches the
  browser or the hosting runtime.
- Never run `db:seed`, `db:reset` or `supabase db push` against a hosted database. Seeder, simulator and verifier
  must stay local-only.

## Frontend rules

- Server Components by default; add `"use client"` only for interactivity, browser APIs or Realtime.
- Filters, search, sorting and pagination live in the URL (search params), so views are shareable and survive reloads.
- Realtime subscriptions are scoped to one organization, debounce refreshes, and clean up on unmount.
- Every data view handles loading, empty and error states (`DataLoadError` for failures).
- Styling with Tailwind and the CSS variables in `src/app/globals.css`; use `cn` from `@/lib/utils`.
  Add shadcn components through the CLI into `src/components/ui/`, don't copy them by hand.
- Interactive elements need accessible names and keyboard support.

## TypeScript

Strict mode. No `any`, no `@ts-ignore` / `@ts-expect-error`, no non-null assertions to silence errors.
Fix the type, or derive it from the Zod schema with `z.infer`.

## Never

- Add a dependency without asking.
- Skip, disable or weaken a test, or loosen an RLS policy, to make something pass.
- Commit `.env*` files (only `.env.example`), keys or real credentials. Demo data stays synthetic and labelled.
- Change CI or deployment config unless the task is about it.
- Push to `main` directly; work on a branch and open a PR.
