# ADR 002 — Audit log built before any other system

## Status
Accepted

## Context
Game state corruption is unrecoverable without a complete
record of every state change. Player disputes require an
authoritative record of who did what and when.

## Decision
The audit log table and log_change() function are the first
things built, before any constituency, player, or election
schema exists. All subsequent tables add audit triggers
before going to production.

## Consequences
- Every state change is recoverable from day one
- Slightly more complex write transactions
- Admin dispute resolution is always possible
- Full game replay from any point in history is possible
