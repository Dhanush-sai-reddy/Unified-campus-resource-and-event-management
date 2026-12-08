# UniNexus — Unified Campus Resource & Event Management

Frontend prototype (React + TypeScript + Vite) for managing campus resources,
events, clubs, and bookings. State is held in memory with mock seed data —
there is no backend in this repository yet.

> **Honest scope:** This is a UI/state prototype built for a hackathon-style
> demo. It does **not** include a Go scheduler, a Node.js API, PostgreSQL,
> Docker, Nginx, or Socket.io. Login is a mock role picker persisted to
> `localStorage`. See [Limitations](#limitations) below.

## What it does

- **Role-based views** — pick Admin / Organizer / Student at login:
  - Students are routed to Events; Resources is hidden from them.
  - Admins/Organizers get a Dashboard (Recharts pie chart), Events, Resources, Clubs, Chat.
- **Events** — create events, draft → pending → approved/rejected lifecycle,
  multi-resource selection (`locationResourceIds` in `types.ts`).
- **Resources & bookings** — room/lab/hall/equipment resources, add/remove
  resources, create bookings (`components/Resources.tsx`).
- **Clubs** — list clubs with members/leads (`components/Clubs.tsx`).
- **Chat** — per-event channels; approving an event auto-posts a welcome
  message into that event's channel (`services/store.ts`).
- **Gemini helpers** (`services/geminiService.ts`, optional):
  - `generateEventDescription` — turns a title + rough notes into a ≤150-word
    event description (used in `components/Events.tsx`).
  - `recommendResource` — defined but not yet wired into the UI; asks Gemini
    to pick the best single resource for a requirement.

## Tech stack (actual)

| Layer | Used here |
|---|---|
| Framework | React 19, React Router (`HashRouter`) |
| Build | Vite 6, TypeScript ~5.8 |
| Styling | Tailwind CSS (CDN script in `index.html`) + custom CSS |
| Charts / icons | Recharts, lucide-react |
| Dates | date-fns |
| AI (optional) | `@google/genai` — Gemini, needs `GEMINI_API_KEY` |
| State | Custom hook `useStore()` (`services/store.ts`), React state only |

## Project structure

```
App.tsx               Routes + role gate
types.ts              User / Club / Event / Resource / Booking / ChatMessage
constants.ts          Mock seed data (users, clubs, resources, events, bookings)
services/
  store.ts            In-memory store hook; mock login via localStorage
  geminiService.ts    Gemini description + resource-recommendation helpers
components/
  Dashboard.tsx  Events.tsx  Resources.tsx  Clubs.tsx
  Chat.tsx  Layout.tsx  Login.tsx  Common.tsx
  ui/                 Badge, Button, Card, Input, Modal, StatCard, Typography
```

## Getting started

Prerequisites: Node.js 18+.

```bash
git clone https://github.com/Dhanush-sai-reddy/Unified-campus-resource-and-event-management.git
cd Unified-campus-resource-and-event-management
npm install
npm run dev          # Vite dev server on http://localhost:3000
```

Build / preview:

```bash
npm run build
npm run preview
```

Optional Gemini features: copy your key into a `.env` file as
`GEMINI_API_KEY=...` (read via `vite.config.ts`). Without it, the app still
runs — the AI helpers return/ show "API Key missing."

## Limitations

- No backend, database, auth, or API calls — all data is mock seed data in
  `constants.ts` and lost on page reload (except the mock login user).
- No conflict detection on bookings, no real-time transport (chat is local
  React state only), no tests.
- Tailwind is loaded from CDN for the prototype; a production setup should
  install it via PostCSS.

## License

MIT
