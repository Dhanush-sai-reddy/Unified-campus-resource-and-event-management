# UniNexus — Unified Campus Resource & Event Management

Campus resource/event management system with a React frontend, a Node.js API,
and a Go scheduler service. Built as a hackathon project — read the
[Limitations](#limitations) section before judging what's production-ready.

> **README policy:** Only claims verified in the code in this repo are stated
> below. No benchmarks, SLA, or infrastructure claims without a file to point to.

## What's in the repo

| Path | What it is |
|---|---|
| `App.tsx`, `components/`, `types.ts`, `constants.ts` | React 19 + Vite + TypeScript frontend (HashRouter) |
| `services/store.ts` | In-memory mock store (seed data from `constants.ts`) — **this is what the UI currently runs on** |
| `services/api.ts` | Typed API client for the backend (`VITE_API_URL`, JWT from `localStorage`); used when `VITE_USE_MOCKS !== 'true'` — not yet fully wired into every screen |
| `services/geminiService.ts` | Optional Gemini helpers: event-description generation (used in `Events.tsx`) and a resource-recommendation function (defined, not yet called from UI) |
| `api/` | Node.js/Express API: auth (JWT + bcryptjs), users, clubs, events, resources, notifications, chat + Socket.io rooms, Prisma → PostgreSQL (`api/prisma/schema.prisma`) |
| `scheduler/` | Go/Fiber service: resource & booking CRUD, per-resource interval-tree overlap checks (`scheduler/pkg/interval/`) loaded from Postgres at startup |

Frontend features: role picker login (Admin / Organizer / Student — mock,
see Limitations), Dashboard with Recharts chart, Events with
draft→pending→approved lifecycle, Resources/bookings, Clubs, and per-event
chat channels (approving an event posts a welcome message, `services/store.ts`).

## Tech stack (verified in manifests)

- **Frontend:** React 19, React Router, Vite 6, TypeScript ~5.8, Tailwind CSS
  (CDN in `index.html`), Recharts, lucide-react, date-fns, `@google/genai`
- **API (`api/package.json`):** Express 4, Prisma 5, PostgreSQL, Socket.io 4,
  jsonwebtoken, bcryptjs, cors, simple-git (audit service in
  `api/src/services/gitAudit.ts`)
- **Scheduler (`scheduler/go.mod`):** Go 1.21, Fiber v2, pgx v5, godotenv

There are **no** Docker, Docker Compose, or Nginx files in this repo.

## Running it

Prerequisites: Node.js 18+, Go 1.21+, PostgreSQL.

```bash
git clone https://github.com/Dhanush-sai-reddy/Unified-campus-resource-and-event-management.git
cd Unified-campus-resource-and-event-management

# Frontend only (mock mode — works with no backend)
npm install
npm run dev            # http://localhost:3000
```

Backend (optional — the UI's mock store does not need it):

```bash
# API
cp api/.env.example api/.env   # set DATABASE_URL, JWT_SECRET
cd api && npm install && npx prisma generate && npx prisma db push && npm run dev
# listens on PORT (default 5000 in code, 3001 in .env.example)

# Scheduler
cp scheduler/.env.example scheduler/.env   # set DATABASE_URL
cd scheduler && go run .           # default port 3002
```

Optional Gemini: set `GEMINI_API_KEY` in a root `.env` (see `vite.config.ts`).
Without it the app still runs; AI helpers report the key is missing.

The API base URL for `services/api.ts` is `VITE_API_URL`
(default `http://localhost:5000`).

## Limitations (honest list)

- **Frontend runs on mock data by default.** Login is a role picker persisted
  to `localStorage` (`services/store.ts`); there is no real auth, persistence,
  or conflict detection in the UI. The API client in `services/api.ts` exists
  but screens are not all migrated to it.
- **Backend is present but unverified end-to-end.** No tests in the repo; the
  Express API and Go scheduler have not been run together as a packaged
  system here. `scheduler/.env.example` defaults to port 3002; the API's
  `.env.example` port (3001) differs from its code default (5000) — set
  `PORT` explicitly.
- **No performance numbers.** The interval tree exists
  (`scheduler/pkg/interval/tree.go`); claims like query latency would need a
  benchmark run — none is included.
- Tailwind via CDN, placeholder JWT secret in `.env.example` (rotate before
  any real deployment), no Docker/Nginx despite earlier README drafts.

## License

MIT
