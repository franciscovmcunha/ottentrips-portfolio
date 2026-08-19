# 0002 — Resolve guest identity by key priority, not name matching

## Context
The same guest can appear multiple times across sources with no shared unique ID. Some
form of matching is needed to avoid duplicate guest records.

## Decision
Build the resolution key from the first available identifier in a fixed priority order:
verified email, then phone, then normalized name — and never resolve two records to the
same identity on name alone if a stronger identifier is available for either.

## Why
A name-only match silently merged two different guests who shared a normalized name in
an earlier version. The fix wasn't a better matching algorithm — it was refusing to
treat a weak signal (name) as equivalent to a strong one (a verified email), and
refusing to guess at all when multiple candidates match on the same key.

## Trade-off accepted
Records with only a name available (no email or phone) resolve less confidently and are
more likely to be flagged ambiguous rather than auto-merged. This is accepted
deliberately — a false "no match" is recoverable by a human review step; a false merge
is not.
