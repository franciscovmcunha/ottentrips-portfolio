# Identity resolution: the same guest, many times

## Why this is harder than it sounds

A guest can appear in the data multiple times: once per stay, sometimes duplicated
across a historical export and a live booking feed, sometimes split across files with no
shared reference. Getting this wrong doesn't just create duplicate rows — it silently
misattributes stays, loyalty history, and outreach to the wrong person.

## Key priority, not name matching

Identity resolution never trusts a name alone. The resolution key is built with a fixed
priority: a verified email address first, a phone number second, a normalized full name
only as a last resort when nothing else is available.

## The bug that motivated this

An earlier version resolved identity by normalized name alone when nothing else was
available, using a simple name → guest-ID lookup. Two different guests who happened to
share a common name (after normalization) collided in that lookup — every booking from
one of them was silently attributed to the other's record instead of being flagged. The
fix was structural, not a patch: build a key → *list of candidates* index instead of a
key → single ID index, and when a lookup returns more than one candidate, **the pipeline
refuses to guess.** The row is marked ambiguous, excluded from anything that would act on
it, and counted so the ambiguity is visible rather than silent.

## Proxy contact addresses

Some booking sources report a masked/relay contact address instead of the guest's real
one (a proxy address that only remains active for a limited window tied to the stay).
These are still useful as a *deduplication signal* — they're stable enough, for that one
window, to recognize "this is the same booking" — but are explicitly never treated as a
durable, reusable contact channel once that window closes.
