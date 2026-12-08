# Loopnote

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](apps/web/package.json)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](apps/web/package.json)
[![Hono](https://img.shields.io/badge/API-Hono-E36002)](apps/web/package.json)
[![Turborepo](https://img.shields.io/badge/monorepo-pnpm%20%2B%20Turborepo-EF4444?logo=turborepo&logoColor=white)](package.json)

Loopnote turns photos a user chooses into reviewed notes, summaries, and spaced flashcards — on the web, synced across that user's devices. It is a free closed beta: it does not scan a photo gallery in the background, does not work offline, and does not bill.

Default product language is Indonesian (`id`), with English (`en`) secondary.

```mermaid
flowchart LR
  U["User"] --> W["apps/web<br/>Next.js 16 · React 19"]
  W -->|"/api/*"| H["Hono route handler"]
  H --> S["server layer<br/>apps/web/src/server"]
  P["shared packages<br/>config · design tokens · schemas"] -.-> W
  P -.-> WK["apps/worker<br/>background service<br/>(foundation: heartbeat + shutdown)"]
```

## Stack

- **Web app:** Next.js 16 (App Router), React 19, Tailwind CSS 4, Hono API routes, Zod
- **Monorepo:** pnpm workspaces + Turborepo — `apps/web`, `apps/worker`, and shared `packages/*` (UI, design tokens, schemas, config)
- **Testing:** Vitest (unit + integration), Playwright (e2e)

## Requirements

- Node.js 24
- pnpm 12

## Run

```bash
pnpm install
cp .env.example .env   # fill in the values
pnpm dev               # http://localhost:3000
```

## Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Run all apps in development |
| `pnpm build` | Build all apps |
| `pnpm test` | Unit tests (Vitest) |
| `pnpm test:integration` | Integration tests |
| `pnpm e2e` | Playwright end-to-end tests |
| `pnpm typecheck` / `pnpm lint` / `pnpm format:check` | Static checks |
| `pnpm verify` | Typecheck, lint, env check, token contrast, formatting, unit tests |
| `pnpm verify:full` | `verify` plus integration and e2e |

## Docs

- `SPEC.md` — root spec: objective, structure, code style, testing strategy, boundaries
- `CAPABILITY-MAP.md` — module map, release phases, build order

## License

MIT
