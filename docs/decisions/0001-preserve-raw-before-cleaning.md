# 0001 — Preserve raw data before any cleaning step

## Context
Guest records are cleaned (name normalization, deduplication, typing) on their way from
ingestion to the models the product reads. Cleaning logic changes over time and
sometimes has bugs.

## Decision
Every ingested row is persisted verbatim (bronze) before any cleaning touches it. All
downstream cleaning reads from bronze and writes to separate layers — it never mutates
or discards the original.

## Why
A real incident motivated this: a cleaning-step bug corrupted a value, and because only
the cleaned value had been kept, the original was already gone by the time the
corruption was noticed. Preserving raw data doesn't prevent cleaning bugs, but it makes
every one of them recoverable — fix the logic, re-run from bronze, done. Without it, a
cleaning bug is a data-loss incident.

## Trade-off accepted
Extra storage for a table that's rarely queried directly. At this project's data
volumes, negligible; would need revisiting at a much larger scale.
