# Data pipeline: sources → bronze → silver → gold

## Two ingestion paths, one destination

Guest and stay data enters the system through two different paths that converge on the
same downstream model:

1. **Historical (batch)** — at onboarding, a hotel exports its guest/booking history
   from its PMS as CSV or Excel and uploads it once. This is the only way to get a
   hotel's pre-existing guest relationships into the system at all.
2. **Live (continuous)** — going forward, hotels forward OTA booking-confirmation and
   channel-manager emails to a dedicated inbox, read on a schedule and parsed for new
   reservations, changes, and cancellations.

Both paths write into the same three-layer model below, so everything downstream
(segmentation, campaigns, dashboards) is indifferent to *how* a guest record arrived.

## Bronze: preserve exactly what arrived

Every ingested row is written to a bronze table as close to verbatim as the source
format allows — usually a JSON blob of the raw row, tagged with its source and an
ingestion-run ID — **before any cleaning, typing, or transformation happens.**

This wasn't a design nicety I started with; it came from a real incident: a downstream
guest record turned up with a name that had been corrupted somewhere in the cleaning
step (a character-encoding mismatch several steps upstream). Because the *cleaned*
value was all that had been kept, there was nothing to recover from — the original,
correct value was already gone. After that, the rule became: **the raw value is always
persisted before any transformation touches it**, so a cleaning bug is a bug you can fix
and re-run, not a bug that has already destroyed the data.

## Silver: typed, resolved, still per-source

Silver models parse and type the bronze rows, apply the schema resolution described in
[`schema-resolution.md`](schema-resolution.md), and resolve guest identity as described
in [`identity-resolution.md`](identity-resolution.md) — but still represent data close
to its source shape. This is where a row can be marked `ambiguous` or `unmapped` and
excluded from anything downstream, rather than guessed at.

## Gold: the marts the product actually reads

Gold models aggregate silver into the shapes the product needs — a "contactable guest"
mart (guests eligible for outreach, with a resolved single identity), an occupancy mart
(bookings by date and room category), and enriched guest segments (repeat-guest flags,
recency, stay value tier) used to prioritize outreach.

## Why dbt

The silver → gold transformation is where the business logic that actually changes
(segmentation rules, eligibility rules) lives, and it changes often enough that it needs
to be testable and reviewable independently of the ingestion code. dbt's test framework
is used to assert invariants at each layer boundary — for example, that no row flagged
ineligible for contact ever appears in a contactable mart, and that no guest-level metric
is computed from a status other than a completed stay.
