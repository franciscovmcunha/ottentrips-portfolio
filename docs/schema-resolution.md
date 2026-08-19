# Schema resolution: no fixed input format

## The problem

A "guest export" from one hotel is not the same shape as one from another hotel, even
when both come from the same PMS vendor — column order, header wording, and even
language (a hotel's report can be in Portuguese, Spanish, or English) vary. Some PMS
setups export identity and stay data in one unified report; others split them across two
or more files that have to be joined back together. There is no schema to code against
up front — the schema has to be *discovered* per file, every time.

## Two-tier resolution

**Fast path.** If a file's headers match a previously-confirmed format exactly, it's
mapped instantly with no ambiguity — this is how every file from a hotel already
onboarded gets processed, at zero marginal cost.

**Fallback path**, when headers don't match anything known: each header is normalized
(case, accents, punctuation) and matched against a dictionary of known aliases per
canonical field (e.g. "check-in", "arrival date", "fecha de entrada", and "chegada" all
resolve to the same field). An exact alias match is accepted automatically; a
high-confidence fuzzy match is accepted; anything below a confidence threshold is left
**unmapped** rather than guessed — and if an unmapped column turns out to be a field the
pipeline actually needs, the whole ingestion run fails loudly with a clear diagnostic
instead of silently producing incomplete data.

## The alias dictionary grows from real cases

The dictionary isn't built by anticipating every PMS vendor in advance — it's seeded with
the formats already seen, and grows by one entry every time a new hotel's format needs a
fallback match reviewed once and confirmed. This mirrors how the fast-path format
registry itself grows: a format is promoted from "resolved by fallback" to "known format"
only after a human has confirmed it once.

## Reconciling multiple files

When identity and stay data arrive split across files, they're joined by whichever key
both files actually share: a shared booking reference when one exists (the strongest
possible key), falling back to the same identity-resolution key described in
[`identity-resolution.md`](identity-resolution.md). If two files disagree on the value of
the same field for what resolves to the same record, that conflict is recorded for
review — it is never silently overwritten by whichever file happened to be read last.
