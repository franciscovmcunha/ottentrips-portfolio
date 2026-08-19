# Data quality: bad data is a result, not a failure to hide

## Two different questions

"Is this row usable?" and "are we allowed to act on it?" are kept as two separate gates,
deliberately never conflated:

- **Technical validity** — does the row parse into a coherent record at all (plausible
  dates, a resolvable identity, no structurally broken fields)?
- **Eligibility** — even for a technically valid row, is there an actual, current basis
  for using this contact (versus a proxy address, versus an explicit opt-out already on
  file)?

A row can pass one gate and fail the other, and both outcomes are tracked separately.

## Validation rules that turned out to matter in practice

- A stay's checkout date has to be after its check-in date — this sounds too obvious to
  mention, but a real bug traced back to a report using an *export* date in a field that
  looked like a check-in date, silently producing impossible date ranges downstream.
- Phone numbers in local (non-international) format can't be parsed without knowing
  which country to assume — a sensible regional default made a large share of phone
  numbers, previously discarded as invalid, usable.
- Placeholder values (a default date of birth a front-desk system fills in rather than
  leaving the field blank) are detected and treated as "unknown," not as real data.

## Failure is counted, not swallowed

Every ingestion run reports how many rows were processed, how many failed validation,
and how many were ambiguous — as first-class, visible numbers, not as a log line nobody
reads. A run that "succeeds" while silently excluding 40% of its rows is not treated as
a success; it's a signal that something about that source needs review.
