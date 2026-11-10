# Cockpit

A personal planning dashboard that runs fully in the browser and keeps all data locally in IndexedDB.

## Why I built it

I wanted one place for what I'm doing today, this week, this month and this quarter, together with my calendar, a list of ideas I've deliberately postponed, and a simple way to log and manage anxiety. I didn't want an account or a server for that, so everything stays on the device.

## What it does

- **Cockpit (home):** today and week tasks, month and quarter objectives, a "current focus" line, the top Parking Lot items, and a quick anxiety score for the day. A "flight path" panel cycles through the today / week / month / quarter lists.
- **Mission:** tabs for Today, Week, Month and Quarter. Today and Week hold tasks (with optional category and due date). Month and Quarter hold objectives. Items can be added, edited, checked off and archived.
- **Schedule:** a calendar with month, week and day views. Events have a type (fitness, work, social, personal, other), a time range, location and notes.
- **Stats:** a one-year activity heatmap from completed tasks, this week's completions, current and longest streak, event balance by type, progress against weekly targets (for example "3 fitness sessions a week"), a 30-day anxiety trend and objective completion rates. All computed on the client in `statsEngine.ts`.
- **Parking Lot:** ideas I'm not acting on yet, with tags, search, archive and a review mode that steps through items one by one. Items untouched for 30+ days are marked stale, and 60+ days as decaying.
- **Calm Mode:** daily anxiety logs (score, thought, body, notes), a history list, and a set of calming messages I can add to and pin. An emergency mode shows the messages full-screen one at a time.
- **Settings:** scanline overlay level, reduce motion, and a reset that wipes local data.
- Keyboard shortcuts: `n` opens quick add on the home page, `/` focuses Parking Lot search, `Esc` closes modals. In emergency mode, `Right`/`Space` and `Left` move between messages.

## How it works

- Data is stored in IndexedDB through Dexie. The schema in `src/lib/db/database.ts` is versioned (currently version 4), and on first load `seed.ts` adds default settings, calm messages and categories.
- Pages never touch Dexie directly. Each entity has a repository (`src/lib/repositories`) that implements an interface from `interfaces.ts`. The idea is to be able to add a cloud-backed implementation later without changing the UI.
- It's a Next.js App Router app, but every page is a client component since all data is local.
- `next-pwa` adds a web manifest and a service worker for installability. The service worker is disabled in development.
- Charts (heatmap, bar, line, progress ring) are small hand-written components, not a chart library.

## Tech stack

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Dexie (IndexedDB), next-pwa.

## Running it

```bash
npm install
npm run dev      # http://localhost:3000
```

Production build:

```bash
npm run build
npm start
```

No environment variables are needed.

## Project structure

```
src/
  app/                  pages: home, mission, schedule, stats, parking-lot, calm, settings
  components/
    calendar/           month/week/day views and event form
    stats/              heatmap, charts, target manager
    layout/             app shell and navigation
    ui/                 shared panels, buttons, modals, inputs, toasts
  lib/
    db/                 Dexie schema and seed data
    models/             TypeScript types
    repositories/       data access layer
    utils/              date helpers and stats calculations
```

## Limitations and next steps

- Data only lives in one browser. There is no sync, backup or export yet; clearing site data deletes everything.
- Cloud sync and auth are planned (the repository layer was written with that in mind), but nothing is implemented.
- No tests.
