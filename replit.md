# Skillyx

An interactive collaborative learning platform for professional training — NOT passive video courses. Features live sessions, community chat, assignments, progress tracking, trainer profiles, and DZD pricing.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied at `/api`)
- `pnpm --filter @workspace/skillyx run dev` — run the React frontend (port 21138, proxied at `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Wouter routing + TanStack Query + shadcn/ui + Tailwind CSS v4
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/skillyx/` — React+Vite frontend (routes at `/`)
- `artifacts/api-server/` — Express 5 API server (routes at `/api`)
- `lib/db/` — Drizzle ORM schema + migrations
- `lib/api-spec/` — OpenAPI spec (`openapi.yaml`) — source of truth for all API contracts
- `lib/api-client-react/` — Generated React Query hooks + Zod schemas (from Orval codegen)
- `artifacts/skillyx/src/pages/` — All frontend pages
- `artifacts/skillyx/src/index.css` — Theme with Royal Blue #003BFF + Cyan #00D9FF palette

## Architecture decisions

- **Contract-first API**: OpenAPI spec in `lib/api-spec/openapi.yaml` drives both server Zod validation and client React Query hooks via Orval codegen.
- **Auth deferred**: All enrollments use `demo-user` as hardcoded userId — auth can be added via Replit Auth or Clerk.
- **No proxy configs**: Vite → API calls go through shared reverse proxy at `localhost:80` (paths: `/api`). No Vite proxy needed.
- **Full-screen pages**: `LiveSessionRoom` and `Login` bypass the Navbar/Footer layout (standalone pages).
- **DZD pricing**: All prices stored as integers in DZD (Algerian Dinar).

## Product

- **Home**: Hero, how it works, featured programs, upcoming sessions, categories, trainers, CTA
- **Programs** (`/programs`): Searchable, filterable program catalog with category pills
- **Program Detail** (`/programs/:id`): Full program page with session schedule, trainer, enrollment card
- **Live Sessions** (`/live-sessions`): List of all upcoming sessions with LIVE badge
- **Live Session Room** (`/live-sessions/:id`): Full-screen classroom UI with chat, participants, controls
- **Dashboard** (`/dashboard`): Stats (enrolled, streak, progress), enrolled programs with progress bars, upcoming sessions
- **Community** (`/community/:programId`): Private course community chat with trainer/student distinction
- **Progress** (`/progress`): Per-program progress with attendance rate, streaks, badges, assignments
- **Login** (`/login`): Login + Signup tabs with Google SSO placeholder
- **Profile** (`/profile`): User profile with stats, menu, enrolled programs

## DB Schema

- `trainers` — trainer profiles (name, specialty, avatar, bio, rating)
- `programs` — training programs (title, description, category, trainer_id, price_dzd, duration_weeks, level)
- `live_sessions` — scheduled live classes (program_id, title, scheduled_at, duration_minutes, status)
- `enrollments` — user enrollments (program_id, user_id, status, progress_percent)
- `messages` — community messages (program_id, author_name, content, is_trainer)
- `assignments` — program assignments (program_id, title, description, due_date, status)

## Seeded Data

- 4 trainers (Yasmine Benali, Karim Meziane, Sofia Hadjadj, Rania Bensaid)
- 7 programs across 6 categories
- 15 live sessions
- 3 enrollments for `demo-user`
- 12 community messages
- 5 assignments

## User preferences

- DZD pricing (Algerian Dinar)
- Royal Blue #003BFF + Cyan #00D9FF brand palette
- Interactive/collaborative — not passive video watching

## Gotchas

- Always run `pnpm --filter @workspace/api-spec run codegen` after changing `openapi.yaml`
- `pnpm --filter @workspace/db run push` only for dev; production needs proper migrations
- Do NOT run `pnpm dev` at workspace root — use workflow restart
- Verify artifacts with `typecheck`, not `build` (build needs PORT env var)
- Hook pattern: queries return `T` directly, mutations use `{ data: {...} }`, `queryKey` required when using `enabled`

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- OpenAPI spec: `lib/api-spec/openapi.yaml`
- Generated hooks: `lib/api-client-react/src/generated/api.ts`
