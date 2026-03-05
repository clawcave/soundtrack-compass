# Soundtrack Compass

A playful mood-to-music planner where users log a daily “vibe” (e.g., calm, focused, bold) and the app generates a tiny playlist card using locally curated prompts (no streaming APIs): suggested genres, tempos, and a 3-track “imaginary setlist” with editable titles. It includes a weekly grid view, quick-searchable tags, and a “shuffle today’s vibe” button that remixes suggestions with simple client-side rules. Entries are saved to localStorage, and the UI is split into clear components: VibePicker, SetlistCard, WeekGrid, TagFilter, and HistoryDrawer.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
