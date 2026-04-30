# ADR 001 — Monorepo structure

## Status
Accepted

## Context
Client, server, and simulation engine need to share TypeScript
types without duplication. Separate repos would require a
published package registry for internal packages.

## Decision
Single monorepo using pnpm workspaces and Turborepo.
Packages are @polsim/engine, @polsim/types, @polsim/config.

## Consequences
- Types are shared across all apps without publishing
- Single git history for all related changes
- CI runs across all packages on every PR
- Split into separate repos only if team size demands it
