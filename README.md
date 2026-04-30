# polsim

A web-based political simulation. See `docs/architecture.md` for system design.

## Prerequisites
- Node.js 20+
- pnpm 9+
- Docker (for local Postgres + Redis)

## Getting started

\`\`\`bash
pnpm install
docker-compose -f infra/docker-compose.yml up -d
pnpm dev
\`\`\`

## Structure

- `apps/client` — React frontend
- `apps/server` — Node.js API + WebSocket server
- `packages/engine` — Pure simulation engine, no I/O
- `packages/types` — Shared TypeScript types
- `packages/config` — Game tuning constants
- `db/` — Migrations and seed scripts
- `docs/` — Design documents and Architecture Decision Records
