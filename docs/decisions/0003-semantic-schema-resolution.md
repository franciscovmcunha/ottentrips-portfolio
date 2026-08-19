# 0003 — Resolve unknown schemas semantically, don't hardcode per vendor

## Context
Input files arrive in header formats that vary by vendor, version, and language, with
no advance way to enumerate every format that will ever appear.

## Decision
Maintain a small registry of fully-confirmed formats for the fast path, and a fallback
resolver that matches unknown headers against a canonical-field alias dictionary by
normalized text and fuzzy similarity — accepting high-confidence matches automatically
and leaving low-confidence or absent matches unmapped rather than guessed.

## Why
Hardcoding a mapping per vendor doesn't scale past a handful of known formats and fails
completely, with no signal, the first time an unanticipated format appears. A resolver
that can say "I don't know what this column is" is strictly safer than one that
silently assumes wrong.

## Trade-off accepted
The fallback path needs a one-time human confirmation the first time a genuinely new
format appears, before it's promoted to the fast-path registry. This is a deliberate
checkpoint, not friction to remove — it's the only point where a wrong automatic
mapping would otherwise go unnoticed.
