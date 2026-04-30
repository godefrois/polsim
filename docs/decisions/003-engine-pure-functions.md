# ADR 003 — Simulation engine as pure functions

## Status
Accepted

## Context
The engine needs to be unit-testable without infrastructure,
and game states need to be replayable deterministically for
debugging and audit purposes.

## Decision
tickEngine(state, seed) takes a GameState and an RNG seed,
returns {newState, events[]}. No database calls, no network
calls, no randomness outside the seeded RNG.

## Consequences
- Engine is fully testable with no Docker or DB
- Any historical state can be replayed exactly
- Server layer owns all I/O and persistence
- RNG seed must be logged per tick
